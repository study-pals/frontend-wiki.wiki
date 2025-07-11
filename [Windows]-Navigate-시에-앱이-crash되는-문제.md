## 문제 상황

우리 프로젝트의 navigation 구조는 다음과 같다.

```
RootStackNavigator
└─ BottomTabNaviator
   └─ HomeScreen
   └─ TasksScreen
   ...
└─ SettingsScreen
```

이때 Windows 환경에서, Home 화면 → Settings 화면으로 navigate 시에 앱이 crash되는 현상이 나타났다. Android 환경에서는 문제없이 동작하였기에 RNW 내부적인 문제일 가능성이 높았다.

## 문제 파헤치기

문제를 일으킬 수 있는 변수들을 소거해가며 정확한 원인 지점을 파악하고자 했다. 어떤 환경에서 문제가 발생하는지 확인하기 위해 아래의 절차대로 디버깅을 수행했다.

```
Stack.Screen -> 다른 Stack.Screen : 문제 없음
Stack.Screen -> BottomTab.Screen: 문제 없음
BottomTab.Screen → BottomTab.Screen: 문제 없음
BottomTab.Screen → Stack.Screen: 앱 crash
```

BottomTab 에서 외부 Stack.Screen으로 navigate할 때에만 문제가 발생한다. 여기서 두 가지 가능성을 떠올릴 수 있었다.

1. Windows 환경에서 Nested Navigation 구조를 사용할 때, 하위 Navigator에서 상위 Navigator로 navigate 시 문제가 발생한다.
2. BottomTabNavigator에서 StackNavigator로 navigate 시 모종의 이유(아마 내부 구현 차이)로 인해 문제가 발생한다.

BottomTabNavigator를 StackNavigator로 대체한 뒤 디버깅해 보았을 때에는 문제가 생기지 않았다. 따라서 2)의 문제인 것을 알 수 있다.

위 정보를 토대로 GPT에게 질문해 보았다.

> *GPT o3*
> 
> 
> **BottomTabNavigator가 내부적으로 쓰는 `react-native-screens` 네이티브 컴포넌트(RNSScreen·RNSScreenStackHeaderConfig 등)가 Windows 빌드엔 아직 완전 구현되지 않아, 탭(Screen) → 상위 Stack.Screen으로 푸시할 때 미존재 뷰를 생성하려다 `hresult_invalid_argument` / UIManager 오류로 즉시 크래시가 발생합니다.** 
> 
> Android에서는 해당 모듈이 포함되어 정상 작동하고, BottomTab을 Stack으로 바꿀 때 JS-only 경로로 돌아가므로 문제가 사라진다는 점이 같은 원인을 뒷받침합니다.
> 

하지만 나는 이미 Windows 환경에서 `react-native-screens`를 비활성화해 두었기 때문에, 해당 패키지 때문에 문제가 발생한다는 것을 믿기 힘들었다. 위 의문을 포함하여 다시 질문해 보았다.

> *GPT o3*
> 
> 
> `enableScreens(false)`는 네이티브 스크린을 “사용하지 않도록” 플래그만 꺼 줄 뿐이고, `@react-navigation/bottom-tabs`는 내부에서 **무조건** ScreenContainer → RNSScreen을 import·렌더링합니다.
> 
> Windows 플랫폼에는 RNSScreen 네이티브 뷰가 등록돼 있지 않으므로 첫 렌더 시 UIManager lookup이 실패해
> 
> ```
> Invariant Violation: requireNativeComponent('RNSScreen')
> ```
> 
> → 앱이 즉시 크래시납니다.
> 
> [[GitHub](https://github.com/software-mansion/react-native-screens/issues/885?utm_source=chatgpt.com)](https://github.com/software-mansion/react-native-screens/issues/885?utm_source=chatgpt.com)
> 
> react-native-screens 3.1.1+부터는 Windows를 화이트리스트에서 제외해 View로 폴백하도록 수정됐으니(또는 2.18.1로 다운그레이드·패치 스텁), 라이브러리 버전을 교체하거나 BottomTab을 JS-only 구현으로 바꾸시면 됩니다.
> 

하지만 Bottom Tab이 내부적으로 `react-native-screens`를 사용하는 것 때문에 발생하는 문제라면, 애초에 Bottom tab을 렌더할 때 문제가 발생해야 하지 않겠는가? 하지만 지금 문제는 BottomTab.Screen → Stack.Screen 로 navigate할 때에만 발생하고 있다. 위 의문을 포함하여 다시 질문해 보았다.

> *GPT o3*
>
>**윈도우에서 BottomTab.Screen → Stack.Screen 전환 순간에만 `requireNativeComponent('RNSScreenStackHeaderConfig')`가 호출**됩니다. `enableScreens(false)`는 `<Screen>` 계열만 뷰로 대체하지만 **헤더 설정 컴포넌트(`RNSScreenStackHeaderConfig`)까지는 무력화하지 못합니다**. 이 네이티브 뷰가 Windows 빌드에 없으니 UIManager가 예외를 던지고 즉시 크래시가 발생합니다. BottomTab 자체·탭 간 전환은 헤더 컴포넌트를 쓰지 않아 초기 렌더링은 정상입니다.
> 
> 
> 탭에서 스택으로 푸시될 때 React Navigation이 헤더 트랜지션용
> 
> **RNSScreenStackHeaderConfig** (네이티브 헤더 뷰)를 새로 붙이는데, Windows 빌드에  그 뷰가 등록돼 있지 않아
> 
> ```
> requireNativeComponent('RNSScreenStackHeaderConfig')
> ```
> 
> 예외가 터지며 크래시가 납니다 — 같은 증상이 공식 이슈에서 “BottomTab + Windows = RNSScreen* not found” 형태로 보고돼 있습니다.
> 
> [[GitHub](https://github.com/software-mansion/react-native-screens/issues/885)](https://github.com/software-mansion/react-native-screens/issues/885)
> 
> [[GitHub](https://github.com/react-navigation/react-navigation/issues/11389?utm_source=chatgpt.com)](https://github.com/react-navigation/react-navigation/issues/11389?utm_source=chatgpt.com)
> 
> - **react-native-screens 2.18.1**(Windows stub 포함)로 내리거나, Yarn resolution으로 Windows만 2.x 계열을 강제. 최신 4.x는 RNSScreenStackHeaderConfig 구현이 아직 없습니다.
> - Windows에서만 `@react-navigation/bottom-tabs` 대신 JS-only 대체(예: `material-bottom-tabs`)를 쓰거나, 각 탭 안에 자체 Stack Navigator를 두고 상위 스택으로 직접 올라가는 패턴을 피합니다.
> - 헤더가 반드시 필요 없다면 `screenOptions={{ headerShown:false }}` 로 BottomTab의 헤더 자체를 끄면 RNSScreenStackHeaderConfig가 만들어지지 않아 크래시가 사라집니다.

Tab Navigator에 `headerShown: false` 옵션을 적용했을 때, 실제로 문제가 발생하지 않았다. 때문에 위 답변을 타당한 추론으로 판단하였다.

```tsx
const BottomTabNavigator = () => (
  <Tab.Navigator
    screenOptions={({ route }) => ({
      ...
      // header: () => <BottomNavHeader />,
    })}
  >
    <Tab.Screen component={HomeScreen} name='Home' />
    <Tab.Screen component={TasksScreen} name='Tasks' />
    ...
  </Tab.Navigator>
);

```

위 코드에 주석 처리된 `header: () => <BottomNavHeader />`는 커스텀 헤더를 Tab Navigator에 넘겨주는 코드이다. 해당 코드를 제거하게 되면 기본 헤더가 렌더링되고 앱이 crash되는 문제가 발생하지 않았다. `header`에 커스텀 헤더를 주입할 경우에만 문제가 발생한다.

```tsx
const BottomTabNavigator = () => (
  <>
    <BottomNavHeader />
    <Tab.Navigator
      screenOptions={({ route }) => ({
        ...
        headerShown: false
      })}
    >
      <Tab.Screen component={HomeScreen} name='Home' />
      <Tab.Screen component={TasksScreen} name='Tasks' />
      ..
    </Tab.Navigator>
  </>
);

```

이를 해결하기 위해 위와 같이 `<BottomNavHeader/>`를 Tab.Navigator의 `header`에 할당하지 않고, 뷰 트리에 삽입한 후 테스트해 보았으나 여전히 같은 문제가 발생했다. 이는 문제가 Navigator에서 발생한 것이 아닐 수 있음을 짐작케 한다.

`<BottomNavHeader/>` 의 자리에 그냥 `<View/>` 컴포넌트를 삽입하였을 때에는 문제가 발생하지 않았다. 이로써 문제의 발원지를 BottomNavHeader 컴포넌트로 좁힐 수 있다.

```tsx
const BottomNavHeader = () => {
  const navigation = useStackNavigation();
  return (
    <SafeAreaView style={{ backgroundColor: theme.color.primary[50] }}>
      <View style={navigatorStyles.header}>
        <Button.Icon
          Icon={Icon.Menu}
          color={theme.color.primary[500]}
          containerStyle={navigatorStyles.menuButton}
        />
        <View style={navigatorStyles.headerRightContainer}>
          <Button.Icon
            Icon={Icon.Noti}
            color={theme.color.primary[500]}
            containerStyle={navigatorStyles.notiButton}
          />
          <Pressable 
            onPress={() => navigation.navigate('Settings')}
            style={navigatorStyles.avatarButton}
          >
            <Avatar
              borderColor={theme.color.primary[100]}
              size='lg'
              src=''
            />
          </Pressable>
        </View>
      </View>
    </SafeAreaView>
  ); 
};
```

결론적으로 문제는 SVG 렌더링에서 발생한 것이었다… BottomNavHeader 컴포넌트에서 svg를 렌더링하는 컴포넌트 (`<Button.Icon />`)들을 모두 제거하니 문제가 발생하지 않았다. 관련하여 알려진 이슈가 있는지 GPT로 조사했다.

> *GPT o3*
>
>BottomNavHeader에 들어간 Icon이 **react-native-svg 기반**인데, Windows용 `react-native-svg`는 네비게이션으로 화면이 교체될 때 해당 SVG 뷰를 제대로 해제하지 못해 `winrt::hresult_invalid_argument` 예외를 일으키는 알려진 이슈가 있어 앱이 바로 종료됩니다.
> 
> 
> [[GitHub](https://github.com/microsoft/react-native-windows/issues/14177)](https://github.com/microsoft/react-native-windows/issues/14177)
> 
> [[Lucide](https://lucide.dev/guide/packages/lucide-react-native)](https://lucide.dev/guide/packages/lucide-react-native)
> 
> 기본 헤더 또는 탭-내 전환에는 SVG가 포함되지 않아 안전하지만, 탭 → 루트 Stack으로 올라가는 순간 기존 SVG 뷰가 언마운트되면서 충돌이 발생합니다.
> 
> 대응은 ① Windows에서 PNG·font-icon으로 교체 또는 SVG 버전을 13.x 이하(버그 없는 구간)로 다운그레이드 / RNW 0.74 + svg 최신 패치 적용, ② 루트 스택 대신 탭-안-스택 패턴으로 상위 화면을 두어 SVG가 포함된 뷰가 언마운트되지 않도록 하는 방법이 가장 확실합니다.
> 

그러나 화면 전환 시 네이티브 단에서 SVG를 언마운트하지 못해 생기는 문제라면, svg가 포함된 화면이라면 화면 전환 시 전부 crash돼야 한다. 하지만 SettingsScreen에서 svg 버튼을 사용하고 있는데, 이 화면에서 다른 화면으로 전환될 때 크래시가 발생하지 않았었다.

그 이유를 알아보기 위해 디버깅하다가 발견한 현상인데, 이상하게도 Svg 컴포넌트를 Pressable 혹은 TouchableOpacity로 감싸고 해당 컴포넌트에 onPress를 전달하면 crash가 발생하지 않는다.

정확한 원인을 파악하지는 못했으나, 이미 이 문제에 너무 많은 시간을 투자했기 때문에 일단 임시 해결책으로 windows 환경에서는 Icon 사용 시 Pressable로 Svg를 감싸 사용하도록 조치하였다.

```tsx
// src/components/Icon/index.windows.tsx
import { Icon } from "@/types";
import { Alert, Pressable } from "react-native";
import { SvgProps } from "react-native-svg";
import IconSet from "./IconSet";

const makeAsPressable = (
  Icon: Icon,
) => ({ onPress, ...props }: SvgProps & { onPress?: () => void }) => (
  <Pressable
    style={{pointerEvents: 'none'}}
    onPress={() => {}}
  >
    <Icon {...props} />
  </Pressable>
);

const WindowsIconSet = Object.fromEntries(
  Object.entries(IconSet).map(([key, icon]) => [
    key,
    makeAsPressable(icon),
  ]),
) as typeof IconSet;

export default WindowsIconSet;
```