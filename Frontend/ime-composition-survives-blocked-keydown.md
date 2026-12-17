# keydown 을 막아도 한글 조합 글자는 칸에 들어간다

화면을 잠그는 기능을 만들었다. 시연이 화면을 움직이는 동안 사람이 누르거나 쳐도 아무 일이 없게 하려고, `window` 캡처 단계에서 사람 입력(`isTrusted`)을 `preventDefault` + `stopImmediatePropagation` 으로 버렸다. 키를 누르면 초점을 시연 말풍선 버튼으로 옮겨 Tab 이 거기 닿게도 했다.

영문 키는 다 막혔다. 그런데 입력칸에 초점을 둔 채 한글을 치면 `ㅎ하한` 이 그대로 들어갔다.

## 왜 들어가나

이벤트를 기록해 보니 이랬다(Chrome, CDP 로 조합 흉내).

```
compositionstart   target=BUTTON
compositionupdate  target=BUTTON
beforeinput        target=BUTTON  insertCompositionText
input              target=INPUT   value="ㅎ"
...
beforeinput        target=BUTTON  insertText
input              target=INPUT   value="ㅎ하한"
```

- 첫 keydown(조합 중이라 `keyCode 229`)을 막고 초점을 버튼으로 옮겼다
- 그 뒤의 조합 이벤트와 `beforeinput` 은 **새 초점인 버튼**을 대상으로 온다 — 그래서 "칸에 대한 beforeinput 을 막는다" 는 잠금이 걸리지 않는다
- 그런데 글자는 **조합을 시작한 원래 칸**에 들어간다. 입력기가 그 칸에 붙어 있기 때문이다
- `insertCompositionText` 의 `beforeinput` 은 원래 취소할 수 없다. 대상이 칸이었어도 `preventDefault` 로는 못 막는다

즉 조합 입력은 keydown 단계에서 막을 수 없다. 초점을 옮겨도 이미 시작한 조합은 끝까지 원래 칸으로 간다.

## 대응 — 막지 말고 되돌린다

1. 막는 순간 **그때 초점이 있던 칸**(`document.activeElement`)의 값을 저장해 둔다. 이벤트 대상이 아니라 초점 칸이다 — 위에서 봤듯 대상은 이미 버튼이다
2. 조합 중인 이벤트(`'isComposing' in event && event.isComposing`)는 저장값을 덮지 않는다. 덮으면 반쯤 조합된 글자가 "되돌릴 값" 이 된다
3. 그 칸에 사람이 낸 `input` 이 오면 저장값으로 되돌린다

```ts
const restore = (event: Event) => {
  const { target } = event;
  if (!event.isTrusted || !isTextField(target)) return;
  const value = before.get(target);
  if (value === undefined || target.value === value) return;
  // React 가 값을 알도록 네이티브 setter 로 넣고 input 을 다시 보낸다
  Object.getOwnPropertyDescriptor(Object.getPrototypeOf(target), 'value')?.set?.call(target, value);
  target.dispatchEvent(new Event('input', { bubbles: true }));
};
window.addEventListener('input', restore, true);
```

- `target.value = value` 만 하면 React 제어 칸은 상태가 그대로라 다음 렌더에 글자가 돌아온다. 네이티브 setter 로 넣고 `input` 을 다시 보내야 `onChange` 가 옛 값을 받는다
- 다시 보내는 `input` 은 `isTrusted: false` 라 잠금을 그대로 지난다
- 되돌리는 대상은 글자 칸(textarea, text 계열 input)만이다. 파일·체크박스 input 에 옛 값을 쓰면 고른 파일이 날아가거나 예외가 난다

## 재현 방법

진짜 입력기는 자동화로 못 친다. Playwright 에서는 CDP 로 조합을 흉내 낸다.

```ts
const cdp = await page.context().newCDPSession(page);
await cdp.send('Input.dispatchKeyEvent', { type: 'rawKeyDown', windowsVirtualKeyCode: 229, key: 'Process' });
await cdp.send('Input.imeSetComposition', { text: 'ㅎ', selectionStart: 1, selectionEnd: 1 });
await cdp.send('Input.insertText', { text: '한' }); // 확정
```

`page.keyboard.insertText` 하나로는 keydown 이 없어 다른 경로를 탄다. 조합 앞에 `rawKeyDown 229` 를 넣어야 실제 순서와 비슷해진다. 이것도 흉내일 뿐이라 Safari·맥 입력기는 손으로 한 번 쳐 봐야 한다.

## 같이 볼 것

- [한글 조합 중 Enter는 제출이 아니다](./ime-composition-enter-is-not-submit.md) — 조합 확정 Enter 와 Safari `keyCode 229` 판정. 이 글의 "조합 중이면 저장값을 덮지 않는다" 도 같은 `isComposing` 판정이다
