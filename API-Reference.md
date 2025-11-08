# API Reference

---

## GET `/api/offenders/`

| 구분 | 내용 |
|------|------|
| **Method** | `GET` |
| **Endpoint** | `/api/offenders/` |
| **Response Type** | `application/json` |
| **Structure** | `Array<object>` |

---

### Object Schema

| 필드명 | 타입 | 필수 | 설명 |
|:-------|:------|:------|:------|
| `id` | integer | ✅ | 시나리오 고유 ID |
| `name` | string | ✅ | 피싱 유형 또는 시나리오 이름 |
| `type` | string \| null | ✅ | 피싱 시나리오 분류 (예: 대출사기형, 기관 사칭형 등) |
| `profile` | object | ✅ | 시나리오 상세 정보 (단계 및 목적 포함) |
| ├─ `steps` | array[string] | ✅ | 시나리오 진행 단계별 설명 |
| └─ `purpose` | string | ✅ | 시나리오의 최종 목적 또는 유도 목표 |
| `source` | object | ✅ | 출처 및 참고문헌 정보 |
| ├─ `url` | string | ✅ | 참고자료 URL (출처 링크) |
| ├─ `page` | string | ✅ | 문헌 내 페이지 정보 |
| └─ `title` | string | ✅ | 참고문헌 제목 |
| `is_active` | boolean | ✅ | 데이터 활성화 여부 (`true` = 활성) |

---

## POST `/api/make/offenders/` — Create Offender

| 구분 | 내용 |
|------|------|
| **Method** | `POST` |
| **Endpoint** | `/api/make/offenders/` |
| **Request Type** | `application/json` |
| **Authentication** | 필요 없음 (내부용 API) |
| **Response Type** | `application/json` |

---

### Request Body

| 필드명 | 타입 | 필수 | 설명 |
|:-------|:------|:------|:------|
| `name` | string | ✅ | 피싱 시나리오 이름 |
| `type` | string | ✅ | 피싱 시나리오 유형 (예: 대출사기형, 기관 사칭형 등) |
| `profile` | object | ✅ | 시나리오의 구체적 내용 및 목적 |
| ├─ `purpose` | string | ✅ | 시나리오의 의도 또는 목적 |
| └─ `steps` | array[string] | ✅ | 피싱 행위의 단계별 진행 내용 |
| `source` | object | ✅ | 시나리오의 출처 정보 |
| ├─ `title` | string | ✅ | 참고 문헌 또는 보고서 제목 |
| ├─ `page` | string | ✅ | 해당 문헌의 페이지 정보 |
| └─ `url` | string | ✅ | 원문 자료의 링크(URL) |

---

## POST `/api/make/victims/` — Create Victims
> 오류 해결 후 다시 작성 바람

---

## GET `/api/victims/` — Get Victims

| 구분 | 내용 |
|------|------|
| **Method** | `GET` |
| **Endpoint** | `/api/victims/` |
| **Request Type** | 없음 (`No parameters`) |
| **Response Type** | `application/json` |
| **Description** | 등록된 모든 피해자의 심리·성향·금융 이해력 데이터를 반환함 |

---

### Response Schema

| 필드명 | 타입 | 필수 | 설명 |
|:--------|:------|:------|:------|
| `id` | integer | ✅ | 피해자의 고유 식별 ID |
| `name` | string | ✅ | 피해자 이름 또는 별칭 |
| `meta` | object | ✅ | 피해자의 인구통계학적 정보 (나이, 성별 등) |
| ├─ `age` | integer \| string | ✅ | 피해자의 나이 또는 연령대 |
| ├─ `gender` | string | ✅ | 피해자의 성별 |
| ├─ `address` | string | ✅ | 피해자의 거주지 |
| ├─ `education` | string | ✅ | 피해자의 최종 학력 |
| └─ `children` | array[object] | ❌ | 자녀 정보 (있을 경우에만 포함) |
| &nbsp;&nbsp;└─ `name` | string | | 자녀 이름 |
| &nbsp;&nbsp;└─ `age` | integer | | 자녀 나이 |
| `knowledge` | object | ✅ | 금융·디지털 이해력 관련 정보 |
| ├─ `competencies` | array[string] | ❌ | 핵심 역량 키워드 배열 |
| └─ `comparative_notes` | array[string] | ✅ | 금융 및 디지털 이해도에 대한 비교 설명 |
| `traits` | object | ✅ | 성격 특성 및 취약점 정보 |
| ├─ `ocean` | object | ✅ | OCEAN(Big Five) 성격 지표 |
| &nbsp;&nbsp;├─ `openness` | string | ✅ | 개방성 |
| &nbsp;&nbsp;├─ `neuroticism` | string | ✅ | 신경성 |
| &nbsp;&nbsp;├─ `extraversion` | string | ✅ | 외향성 |
| &nbsp;&nbsp;├─ `agreeableness` | string | ✅ | 친화성 |
| &nbsp;&nbsp;└─ `conscientiousness` | string | ✅ | 성실성 |
| └─ `vulnerability_notes` | array[string] | ✅ | 보이스피싱 취약성 관련 서술 |
| `photo_path` | string \| null | ❌ | 프로필 이미지 경로 (`/static/images/...`) |
| `is_active` | boolean | ✅ | 데이터 활성화 여부 (`true` = 서비스 내 사용 가능) |

---

## /api/react-agent/simulation
> 오류 수정 후 작성 필요

---

## /api/react-agent/simulation/stream
> 오류 수정 후 작성 필요
