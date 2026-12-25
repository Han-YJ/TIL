# `cancelQueries` 는 `invalidateQueries` 가 남긴 표시까지 되돌린다

목록에서 별표를 누르면 저장한 뒤 관련 목록을 모두 무효화하고, 옛 응답이 늦게 와서 덮지 않도록 진행 중인 조회를 끊었다. 별표는 맞게 나왔다. 그런데 다른 폴더에 갔다가 `staleTime` 안에 돌아오면 그 사이 온 새 항목이 보이지 않았다. 에러도, 요청도 없었다.

아래는 `@tanstack/query-core` 5.100.9 기준이다.

## 증상

```ts
queryClient.invalidateQueries({ queryKey: ['list'] });
await queryClient.cancelQueries({ queryKey: ['list'] });
```

둘 다 불렀으니 「끊었고, 다음에 다시 받는다」로 읽힌다. 하지만 조회 중이던 목록에 구독자가 없으면 무효화가 사라진다.

## 원인: 되돌리는 것은 데이터가 아니라 state 전체다

조회를 시작할 때 쿼리는 그 시점의 state 를 통째로 보관한다. `cancelQueries` 는 기본값이 `revert: true` 라서, 끊을 때 보관해 둔 state 를 다시 덮어쓴다.

```ts
// 조회 시작
this.#revertState = this.state;

// 취소
this.setState({ ...this.#revertState, fetchStatus: 'idle' });
```

`isInvalidated` 도 state 의 일부다. 조회가 시작된 뒤에 무효화했다면, 취소하면서 `false` 로 돌아간다. `staleTime` 이 남아 있으면 그 쿼리는 신선한 것으로 취급돼 다시 마운트해도 요청하지 않는다.

## 화면에 떠 있는 목록에서는 드러나지 않는다

조회 중에 무효화하고 바로 취소한 뒤, 다시 마운트한 결과다.

| 쿼리 | 취소 뒤 `isInvalidated` | 다시 마운트하면 |
|---|---|---|
| 구독 중 · 기본 무효화 | `true` | 다시 받음 |
| 구독 중 · `refetchType: 'none'` | `false` | 받지 않음 |
| 구독 없음 · 기본 무효화 | `false` | 받지 않음 |

구독 중인 쿼리는 무효화가 곧바로 새 조회를 시작한다. 이때 보관되는 state 에는 이미 `isInvalidated: true` 가 들어 있어 취소해도 남는다. 그래서 보고 있는 화면만 확인하면 멀쩡하고, 방금 떠난 화면에서만 새 데이터가 빠진다.

## 해결: 끊은 다음에 무효화한다

```ts
await queryClient.cancelQueries({ queryKey: ['list'] });
await queryClient.invalidateQueries({ queryKey: ['list'] });
```

`cancelQueries(filters, { revert: false })` 로도 표시는 남는다. 다만 데이터가 없던 첫 조회를 끊는 경우 등은 따로 확인해야 해서, 순서를 바꾸는 쪽이 단순하다.

## 일반화

- **취소를 「요청만 멈추는 것」으로 보지 않는다.** 조회가 시작된 뒤 state 에 생긴 변화도 함께 되돌아간다.
- **무효화는 마지막에 둔다.** 낙관적 업데이트의 정석인 `onMutate` 에서 취소, `onSettled` 에서 무효화가 이 순서다. 저장이 끝난 뒤 취소를 한 번 더 넣을 때 깨지기 쉽다.
- **테스트는 구독이 없는 쿼리로도 만든다.** 구독 중인 쿼리만 쓰면 순서가 틀려도 통과한다.
