## ❓ 문제

### ⚠️오류

BottomSheetModal을 연 상태에서 BottomSheetModal이 리렌더링된 후 모바일 뒤로가기 버튼이 정상적으로 동작하지 않는 오류가 발생하였습니다.

<br />

### 🖥️ 발생 환경

운영체제, 브라우저, 의존성 목록 등

- Android
- Galaxy S8+
- react-native v0.76.5
- @gorhom/bottom-sheet v5.0.6

<br />

### 🕘 발생 일시

버그가 발생한 날짜와 시간을 입력해 주세요. (Ex. 2024년 10월 1일, 오후 3시 30분)

- 2025년 1월 30일 오후 8시 30분

<br />

## 📖 해결 과정

기존에 구현한 useBackHandler 커스텀 훅은 다음과 같이 작성되어 있었습니다.

```typescript
import {BackHandler} from 'react-native';

export const useBackHandler = (action: Function) => {
  const backAction = () => {
    action();
    return true;
  };

  const addBackPressEventListener = () => {
    BackHandler.addEventListener('hardwareBackPress', backAction);
  };

  const removeBackPressEventListener = () => {
    BackHandler.removeEventListener('hardwareBackPress', backAction);
  };

  return {addBackPressEventListener, removeBackPressEventListener};
};
```

위와 같이 구현한 결과 해당 커스텀 훅을 사용하는 컴포넌트가 리렌더링되는 경우 backAction, addBackPressEventListenter, removeBackPressEventListener 함수가 새롭게 정의되는 문제가 발생하여 모바일 뒤로가기 버튼이 정상적으로 동작하지 않는 문제가 발생하였습니다. 따라서 컴포넌트가 리렌더링되더라도 함수가 재정의되는 문제를 방지하기 위해 다음과 같이 useCallback 훅을 사용하였습니다.

```typescript
import {useCallback} from 'react';
import {BackHandler} from 'react-native';

export const useBackHandler = (action: Function) => {
  const backAction = useCallback(() => {
    action();
    return true;
    // eslint-disable-next-line react-hooks/exhaustive-deps
  }, []);

  const addBackPressEventListener = useCallback(() => {
    BackHandler.addEventListener('hardwareBackPress', backAction);
  }, [backAction]);

  const removeBackPressEventListener = useCallback(() => {
    BackHandler.removeEventListener('hardwareBackPress', backAction);
  }, [backAction]);

  return {addBackPressEventListener, removeBackPressEventListener};
};
```

<br />

## 📚 참고 자료

- https://reactnative.dev/docs/backhandler
