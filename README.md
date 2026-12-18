## Tour Wish App (지역별 여행지 탐색 및 위시리스트)

## 1.프로젝트 주제
- **선정한 공공데이터 API:** 한국관광공사_국문 관광정보 서비스_GW (`KorService2`)
- **서비스 기획 의도:** 전국 지역별 관광지, 축제/행사, 음식점, 숙박 정보를 한눈에 탐색하고, 관심 있는 장소를 위시리스트에 담아 나만의 여행 기록(별점·한줄 메모·방문 여부)을 관리할 수 있는 Flutter 웹 애플리케이션입니다.

## 2. 기능 및 구성
- **기본 기능 (회원 관리):** Firebase Authentication을 연동한 이메일/비밀번호/이름 기반 회원가입 및 로그인 기능
- **자율 선택 기능:**
  - 지역별·카테고리별(전체/관광지/축제/음식점/숙박) 필터링 및 키워드 검색 (`areaBasedList2`, `searchKeyword2`)
  - 관심 여행지 즐겨찾기(찜하기) 및 마이페이지 조회 (Firebase Firestore 연동)
  - 여행지 상세 정보 조회, 한줄 메모·별점·방문 기록 작성 및 수정
  - 카카오맵 연동으로 위치 확인 기능
- **화면 및 기술 구성:** Flutter (Web), Firebase (Authentication, Firestore), 한국관광공사 OpenAPI, GitHub Pages

## 3. 트러블 슈팅
- **API 정렬 파라미터(`arrange`) 및 데이터 누락 문제:** `areaBasedList2`에서 대표이미지 필수 포함 옵션(`O`/`Q`)을 사용할 경우 '대전' 등 일부 지역에서 검색 결과가 적게 나오거나 특정 장소('성심당' 등)가 제외되는 현상을 확인했습니다. 이에 지역 목록 조회는 이미지가 있는 깔끔한 화면(`O`/`Q`)으로 유지하고, 키워드 검색(`searchKeyword2`)은 `arrange=C`로 분리하여 이미지 유무와 관계없이 검색 결과가 정상적으로 나오도록 수정했습니다.
- **카테고리 칩 UI 겹침 오류:** 웹 환경에서 `SingleChildScrollView` 내 카테고리 칩 글씨가 잘려 보이는 레이아웃 문제를 `Wrap` 위젯으로 교체하여 해결했습니다.
- **GitHub Pages 배포 오류:** 대용량 파일 및 숨김 파일(`.last_build_id`)로 인해 GitHub 웹 업로드가 실패하는 문제를 확인하고, 필수 웹 빌드 파일(`index.html`, `main.dart.js`, `assets`, `icons` 등) 위주로 업로드하여 `main` 브랜치에서 정상 배포했습니다.
- **제한사항:** 일부 관광지·음식점은 한국관광공사 OpenAPI 원본 데이터에 좌표(`mapx`, `mapy`) 또는 이미지가 누락되어 있어 지도 연동 및 이미지 표시가 제한될 수 있습니다.

## 4. 회고
- AI가 생성한 코드를 그대로 쓰는 데 그치지 않고, 실제 API 응답 구조(`arrange` 옵션, 빈 값 처리)와 Flutter 웹 빌드·배포 과정의 오류를 직접 확인하고 디버깅하며 해결했습니다.
- 향후에는 좌표가 누락된 장소에 대한 예외 안내 팝업을 추가하고, 반응형 레이아웃과 디자인 완성도를 더 높여보고 싶습니다.
- <img width="955" height="906" alt="스크린샷 2026-12-18 151026" src="https://github.com/user-attachments/assets/caa38774-6928-4d40-92de-78f30d680ef8" />
<img width="936" height="897" alt="스크린샷 2026-12-18 151259" src="https://github.com/user-attachments/assets/95c512d0-b901-45c1-9c32-c28e7d7e04df" />
<img width="947" height="888" alt="스크린샷 2026-12-18 151307" src="https://github.com/user-attachments/assets/5acfdfa6-5e9c-4553-ba36-fd891ec6ebb7" />
