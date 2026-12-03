# Edge 에너지 페르소나 테스트

빌드 과정 없는 정적 페이지예요. 이 폴더를 그대로 GitHub 저장소에 올리면 GitHub Pages로 배포돼요.

## 파일 구성

```
index.html      테스트 페이지 전체 (문항·결과·이미지 생성·QR 포함)
fonts/          Pretendard 400/500/600/700, Futura Bold/Medium
.nojekyll       GitHub Pages가 파일을 그대로 서비스하도록 하는 빈 파일
```

## GitHub Pages 배포

1. GitHub에서 새 저장소를 만들어요 (예: `energy-persona`).
2. 이 폴더 안의 파일을 모두 저장소 최상단에 올려요. `index.html`이 저장소 루트에 있어야 해요.
3. 저장소 **Settings → Pages**로 가요.
4. **Source: Deploy from a branch**, **Branch: `main` / `(root)`**를 고르고 저장해요.
5. 1~2분 뒤 `https://<계정>.github.io/<저장소>/` 주소로 열려요.

## 참고

- 공유 링크와 'QR로 내 폰에 저장' QR은 페이지가 열린 주소를 기준으로 자동으로 만들어져요. 배포 주소가 바뀌어도 코드를 고칠 필요가 없어요.
- 결과 이미지 저장은 '이미지 저장하기' 버튼(파일 다운로드)과 이미지 길게 누르기 둘 다 돼요.
- 서버나 데이터베이스는 쓰지 않아요. 응답과 이름은 어디에도 저장되지 않고, QR 링크에는 유형과 입력한 이름만 담겨요.
- `fonts/`의 Futura는 상용 폰트예요. 공개 저장소에 올리면 누구나 파일을 내려받을 수 있으니, 웹 사용 라이선스를 확인해 주세요.
