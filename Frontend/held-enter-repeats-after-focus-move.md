# 누르고 있는 Enter 는 포커스가 옮겨 간 버튼까지 누른다

목록에서 항목을 지우고 포커스를 옆 항목의 「삭제」 버튼으로 옮기는 UI 를 만들었다. 접근성 권장대로 지운 자리 근처로 포커스를 보낸 것이다. 그런데 「삭제」 에서 Enter 를 잠깐 누르고 있으면 **항목이 하나가 아니라 여러 개 지워진다.** Chromium 에서 잠깐 누르고 있었더니 4개가 지워졌다.

## 왜 그런가

- 키를 누르고 있으면 브라우저가 `keydown` 을 반복해서 보낸다. 반복된 이벤트는 `event.repeat === true` 다
- 버튼에서 Enter 를 누를 때 `click` 이 일어나는 시점은 `keydown` 이다 (Space 는 `keyup`)
- 첫 `keydown` 이 항목을 지우고, 렌더 뒤 포커스가 옆 항목의 「삭제」 로 옮겨 간다
- 이어서 오는 반복 `keydown` 은 **그 순간 포커스를 가진 요소**로 간다. 새로 포커스를 받은 「삭제」 가 눌리고, 같은 일이 반복된다

이벤트가 원래 누른 버튼을 기억하지 않는다는 게 핵심이다. 포커스를 다음 버튼으로 옮긴 덕분에 다음 버튼이 계속 눌린다.

## 고치는 방법

포커스를 옮긴 요소에서 **반복된 Enter 만** 막는다. 그리고 Enter 를 떼면 막기를 푼다.

```ts
function holdRepeatedEnter(element: HTMLElement) {
  const block = (event: KeyboardEvent) => {
    if (event.key === 'Enter' && event.repeat) event.preventDefault();
  };
  const releaseOnEnter = (event: KeyboardEvent) => {
    if (event.key === 'Enter') release();
  };
  const release = () => {
    element.removeEventListener('keydown', block);
    element.removeEventListener('keyup', releaseOnEnter);
    element.removeEventListener('blur', release);
  };
  element.addEventListener('keydown', block);
  element.addEventListener('keyup', releaseOnEnter);
  element.addEventListener('blur', release);
}

// 포커스를 옮긴 직후
next.focus();
if (document.activeElement === next) holdRepeatedEnter(next);
```

- **`repeat` 만 막는다** — 사용자가 손을 뗐다가 다시 누른 Enter 는 정상적으로 동작해야 한다
- **Enter 의 `keyup` 에서만 푼다** — Shift 같은 다른 키를 떼도 풀리면, 그사이 반복 Enter 가 다시 새어 들어간다
- **`blur` 에서도 푼다** — 사용자가 Tab 등으로 다른 곳으로 가면 리스너가 남지 않게
- **포커스가 이미 그 요소에 있어도 막는다** — "포커스가 옮겨 가지 않았으면 건너뛰자" 는 조건을 넣고 싶어진다. 하지만 목록을 다시 그려도 DOM 이 유지되는 경우, 지운 항목 자리에 같은 요소가 남아 포커스가 그대로일 수 있다. 이때도 다음 반복 Enter 가 새 항목을 지운다. 이 조건을 넣었다가 리뷰에서 원래 구멍이 다시 열린 걸 잡았다

## 테스트로 고정하기

jsdom 에서도 재현할 수 있다. 눌러진 상태를 흉내 내려면 `repeat: true` 인 `keydown` 을 보내고, `defaultPrevented` 로 막혔는지 본다.

```ts
const repeated = new KeyboardEvent('keydown', { key: 'Enter', repeat: true, cancelable: true });
next.dispatchEvent(repeated);
expect(repeated.defaultPrevented).toBe(true);

next.dispatchEvent(new KeyboardEvent('keyup', { key: 'Shift' }));
// Shift 를 떼도 아직 막혀야 한다
next.dispatchEvent(new KeyboardEvent('keyup', { key: 'Enter' }));
// Enter 를 떼면 풀린다
```

jsdom 은 `dispatchEvent` 로 보낸 `keydown` 에서 `click` 을 만들지 않는다. 그래서 "몇 개가 지워졌는가" 는 실제 브라우저에서 확인하고, 단위 테스트는 "반복 Enter 의 기본 동작이 막혔는가" 만 본다.

## 정리

- 지운 자리로 포커스를 옮기는 UI 는 포커스 이동이 반복 키 입력의 목적지도 바꾼다
- 삭제처럼 되돌리기 어려운 동작을 하는 버튼이라면, 포커스를 받은 버튼에서 반복 Enter 를 떼기 전까지 막는다
- 같은 포커스 이동 로직을 여러 목록이 함께 쓴다면 그 공통 훅 한 곳에서 막는다
