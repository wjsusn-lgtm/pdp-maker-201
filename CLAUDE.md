# CLAUDE.md

## 이미지 생성은 Codex(GPT)에 위임

기획·카피·판단은 Claude가 직접 한다. 이미지가 필요하면 Claude가 직접 그리지 말고
OpenAI Codex CLI의 `$imagegen`(gpt-image)에 맡긴다.

```bash
mkdir -p output/images
codex exec --sandbox workspace-write --skip-git-repo-check -o output/images/last.txt \
  '$imagegen <구체적인 프롬프트: 용도, 스타일, 색, 구도, 비율, 글자 유무>. output/images/<파일명>.png로 저장'
```

규칙:
- **프롬프트는 반드시 작은따옴표로 감싼다.** 큰따옴표면 셸이 `$imagegen`을 변수로 지워버린다.
- 프롬프트는 Claude가 구체적으로 쓴다. 자영이꺼 톤(Y2K·캐릭터·파스텔)을 기본으로 깔고, 용도(상세페이지 배경 / 인스타 피드 1:1 / 릴스 9:16)를 명시한다.
- 실행 후 파일이 실제로 생겼는지 확인하고(`ls`, 이미지 열람), 결과를 사용자에게 보여준다.
- 이미지는 `output/images/`에 저장한다. 이 폴더는 gitignore 대상이라 커밋되지 않는다.
- 캐릭터 라이선스가 확인되지 않은 상품은 캐릭터명 대신 디자인 묘사로 프롬프트를 쓴다.
- GPT의 두 번째 의견이 필요하면 `codex exec '<질문>'`으로 묻고, Claude가 답을 비교해 정리한다.

## 실행 전 확인 (환경)

- `codex --version` 이 없으면 설치: `npm install -g @openai/codex`
- `codex login status` 가 로그인 안 됨이면: `codex login --device-auth` 를 실행하고,
  출력된 링크와 코드를 사용자에게 전달해 ChatGPT 계정으로 로그인하게 한다.
- 클라우드 세션은 끝나면 설치·로그인이 사라진다. 새 세션마다 위 두 단계를 다시 한다.
- 이미지 생성은 사용자 ChatGPT 요금제의 Codex 사용량을 쓴다. 대량 생성 전에는 장수를 먼저 확인받는다.
