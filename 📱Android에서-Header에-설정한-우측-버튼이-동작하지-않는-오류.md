## ❓ 문제

### ⚠️오류

리액트 네이티브로 진행한 프로젝트에서 Header에 버튼을 useEffect로 등록한 경우 버튼 클릭 시 동작하지 않는 오류가 발생하였습니다.

![스크린샷 2025-01-16 212230](https://github.com/user-attachments/assets/9f71dfff-9f06-4ef3-bf18-99decdd0e7ea)

https://reactnavigation.org/docs/header-buttons#header-interaction-with-its-screen-component

위의 링크에서 확인할 수 있는 예제처럼 useEffect로 Header에 버튼을 등록한 경우, 버튼을 클릭하더라도 onPress에 등록한 콜백 함수가 호출되지 않았습니다.

```typescript
export const DiaryEditorScreen = () => {
  ...

  useEffect(() => {
    navigation.setOptions({
      // eslint-disable-next-line react/no-unstable-nested-components
      headerRight: () => <DiaryRegisterButton methods={methods} />,
    });
  }, [methods, navigation]);

  ...
}
```

```typescript
import {tw} from '@src/libs/tailwind';
import {Diary} from '@src/types/diary';
import React, {useState} from 'react';
import {UseFormReturn} from 'react-hook-form';
import {Pressable, Text} from 'react-native';

interface DiaryRegisterButtonProps {
  methods: UseFormReturn<Diary, any, undefined>;
}

export const DiaryRegisterButton = ({methods}: DiaryRegisterButtonProps) => {
  const [count, setCount] = useState(0);
  const handleSubmit = () => {
    setCount(value => value + 1);
    console.log(methods.getValues('title'));
  };

  return (
    <Pressable
      style={({pressed}) => {
        return tw.style([pressed ? 'bg-slate-100' : '', 'rounded-2xl p-2']);
      }}
      onPress={() => handleSubmit()}>
      <Text style={tw`font-semibold text-primary-green`}>{count}</Text>
    </Pressable>
  );
};
```

<br />

### 🖥️ 발생 환경

운영체제, 브라우저, 의존성 목록 등

- Android
- Galaxy S8+
- react-native v0.76.5
- @react-navigation/native v7.0.14
- @react-navigation/native-stack v7.2.0

<br />

### 🕘 발생 일시

버그가 발생한 날짜와 시간을 입력해 주세요. (Ex. 2024년 10월 1일, 오후 3시 30분)

- 2025년 1월 15일 오후 5시 30분

<br />

## 📖 해결 방법

https://github.com/react-navigation/react-navigation/issues/7052

위의 링크에 따르면 2025년 1월 15일을 기준으로 react-navigation 라이브러리를 Android에서 사용하고 있을 때 onPress가 정상적으로 동작하지 않는 오류가 발생하고 있습니다. 해당 문제를 해결하기 위해 다음과 같이 onPress 대신 onPressOut를 사용하여 버튼 클릭 시 콜백 함수가 정상적으로 동작하도록 수정하였습니다.


```typescript
import {tw} from '@src/libs/tailwind';
import {Diary} from '@src/types/diary';
import React, {useState} from 'react';
import {UseFormReturn} from 'react-hook-form';
import {Pressable, Text} from 'react-native';

interface DiaryRegisterButtonProps {
  methods: UseFormReturn<Diary, any, undefined>;
}

export const DiaryRegisterButton = ({methods}: DiaryRegisterButtonProps) => {
  const [count, setCount] = useState(0);
  const handleSubmit = () => {
    setCount(value => value + 1);
    console.log(methods.getValues('title'));
  };

  return (
    <Pressable
      style={({pressed}) => {
        return tw.style([pressed ? 'bg-slate-100' : '', 'rounded-2xl p-2']);
      }}
      onPressOut={() => handleSubmit()}>
      <Text style={tw`font-semibold text-primary-green`}>{count}</Text>
    </Pressable>
  );
};
```

<br />

## 📚 참고 자료

- https://reactnavigation.org/docs/getting-started
- https://github.com/react-navigation/react-navigation/issues/7052