# 파일 끌기 강조 해제는 dragleave 의 relatedTarget 만으로 안 된다 — 창 밖 판정은 좌표로

넓은 영역(탭 본문, 드로어 본문)에 파일을 끌어다 놓는 UI를 만들 때 "끄는 동안 강조"를 언제 끌지가 생각보다 까다롭다. `dragenter`/`dragleave` 는 자식 요소를 넘나들 때마다 터지기 때문이다.

## 기본 판정 — relatedTarget

`dragleave` 의 `relatedTarget` 은 커서가 들어간 요소다. 그게 영역 안이면 자식끼리 옮겨 간 것이니 무시하고, 영역 밖이면 강조를 끈다.

```ts
const next = event.relatedTarget as Node | null;
if (next && event.currentTarget.contains(next)) return;
```

## Safari 는 relatedTarget 을 비워 보낸다

Safari 는 `dragleave` 의 `relatedTarget` 을 항상 `null` 로 준다. 그래서 `null` 일 때는 좌표로 판정해야 한다 — 커서가 영역 사각형 밖이면 끈다.

```ts
const { clientX: x, clientY: y } = event;
const rect = event.currentTarget.getBoundingClientRect();
const outside = x < rect.left || x >= rect.right || y < rect.top || y >= rect.bottom;
```

## 함정 — 창 가장자리에 붙은 영역

영역이 창 가장자리까지 차 있으면(왼쪽 SNB 없는 화면, 오른쪽 드로어) 창 밖으로 끌고 나가도 좌표 판정이 "안쪽"으로 나온다. 브라우저가 창을 벗어난 `dragleave` 에 좌표를 `0,0` 으로 보내기 때문이다 — 영역 rect 가 `left: 0` 이면 `(0,0)` 은 사각형 안이다.

그래서 창 밖 조건을 따로 둔다.

```ts
const leftWindow =
  (x === 0 && y === 0) || x < 0 || y < 0 ||
  x >= window.innerWidth || y >= window.innerHeight;
if (leftWindow || outside) setDragging(false);
```

- `(0,0)` 만 창 밖으로 본다. `x === 0` 만으로 판정하면 창 왼쪽 끝 첫 열(`(0, 50)`)에서 자식 사이를 옮길 때 강조가 깜빡인다.
- 그래도 못 잡는 경우(잘린 영역, 일부 브라우저의 가장자리 이벤트)가 남으므로, `dragover` 가 일정 시간(예: 1초) 안 오면 끄는 타이머를 안전망으로 둔다. `dragover` 는 커서가 영역 위에 있는 동안 계속 터지므로 "끊기면 떠났다"로 볼 수 있다.

## 테스트 함정 — 분기를 실제로 타는지

이 분기를 단위 테스트할 때, 영역 rect 를 창 전체 크기로 목킹하면 창 밖 좌표도 "영역 밖" 조건에 걸려 `leftWindow` 를 지워도 테스트가 통과한다. 경우마다 rect 를 따로 둔 표 테스트로 쓰고, 분기를 지웠을 때 실패하는지(뮤테이션 확인)까지 본다.

| 경우 | rect | 좌표 | 기대 |
|---|---|---|---|
| 창 왼쪽에 붙은 영역, 첫 열 | left 0 | (0, 50) | 유지 |
| 창 왼쪽에 붙은 영역, 창 밖 | left 0 | (0, 0) | 해제 |
| 영역 오른쪽 경계 | right 300 | (300, 50) | 해제 |
| 영역 왼쪽·위 경계 | left 10, top 10 | (10, 10) | 유지 |

jsdom 은 박스를 계산하지 않으므로 `getBoundingClientRect` 목킹이 곧 테스트의 전제다 — 목킹 값이 판정 분기를 가려 버리지 않는지가 핵심이다.
