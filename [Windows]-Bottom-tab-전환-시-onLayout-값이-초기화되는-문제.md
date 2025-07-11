## 문제 상황

BottomSheet의 상하 이동을 제어하기 위해 `Animated.View`의 높이를 `onLayout`으로 측정하고, 해당 높이만큼 y좌표를 위아래로 translate하도록 애니메이션을 구성했다.

```tsx
const BottomSheet = ({ ... }) => {
  const containerHeightRef = useRef(Dimensions.get('screen').height);
  
  const onContainerLayout = (e: LayoutChangeEvent) => {
    containerHeightRef.current = (e.nativeEvent.layout.height);
  };

  const popupAnimatedStyle = {
    transform: [
      {
        translateY: animation.interpolate({
          inputRange: [0, 1],
          outputRange: [containerHeightRef.current, 0],
        }),
      },
    ],
  };  

  ...
  return (
    <Backdrop>
      <Animated.View
        onLayout={onContainerLayout}
        style={popupAnimatedStyle}
      >
        {children}
      </Animated.View>
    </Backdrop>
  );
};
```

이때 Windows 환경에서 문제가 발생했다. 첫 렌더 시에는 문제없이 동작하지만, 바텀 탭 전환  이후에 BottomSheet의 애니메이션 속도가 비정상적으로 빨라지는 문제가 있었다.

## 원인 파악하기

`onLayout`으로 측정한 height가 바텀 탭 전환 이후에, useRef 초깃값으로 할당해 줬던 `Dimensions.get('screen').height`로 고정되는 것이 원인이었다. 바텀시트의 높이가 전체 스크린 높이로 설정되어 상하 이동 애니메이션이 비정상적으로 빠르게 보였던 것이다.
ref에 저장되어 있어야 할 값이 초깃값으로 대체되고 있으므로, 탭 전환 시에 BottomSheet 컴포넌트가 언마운트되고 있을 가능성이 있었다. 이를 확인하기 위해 `useEffect`의 cleanup 함수에 Alert를 띄워 디버깅해 보았다.

```tsx
  // BottomSheet.tsx
  useEffect(() => {
    ...
    return () => {
      animationInstance.stop();
      Alert.alert('Component has unmounted');
    };
  }, [enabled, animation]);
```

테스트 결과, Android에서는 탭 전환 시 Alert가 발생하지 않으나 Windows 환경에서는 탭 전환 시에 Alert가 발생하는 것을 확인할 수 있었다. 이는 Windows 환경에서 탭 전환 시 컴포넌트의 언마운트가 발생한다는 것을 의미한다.

관련하여 조사해본 결과, 나와 비슷한 이슈를 발견할 수 있었다.

> https://github.com/react-navigation/react-navigation/issues/12172
> 
> 
> 
> *I use bottom tab navgiation react native for windows, **when clicking on a tab all screens in the tab are initialized again**. I tried initializing a new project and got the same situation. I use the latest version of react native, react native windows navigation.*
> 
> ***react native windows is unmounting unfocused screens** (iirc when they are hidden from a11y). **it's a bug in react native windows** since the same code works correctly on all other platforms.*
> 

요약하면 react native windows에서 navigator가 포커스 해제된 화면을 언마운트하는 버그가 존재한다는 내용이다.

`react-navigation`은 내부적으로 `react-native-screens`를 사용한다. 그런데 예전에 Windows에서 `react-native-screens`가 문제를 일으켜 비활성화해 두었는데, 이 때문에 발생한 문제일 가능성도 있었다. 이를 확인하기 위해 Android에서도 `react-native-screens`를 비활성화 후 테스트해보았다. 하지만 Android에서는 여전히 탭 전환 시에도 컴포넌트의 unmount가 트리거되지 않았는데, 결국 RNW의 내부적인 문제가 맞는 듯하다.

## 문제 파헤치기

그런데 다른 탭으로 전환 시에 화면이 언마운트된다고 해도, 다시 해당 탭으로 전환하게 되면 언마운트되었던 화면이 다시 마운트될 것이고, 이때 BottomSheet 컴포넌트의 `onLayout` 함수가 실행되어야 하지 않는가? 하지만 실제로는 탭 전환 시에 `onLayout` 함수는 실행되지 않는다.

그 이유를 찾기 위해 문제의 원인이 될 수 있는 다른 지점을 탐색해보고자 했다.

현재 BottomSheet는 내부적으로 Backdrop의 구현을 사용한다. 그리고 이 Backdrop은 `@gorhom/portal` 패키지를 사용하여 포탈로써 전역적인 동작을 구현하였다. PortalHost를 Navigator보다 상위 레벨에 선언해 두고, 이 PortalHost를 구독하는 Portal을 Backdrop에서 사용함으로써 어느 화면에서든 Backdrop이 화면보다 위에 출력될 수 있도록 한다.

이때 Portal의 사용 방식에서 문제가 발생했을 듯했고, 직감이 들어맞았다.

```tsx
// Backdrop.tsx
const Backdrop = ({ ... }) => {
  ...
  return (
    <Portal 
      handleOnMount={mount => mount()}
      handleOnUnmount={unmount => {}}
      hostName='BackdropPortalHost'
    >
      <Animated.View
        style={[
          backdropStyle({ enabled }),
          backdropAnimatedStyle,
        ]}
      >
        <Pressable onPress={onPress} style={{ flex: 1 }} />
      </Animated.View>
      {children}
    </Portal>
  );
```

디버깅을 수행하다가 얼떨결에 해결 방법을 찾았다.

`@gorhom/portal` 에서 Portal 컴포넌트의 마운트 및 언마운트 시점을 개발자가 제어할 수 있도록 하는 `(mount)=>handleOnMount`, `(unmount)=>handleOnUnmount` API를 제공하는데, `(unmount)=>handleOnUnmount`에서 `unmount` 콜백을 호출하지 않도록 하면 문제가 발생하지 않았다.

하지만 단순히 Portal의 unmount를 호출하지 않도록 처리하면, Backdrop이 언마운트/마운트될 때마다 가상 DOM에 컴포넌트가 쌓여 성능 저하의 원인이 되거나 예상치 못한 버그를 발생시킬 수 있을 것이다. 문제를 덮어두기보다는 근본적인 원인을 찾아 해결하고자 했다.

## `@gorhom/portal` 라이브러리 코드 살펴보기

그런데 문득 의문이 생겼다. 앞서 포탈 컴포넌트의 `handleOnMount`, `handleOnUnmount`에 빈 함수를 넘겼을 때에도 해당 포탈은 정상적으로 렌더링되었다. 그렇다면 이 메서드들의 존재 의의가 무엇인가? 그리고 이들이 실제로 컴포넌트의 마운트를 제어하는 것은 맞는가?

```tsx
// Portal.tsx
const PortalComponent = ({
  name: _providedName,
  hostName,
  handleOnMount: _providedHandleOnMount,
  handleOnUnmount: _providedHandleOnUnmount,
  handleOnUpdate: _providedHandleOnUpdate,
  children,
}: PortalProps) => {
  const handleOnMount = useCallback(() => {
    if (_providedHandleOnMount) {
      _providedHandleOnMount(() => addUpdatePortal(name, children));
    } else {
      addUpdatePortal(name, children);
    }
  }, [_providedHandleOnMount, addUpdatePortal]);
  handleOnMountRef.current = handleOnMount;
...
```

라이브러리 구현 중 일부를 살펴보겠다. 개발자가 `handleOnMount`를 포탈 컴포넌트에 넘기면, 포탈은 마운트 시점에 `handleOnMount`를 실행한다. 반면 개발자가 `handleOnMount`를 넘기지 않았다면 사전 정의된 `addUpdatePortal` 을 실행한다. 따라서 개발자가 `handleOnMount` 함수를 구현할 때 콜백으로 넘어오는 `mount` (=`addUpdatePortal`) 함수를 내부적으로 호출해주지 않는다면, 해당 포탈은 PortalProvider에 등록되지 않을 것임이 자명하다.

하지만 실제로는 `handleOnMount` 에서 `mount`를 호출해주지 않아도 포탈은 정상 렌더링되었다. 그 이유는 `handleOnUpdate`에서 `handleOnMount`와 동일한 로직을 수행하고 있기 때문이었다.

```tsx
// portal.tsx
  const handleOnUpdate = useCallback(() => {
    if (_providedHandleOnUpdate) {
      _providedHandleOnUpdate(() => addUpdatePortal(name, children));
    } else {
      addUpdatePortal(name, children);
    }
  }, [_providedHandleOnUpdate, addUpdatePortal, children]);
  handleOnUpdateRef.current = handleOnUpdate;
  ...
  
  useEffect(() => {
    handleOnMountRef.current?.();
    return () => {
      handleOnUnmountRef.current?.();

      // remove callbacks refs
      handleOnMountRef.current = undefined;
      handleOnUnmountRef.current = undefined;
      handleOnUpdateRef.current = undefined;
    };
  }, []);
  useEffect(() => {
    handleOnUpdateRef.current?.();
  }, [children]);
```

첫 번째 useEffect가 마운트 시 실행되는 로직이다. 내가 포탈 컴포넌트에 `handleOnMount={() => {}}`를 넘겨 오버라이드 했기 때문에, `addUpdatePortal`을 호출하는 기본 분기(`else`)는 차단된다. 따라서 내가 넘긴 빈 함수를 호출하게 되고, 포탈이 마운트되지 않아야 할 것이다.

하지만 `handleOnMount`에 빈 함수를 넘겨도 포탈이 정상적으로 마운트되는 이유가 무엇일까? 두 번째 `useEffect`를 보면 `handleOnUpdateRef`를 호출하고 있다. 의존성 배열에 `children`이 들어가 있지만, children이 변경될 때뿐 아니라 컴포넌트가 마운트될 때도 해당 useEffect는 실행된다. 이때 내가 컴포넌트에 `handleOnUpdate`를 넘기지 않았었으므로 `addUpdatePortal`을 호출하는 기본 분기(`else`)가 실행된다.

때문에 `handleOnMount` 에 빈 함수를 넘겨도 포탈이 정상적으로 마운트되었던 것이다. 실제로 컴포넌트에 `handleOnMount`, `handleOnUpdate` 둘 다 빈 함수로 넘겨주게 되면 포탈이 동작하지 않았다. 개인적으로 직관적이지 못한 동작이라고 생각한다.

마지막으로 라이브러리의 개략적인 동작을 살펴보겠다. 포탈이 마운트될 때, 해당 포탈의 식별자인 name이 랜덤 생성된다. 모든 포탈은 PortalContext의 상태 배열 하에 관리되는데, `addUpdatePortal`이 호출될 때 해당 포탈의 name과 children을 Context Provider에 넘겨 해당 포탈 정보를 상태 배열에 push한다. 그리고 `removePortal`이 호출될 때는 해당 포탈의 name을 상태 배열에서 찾아내어 제거한다.

결론적으로 `handleOnMount`, `handleOnUnmount` 메서드는 실제로 컴포넌트의 마운트/언마운트를 제어하고 있는 게 맞으며, 이제 포탈의 언마운트 → 마운트 시에 왜 `onLayout` 함수가 호출되지 않는지를 알아봐야 한다.

## `onLayout` 함수의 동작 이해하기

GPT에게 자문을 구했다.

> GPT o4 mini
> 
> 
> `onLayout`이 불리지 않는 가장 큰 이유는, React Native의 레이아웃 알고리즘이 “뷰가 완전히 새로 생성되어 네이티브 레이어에 배치”될 때만 `onLayout` 콜백을 트리거하기 때문입니다. 지금처럼 포털 구조에서
> 
> 1. **JS 컴포넌트는 언마운트/마운트**되어도
> 2. **네이티브 뷰 트리 자체는 재사용**되면
> 
> 레이아웃 엔진에는 “이미 배치된 뷰”로 인식돼 `onLayout`을 다시 호출해 주지 않아요.
> 

요약하면 `onLayout`이 JS단이 아닌 네이티브 단에 의존성을 가지고 있는데, 포탈의 언마운트/마운트 시에 모종의 이유로 이전의 네이티브 뷰를 재사용하게 되어 `onLayout`이 트리거되지 않는다는 내용이다.

하지만 `onLayout`이 네이티브 뷰에 의존한다는 부분이 의심스러워 공식 문서를 살펴보았다.

> [https://reactnative.dev/docs/view](https://reactnative.dev/docs/view?utm_source=chatgpt.com)
> 
> 
> # **`onLayout`**
> 
> Invoked on mount and on layout changes.
> 
> This event is fired immediately once the layout has been calculated, but the new layout may not yet be reflected on the screen at the time the event is received, especially if a layout animation is in progress.
> 
> ---
> 
> ```tsx
> ({nativeEvent:LayoutEvent}) => void
> ```
> 
> ---
> 

콜백의 인자가 `nativeEvent`로 명시된 것을 보아, 네이티브 단에 의존하는 것이 맞는 듯하다. 하지만 왜 포탈을 언마운트/마운트 했을 때에 기존의 네이티브 뷰를 재사용하게 되는 것인가? 라이브러리 구현에 따르면 포탈이 새로 마운트될 때 `nanoid()` 메서드에 의해 포탈의 식별자인 `name`이 새로 랜덤 생성되므로, 라이브러리가 포탈 컴포넌트를 캐싱해두는 것은 아닐 것이다. 따라서 새로 마운트된 포탈은 완전히 새로운 ReactNode이어야 하며 이전의 네이티브 뷰와도 아무런 관계를 가지지 않아야 한다.

이에 대해 GPT가 다음과 같은 추론을 제시했다.

> GPT o4 mini
> 
> 
> `PortalComponent` 내부에서 `name`은 `useMemo` 덕분에 **한 번만** 생성됩니다. 하지만 스크린 전환으로 `PortalComponent`가 완전히 언마운트 → 리마운트되면, 그때 다시 `useMemo`가 실행되면서 `nanoid()`로 전혀 다른 `name`이 할당돼요. 즉, 사실 **키가 달라지기 때문에** “같은 키로 재사용(reuse)” 이라고 볼 수 없습니다.
> 
> 그런데도 React Native가 네이티브 뷰를 재사용해서 `onLayout`이 다시 호출되지 않는 이유는, **`PortalHost`에서 렌더할 때 key를 전혀 붙여주지 않기 때문**입니다. 소스 코드를 보면:
> 
> ```tsx
> return <>{state.map(item => item.node)}</>;
> ```
> 
> - 여기서 `item.node`(예: `<Animated.View …>`)에 `key={item.name}` 같은 프로퍼티가 없으니,
> - React는 “이 리스트 전체”를 프래그먼트 하나로 보고, 요소 간 키를 비교하지 않습니다.
> - 그 결과 **인덱스 기반**으로 간단히 “자식 노드를 재사용”해 버려서, 네이티브 레이아웃 엔진은 “이미 배치된 뷰”로 인식하고 `onLayout`을 다시 트리거하지 않습니다.

합리적인 추론으로 보인다.
React의 reconciliation 알고리즘은 리스트를 렌더할 때 key가 없으면 기본적으로 인덱스를 키처럼 사용해서 아이템을 추적한다. 즉, `state.map(item ⇒ item.node)` 에서 `key` 를 명시하지 않으면 React는 내부적으로 `0,1,2…` 같은 인덱스를 써서 같은 위치의 뷰를 “변경”으로 간주하고 재사용하게 된다. 이 때문에, 포탈에서 언마운트→마운트 사이클이 일어나더라도 같은 인덱스 위치에 다시 들어오는 뷰는 “갱신”으로 처리되어 네이티브 레이아웃이 재계산되지 않고 `onLayout`이 발동하지 않는 것이다.

```tsx
return <>
  {state.map(item => (
    <React.Fragment key={item.name}>
      {item.node}
    </React.Fragment>
  ))}
</>;
```

PortalHost에서 포탈을 렌더할 때, 각 포탈의 식별자인 `item.name`을 키 값으로 할당해 줌으로써 문제를 해결할 수 있었다.

`patch-package` 라이브러리를 이용해 위 변경사항을 반영한 패치를 생성하였고 이를 프로젝트에 적용하였다.