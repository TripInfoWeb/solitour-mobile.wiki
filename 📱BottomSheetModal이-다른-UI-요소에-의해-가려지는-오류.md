## ❓ 문제

### ⚠️오류

아래 사진과 같이 BottomSheetModal이 화면에 나타날 때 다른 UI 요소에 의해 가려지는 오류가 발생하였습니다.

![Screenshot_20250125-141518_Solitour](https://github.com/user-attachments/assets/e9148495-4956-49ce-9cfe-3fac557b5ed1)

![Screenshot_20250125-141524_Solitour](https://github.com/user-attachments/assets/a01d371d-299b-4c23-ad28-ea03ae007129)

<br />

### 🖥️ 발생 환경

운영체제, 브라우저, 의존성 목록 등

- Android
- Galaxy S8+
- react-native v0.76.5
- @gorhom/bottom-sheet v5.0.6
- twrnc v4.6.0

<br />

### 🕘 발생 일시

버그가 발생한 날짜와 시간을 입력해 주세요. (Ex. 2024년 10월 1일, 오후 3시 30분)

- 2025년 1월 25일 오후 2시 30분

<br />

## 📖 해결 과정

BottomSheetModal이 화면이 나타날 때 다른 UI 요소에 의해 가려지는 문제는 다음과 같이 shadow 설정 부분 때문에 발생하는 것이었습니다.

![화면 캡처 2025-01-25 141549](https://github.com/user-attachments/assets/11b60af1-1c48-450c-b22c-88e9535700f9)

따라서 다음과 같이 shadow 설정 부분을 제거하여 문제를 해결하였습니다.

```typescript
(...)

<View
  style={tw`flex h-20 w-full flex-row items-center gap-2.5 rounded-t-2xl bg-white px-2.5 pb-3 pt-[1.125rem]`}>
  <Pressable

(...)
```

<br />

## 📚 참고 자료

- https://gorhom.dev/react-native-bottom-sheet/