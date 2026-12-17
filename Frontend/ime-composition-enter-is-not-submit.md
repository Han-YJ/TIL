# 한글 조합 중 Enter는 제출이 아니다

한글 이름을 입력하고 Enter로 저장하면 이름이 잘린 채 저장되는 버그를 만났다.

`홍길동`을 치고 Enter를 눌렀는데 `홍길`이 저장된다. 영문 이름으로 테스트하면 멀쩡하다.

## 왜 걸리나

한글·일본어·중국어 입력은 IME(Input Method Editor)를 거친다. 자모를 조합하는 동안 입력창에는 미확정 문자열이 떠 있고, **Enter는 그 조합을 확정하는 키**다. 조합이 끝나야 비로소 `input` 이벤트가 최종 값으로 발생한다.

그런데 `keydown`은 조합 확정 Enter에서도 똑같이 발생한다. 그래서 이런 핸들러는 확정 직전의 값을 읽는다.

```ts
onKeyDown={(e) => {
  if (e.key === 'Enter') save(value);   // value가 아직 확정 전이다
}}
```

영문은 조합 단계가 없어서 이 버그가 안 보인다. 그래서 **테스트를 영문으로 하면 절대 못 잡는다.**

## 대응

`KeyboardEvent.isComposing`으로 조합 중인지 판별한다. React에서는 합성 이벤트가 아니라 `nativeEvent`에 있다.

```ts
onKeyDown={(e) => {
  if (e.key !== 'Enter' || e.nativeEvent.isComposing) return;
  e.preventDefault();
  save(value);
}}
```

`compositionstart`/`compositionend` 이벤트로 직접 플래그를 관리하는 방법도 있지만, 단발 판정에는 `isComposing` 하나면 충분하다.

## 호출부마다 쓰면 반드시 빠뜨린다

이 가드는 "Enter로 확정하는 입력"이라면 전부 필요하다. 문제는 호출부가 `onKeyDown`을 직접 달 때마다 사람이 기억해서 다시 써야 한다는 것이다.

실제로 한 코드베이스에서 Enter를 다루는 자리를 세어 보니 21곳이었고, 그중 텍스트 입력인 곳 몇 개에 가드가 빠져 있었다. 흥미롭게도 **자기가 Enter 시맨틱을 소유한 컴포넌트**(태그 입력, 검색형 셀렉트 등)에는 전부 들어 있었다. 빠진 곳은 범용 `Input`에 핸들러를 바깥에서 붙인 자리들이었다.

그래서 입력 컴포넌트가 슬롯으로 소유하는 쪽이 낫다.

```tsx
type InputProps = {
  /** Enter로 확정하는 입력의 실행 콜백. 조합 중 Enter는 무시한다. */
  onEnter?: () => void;
};

// 내부
onKeyDown={(event) => {
  props.onKeyDown?.(event);                  // 호출부 핸들러가 먼저
  if (!onEnter || event.defaultPrevented) return;
  if (event.key !== 'Enter' || event.nativeEvent.isComposing) return;
  event.preventDefault();
  onEnter();
}}
```

호출부는 `onEnter={handleSave}`만 쓰면 되고, 화살표·Escape처럼 다른 키도 다뤄야 하면 `onKeyDown`을 함께 넘긴다. 순서를 "호출부 먼저 → `defaultPrevented`면 중단"으로 두면 호출부가 Enter를 가로챌 여지도 남는다.

## 테스트

jsdom에서 `fireEvent.keyDown`에 `isComposing`을 실어 검증할 수 있다.

```ts
fireEvent.keyDown(input, { key: 'Enter', isComposing: true });
expect(onEnter).not.toHaveBeenCalled();
```

주의할 점 하나 — 이 가드를 추가하면 **`nativeEvent` 없이 만든 가짜 이벤트를 넘기던 기존 테스트가 깨진다.** `{ key: 'Enter', preventDefault: vi.fn() }` 같은 객체를 쓰고 있었다면 `nativeEvent: { isComposing: false }`를 채워 실제 이벤트 모양에 맞춰야 한다.

## Safari 는 `isComposing` 만으로 부족하다

Safari 는 조합을 확정하는 키의 `keydown` 에서 `isComposing` 을 `false` 로 주고 `keyCode` 를 `229` 로 준다. 그래서 `isComposing` 만 보면 Safari 에서는 위 버그가 그대로 남는다. MDN 이 권하는 판정은 둘 다 보는 것이다.

```ts
const composing = event.isComposing || event.keyCode === 229;
```

### 그런데 구분자 키에 이걸 그대로 쓰면 반대 버그가 난다

태그·칩 입력처럼 쉼표로 항목을 끊는 칸에서 위 판정을 쓰면, 조합 중에 누른 쉼표의 `keydown` 도 `229` 로 와서 "조합 중"으로 걸러진다. 구분자 처리가 통째로 건너뛰어지고 **쉼표가 칸에 글자로 들어간다.**

Enter 와 구분자 키가 원하는 것이 다르다.

- Enter — 조합 확정 키 그 자체다. 확정 Enter 를 실행으로 받으면 안 되니 `229` 까지 막는다
- 쉼표 같은 구분자 — 눌린 순간 조합은 이미 끝난다. 막아야 할 건 진짜 조합 중(`isComposing`)일 때뿐이다

그래서 판정 함수 하나에 옵션을 둔다.

```ts
export function isComposingKey(event: KeyboardEvent, { separator = false } = {}) {
  return event.isComposing || (!separator && event.keyCode === 229);
}
```

Enter 가 구분자 목록에도 들어 있는 컴포넌트(태그 입력의 Enter)는 `separator: false` 쪽으로 판정해야 한다는 점만 주의하면 된다. 이 함정은 Safari 에서 쉼표로 끊는 입력을 직접 쳐 보기 전엔 안 보인다 — 영문 테스트로는 Enter 버그와 마찬가지로 절대 못 잡는다.

## 같이 볼 것

- [keydown 을 막아도 한글 조합 글자는 칸에 들어간다](./ime-composition-survives-blocked-keydown.md) — 입력을 막으려고 keydown 을 버리고 초점을 옮겨도 이미 시작한 조합은 원래 칸에 들어간다. 막지 말고 되돌리는 방법
