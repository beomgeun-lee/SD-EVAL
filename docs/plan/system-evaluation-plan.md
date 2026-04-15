# 인사평가 시스템 구축 계획

## 프로젝트 개요

**목적**: 조직의 KPI 평가 및 다면 평가를 통합 관리하는 인사평가 시스템 구축  
**대상**: 기업 내부 HR 시스템  
**역할**: 평가 관리자 / 피평가자 / 평가자 (상위 조직장 / 동료)

---

## 시스템 아키텍처

```
┌─────────────────────────────────────────────────────────────┐
│                      Frontend (SPA)                         │
│              React + TypeScript + Tailwind CSS              │
└────────────────────────┬────────────────────────────────────┘
                         │ REST API / JWT Auth
┌────────────────────────▼────────────────────────────────────┐
│                   Backend API Server                        │
│              Spring Boot (Java) / Node.js                   │
│         [인증] [권한] [평가] [KPI] [다면평가] [로그]           │
└────────────────────────┬────────────────────────────────────┘
                         │
┌────────────────────────▼────────────────────────────────────┐
│                      Database                               │
│              PostgreSQL (주 DB) + Redis (세션/캐시)           │
└─────────────────────────────────────────────────────────────┘
```

---

## 1. 시스템 관리 모듈

### 1-1. 프로그램(메뉴) 관리

**기능 목록**:
- 프로그램 등록/수정/삭제/조회
- 프로그램 URL, 아이콘, 정렬순서 관리
- 프로그램 활성/비활성 상태 관리
- 트리 구조 메뉴 관리 (상위메뉴/하위메뉴)

**주요 데이터**:
```
PROGRAM (프로그램)
- program_id       : 프로그램 ID (PK)
- parent_id        : 상위 프로그램 ID (FK)
- program_name     : 프로그램명
- program_url      : URL
- program_icon     : 아이콘
- sort_order       : 정렬순서
- use_yn           : 사용여부
- created_at / updated_at
```

### 1-2. 권한 관리

**기능 목록**:
- 권한 그룹 등록/수정/삭제 (시스템관리자, 평가관리자, 일반사용자 등)
- 권한별 메뉴 접근 권한 설정 (조회/등록/수정/삭제)
- 권한 복사 기능

**주요 데이터**:
```
ROLE (권한)
- role_id          : 권한 ID (PK)
- role_name        : 권한명
- role_desc        : 권한 설명
- use_yn           : 사용여부

ROLE_MENU (권한별 메뉴)
- role_id          : 권한 ID (FK)
- program_id       : 프로그램 ID (FK)
- read_yn          : 조회권한
- write_yn         : 등록권한
- update_yn        : 수정권한
- delete_yn        : 삭제권한
```

### 1-3. 공통코드 관리

**기능 목록**:
- 코드 그룹 관리 (평가상태, 평가유형, KPI유형 등)
- 코드 상세 관리
- 코드 정렬 및 활성화 관리

**주요 데이터**:
```
CODE_GROUP (코드 그룹)
- group_code       : 그룹코드 (PK)
- group_name       : 그룹명
- use_yn           : 사용여부

CODE_DETAIL (코드 상세)
- group_code       : 그룹코드 (FK)
- detail_code      : 상세코드 (PK)
- detail_name      : 코드명
- sort_order       : 정렬순서
- use_yn           : 사용여부
```

---

## 2. 로그 관리 모듈

### 2-1. 접속 로그

**기능 목록**:
- 사용자 로그인/로그아웃 이력 기록
- IP 주소, 브라우저 정보 기록
- 접속 실패 이력 관리
- 기간별 접속 통계 조회

**주요 데이터**:
```
ACCESS_LOG (접속 로그)
- log_id           : 로그 ID (PK)
- user_id          : 사용자 ID
- login_dt         : 로그인 일시
- logout_dt        : 로그아웃 일시
- ip_address       : IP 주소
- user_agent       : 브라우저 정보
- login_result     : 로그인 결과 (성공/실패)
- fail_reason      : 실패 사유
```

### 2-2. 프로그램 사용 로그

**기능 목록**:
- 사용자별 프로그램 접근 이력
- 등록/수정/삭제 액션 로그
- 데이터 변경 전/후 값 기록 (감사 로그)

**주요 데이터**:
```
PROGRAM_LOG (프로그램 사용 로그)
- log_id           : 로그 ID (PK)
- user_id          : 사용자 ID
- program_id       : 프로그램 ID
- action           : 액션 (조회/등록/수정/삭제)
- request_data     : 요청 데이터 (JSON)
- before_data      : 변경 전 데이터 (JSON)
- after_data       : 변경 후 데이터 (JSON)
- action_dt        : 액션 일시
- ip_address       : IP 주소
```

---

## 3. 사용자 관리 모듈

### 3-1. 부서 관리

**기능 목록**:
- 부서 트리 구조 관리 (상위부서/하위부서)
- 부서장 지정
- 부서 이동/폐지 처리

**주요 데이터**:
```
DEPARTMENT (부서)
- dept_id          : 부서 ID (PK)
- parent_dept_id   : 상위 부서 ID (FK)
- dept_name        : 부서명
- dept_code        : 부서 코드
- dept_head_id     : 부서장 사원 ID (FK)
- sort_order       : 정렬순서
- use_yn           : 사용여부
```

### 3-2. 사원 관리

**기능 목록**:
- 사원 기본 정보 등록/수정 (이름, 사번, 직급, 직책, 부서)
- 입사/퇴사 처리
- 사원 검색 (이름, 부서, 직급)
- 조직도 보기

**주요 데이터**:
```
EMPLOYEE (사원)
- emp_id           : 사원 ID (PK)
- emp_no           : 사번
- emp_name         : 이름
- dept_id          : 부서 ID (FK)
- position_code    : 직급 코드
- title_code       : 직책 코드
- join_date        : 입사일
- leave_date       : 퇴사일
- emp_status       : 재직상태 (재직/휴직/퇴직)
- email            : 이메일
- phone            : 연락처
```

### 3-3. 사용자 관리

**기능 목록**:
- 사용자 계정 생성/수정/잠금
- 사용자-사원 연결
- 비밀번호 초기화
- 사용자별 권한 부여

**주요 데이터**:
```
USER (사용자)
- user_id          : 사용자 ID (PK)
- emp_id           : 사원 ID (FK)
- login_id         : 로그인 ID
- password         : 비밀번호 (BCrypt 암호화)
- role_id          : 기본 권한 ID (FK)
- last_login_dt    : 최종 로그인 일시
- login_fail_cnt   : 로그인 실패 횟수
- account_locked   : 계정 잠금 여부
- use_yn           : 사용여부

USER_ROLE (사용자별 권한 - 다중권한 지원)
- user_id          : 사용자 ID (FK)
- role_id          : 권한 ID (FK)
- granted_at       : 권한 부여 일시
```

---

## 4. 평가 관리 모듈

### 4-1. 평가 기본 설정 (평가 관리자)

#### 평가 마스터

**기능 목록**:
- 평가 연도별 마스터 생성 (예: 2024년 상반기 평가)
- 평가 유형 설정 (KPI 평가, 다면 평가 포함 여부)
- 평가 상태 관리 (설정중/진행중/완료/마감)

**주요 데이터**:
```
EVAL_MASTER (평가 마스터)
- eval_id          : 평가 ID (PK)
- eval_name        : 평가명 (예: 2024년 상반기 인사평가)
- eval_year        : 평가 연도
- eval_half        : 평가 반기 (상반기/하반기/연간)
- kpi_yn           : KPI 평가 포함 여부
- multi_yn         : 다면 평가 포함 여부
- eval_status      : 평가 상태 코드
- created_by / created_at
```

#### 평가 기간 관리

**기능 목록**:
- KPI 등록 기간, KPI 평가 기간, 다면 평가 기간 별도 설정
- 1차/2차 평가 기간 구분
- 기간 내 알림 발송 설정

**주요 데이터**:
```
EVAL_PERIOD (평가 기간)
- period_id        : 기간 ID (PK)
- eval_id          : 평가 ID (FK)
- period_type      : 기간 유형 (KPI등록/KPI1차평가/KPI2차평가/다면평가/결과공개)
- start_date       : 시작일
- end_date         : 종료일
- use_yn           : 사용여부
```

#### 평가 그룹

**기능 목록**:
- 평가 그룹 설정 (임원/팀장/팀원 등)
- 그룹별 평가 비중 설정 (KPI 70%, 다면 30% 등)
- 그룹별 평가 척도 연결

**주요 데이터**:
```
EVAL_GROUP (평가 그룹)
- group_id         : 그룹 ID (PK)
- eval_id          : 평가 ID (FK)
- group_name       : 그룹명
- kpi_weight       : KPI 가중치 (%)
- multi_weight     : 다면 가중치 (%)
- scale_id         : 평가 척도 ID (FK)
```

#### 평가 척도

**기능 목록**:
- 등급 수 설정 (5등급: S/A/B/C/D 등)
- 등급별 점수 범위, 비율 설정
- 강제 분포 여부 설정

**주요 데이터**:
```
EVAL_SCALE (평가 척도)
- scale_id         : 척도 ID (PK)
- eval_id          : 평가 ID (FK)
- scale_name       : 척도명
- force_dist_yn    : 강제 분포 여부

EVAL_SCALE_GRADE (척도 등급)
- grade_id         : 등급 ID (PK)
- scale_id         : 척도 ID (FK)
- grade_name       : 등급명 (S/A/B/C/D)
- score_min        : 최소 점수
- score_max        : 최대 점수
- dist_ratio       : 강제 분포 비율 (%)
- sort_order       : 정렬순서
```

#### 평가 대상자 / 평가자 관리

**기능 목록**:
- 평가 대상자 일괄 등록 (부서/그룹 기준 자동 등록)
- 평가자(상위 조직장) 자동 매핑 또는 수동 지정
- 평가 제외자 처리
- 평가자-피평가자 매핑 현황 조회

**주요 데이터**:
```
EVAL_TARGET (평가 대상자)
- target_id        : 대상자 ID (PK)
- eval_id          : 평가 ID (FK)
- emp_id           : 피평가자 사원 ID (FK)
- group_id         : 평가 그룹 ID (FK)
- exclude_yn       : 제외 여부
- exclude_reason   : 제외 사유

EVAL_EVALUATOR (평가자)
- eval_rel_id      : 평가 관계 ID (PK)
- eval_id          : 평가 ID (FK)
- target_emp_id    : 피평가자 사원 ID (FK)
- evaluator_emp_id : 평가자 사원 ID (FK)
- eval_type        : 평가 유형 (KPI1차/KPI2차/다면)
- eval_order       : 평가 순서 (1차/2차)
```

---

### 4-2. KPI 관리 (평가 관리자)

#### KPI 항목 관리

**기능 목록**:
- KPI 항목 등록/수정/삭제 (목표명, 측정 방법, 단위)
- KPI 유형 설정: 수량형 (목표수량 달성률), 비율형 (%), 정성형 (점수)
- KPI 가중치 설정 (합계 100%)
- KPI 공통 항목 / 부서별 항목 구분

**주요 데이터**:
```
KPI_ITEM (KPI 항목 - 관리자 등록 공통 항목)
- item_id          : 항목 ID (PK)
- eval_id          : 평가 ID (FK)
- dept_id          : 부서 ID (NULL이면 공통)
- item_name        : KPI명
- item_type        : 유형 (수량/비율/정성)
- unit             : 단위
- sort_order       : 정렬순서
```

#### KPI 진행 상태 / 등급 관리

**기능 목록**:
- KPI 평가 진행 현황 대시보드 (부서별/개인별)
- 미등록/등록완료/1차평가완료/2차평가완료 상태 현황
- 관리자 KPI 등급 수동 조정 (강제 분포 조정 시)
- 전체 점수/등급 확정 처리

---

### 4-3. KPI 평가 (피평가자)

#### KPI 등록

**기능 목록**:
- 본인 KPI 목표 등록 (기간 내에만 가능)
- 공통 KPI 항목에서 선택 + 개인 KPI 추가
- KPI별 가중치 설정 (합계 100% 검증)
- KPI 설명, 측정 방법, 목표값 입력
- 임시 저장 / 최종 제출 구분

**주요 데이터**:
```
KPI_REGISTER (KPI 등록 - 피평가자)
- kpi_id           : KPI ID (PK)
- eval_id          : 평가 ID (FK)
- target_emp_id    : 피평가자 사원 ID (FK)
- item_id          : KPI 항목 ID (FK, NULL이면 개인추가)
- kpi_name         : KPI명
- kpi_desc         : 상세 설명
- kpi_type         : 유형 (수량/비율/정성)
- target_value     : 목표값
- unit             : 단위
- weight           : 가중치 (%)
- submit_status    : 제출 상태 (임시/제출)
- submit_dt        : 제출 일시
```

#### KPI 평가 (자가 평가)

**기능 목록**:
- 등록한 KPI 목표 대비 실적 입력
- 실적값 입력 시 자동 달성률 계산
- 자가 점수 입력 및 코멘트 작성
- 증빙 첨부파일 등록

**주요 데이터**:
```
KPI_SELF_EVAL (자가 평가)
- self_eval_id     : 자가 평가 ID (PK)
- kpi_id           : KPI ID (FK)
- actual_value     : 실적값
- achieve_rate     : 달성률 (%)
- self_score       : 자가 점수
- self_comment     : 자가 평가 코멘트
- file_ids         : 첨부파일 ID 목록
- submit_status    : 제출 상태
- submit_dt        : 제출 일시
```

#### KPI 결과 조회

**기능 목록**:
- 본인 최종 KPI 평가 결과 조회
- 항목별 점수, 가중 점수, 총점 확인
- 최종 등급 확인
- 1차/2차 평가자 코멘트 확인

---

### 4-4. KPI 평가 (평가자)

#### KPI 1차/2차 평가 목록

**기능 목록**:
- 담당 피평가자 목록 조회
- 목록에서 피평가자 순위 조절 (드래그&드롭 또는 순위 직접 입력)
- 강제 분포 기준 충족 여부 실시간 표시
- 일괄 평가 등급 적용
- 평가 진행 상태 표시 (미완료/완료)

**주요 데이터**:
```
KPI_EVAL_RESULT (KPI 평가 결과)
- result_id        : 결과 ID (PK)
- kpi_id           : KPI ID (FK)
- eval_id          : 평가 ID (FK)
- target_emp_id    : 피평가자 사원 ID (FK)
- evaluator_emp_id : 평가자 사원 ID (FK)
- eval_order       : 평가 차수 (1/2)
- rank_order       : 순위
- total_score      : 총점
- final_grade      : 최종 등급
- eval_comment     : 평가 총평
- eval_status      : 평가 상태
- eval_dt          : 평가 완료 일시
```

#### KPI 평가 상세

**기능 목록**:
- 피평가자 KPI 목표/실적 상세 확인
- 항목별 평가자 점수 입력 (자가평가 점수 참고)
- 항목별 코멘트 작성
- 달성률, 가중점수 자동 계산
- 최종 총점 확인 후 제출

**주요 데이터**:
```
KPI_ITEM_SCORE (KPI 항목별 점수)
- score_id         : 점수 ID (PK)
- result_id        : 평가 결과 ID (FK)
- kpi_id           : KPI ID (FK)
- evaluator_score  : 평가자 점수
- weighted_score   : 가중 점수
- item_comment     : 항목별 코멘트
```

---

### 4-5. 다면 평가 (평가 관리자)

#### 다면 평가 관리

**기능 목록**:
- 다면 평가 설정 (평가 마스터에 연결)
- 익명 평가 여부 설정
- 응답 완료 현황 모니터링
- 결과 공개 여부 및 시점 설정

**주요 데이터**:
```
MULTI_EVAL_CONFIG (다면 평가 설정)
- config_id        : 설정 ID (PK)
- eval_id          : 평가 ID (FK)
- anonymous_yn     : 익명 여부
- min_evaluator_cnt: 최소 평가자 수 (미달 시 결과 미공개)
- result_open_yn   : 결과 공개 여부
- result_open_dt   : 결과 공개 일시
```

#### 문항 관리

**기능 목록**:
- 문항 등록/수정/삭제 (주관식/객관식 구분)
- 객관식 답변 보기 설정
- 문항 카테고리 구분 (리더십/협업/전문성 등)
- 문항 가중치 설정
- 문항 순서 정렬

**주요 데이터**:
```
MULTI_QUESTION (다면 평가 문항)
- question_id      : 문항 ID (PK)
- eval_id          : 평가 ID (FK)
- category         : 문항 카테고리
- question_text    : 문항 내용
- question_type    : 문항 유형 (주관식/객관식)
- weight           : 가중치
- sort_order       : 정렬순서

MULTI_QUESTION_OPTION (객관식 보기)
- option_id        : 보기 ID (PK)
- question_id      : 문항 ID (FK)
- option_text      : 보기 내용
- option_score     : 점수
- sort_order       : 정렬순서
```

#### 다면 평가 대상자/평가자 관리

**기능 목록**:
- 피평가자별 평가자 자동 배정 (동일 부서 + 타 부서 기준 설정)
- 평가자 수동 추가/제외
- 본인 평가 포함 여부 설정
- 평가자 배정 현황 조회

**주요 데이터**:
```
MULTI_EVALUATOR (다면 평가자 배정)
- assign_id        : 배정 ID (PK)
- eval_id          : 평가 ID (FK)
- target_emp_id    : 피평가자 사원 ID (FK)
- evaluator_emp_id : 평가자 사원 ID (FK)
- relation_type    : 관계 유형 (상사/동료/부하/자가)
- assign_status    : 배정 상태 (배정/완료/미응답)
```

#### 다면 평가 결과 조회 (관리자)

**기능 목록**:
- 전체 응답 현황 대시보드
- 피평가자별 문항 평균 점수 조회
- 카테고리별 점수 분포 차트
- 주관식 응답 목록 조회
- 결과 Excel 다운로드

---

### 4-6. 다면 평가 (피평가자 / 평가자)

#### 피평가자 (본인 결과 확인)

**기능 목록**:
- 본인 다면 평가 결과 조회 (결과 공개 후)
- 카테고리별 점수 확인
- 주관식 응답 확인 (익명 처리)
- 비교 분석 (부서 평균, 전체 평균)

#### 평가자 (동료 평가 수행)

**기능 목록**:
- 배정된 피평가자 목록 확인
- 각 피평가자별 문항 응답 (객관식 선택 + 주관식 작성)
- 임시 저장 및 최종 제출
- 제출 완료 현황 확인

**주요 데이터**:
```
MULTI_EVAL_RESPONSE (다면 평가 응답)
- response_id      : 응답 ID (PK)
- assign_id        : 배정 ID (FK)
- question_id      : 문항 ID (FK)
- option_id        : 선택 보기 ID (FK, 객관식)
- text_response    : 주관식 응답
- score            : 점수
- submit_yn        : 제출 여부
- submit_dt        : 제출 일시
```

---

## 5. 개발 우선순위 및 단계별 계획

### Phase 1 - 기반 시스템 (4주)
```
Week 1-2: 시스템 기반
  - 프로젝트 환경 설정 (DB, 빌드, 배포 환경)
  - 공통코드 관리
  - 부서/사원/사용자 관리
  - JWT 기반 인증/인가

Week 3-4: 시스템 관리
  - 프로그램(메뉴) 관리
  - 권한 관리 + 권한별 메뉴 관리
  - 로그 관리 (접속/프로그램 사용)
```

### Phase 2 - 평가 기본 설정 (3주)
```
Week 5-6: 평가 기본 설정
  - 평가 마스터 관리
  - 평가 기간 관리
  - 평가 그룹 / 척도 관리

Week 7: 평가 대상자/평가자 관리
  - 대상자 일괄 등록
  - 평가자 매핑
```

### Phase 3 - KPI 평가 (4주)
```
Week 8-9: KPI 피평가자 기능
  - KPI 등록 (목표 설정)
  - KPI 자가 평가
  - KPI 결과 조회

Week 10-11: KPI 평가자 기능
  - KPI 평가 목록 + 순위 조절
  - KPI 평가 상세 (항목별 점수)
  - KPI 관리자 기능 (진행 현황, 등급 조정)
```

### Phase 4 - 다면 평가 (4주)
```
Week 12-13: 다면 평가 기본 설정
  - 문항 관리 (주/객관식)
  - 평가자 배정 관리
  - 다면 평가 설정

Week 14-15: 다면 평가 실행
  - 평가자 응답 화면
  - 피평가자 결과 확인
  - 관리자 결과 조회/통계
```

### Phase 5 - 고도화 및 안정화 (3주)
```
Week 16-17: 대시보드 및 통계
  - 전체 평가 현황 대시보드
  - 부서별/개인별 통계
  - Excel 내보내기

Week 18: QA 및 안정화
  - 통합 테스트
  - 성능 최적화
  - 보안 점검
```

---

## 6. 핵심 비즈니스 규칙

### KPI 평가 규칙
1. KPI 가중치 합계는 반드시 100%여야 함
2. KPI 등록 기간 외에는 목표 수정 불가 (관리자 예외)
3. 1차 평가 완료 후 2차 평가 가능
4. 강제 분포 설정 시 등급별 비율 준수 강제
5. 2차 평가자가 없는 경우 1차 평가가 최종 평가

### 다면 평가 규칙
1. 최소 평가자 수 미달 시 결과 비공개
2. 자가 평가(본인 평가)는 결과에서 제외하거나 별도 처리
3. 익명 설정 시 개별 평가자 식별 불가 (관리자도)
4. 평가 기간 종료 후 응답 수정 불가

### 권한 규칙
1. 시스템관리자: 전체 설정 관리, 모든 데이터 조회
2. 평가관리자: 평가 설정 및 관리, 결과 조회
3. 일반사용자(평가자/피평가자): 본인 관련 데이터만 접근

---

## 7. 기술 스택 권고

| 영역 | 기술 | 비고 |
|------|------|------|
| Frontend | React + TypeScript | SPA |
| UI Library | Ant Design 또는 MUI | 관리 시스템 특화 |
| State | Zustand / React Query | |
| Backend | Spring Boot 3.x (Java 17) | |
| ORM | JPA + QueryDSL | |
| Database | PostgreSQL 15 | |
| Cache | Redis | 세션, 코드 캐시 |
| Auth | Spring Security + JWT | |
| 파일 저장 | MinIO (S3 호환) | 첨부파일 |
| 빌드 | Gradle | |
| 배포 | Docker + Nginx | |

---

## 8. 주요 화면 목록

### 시스템 관리
- `/admin/program` - 프로그램(메뉴) 관리
- `/admin/role` - 권한 관리
- `/admin/role-menu` - 권한별 메뉴 설정
- `/admin/code` - 공통코드 관리

### 사용자 관리
- `/admin/dept` - 부서 관리
- `/admin/employee` - 사원 관리
- `/admin/user` - 사용자 관리

### 로그 관리
- `/log/access` - 접속 로그
- `/log/program` - 프로그램 사용 로그

### 평가 관리자
- `/eval/master` - 평가 마스터 관리
- `/eval/period` - 평가 기간 관리
- `/eval/group` - 평가 그룹/척도 관리
- `/eval/target` - 평가 대상자/평가자 관리
- `/eval/kpi/manage` - KPI 진행 현황 관리
- `/eval/multi/manage` - 다면 평가 관리
- `/eval/multi/question` - 다면 문항 관리
- `/eval/multi/result` - 다면 평가 결과 조회

### 평가 참여자
- `/my/kpi/register` - KPI 목표 등록 (피평가자)
- `/my/kpi/eval` - KPI 자가 평가 (피평가자)
- `/my/kpi/result` - KPI 결과 확인 (피평가자)
- `/eval/kpi/list` - KPI 평가 대상자 목록 (평가자)
- `/eval/kpi/detail/:id` - KPI 평가 상세 (평가자)
- `/my/multi/eval` - 다면 평가 응답 (평가자)
- `/my/multi/result` - 다면 평가 결과 (피평가자)

---

*작성일: 2026-04-15*
