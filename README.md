# ossm-landing

OSSM 소개 페이지 (GitHub Pages, 정적 HTML).

- `assets/ossm-vscode.mp4` — VS Code 확장 데모 (`../ossm-video`의 `OssmVSCode` 컴포지션)
- `assets/ossm-cli.mp4` — CLI 데모 (`OssmDemo` 컴포지션)
- 두 영상 모두 실제 OSSM CLI·확장 코드로 녹화한 데이터를 재생합니다 (`ossm-video/scripts/`).
- `main`에 push하면 `.github/workflows/pages.yml`이 GitHub Pages로 배포합니다
  (저장소 Settings → Pages → Source를 **GitHub Actions**로 한 번 지정).

영상 갱신:

```powershell
cd ..\ossm-video
node scripts/record-vscode.mjs; npm run record
npx remotion render OssmVSCode out/ossm-vscode.mp4 --crf=26
npx remotion render OssmDemo out/ossm-demo.mp4 --crf=22
```

로컬 미리보기:

```powershell
npx http-server . -p 4173
```
