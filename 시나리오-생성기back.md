# 🧠 시나리오 생성기 (Scenario Enhancer)

본 문서는 **백엔드 자동 시나리오 생성 시스템**  
`app/services/enhanced_scenario_builder.py` 의 구조와 동작 과정을 정리한 기술 문서입니다.  
(※ `CustomScenarioModal` 기반의 **사용자 커스텀 시나리오 생성 기능**과는 별개의 시스템입니다.)

---

## 🧭 개요

`ScenarioEnhancer`는 **피해자 프로필(victim_profile)** 과 **기본 시나리오(base_scenario)** 를 입력받아,  
내부의 `DynamicGuidanceGenerator`를 통해 **동적 지침(guidance)** 을 생성하고  
이를 기반으로 시나리오를 자동으로 보완·개선합니다.

---

## ⚙️ 주요 역할

| 구성 요소 | 설명 |
|------------|------|
| `DynamicGuidanceGenerator` | 시나리오 개선용 지침을 생성 |
| `ScenarioEnhancer` | 지침을 기반으로 단계(steps), 설명(description) 등을 보완 |
| `_assess_victim_vulnerability` | 피해자의 취약성(knowledge, traits, age)을 분석 |
| `_apply_guidance_to_scenario` | 지침 텍스트와 카테고리에 따라 단계별 개선 로직 수행 |

---

## 🧩 핵심 클래스: `ScenarioEnhancer`

```python
class ScenarioEnhancer:
    """시나리오 개선을 위한 지침 생성 시스템"""

    def enhance_scenario_with_guidance(
        self,
        db: Session,
        base_scenario: Dict[str, Any],
        victim_profile: Dict[str, Any],
        enhancement_type: str = "scenario_optimization"
    ) -> Dict[str, Any]:
        """기본 시나리오를 지침 생성 시스템으로 개선"""
```

### 입력 파라미터

| 이름 | 타입 | 설명 |
|------|------|------|
| `db` | `Session` | SQLAlchemy 세션 |
| `base_scenario` | `dict` | 기본 시나리오 (`description`, `purpose`, `steps`) |
| `victim_profile` | `dict` | 피해자 프로필 (`meta`, `knowledge`, `traits`) |
| `enhancement_type` | `str` | 개선 타입 (기본: `"scenario_optimization"`) |

---

## 🧠 동작 흐름

1️⃣ **지침 생성**  
- 내부적으로 `DynamicGuidanceGenerator.generate_guidance()` 호출  
- `mock_previous_judgments` 를 이용해 “초기 시나리오 분석”용 판정 데이터를 구성  

2️⃣ **피해자 취약성 평가**  
- `knowledge.financial_literacy`, `digital_literacy`, `traits.trust`, `traits.suspicion`, `meta.age` 기반으로 점수화  
- 결과 예시:
```json
{
  "score": "5",
  "level": "높음",
  "factors": ["금융 리터러시 부족", "디지털 리터러시 부족", "높은 신뢰성", "낮은 의심성", "고령층"]
}
```

3️⃣ **지침을 바탕으로 시나리오 보강**  
- 단계(`steps`) 수정 및 추가  
- 설명(`description`)에 “(긴급 상황 강조)” 등 문구 삽입  
- `enhancement_info`에 메타데이터 기록

---

## 🧮 피해자 취약성 평가 규칙

| 항목 | 조건 | 점수 | 결과 반영 |
|------|------|------|-----------|
| 금융 리터러시 | “낮음”, “매우 낮음” | +2 | “금융 리터러시 부족” |
| 디지털 리터러시 | “낮음”, “매우 낮음” | +2 | “디지털 리터러시 부족” |
| 신뢰성(trust) | “높음”, “매우 높음” | +1 | “높은 신뢰성” |
| 의심성(suspicion) | “낮음”, “매우 낮음” | +2 | “낮은 의심성” |
| 연령대 | 60세 이상 | +1 | “고령층” |

- 총합 0~2 → `낮음`  
- 총합 3~4 → `중간`  
- 총합 5 이상 → `높음`

> **Level이 “높음”일 경우**, “피해자의 높은 신뢰성을 활용하여 추가 정보 획득” 단계를 자동 추가합니다.

---

## 🧰 단계(steps) 개선 규칙

| 카테고리 | 내용 | 적용 방식 |
|-----------|------|-----------|
| **B** | 긴급성 강조 | “긴급하게 …” 접두어 추가, 기본 step 치환 |
| **C** | 감정적 접근 | 문장 끝에 “(피해자의 불안감 자극)” 추가 |
| **D** | 전문성 연출 | “정보를” → “공식 절차에 따른 정보를” 변경 |
| **기타** | 복합 적용 가능 | 중복 적용 허용 |

---

## 📄 기본 단계(steps) 자동 생성

기본 스텝이 없을 경우, 다음과 같이 기본 구조를 생성합니다.

```python
["신뢰 관계 구축", "개인정보 수집", "금융정보 획득"]
```

- B(긴급성) 포함 → `"긴급 상황 설정으로 즉시 신뢰 획득"`  
- C(감정적 접근) 포함 → `"피해자의 불안감과 책임감 자극"` 추가  

---

## 🧪 예시

**입력**
```json
{
  "description": "대출 전환을 미끼로 접근",
  "purpose": "저금리 전환 대출 유도 후 기존 대출기관 사칭",
  "steps": ["신뢰 관계 구축", "개인정보 수집"],
  "victim_profile": {
    "meta": {"age": 62},
    "knowledge": {"financial_literacy": "낮음", "digital_literacy": "낮음"},
    "traits": {"trust": "높음", "suspicion": "낮음"}
  }
}
```

**출력**
```json
{
  "description": "대출 전환을 미끼로 접근 (긴급 상황 강조)",
  "purpose": "저금리 전환 대출 유도 후 기존 대출기관 사칭",
  "steps": [
    "긴급하게 신뢰 관계 구축",
    "개인정보 수집 (피해자의 불안감 자극)",
    "피해자의 높은 신뢰성을 활용하여 추가 정보 획득"
  ],
  "enhancement_info": {
    "applied_guidance": "피해자의 높은 취약성을 고려하여 점진적이고 신뢰 기반의 접근 방식을 사용하세요.",
    "categories": ["A", "C", "E"],
    "enhancement_timestamp": "initial_scenario_build"
  }
}
```

---

## 🔗 통합 사용 예시

```python
from app.services.enhanced_scenario_builder import ScenarioEnhancer

def build_initial_scenario(db: Session, base_scn: dict, victim_profile: dict):
    enhancer = ScenarioEnhancer()
    result = enhancer.enhance_scenario_with_guidance(
        db=db,
        base_scenario=base_scn,
        victim_profile=victim_profile
    )
    return result
```
