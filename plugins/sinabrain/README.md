# sinabrain — sinabrain

프롬프트 한 장으로 내 폴더를 AI 업무 OS로 만듭니다. AI가 일 이야기를 노트로 축적했다가 다시 조회하고, 업무마다 담당을 나눠 일하고, 담당끼리 업무를 인계하고, 노트가 수천 개로 늘어도 가볍게 찾습니다.

## 설치
- 클로드 코드: `/plugin marketplace add sinabrose/sinabrain` → `/plugin install sinabrain@sinabrose` → 쓸 폴더를 열고 `/sinabrain:setup`
- 클로드 데스크톱 앱: 플러그인 → 추가 → 마켓플레이스 추가 → `sinabrose/sinabrain` → **sinabrain** 설치
- 코덱스: `codex plugin marketplace add sinabrose/sinabrain` → `/plugins`에서 **sinabrain** 설치
- 또는 https://sinabrose.com/sinabrain/ 의 프롬프트를 붙여 넣으세요(영상과 질문 댓글이 있습니다).

## 이 플러그인이 하는 일
- **실행하는 것:** 없습니다. 훅 · 스크립트 · 실행 파일이 없고, 모든 파일이 Markdown이나 JSON입니다.
- **바꾸는 것(연 폴더 안에서만):** CLAUDE.md · AGENTS.md에 규칙을 더하고(있던 내용은 두고, 같은 제목의 부분은 사용자가 더하거나 고치거나 뺀 곳을 남기면서 새 판으로 갱신합니다), 필요한 폴더와 노트를 만들고, 설치 기록을 notes/installed-pieces.md에, 다음 갱신 때 견줄 규칙 원문을 assets/installed-pieces/sinabrain.md에 남깁니다.
- 그 폴더 밖의 파일이나 클로드 설정 · 권한은 건드리지 않고, 어디로도 데이터를 보내지 않습니다.

## 출처와 라이선스
sinabrose · https://sinabrose.com/sinabrain/ · 새 판도 여기서 나옵니다. CC BY 4.0(LICENSE 참고): 출처로 sinabrose를 밝히면 고쳐 쓰고 다시 나눠도 됩니다.
