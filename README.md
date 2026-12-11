# Christmas AR Web

스마트폰 브라우저에서 Hiro 마커를 인식해 3D 크리스마스 트리를 띄우는 WebAR 체험 페이지입니다.

## 로컬 실행
이 프로젝트는 정적 웹페이지입니다. `index.html`을 로컬 서버로 실행하거나 Vercel에 배포하세요.
카메라 권한은 HTTPS 또는 localhost에서만 정상적으로 동작합니다.

## Vercel 배포
1. GitHub 저장소에 `index.html`을 업로드합니다.
2. Vercel에서 **Add New → Project**를 선택합니다.
3. 해당 GitHub 저장소를 가져옵니다.
4. Framework Preset은 **Other**로 선택합니다.
5. Build Command와 Output Directory는 비워 둔 채 Deploy를 누릅니다.

## 체험 방법
1. 배포된 HTTPS 주소를 스마트폰에서 엽니다.
2. 카메라 사용을 허용합니다.
3. `Hiro 마커 이미지 열기`를 눌러 마커를 다른 기기에 띄우거나 인쇄합니다.
4. AR 페이지로 돌아와 카메라로 마커 전체를 비춥니다.

## 참고
- 이 예제는 이미지 마커 기반 AR입니다. 바닥을 자동 인식해 물체를 배치하는 방식은 아닙니다.
- AR.js와 A-Frame을 CDN으로 불러옵니다. 인터넷 연결이 필요합니다.
- iOS Safari 및 Android Chrome에서 HTTPS로 테스트하세요. 기기·브라우저별 카메라 지원 차이가 있을 수 있습니다.
