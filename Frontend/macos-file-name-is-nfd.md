# 맥 크롬이 넘기는 한글 파일 이름은 자모 분리형이다

맥에서 「보고서-최종본.pdf」 를 올렸더니 파일명 칸에 「최종ᄇ ᅩᆫ」 처럼 한 글자가 둘로 갈라져 보였다. 디스크에서 이름을 확인하면 멀쩡한 완성형이었다.

## 브라우저가 이름을 분리형으로 바꿔 넘긴다

화면에 보인 글자를 코드 포인트로 풀어 보면 「본」 이 `U+1107 U+1169 U+11AB`(ㅂ + ㅗ + ㄴ) 세 개였다. 디스크 이름은 완성형(NFC)인데, macOS 크롬은 파일 선택창에서 고른 파일의 `file.name` 을 자모 분리형(NFD)으로 넘긴다. 정규화 없이 서버로 보내면 분리형 그대로 저장된다.

분리형이라도 이어서 그리면 브라우저가 한 글자로 합쳐 보여 주니 평소엔 티가 안 난다. 깨진 건 이름을 잘라 그리는 곳이다. 긴 이름을 「앞부분 · 끝 몇 글자 · 확장자」 세 조각으로 나눠 가운데부터 줄이는데, `slice` 가 코드 단위로 자르니 한 글자의 자모가 다른 `<span>` 으로 갈라졌고, 조각 경계를 넘어서는 합쳐지지 않는다.

두 곳에서 고쳤다.

- **들어올 때**: 파일 입력 · 끌어 놓기에서 이름만 완성형으로 바꾼 `File` 로 갈아 끼운다. 이후 표시 · 전송 · 이름 비교가 모두 같은 이름을 쓴다.
- **보여 줄 때**: 자르기 전에 `normalize('NFC')`. 이미 분리형으로 저장된 이름도 정상으로 보인다.

```ts
export function withComposedName(file: File): File {
  const name = file.name.normalize('NFC');
  return name === file.name ? file : new File([file], name, { type: file.type, lastModified: file.lastModified });
}
```

## 자를 땐 보이는 글자 단위로 — 단 `Intl.Segmenter` 는 대비가 필요하다

완성형으로 맞춰도 코드 단위로 자르면 이모지(서로게이트 쌍)나 👨‍👩‍👧 같은 결합 이모지는 여전히 갈라진다. 보이는 글자(grapheme) 단위로 자르려면 `Intl.Segmenter` 를 쓴다.

이때 함정이 있다. `Intl.Segmenter` 는 Firefox 125 부터인데, browserslist 를 따로 두지 않은 Next 프로젝트의 기본 지원 범위는 Firefox 111 부터다. 모듈 최상단에서 `new Intl.Segmenter()` 를 하면 그 브라우저에선 모듈을 불러오는 순간 오류가 나고, 그 모듈을 쓰는 화면 청크가 통째로 깨진다. 글자 수를 세는 작은 유틸 모듈 하나 때문에 그걸 불러오는 화면 전체가 그 상태였다.

```ts
// Intl.Segmenter 가 없는 브라우저는 코드 포인트로 나눈다 — 결합 이모지는 여러 글자로 갈린다.
const segmenter = typeof Intl.Segmenter === 'function' ? new Intl.Segmenter('ko', { granularity: 'grapheme' }) : null;

export function* graphemesOf(text: string): Generator<string> {
  if (!segmenter) {
    yield* text;
    return;
  }
  for (const { segment } of segmenter.segment(text)) yield segment;
}
```

대비 경로(코드 포인트)는 서로게이트 쌍은 지키지만 분리형 한글 · 결합 문자는 가른다. 그래서 세거나 자르기 전 `normalize('NFC')` 가 대비 경로에서도 의미가 있다. 분리형 한글이 한 글자로 돌아오기 때문이다.

## 테스트에서 `Intl` 을 스텁할 때

대비 경로를 시험하려고 `vi.stubGlobal('Intl', { ...Intl, Segmenter: undefined })` 를 썼더니 `Intl` 에 `Segmenter` 하나만 남았다. `Intl` 의 내장 기능(`DateTimeFormat` 등)은 열거되지 않는 속성이라 스프레드로 복사되지 않는다. 원래 `Intl` 을 프로토타입으로 두면 나머지가 산다.

```ts
vi.stubGlobal('Intl', Object.assign(Object.create(Intl), { Segmenter: undefined }));
vi.resetModules(); // 모듈 최상단에서 Segmenter 를 잡으니 다시 불러와야 스텁이 먹는다
const { graphemesOf } = await import('./graphemes');
```

입력도 조심한다. 소스에 `'é'` 라고 쓰면 대개 완성형 한 글자(U+00E9)라 결합 문자 시험이 되지 않는다. `'é'` 처럼 이스케이프로 써야 편집기가 정규화해도 분리형이 남는다.
