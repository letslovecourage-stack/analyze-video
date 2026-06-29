# analyze-video

장르 불문 어떤 영상이든 **사용자가 정한 렌즈(목적·관점)** 에 맞춰
메시지 · 핵심 내용 · 인사이트 · 레슨런을 **8섹션 구조**로 밀도 있게 추출하는 영상 분석 스킬.

단순 요약이 아니라, `관측 → 메커니즘·이유 → 이식 가능한 원리` 규칙으로
*영상을 안 봐도 될 만큼* 정리하고, 콘텐츠 타입(강의/인터뷰/다큐/내러티브 등)에 맞게 구조 분석을 적응시킨다.

---

## 설치 — Claude Code (터미널, 자동 분석)

URL만 주면 다운로드·자막추출·분석까지 자동. 단, **`watch` 플러그인이 선행 의존성**이다(영상 수집 담당).

```
# 1) 의존성: watch 플러그인 (영상 다운로드·자막 추출)
/plugin marketplace add bradautomates/claude-video
/plugin install watch@claude-video

# 2) 이 플러그인 설치  (<your-github-username> 을 본인 계정으로 교체)
/plugin marketplace add <your-github-username>/analyze-video
/plugin install analyze-video@analyze-video

/reload-plugins
```

추가로 시스템 도구가 필요하다(watch가 사용):
- **macOS:** `brew install ffmpeg yt-dlp`
- **Linux:** 패키지 매니저로 `ffmpeg` + `pip install yt-dlp`
- **Windows:** `winget install ffmpeg` + `pip install yt-dlp`
- (선택) 자막 없는 영상의 음성 인식용 Whisper API 키 — watch 설치 마법사가 안내. 유튜브는 보통 자막이 있어 없어도 됨.

### 사용
```
/analyze-video <영상URL> [렌즈/목적]
예) /analyze-video https://youtu.be/abc 내러티브 디자이너 관점으로 스토리 설계 인사이트
```
렌즈를 생략하면 영상 주제를 보고 기본 렌즈를 제안하며 물어본다.

---

## 사용 — Claude 앱(claude.ai), 설치 없이

영상 다운로드 기능이 없으므로 **자막을 직접 붙여넣는** 방식.
`skills/analyze-video/claude-app-prompt.md` 안의 「프롬프트 본문」을 복사해
claude.ai **프로젝트 지침**에 붙여넣고, 유튜브 자막(설명란 "..." → 스크립트 표시 → 복사)을 채팅에 붙여넣으면 동일하게 분석된다.

---

## 구성
- `skills/analyze-video/SKILL.md` — Claude Code 스킬 본체 (watch로 수집 → 렌즈 확인 → 분석)
- `skills/analyze-video/claude-app-prompt.md` — Claude 앱용 프롬프트 + 사용법
- `.claude-plugin/` — 마켓플레이스/플러그인 매니페스트

## 의존성
- [watch](https://github.com/bradautomates/claude-video) (영상 수집) · ffmpeg · yt-dlp

## License
MIT
