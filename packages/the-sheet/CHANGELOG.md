# @the-sheet/the-sheet

## 1.1.2

### Patch Changes

- Fix a crash ("2 active scroll views") when a scroll view unmounts while the sheet stays open. The unmount cleanup now removes the scroll view id on the UI thread, so it is ordered with the claim reaction instead of racing it.

## 1.1.1

### Patch Changes

- Add a small guard for disableDrag
- Bump dev dependencies (eslint, jest, prettier, `react-native-builder-bob`, `@react-native/eslint-config` and others)
- ⚠️ **Possible type errors on newer stacks (types only, no runtime change):** 1.x is built and typed against Reanimated 3, React Native 0.79 and Gesture Handler 2.24. The type declarations reference names that newer versions removed, such as `AnimateProps` (Reanimated 4) and `DefaultSectionT` / generic `VirtualizedListProps` (React Native 0.88). If you use 1.x with Reanimated 4 or a much newer React Native and your `tsconfig.json` does not set `skipLibCheck: true`, `tsc` may report errors. Use 2.x for those stacks.

## 1.1.0

### Minor Changes

**New package: `@the-sheet/keyboard-controller`**

- Adds `BottomSheetInlineKeyboardExpander` for `react-native-keyboard-controller` users (chat-composer style sheets); on Android it temporarily forces `adjustNothing` while mounted and restores the default mode on unmount
- Peer deps: `react`, `react-native`, `react-native-reanimated`, `react-native-keyboard-controller`

**`@the-sheet/the-sheet`**

- ⚠️ **BREAKING (shipped as minor — update your code):** `SheetKeyboardProvider` prop `androidWindowSoftInputMode: AnimatedProp<...>` is renamed to `defaultAndroidWindowSoftInputMode: adjustResize | adjustPan | adjustNothing` (plain value). `androidWindowSoftInputMode` remains as a mutable shared value in context, initialized from the new prop
  - Migration: `<SheetKeyboardProvider androidWindowSoftInputMode={...}>` → `<SheetKeyboardProvider defaultAndroidWindowSoftInputMode={...}>`
- Extracts keyboard-expander logic into a new public hook `useBottomSheetKeyboardExpand({ isInputFocused, keyboardOffset })` (returns `{ targetHeight, currentHeight }`); `BottomSheetKeyboardExpander` is now a thin wrapper with no behavior change

## 1.0.25

### Patch Changes

- Move bottom sheet keyboard expander constants to public interface

## 1.0.24

### Patch Changes

#### Scroll views

**Introduce `isActive` prop to all scroll views** (🐛 **Bug Fix**)

- Only one scroll view should control the bottom sheet height at a time
- When navigating between screens inside a bottom sheet (via React Navigation or an embedded stack navigator), the previous screen's scroll view stays mounted while the new screen's scroll view mounts — both fight for the main `scrollViewRef`
- This prop lets you explicitly tell the bottom sheet which scroll view is active. Drive it from your navigation state (e.g. `isFocused`)

Applies to: `BottomSheetScrollView`, `BottomSheetFlatList`, `BottomSheetVirtualizedList`, `BottomSheetSectionList`, `BottomSheetFlashList`, `BottomSheetFlashList` (v2)

---

**You can now pass `ref` to all scroll views**

- `BottomSheetScrollView` forwards `ref<ScrollView>`
- `BottomSheetFlatList` forwards `ref<FlatList<T>>`
- `BottomSheetVirtualizedList` forwards `ref<VirtualizedList<T>>`
- `BottomSheetSectionList` forwards `ref<SectionList<T>>`
- `BottomSheetFlashList` / `BottomSheetFlashList` (v2) forwards `ref<FlashListRef<T>>`

You can still use `scrollViewRef` from `useBottomSheet()` to access whichever scroll view is currently active — it's now set by the claiming system rather than directly by the scroll view.

---

**Introduce a few hooks for scroll views:**

- `useBottomSheetClaimScrollViewRef` — used by scroll views to claim the main `scrollViewRef` when active
- `useBottomSheetCleanupScrollViewMetadata` — used by scroll views to clean up their metadata on unmount
- `useBottomSheetLockScroll` — used by scroll views to lock scroll position (works together with the panning gesture orchestration)

---

**`useBottomSheetScrollViewUtils` now requires `scrollViewId`** (⚠️ **BREAKING**)

- Pass a unique `scrollViewId` (e.g. from `useId()`) so metadata is tracked per scroll view

---

**Remove `isScrollViewReady`, `scrollY`, `scrollViewHeight`, `scrollViewContentHeight` from `useBottomSheet()`** (⚠️ **BREAKING**)

- Replaced with per-scroll-view metadata accessed via:
  - `activeScrollViewIds` — which scroll views are currently active (last item = most recent)
  - `getScrollViewMetadata(id)` — returns `{ scrollY, scrollViewHeight, scrollViewContentHeight, hasLaidOut }` for a given scroll view
  - `cleanupScrollViewMetadata(id)` — removes metadata entry
  - `scrollViewMetadataMap` — raw ref to the metadata store

---

**Safety net: timeout for stale active scroll views**

- If 2+ scroll views remain active for more than 3 seconds, an error is thrown
- This catches cases where `isActive` is not being toggled correctly

---

#### Height claims

**Introduce `isActive` prop to `HeightClaim`** (🐛 **Bug Fix**)

- Similar to the scroll view `isActive` prop
- Height claims from inactive screens no longer contribute to the height fill calculation

---

**Expose `activeClaimIds` from `useHeightBudget()`**

- Which height claims are currently active

---

#### Developer experience

**Improved error messages**

- All error messages now include the file path (e.g. `@the-sheet/the-sheet - src/core/bottom-sheet/bottom-sheet-provider.tsx - useBottomSheet must be used within a BottomSheetProvider`)
- Makes it easier to trace where an error originates

## 1.0.23

### Patch Changes

- Remove redundant code in BottomSheetKeyboardExpander

## 1.0.22

### Patch Changes

#### Changes only in `@the-sheet/embedded-stack-navigator`

- Add `react-native-reanimated` as a peer dependency (⚠️ **BREAKING**)

---

- Remove `SLIDE_DURATION_MS`. Instead, sliding animation is done through new combo `withSpring` + `SPRING_CONFIG` (⚠️ **BREAKING**)

---

- Add new value for `transitionType` = `none`

---

- Add `animateDynamicHeight` prop to control whether the height of the stack navigator should animate when the content height changes. Defaults to `true`

---

- Add `fill` prop to control whether the stack navigator should fill the parent container. Defaults to `false` (⚠️ **BREAKING**)

  - Before, the stack navigator would always fill the parent container, but now it will only do so if `fill` is set to `true`

---

- Add `styles` prop to override some stylings in the stack navigator

## 1.0.21

### Patch Changes

- Make `BottomSheetRegistryProvider` optional
- Add `useBottomSheetRegistryDangerously`

- Add `BottomSheetPresenterRegistryProvider` (also optional)
- Add `useBottomSheetPresenterRegistry` and `useBottomSheetPresenterRegistryDangerously`

- Add `id` prop to `BottomSheetPresenter` for registry lookups
- Add `presenterHeight`, `presenterVisibleHeight`, and `presenterVisibleRatio` to `BottomSheetPresenterContextType`

- Skips sheet/presenter's visible height and ratio computation when sheet/presenter's height is 0, which prevents NaN cases

## 1.0.20

### Patch Changes

- Expose API `putOnTop` on `SheetStackItem`
- Expose API `reshow` on `BottomSheetPresenter`

## 1.0.19

### Patch Changes

- Fix bug: Remove stack item from stack provider when stack item unmounts, so it does not cause memory leak

## 1.0.18

### Patch Changes

- Rename `react-native-embedded-stack-navigator` to `@the-sheet/embedded-stack-navigator` (⚠️ **BREAKING**)

- Rename `react-native-universe-portal` to `@the-sheet/universe-portal` (⚠️ **BREAKING**)

- Rename `react-native-the-sheet` to `@the-sheet/the-sheet` (⚠️ **BREAKING**)

---

- Remove `ScrollViewRefCore` (⚠️ **BREAKING**)

- Make type of `scrollViewRef` more general: `AnimatedRef<any>`
  - Users can cast it to more specific types when used

---

- Add support for `@shopify/flash-list` - `BottomSheetFlashList`
  - `@the-sheet/flash-list` for `@shopify/flash-list@1.x`
  - `@the-sheet/flash-list-v2` for `@shopify/flash-list@2.x`

# react-native-the-sheet

## 1.0.17

### Patch Changes

- Add `BottomSheetSectionList` and `BottomSheetVirtualizedList` components

## 1.0.16

### Patch Changes

- Update type of `BackdropProps.styles.root` to `StyleProp<AnimatedStyle<ViewStyle>>`

## 1.0.15

### Patch Changes

**Examples**:

- Add example `YouTube Clone` to `example-expo` app

**Backdrop**:

- Change default background color of backdrop to #000000
- Add disabled state to backdrop (default to false)

**Hooks**:

- Export hooks:
  - `useSyncedRef`
  - `useSyncedSharedValue`
  - `useToSharedValue`
  - `useToStateValue`

**Utils**:

- Export util `isApproxEqual`

**Constants**:

- Export `SPRING_CONFIG`

**Types**:

- Rename `SheetStackItemPushBehavior` to `SHEET_STACK_ITEM_PUSH_BEHAVIOR` (⚠️ **BREAKING**)

**Bottom Sheet Hooks**:

You can use these two hooks together to lock scroll when bottom sheet is translating:

- Add `onContentSizeChange` to props of `useBottomSheetScrollViewUtils`

- `useBottomSheetScrollViewUtils` returns new properties:
  - `setScrollViewInteracting`
  - `unsetScrollViewInteracting`
  - `onContentSizeChange`

**Bottom Sheet Constants**:

- Export:
  - `TRANSLATE_Y_REST_THRESHOLD`
  - `SCROLL_Y_TOP_THRESHOLD`
  - `MICRO_FLICK_VELOCITY_THRESHOLD`
  - `FLICK_VELOCITY_THRESHOLD`

**BottomSheetProvider**:

- Rename `isScrolling` to `isScrollViewInteracting` (⚠️ **BREAKING**)
- Change type of `isScrollViewInteracting` back to boolean (⚠️ **BREAKING**)

- Add states
  - `isTranslateYAnimating`
  - `scrollViewHeight`
  - `scrollViewContentHeight`
  - `keyboardExpanderTargetHeight`
  - `keyboardExpanderCurrentHeight`
  - `keyboardExpanderHeightRatio`

**BottomSheet**:

- No longer use effect `usePanGestureLockScroll` at this level
- Lock scrolling is purely controlled by `useBottomSheetPanGesture` together with `BottomSheetScrollView` or `BottomSheetFlatList` using `useAnimatedReaction`

**BottomSheetFlatList + BottomSheetScrollView**:

- Add prop `getPanGesture`
- Take control of `onContentSizeChange`

**BottomSheetHandle + BottomSheetView**:

- Add prop `getPanGesture`, `testID`

**BottomSheetKeyboardExpander**:

- Report back `keyboardExpanderTargetHeight`, `keyboardExpanderCurrentHeight`, `keyboardExpanderHeightRatio` to context

## 1.0.14

### Patch Changes

- `onMomentumBegin` in `useBottomSheetScrollViewUtils` no longer sets scrolling, which blocks bottom sheet panning

## 1.0.13

### Patch Changes

- Make `AnimatedProp` + `SnapPoint` types public

## 1.0.12

### Patch Changes

- Introduce AnimatedProp => T | { value: T }

`BottomSheetProviderProps`

- Make `snapPoints`, `enableFloat`, `enableOverdrag`, `disableDrag` as AnimatedProp

`BottomSheetProps`

- Make `fill` as AnimatedProp

`BottomSheetViewProps`

- Make `fill` as AnimatedProp

`BottomSheetScrollViewProps`

- Make `fill` as AnimatedProp

`BottomSheetFlatListProps`

- Make `fill` as AnimatedProp

`BottomSheetKeyboardExpanderProps`

- Make `keyboardOffset` as AnimatedProp

`HeightBudgetProviderProps`

- Make `maxHeight` as AnimatedProp

`SheetKeyboardProviderProps`

- Make `androidWindowSoftInputMode` as AnimatedProp

## 1.0.11

### Patch Changes

- Fix a race condition in `BottomSheetKeyboardExpander` on iOS

## 1.0.10

### Patch Changes

**Goal of this release**: First steps to hoist internal states of bottom sheet to a global provider, which allows new patterns and better DX

- Export `useBottomSheetPanGesture`

- Export `useBottomSheetScrollViewUtils`

- Introduce required global provider for bottom sheet `BottomSheetRegistryProvider` (⚠️ **BREAKING**)

- Introduce extra layer provider for bottom sheet `BottomSheetProvider` (⚠️ **BREAKING**)

- Remove certain props from `BottomSheet` to `BottomSheetProvider` (⚠️ **BREAKING**)

- Remove `BottomSheetPositionTracker` (⚠️ **BREAKING**)

- `SheetKeyboardProvider` now requires `androidWindowSoftInputMode` to be explicitly set by user (⚠️ **BREAKING**)
  - When using Android input mode `adjustResize` + `non-edge-to-edge` + `KeyboardProvider`, set `androidWindowSoftInputMode` of `SheetKeyboardProvider` to `adjustNothing`

- Improve `BottomSheetKeyboardExpander` to work better with different combos of Android input modes, edge-to-edge, and `KeyboardProvider`

## 1.0.9

### Patch Changes

- Calculate the true safe area more accurately using frame.x and frame.y
- Also, expose `trueLeft` and `trueRight`

## 1.0.8

### Patch Changes

- Add `InputFocusProvider` to granularly observe input focus (⚠️ **BREAKING**)
- Change `maxHeight` of `HeightBudgetProvider` and `HeightBudgetContextType` to be a shared value (⚠️ **BREAKING**)
- Change `enableOverdrag` to be a shared value (⚠️ **BREAKING**)

## 1.0.7

### Patch Changes

- BottomSheetScrollViewProps has a more defined prop interface (⚠️ **BREAKING**)
  - Remove `styles` prop
- BottomSheetFlatListProps has a more defined prop interface (⚠️ **BREAKING**)
  - Remove `styles` prop

- Rename `SheetKeyboardProviderContextType` to `SheetKeyboardContextType` (⚠️ **BREAKING**)
- Rename `useSheetKeyboardProvider` to `useSheetKeyboard` (⚠️ **BREAKING**)

- Add `useHeightBudget`, `HeightBudgetProvider`, `HeightClaim`, and `HeightFill` to support for deeply nested dynamic sizing scroll views

## 1.0.6

### Patch Changes

- Refactor internal code structure

- Improve `SheetKeyboardProvider` to also listen to `keyboardWillChangeFrame` event on iOS, which detects keyboard height changes due to emoji keyboard type

- Improve `BottomSheetKeyboardExpander` to take keyboard height changes after initial height into account

## 1.0.5

### Patch Changes

- Add a requirement for `react-native-safe-area-context` + `SafeAreaProvider` (⚠️ **BREAKING**)
- Introduce and add a requirement for `SheetKeyboardProvider` (⚠️ **BREAKING**)
- Rename `KeyboardExpander` to `BottomSheetKeyboardExpander` (⚠️ **BREAKING**)
- Introduce `useTrueSafeArea` hook

- Overall, support safe area and Android edge-to-edge quirks more robustly for bottom sheet presenter, bottom sheet, and keyboard expander

## 1.0.4

### Patch Changes

- Update `KeyboardExpander` to push the input just enough to be above the keyboard, instead of pushing an amount equal to the keyboard height all the time

- Expose `keyboardOffset` prop on `KeyboardExpander` to allow users to specify an additional offset on iOS and Android depending on screen mode and layout

## 1.0.3

### Patch Changes

- Update `Backdrop` to use `Animated.View` to allow for animated styling

- Add `BottomSheetFooter` component, which sticks to the bottom of the sheet

- Add `sheetVisibleHeight` and `sheetVisibleRatio` to `BottomSheetContext`

- Remove `useBottomSheetPositionTracker` hook, as you can now access the visible height and ratio directly from the context (⚠️ **BREAKING**)

- Add `trackBottomSheetVisibleRatio` to `BottomSheetPositionTracker`

## 1.0.2

### Patch Changes

- Add disableDrag to BottomSheet

## 1.0.1

### Patch Changes

- Rename embedded stack navigator (⚠️ **BREAKING**)
  - MiniStackRoute -> EmbeddedStackRoute
  - MiniStackNavigationApi -> EmbeddedStackNavigationApi
  - MiniStackNavigationContext -> EmbeddedStackNavigationContext
  - MiniStackRouteContext -> EmbeddedStackRouteContext
  - useMiniStackNavigation -> useEmbeddedStackNavigation
  - useMiniStackRoute -> useEmbeddedStackRoute
  - useMiniStackRouteDangerously -> useEmbeddedStackRouteDangerously
  - MiniStackNavigator -> EmbeddedStackNavigator
  - StackScreen -> EmbeddedStackScreen

- EmbeddedStackNavigatorProps (NEW)
- EmbeddedStackScreenProps (NEW)
