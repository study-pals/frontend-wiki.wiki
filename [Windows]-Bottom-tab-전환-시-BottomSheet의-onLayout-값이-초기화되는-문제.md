## 문제 상황

바텀시트의 상하 이동을 제어하기 위해 onLayout으로 컴포넌트 높이를 측정하고, enable/disable 상태에 따라 해당 높이만큼 translateY 애니메이션을 적용했다. 초기 높이 값은 전체 스크린 높이를 기준으로 설정했다.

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

이때 Windows 환경에서 문제가 발생했다. 첫 렌더 시에는 문제없이 동작하지만, 바텀 탭 전환 이후에 BottomSheet의 애니메이션 속도가 비정상적으로 빨라지는 문제가 있었다.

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

테스트 결과, Android 환경에서는 탭 전환 시 Alert가 발생하지 않았지만 Windows 환경에서는 탭 전환 시 Alert가 발생하는 것을 확인할 수 있었다. 이는 Windows 환경에서 탭 전환 과정에서 컴포넌트가 언마운트되고 있음을 의미한다.

관련 내용을 조사하던 중 유사한 이슈를 발견할 수 있었다.

> https://github.com/react-navigation/react-navigation/issues/12172
> 
> 
> 
> *I use bottom tab navgiation react native for windows, **when clicking on a tab all screens in the tab are initialized again**. I tried initializing a new project and got the same situation. I use the latest version of react native, react native windows navigation.*
> 
> ***react native windows is unmounting unfocused screens** (iirc when they are hidden from a11y). **it's a bug in react native windows** since the same code works correctly on all other platforms.*
> 

이 이슈에 따르면 React Native Windows 환경에서는 Navigator가 포커스를 잃은 화면을 언마운트하는 버그가 존재한다. Android, iOS, macOS 환경에서는 Bottom Tab 내비게이션 전환 시 이전 화면이 유지되지만, Windows에서는 이 동작이 다르게 나타나면서 문제가 발생한 것으로 보인다.

한편 react-navigation은 내부적으로 react-native-screens 라이브러리를 사용한다. 과거 Windows 환경에서 react-native-screens가 문제를 일으켜 해당 기능을 비활성화해 두었던 적이 있어, 이 설정이 원인일 가능성도 고려했다. 이를 검증하기 위해 Android 환경에서도 react-native-screens를 비활성화한 뒤 동일한 테스트를 진행했다.

그러나 Android 환경에서는 react-native-screens를 비활성화하더라도 탭 전환 시 컴포넌트의 unmount가 발생하지 않았다. 따라서 해당 문제는 react-native-windows 환경에서 발생하는 내부적인 화면 관리 동작 차이로 인한 문제로 판단했다.

## 문제 파헤치기

다른 탭으로 전환할 때 화면이 언마운트된다면, 다시 해당 탭으로 돌아왔을 때 언마운트되었던 화면이 새롭게 마운트되어야 한다. 이 경우 BottomSheet 컴포넌트의 onLayout 함수가 다시 실행되는 것이 자연스럽다. 그러나 실제로는 탭 전환 이후에도 onLayout 함수가 실행되지 않는 현상이 발생했다.

이 원인을 파악하기 위해 BottomSheet의 구조를 다시 살펴보며 문제의 가능성이 있는 지점을 탐색했다.

현재 BottomSheet는 내부적으로 Backdrop 컴포넌트를 사용하고 있으며, 이 Backdrop은 @gorhom/portal 패키지를 이용해 포탈 형태로 구현되어 있다. PortalHost를 Navigator보다 상위 레벨에 선언하고, Backdrop에서 이를 구독하는 Portal을 사용함으로써 어느 화면에서든 Backdrop이 화면 위에 렌더링되도록 구성되어 있다.

이 구조를 검토하던 중 Portal을 사용하는 방식에서 문제가 발생했을 가능성을 발견했고, 실제로 해당 부분이 원인이었다.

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

디버깅 과정에서 `@gorhom/portal`의 API를 활용하면 문제가 발생하지 않는다는 사실을 발견했다.

`@gorhom/portal`은 Portal 컴포넌트의 마운트 및 언마운트 시점을 개발자가 제어할 수 있도록 `(mount) => handleOnMount`, `(unmount) => handleOnUnmount` API를 제공한다. 이때 `handleOnUnmount` 내부에서 전달된 unmount 콜백을 호출하지 않도록 처리하면 문제가 재현되지 않았다.

그러나 단순히 Portal의 unmount 호출을 막는 방식은 근본적인 해결책이 아니다. Backdrop이 언마운트/마운트될 때마다 가상 DOM에 컴포넌트가 누적될 가능성이 있으며, 이는 성능 저하나 예상치 못한 버그로 이어질 수 있다. 따라서 문제를 우회하기보다 근본적인 원인을 파악하는 것이 필요했다.

## `@gorhom/portal` 라이브러리 코드 분석

이때 문득 의문이 생겼다. 앞서 포탈 컴포넌트의 `handleOnMount`, `handleOnUnmount`에 빈 함수를 넘겼을 때에도 해당 포탈은 정상적으로 렌더링되었다. 그렇다면 이 메서드들의 존재 의의가 무엇인가? 그리고 이들이 실제로 컴포넌트의 마운트를 제어하는 것은 맞는가? 의문을 해결하기 위해 라이브러리 구현 중 일부를 살펴보았다.

```tsx
// Portal.tsx
const handleOnMount = useCallback(() => {
  if (_providedHandleOnMount) {
    _providedHandleOnMount(() => addUpdatePortal(name, children));
  } else {
    addUpdatePortal(name, children);
  }
}, [_providedHandleOnMount, addUpdatePortal]);
```

Portal 컴포넌트는 마운트 시점에 `handleOnMount`를 실행한다. 개발자가 `handleOnMount`를 전달하지 않은 경우 기본적으로 `addUpdatePortal`이 호출되어 포탈이 PortalProvider에 등록된다.

반대로 개발자가 `handleOnMount`를 직접 구현할 경우, 콜백으로 전달되는 mount (addUpdatePortal) 함수를 내부에서 호출하지 않으면 포탈이 등록되지 않아야 한다.

하지만 실제로는 handleOnMount에서 mount를 호출하지 않아도 포탈이 정상적으로 렌더링되는 현상이 발생했다.

그 이유는 handleOnUpdate에 있었다.

```tsx
// portal.tsx
useEffect(() => {
  handleOnMountRef.current?.();
  return () => {
    handleOnUnmountRef.current?.();
  };
}, []);

useEffect(() => {
  handleOnUpdateRef.current?.();
}, [children]);
```

첫 번째 useEffect는 컴포넌트 마운트 시 실행되는 로직이다. handleOnMount={() => {}} 형태로 오버라이드하면 기본 분기(addUpdatePortal)는 실행되지 않는다.

하지만 두 번째 useEffect에서 handleOnUpdateRef가 호출되는데, 이 effect는 children이 변경될 때뿐 아니라 컴포넌트가 최초 마운트될 때도 실행된다.

이때 handleOnUpdate를 전달하지 않았다면 기본 분기(addUpdatePortal)가 실행되어 포탈이 정상적으로 등록된다.

따라서 handleOnMount를 빈 함수로 전달하더라도 포탈이 정상적으로 마운트되는 것이다. 실제로 handleOnMount와 handleOnUpdate를 모두 빈 함수로 전달하면 포탈이 동작하지 않았다.

개인적으로는 다소 직관적이지 않은 동작이라고 느껴졌다.

Portal 동작 구조

Portal의 동작 구조를 정리하면 다음과 같다.

1. 포탈이 마운트될 때 `nanoid()`를 통해 포탈의 식별자인 name이 생성된다.
2. 모든 포탈은 PortalContext의 상태 배열에서 관리된다.
3. `addUpdatePortal`이 호출되면 name과 children이 Context Provider의 상태 배열에 추가된다.
4. `removePortal`이 호출되면 해당 name을 찾아 상태 배열에서 제거한다.

즉 handleOnMount와 handleOnUnmount는 실제로 포탈의 마운트/언마운트 동작을 제어하는 역할을 수행한다.

이제 남은 의문은 다음과 같다.

> 포탈이 언마운트된 뒤 다시 마운트되는데도 왜 onLayout이 호출되지 않는가?

## `onLayout`의 동작 이해

이에 대해 GPT의 의견을 참고했다.

> GPT o4 mini
> 
> `onLayout`이 불리지 않는 가장 큰 이유는, React Native의 레이아웃 알고리즘이 “뷰가 완전히 새로 생성되어 네이티브 레이어에 배치”될 때만 `onLayout` 콜백을 트리거하기 때문입니다. 지금처럼 포털 구조에서
> 
> 1. **JS 컴포넌트는 언마운트/마운트**되어도
> 2. **네이티브 뷰 트리 자체는 재사용**되면
> 
> 레이아웃 엔진에는 “이미 배치된 뷰”로 인식돼 `onLayout`을 다시 호출해 주지 않아요.
> 

즉 JS 컴포넌트는 새로 마운트되었지만 네이티브 뷰는 재사용되는 상황이 발생할 수 있다.

이 경우 레이아웃 엔진은 이미 배치된 뷰로 인식하기 때문에 onLayout을 다시 트리거하지 않는다.

하지만 또 하나의 의문이 남는다.

Portal이 새로 마운트될 때 name은 `nanoid()`로 새롭게 생성된다. 즉 완전히 새로운 ReactNode가 생성되므로 이전 네이티브 뷰와 연결될 이유가 없어 보인다.

이에 대해 GPT는 다음과 같은 가능성을 제시했다.

## PortalHost의 key 문제

> GPT o4 mini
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

React의 reconciliation 알고리즘은 리스트를 렌더할 때 key가 없으면 기본적으로 인덱스를 키처럼 사용해서 아이템을 추적한다. 즉, `state.map(item ⇒ item.node)` 에서 `key` 를 명시하지 않으면 React는 내부적으로 `0,1,2…` 같은 인덱스를 써서 같은 위치의 뷰를 “변경”으로 간주하고 재사용하게 된다. 이 때문에, 포탈에서 언마운트→마운트 사이클이 일어나더라도 같은 인덱스 위치에 다시 들어오는 뷰는 “갱신”으로 처리되어 네이티브 레이아웃이 재계산되지 않고 `onLayout`이 호출되지 않는 것이다.

## 해결 방법

PortalHost에서 포탈을 렌더링할 때 각 포탈의 식별자인 item.name을 key로 명시하여 문제를 해결할 수 있었다.

```tsx
return (
  <>
    {state.map(item => (
      <React.Fragment key={item.name}>
        {item.node}
      </React.Fragment>
    ))}
  </>
);
```

이렇게 수정하면 React가 포탈을 서로 다른 요소로 인식하게 되고, 네이티브 뷰가 재사용되지 않아 onLayout 이벤트가 정상적으로 호출된다.

마지막으로 patch-package를 사용해 해당 변경 사항을 패치 형태로 생성하고 프로젝트에 적용하여 문제를 해결했다.