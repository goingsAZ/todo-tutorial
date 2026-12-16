# Todo Tutorial

[Claude Code Playbook](https://docs.claude-hunt.com) 강의에서 작은 할 일 앱을 직접 만들어 보며 Claude Code 쓰는 법을 배우는 연습용 저장소입니다.

## 관련 링크

- 강의 본문: https://docs.claude-hunt.com
- 수강생 결과물 공유: https://claude-hunt.com

## 기술 스택

- Next.js 16 (App Router, Turbopack)
- React 19
- Tailwind CSS v4
- shadcn/ui (radix-maia 스타일, taupe 베이스)
- TypeScript / ESLint / Prettier
- 패키지 매니저: bun 1.3.6

## 시작하기

### 준비물

- [Git](https://git-scm.com)
- [Node.js](https://nodejs.org) 20 이상 (Next.js 실행에 필요, v24에서 확인)
- [Bun](https://bun.sh) 1.3.6 이상 (패키지 매니저, 1.4.5에서 확인)

설치 확인:

```bash
git --version
node -v
bun -v
```

### 설치와 실행

```bash
git clone https://github.com/goingsAZ/todo-tutorial.git
cd todo-tutorial
bun install
bun dev
```

터미널에 `Ready`가 보이면 [http://localhost:3000](http://localhost:3000) 에서 앱이 열립니다. 종료는 `Ctrl+C` 입니다. 3000번 포트가 이미 쓰이고 있으면 기존 프로세스를 종료하거나 `-p` 옵션으로 다른 포트를 지정하세요 (예: `bun run start -- -p 3001`).

### 자주 쓰는 스크립트

```bash
bun run build      # 프로덕션 빌드
bun run start      # 빌드 결과 실행 (먼저 build 필요)
bun run lint       # ESLint
bun run typecheck  # tsc --noEmit
bun run test       # Vitest 테스트 한 번 실행
bun run format     # Prettier 포맷팅 (파일을 직접 수정함)
```

> 참고: `bun run format`은 `.ts`/`.tsx` 파일을 실제로 고칩니다. Windows에서는 줄바꿈(LF/CRLF) 차이로 건드리지 않은 파일까지 바뀐 것으로 보일 수 있으니, 실행 후 `git status`로 확인하세요.

## 레슨별 시작 브랜치

레슨마다 시작 시점의 코드를 `lesson/<레슨 이름>` 브랜치로 제공합니다. 레슨 본문이 안내하는 브랜치로 바꾼 뒤 따라가세요.

```shell
git checkout lesson/claude-md
```

## 컴포넌트 추가

shadcn/ui 컴포넌트는 다음과 같이 추가합니다.

```bash
bunx --bun shadcn@latest add button
```

`components/ui` 디렉토리에 컴포넌트가 추가됩니다.

## 컴포넌트 사용

```tsx
import { Button } from "@/components/ui/button";
```
