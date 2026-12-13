# MathNote_V1.0
MathNote_V1.0 for iPad Math formula Writing Tool
Made by using GPT.
Not for Sale. For people who have difficulties to write math formula by hand.

MathNote v1.0 — iPad용 수학 문서 웹 앱 프로토타입
=================================================

[주요 기능]
- 문서 여러 개 만들기 / 제목 변경 / 삭제 / 로컬 자동 저장
- 본문에 인라인 수식 삽입, 터치하여 기존 수식 재편집
- 수학 기본 키보드: x,y,z,a,b, 0~9, 괄호, 분수, 지수, 제곱근, 사칙연산
- 확장 탭: 함수 및 미적분, 기호, 알파벳, 그리스 문자
- 분자/분모 및 지수 등 실제 수식 빈칸 직접 선택, 이전/다음 위치 이동
- 수식 편집 중 실행 취소/다시 실행, 취소 및 완료
- 편집 가능한 JSON 내보내기 및 가져오기, LaTeX 텍스트 내보내기, 인쇄/PDF

[PC에서 먼저 테스트]
별도로 제공되는 MathNote.html 파일을 Chrome, Edge 또는 Safari에서 열면 됩니다.
브라우저의 파일 URL 보안 정책에 따라 로컬 저장이 제한될 수 있습니다.

[아이패드 홈 화면 앱으로 설치]
1. ZIP을 압축 해제합니다.
2. index.html, manifest.webmanifest, sw.js, icon-192.png, icon-512.png를
   같은 폴더 구조로 HTTPS 정적 웹 호스팅에 업로드합니다.
   예: GitHub Pages의 새 저장소 root에 파일을 업로드/커밋한 뒤
   Settings > Pages > Deploy from a branch > main > /(root) > Save.
   (공개 저장소에 앱 소스가 공개될 수 있습니다. 작성한 개인 문서는 업로드하지 마세요.)
3. 생성된 HTTPS 사이트 주소를 아이패드 Safari로 엽니다.
4. 공유 > 홈 화면에 추가 > 웹 앱으로 열기(표시되는 경우) > 추가.
5. 홈 화면의 MathNote 아이콘으로 실행합니다.
공식 Apple 안내: https://support.apple.com/guide/ipad/ipad8f1f7a29/ipados
GitHub Pages 안내: https://docs.github.com/en/pages/getting-started-with-github-pages/configuring-a-publishing-source-for-your-github-pages-site

[입력 방법]
- 일반 문장: 본문을 터치하여 iPad 기본 키보드로 입력.
- 수식: 본문 삽입 위치 선택 > ＋ 수식 > 수학 키패드 > 완료 · 문장 입력.
- 분수: 바로 앞의 연속된 항이 있으면 분자로 이동하고 커서는 분모로 갑니다.
  아무 항도 없으면 빈 분수 템플릿의 분자로 커서가 갑니다.
- 지수: 바로 앞의 변수, 수 또는 괄호 그룹에 지수를 추가합니다.
- 괄호: 여는 괄호는 닫는 괄호도 생성합니다. 닫는 괄호를 누르면 그룹 밖으로 이동합니다.
- 구조 내부 이동: 빈칸을 직접 누르거나 다음 칸 ↹를 누르세요. 좌우 화살표로 세밀하게 이동합니다.
- 기존 수식은 터치하면 편집할 수 있습니다.
- 문서 목록에서 새 문서를 만들거나 JSON을 가져옵니다.
- 내보내기에서 JSON 백업, LaTeX 텍스트, 인쇄/PDF를 선택합니다.

[기술 및 저장]
서버·외부 CDN·외부 수식 라이브러리 없이 HTML/CSS/JavaScript로 구성했습니다.
문서 데이터는 브라우저 localStorage에 저장됩니다. 클라우드 동기화는 없습니다.
웹 앱의 서비스 워커는 HTTPS에서 정적 리소스의 오프라인 캐시를 제공합니다.
중요한 문서는 정기적으로 JSON 파일로 백업하세요. 브라우저 데이터 삭제 시 손실될 수 있습니다.

[검증 범위와 제한]
- Chromium의 터치 에뮬레이션에서 기본 및 중첩 수식 입력, 괄호 그룹 지수, 인라인 삽입,
  재편집, JSON 저장 모델 복원 및 내보내기, 세로/가로 화면 배치를 확인했습니다.
- 실행 환경의 URL 탐색 제한으로 테스트용 HTML 삽입과 로컬 저장소 대체 객체를 사용했습니다.
  실제 iPad Safari의 키보드 전환, 저장소 및 서비스 워커 오프라인 실행은 미검증입니다.
- App Store용 네이티브 iPadOS 앱이나 이미 호스팅된 웹사이트가 아닙니다.
- 고등수학 입력의 핵심 기능에 집중했습니다. 수식 계산, 필기 인식, 협업, 행렬 편집,
  Word 호환 문서 저장 등은 포함하지 않았습니다.
