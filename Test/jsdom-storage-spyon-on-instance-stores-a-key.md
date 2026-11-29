# jsdom 의 `sessionStorage` 에 spy 를 걸면 메서드가 아니라 저장 키가 바뀐다

"저장소 쓰기가 실패하면(용량 초과·사파리 사생활 보호 모드) 이렇게 처리한다" 를 테스트하려고 흔히 이렇게 쓴다.

```ts
vi.spyOn(window.sessionStorage, 'setItem').mockImplementation(() => {
  throw new Error('QuotaExceededError');
});
```

jsdom 에서는 이 spy 가 아무 일도 하지 않는다. 그런데 테스트는 통과할 수 있다.

## 실측 (vitest + jsdom 29)

```ts
const spy = vi.spyOn(window.sessionStorage, 'setItem').mockImplementation(() => {
  throw new Error('quota');
});
window.sessionStorage.setItem('a', '1');
// 던지지 않음 · spy.mock.calls.length === 0 · sessionStorage.length === 2
```

- `setItem('a', '1')` 은 던지지 않고 실제로 저장된다
- spy 호출 수는 0 이다
- `length` 가 2 다. `a` 말고 하나가 더 있다

jsdom 의 `Storage` 인스턴스는 프로퍼티 대입을 **저장 항목 쓰기**로 받는다(Web Storage 명세의 named property setter). `vi.spyOn` 이 인스턴스에 `setItem` 을 덮어쓰면 `"setItem"` 이라는 키에 함수 문자열이 저장될 뿐, 메서드는 프로토타입의 원래 것이 그대로 불린다. 손으로 `sessionStorage.setItem = fn` 을 대입해도 같다.

## 왜 헛통과하나

"실패하면 이렇게 처리한다" 를 확인하는 단언이 실패가 안 나도 성립하는 모양이면, 예외 경로를 한 번도 타지 않고 통과한다. 예를 들어 "예외가 밖으로 새지 않는다" 나 "새로고침은 일어난다" 같은 단언이다. spy 호출 수를 같이 단언하지 않으면 알아챌 길이 없다.

## 대응

프로토타입에 건다.

```ts
vi.spyOn(Storage.prototype, 'setItem').mockImplementation(() => {
  throw new Error('quota');
});
```

- `localStorage` 와 `sessionStorage` 가 같은 프로토타입을 쓰므로 둘 다 걸린다. 한쪽만 실패시키려면 구현 안에서 `this === window.sessionStorage` 로 가른다
- 예외 경로 테스트에는 `expect(spy).toHaveBeenCalled()` 를 같이 둔다. 그래야 spy 가 안 걸렸을 때 테스트가 빨개진다
