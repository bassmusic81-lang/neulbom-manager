# 정라초 늘봄 매니저

## 기준 자료
- 늘봄 관련 작업(출결, 시간표, 수강 형태, 특이사항, 늘봄허브 신청 현황 등)은 **이 저장소 `main`의 `index.html`을 기준**으로 한다.
- 작업 전에 `main`의 최신 내용을 먼저 받아서 확인한다. 기억이나 다른 자료(`neulbom-data`의 `data.json` 등)보다 `index.html`이 우선이다.

## 파일 구성
- `index.html` : 관리자 앱 (기준 데이터)
- `parent/index.html` : 학부모 앱
- `inst/index.html` : 강사 앱
- 시간표·수강 형태·공지처럼 세 앱에 함께 보이는 내용은 세 파일에 모두 반영한다.

## `index.html` 주요 데이터
- `STUDENTS` : 학생 명부와 메모
- `SCHEDULES` : 반별 요일 맞춤형 시간표 (1·2교시)
- `SEM2_ENROLL`, `SEM2_ENROLL_CHANGES` : 학생별 수강 형태와 날짜별 변경. 판정은 `sem2Attends()` 규칙을 따른다.
- `COMPUTER_AB`, `ROBOT_A`, `ROBOT_B` : 맞춤형 대신 방과후를 듣는 학생
- `INCIDENTS` : 특이사항 기록 (결석 예정, 수강 변경, 휴강 대체 등)
- `AFTER_SCHOOL`, `INSTRUCTOR_MAP` : 방과후 시간표와 강사 연락처
- `HUB_LIST`, `HUB_SEED`, `HUB_STATUS`, `HUB_DAYCARE` : 늘봄허브 신청·승인 현황. 상태를 바꾸면 화면의 기준 시각 문구도 함께 고친다.

## 작업 방식
- 일일 출결 특이사항은 해당 날짜의 수강 형태, `INCIDENTS`, 방과후 명단을 함께 확인해 정리한다.
- 학생 이름·연락처 등 개인정보는 외부 서비스로 보내지 않는다.
