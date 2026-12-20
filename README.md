# 교육분야 인공지능 윤리원칙(2026) 교수자 가이드

「교육분야 인공지능 윤리원칙(2026) 시안」을 교수자·학부모 관점에서 정리하고, 모션그래픽 영상 및 프레젠테이션·가정통신문 자료를 함께 제공하는 정적 웹페이지입니다.

## 📁 포함 파일 구성
- `index.html` : 인터랙티브 교수자 가이드 웹페이지 (MP4 재생, 9대 원칙 탐색기, 4단계 자가 점검 체크리스트, 전체 자료 다운로드)
- `.nojekyll` : GitHub Pages 정적 파일 및 한글 파일명 서빙 보장용 설정 파일
- `부산단디고딕B.ttf` : 웹페이지 및 슬라이드·영상에 적용된 전용 서체
- `교육분야_인공지능_윤리원칙(2026)_교수자_정리.pptx` : 13슬라이드 강의용 프레젠테이션
- `교육분야_인공지능_윤리원칙(2026)_모션그래픽.mp4` : 한국어 내레이션·BGM 포함 핵심 요약 모션그래픽 (1분 21초)
- `가정통신문_교육분야_인공지능_윤리원칙_안내_v2.hwpx` : 학부모 안내용 가정통신문 (A4 1페이지 양식)
- `교육분야_인공지능_윤리원칙(2026)_교수자_정리.md` : 교수자 관점 핵심 정리 마크다운
- `DESIGN.md` : 슬라이드 및 웹페이지 디자인 시스템 문서
- `docs/` : 교육부 원문 시안 PDF 및 조간보도자료 HWPX

---

## 🚀 GitHub 업로드 및 GitHub Pages 호스팅 방법

### 1) GitHub 새 저장소(Repository) 생성 후 업로드
이 폴더(`github_pages`) 안의 **모든 파일과 폴더**(`index.html`, `.nojekyll`, `docs/` 등)를 GitHub 저장소의 루트에 업로드합니다.

```bash
cd github_pages
git init
git add .
git commit -m "Deploy AI Ethics 2026 Educator Guide"
git branch -M main
git remote add origin https://github.com/<사용자계정>/<저장소이름>.git
git push -u origin main
```
*(웹 브라우저에서 GitHub 저장소의 **Add file → Upload files**로 이 폴더 안의 파일들을 드래그 앤 드롭해도 됩니다. 단, 숨김 파일 `.nojekyll`도 함께 올려주세요.)*

### 2) GitHub Pages 활성화
1. GitHub 저장소 상단 **Settings** → 좌측 메뉴 **Pages** 이동
2. **Build and deployment** → **Source**를 `Deploy from a branch`로 선택
3. **Branch**를 `main` / `/ (root)`로 지정 후 **Save** 클릭
4. 약 1~2분 뒤 `https://<사용자계정>.github.io/<저장소이름>/` 주소로 접속 가능!
