# ossm-landing

OSSM 소개 페이지 (GitHub Pages, 정적 HTML).

- `assets/ossm-demo.mp4`, `assets/poster.png` — `../ossm-video`에서 렌더링한 실제 사용 영상
- `main`에 push하면 `.github/workflows/pages.yml`이 GitHub Pages로 배포합니다.
  (저장소 Settings → Pages → Source를 **GitHub Actions**로 한 번 지정)
- 배포 전 `OWNER`를 실제 GitHub 계정으로 바꾸세요: `index.html`, `../ossm-core/README.md`, `../ossm-core/install.ps1`, `../ossm-video/src/Demo.tsx`

로컬 미리보기:

```powershell
npx http-server . -p 4173
```
