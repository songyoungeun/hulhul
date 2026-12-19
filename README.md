# 훌훌

서버나 DB 없이 화면만 있는 정적 사이트예요. 진행 기록과 묘비는 그 기기의 브라우저(localStorage)에만 남아요.

- index.html: 게임 전체
- three.min.js: 3D 그림 도구(three.js r128, MIT 라이선스, THREE-LICENSE.txt)
- vercel.json: three.min.js를 오래 캐시하는 설정(없어도 동작해요)

## Vercel에 올리기 (CLI)
1. 이 폴더에서 `npx vercel` 실행
2. 브라우저에서 Vercel 로그인
3. 질문에는 기본값으로 엔터 (Framework는 Other, Build Command 없음)
4. 미리보기 주소가 나오면 확인 후 `npx vercel --prod`로 실제 주소에 올리기

## 로컬에서 먼저 보기
`npx serve .` 후 브라우저에서 열기 (파일을 더블클릭해서 열어도 대부분 동작해요)
