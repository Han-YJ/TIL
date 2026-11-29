# 배포 전부터 열려 있던 탭: `deploymentId` 는 화면 이동만 살리고 Server Action 은 못 살린다

배포 뒤에도 사용자는 옛 빌드로 그린 탭을 계속 쓴다. 이 탭이 새 서버와 엇갈리는 것을 Next.js 는 version skew 라고 부른다. 증상은 세 가지다.

- 옛 JS·CSS 파일을 요청하는데 서버에 없다
- 옛 빌드의 Server Action ID 로 호출하는데 새 서버가 모른다 (`Failed to find Server Action`)
- 미리 받아 둔 옛 페이지 데이터가 새 서버와 안 맞는다

## Server Action ID 는 코드가 같아도 바뀐다

액션 ID 는 빌드 산출물의 일부이고 추측할 수 없는 값이다. 새 배포는 보통 새 ID 를 만든다. 소스가 그대로여도 Next.js 가 최대 14일마다 ID 를 돌린다. 그래서 "이번 배포에서 그 액션은 안 바꿨으니 괜찮다" 가 성립하지 않는다. 옛 탭의 호출은 옛 서버가 살아 있지 않으면 되살릴 방법이 없다.

## `deploymentId` 가 해 주는 것

`next.config` 에 `deploymentId` 를 주면 (예: 빌드 커밋 해시) 다음이 켜진다.

- 정적 파일 주소에 `?dpl=<deploymentId>` 가 붙는다
- 클라이언트 화면 이동 요청에 `x-deployment-id` 헤더가 실린다
- 서버가 이 값을 자기 값과 비교해 다르면 클라이언트 이동 대신 **전체 새로고침**을 한다

`deploymentId` 를 주면 build ID 는 고정값이 되고, 버전 차이는 deployment ID 로 판정한다(`generateBuildId` 를 따로 주지 않는 한).

## 함정

새로고침으로 살아나는 건 **화면 이동**뿐이다. 옛 탭이 화면 이동 없이 바로 저장 버튼을 누르면 옛 액션 ID 로 호출이 나가고 그대로 실패한다. `deploymentId` 는 이 경우를 막지 않는다.

남는 경우는 UI 에서 받아야 한다. Next.js 문서도 이 오류를 실패로 끝내지 말고 새로고침으로 복구하는 재시도 경로로 보여 주라고 권한다. 입력값이 있는 폼이면 새로고침 전에 입력을 살릴 방법도 같이 정해야 한다. `useState` 상태는 새로고침에서 사라진다.

실제로 얼마나 자주 나는지 모르겠으면, 안내 UI 부터 만들기 전에 이 오류를 따로 세어 보는 것도 방법이다. 배포 주기와 사용자가 탭을 열어 두는 시간에 따라 건수가 크게 다르다.

## 참고

- Next.js 16 문서: `guides/self-hosting` 「Version Skew」, `guides/server-actions` 「Deployment considerations」, `next-config-js/deploymentId`
- 여러 인스턴스로 띄우면 `NEXT_SERVER_ACTIONS_ENCRYPTION_KEY` 도 인스턴스끼리 같게 맞춰야 한다. 기본값은 빌드마다 새로 만드는 키다.
