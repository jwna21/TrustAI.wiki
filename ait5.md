좋습니다. 아래는 Federal Aviation Administration (FAA)의 **“Roadmap for Artificial Intelligence Safety Assurance”** ([연방 항공국](https://www.faa.gov/media/82891?utm_source=chatgpt.com))를 바탕으로, **항공 AI 시스템**에 대해 실제 적용 가능한 **보증(assurance) 절차 설계 틀**을 제안한 것입니다. 교수님 연구 혹은 설계 강의에 맞춤해서 조정하셔도 좋을 겁니다.

---

## **항공 AI 보증 절차 설계 틀**

대상 : 항공기 제어·운항·지원 시스템 내 AI/ML 모듈  
 목적 : AI가 항공 운항 시스템 중 안전에 직결될 때, 설계부터 운용까지 신뢰성·안전성 확보  
 참고 : FAA가 “점진적 도입”, “기존 항공 안전 프레임워크 활용”을 강조하고 있음. ([Globalair.com](https://www.globalair.com/articles/faa-issues-roadmap-for-ai-in-aviation?id=7829&utm_source=chatgpt.com))

### **1. 맥락 설정 (Context of Use)**

* AI 모듈이 사용될 항공 시스템·기능 정의 (예 : 착륙 보조, 지상 택싱 지원, 드론 탐지)

* 해당 기능의 위험 (severity) 및 운영 범위 정의 (승객 수송 vs. 실험비행 등)

* AI 모듈이 대체·보조하는 기존 기능과의 비교 (사람 조종사 vs. 자동지원 vs. 완전 자율)

* FAA는 “Learned AI”(배포 후 고정)와 “Learning AI” (운용 중 적응) 구분을 강조함. ([militaryaerospace.com](https://www.militaryaerospace.com/commercial-aerospace/article/55133130/faa-lays-out-roadmap-for-ai-safety-in-aircraft?utm_source=chatgpt.com))

  * 따라서: 만약 AI가 운용 중 학습·변경 가능하다면 추가적인 보증 활동이 필요.

### **2. 위험 식별 및 분석 (Risk/Hazard Identification)**

* AI 모듈 작동 실패 혹은 오작동 시 예상 가능한 위험 시나리오 도출

  * 예 : 센서 장애 → 인식 오류 → 오작동 명령 발생 → 택싱 충돌

* 입력 변화(센서 노이즈, 환경 변화) 또는 분포 drift 가능성 고려

* “AI 내부 상태 변화(학습 등)”로 인한 동작 변화 가능성 식별

* 항공 시스템 통합 시 AI‑기존 시스템 간 상호작용으로 발생 가능한 위험 분석

  * FAA 문서에서 “통합(interaction) / 시스템 통합 리스크” 우려사항으로 명시됨. ([militaryaerospace.com](https://www.militaryaerospace.com/commercial-aerospace/article/55133130/faa-lays-out-roadmap-for-ai-safety-in-aircraft?utm_source=chatgpt.com))

* 각 위험에 대해 **심각도(severity)** 및 **발생 가능성(probability)** 등 계층화

  * 항공 분야에서는 치명적 사고 가능성인 경우 “극히 희박 (Extremely Improbable)” 수준을 요구. ([위키백과](https://en.wikipedia.org/wiki/AC_25.1309-1?utm_source=chatgpt.com))

* 위험 완화 (mitigation) 및 잔여 위험(residual risk) 정의

### **3. 설계 보증 단계 (Design‑Time Assurance)**

* 데이터 보증 (Data Assurance)

  * 훈련/검증 데이터의 대표성, 품질(drift 가능성, 이상치 포함) 검토

  * 데이터 적합성 평가 및 문서화

* 모델 개발/검증

  * 모델 구조·알고리즘 명세, 학습 방식(고정 vs 적응) 명시

  * 성능 검증: 다양한 시나리오(정상/이상/극한) 테스트

  * 설명 가능성(interpretable) 및 추적 가능성(traceability) 확보

* 소프트웨어/하드웨어 통합

  * 기존 항공 인증 기준 (e.g., DO‑178C/DO‑254) 와의 정합성 검토 ([RTCA](https://www.rtca.org/news/webinar-taps-faa-chief-scientist-for-perspective-on-assuring-safety-of-ai-ml-in-aviation-software/?utm_source=chatgpt.com))

  * 변경관리(change control), 구성 관리(configuration management) 프로세스 수립

* 검증/검사(verif/val)

  * 테스트 커버리지, 경계값 테스트, 실패 모드 시험(fault‑injection)

  * 적응형 학습 모델의 경우 운용 중 성능 저하 가능성 대비 모니터링 계획 포함

* 설계 인수(acceptance) 기준 및 문서화

  * 요구사항 대비 충족 여부, 검증 결과 기록, 보증 케이스(assurance case) 작성

### **4. 운용 보증 단계 (Operation‑Time Assurance)**

* 초기 배포 및 운용 모니터링

  * 낮은 위험(예 : 실험비행/보조 기능)부터 점진적 적용(Faa 권고) ([Globalair.com](https://www.globalair.com/articles/faa-issues-roadmap-for-ai-in-aviation?id=7829&utm_source=chatgpt.com))

  * 성능 모니터링: 입력 분포 변화, 모델 출력 변화, 오류 빈도 등

* 인시던트 및 이상 탐지

  * 로그/감사(audit) 기능: 입력·출력·모델 상태 변화 기록

  * 이상 동작 시 알림 및 리커버리(recovery) 계획

* 변경/학습 관리

  * 학습 모델이나 적응 모델의 경우 재검증(offline or online) 계획 수립

  * 배포 후 변경시 안전 재검증 및 인가 절차 설정

* 지속적 개선 및 재보증

  * 운용 데이터 기반 피드백 루프(feedback loop) 설계

  * 잔여 위험 분석 및 보완 조치

* 비상 모드/fail‑safe 대책

  * AI가 오작동 시 인간 개입 또는 자동적 안전 상태 전환 기능 포함

  * 예 : 비행 중 AI 명령 오류 시 조종사 수동 전환 가능성 확보

### **5. 감시 및 감사 (Assurance Oversight)**

* 책임자 지정 (시스템 개발자, 인증 엔지니어, 운영자)

* 보증 케이스(assurance case) 문서화 및 외부 검토 가능성 확보

  * 연구문헌에서는 윤리/신뢰성 보증을 위한 패턴 제안됨 (예 : “PRAISE” 윤리 보증 주장 패턴) ([arXiv](https://arxiv.org/abs/2203.15370?utm_source=chatgpt.com))

* 독립 감사(independent audit) 및 검토위원회 구성

* 규제기관·표준기구 참여 및 인증 준비

  * FAA 로드맵은 “산업 합의 표준(consensus standards) 활용”을 강조함 ([Globalair.com](https://www.globalair.com/articles/faa-issues-roadmap-for-ai-in-aviation?id=7829&utm_source=chatgpt.com))

* 문서화 및 증거(evidence) 확보

  * 설계 시·검증 시·운용 시 생성된 로그, 테스트 결과, 변경 이력 등이 완비되어야 함

* 보고 및 자료 제출

  * 인증 기관, 규제 기관 또는 내부 위험 위원회에 대한 정기 보고 체계

  * 변경된 위험 환경/모델 업데이트 시 보고 절차 설정

### **6. 종료 및 폐기 (Decommissioning)**

* 시스템 수명이 다하거나 기술이 구식이 되었을 때, AI 모듈 폐기·교체 계획 마련

* 데이터/모델의 저장·접근 통제 종료 절차

* 보증 피해(예 : 모델 성능 하락) 이후 교체/리트로핏(retrofit) 계획

* 보증 케이스 종료 문서화

---

## **적용 예시 (Case Study)**

예 : 항공기 지상 택싱 지원 AI  
 1. 맥락 정의 : 지상 택싱 중 장애물 탐지 및 회피를 지원하는 AI 시스템. 승객 여객기 택싱 중 착륙 후 게이트 이동 상황.  
 2. 위험 식별 : 센서 장애로 장애물 미인식 → 충돌 가능성. 낮은 조명 조건에서 인식 오류. 입력 데이터 분포 택시웨이마다 상이.  
 3. 설계 보증 : 다양한 조명·날씨 조건 데이터 확보. 모델은 고정형(learned) 방식. 택시웨이 지형·차선·장애물 데이터 다수 확보. 테스트 시 충돌 회피 실패 시나리오 포함. 로그 출력: 인식 confidence, 회피 경로 제안 기록.  
 4. 운용 보증 : 초기에는 실험비행으로 적용. 택시웨이 저속 상태에서 AI 안내만 제공, 조종사 수동 제어 유지. 입력 분포 모니터링, 장애물 인식 실패 횟수 기록.  
 5. 감사 : 보증 케이스 문서화, 독립 안전 심사위원회 검토. 로그 감사 및 이상 탐지 결과 보고.  
 6. 종료 : 시스템이 5년 이상 운용되어 노후화되면 교체 계획 수립, 데이터 및 모델 폐기·리트로핏 절차 마련.

---

필요하시면 위 틀을 \*\*교수님 담당 교과목(예 : 임베디드시스템/항공소프트웨어안전설계)\*\*에 맞춰서 슬라이드용 템플릿이나 PDF 형식으로 정리해 드릴 수 있어요. 그렇게 할까요?

# **Trustworthy AI Assurance for Aerospace Systems**

## **Overview**

This document outlines a structured AI assurance framework for aviation systems, based on FAA's "Roadmap for AI Safety Assurance" and integrated with attributes of Trustworthy AI from NIST AI RMF 1.0, ISO/IEC TR 24028:2020, and SAE AIR-6988. Each assurance phase is designed to align with specific trustworthiness attributes and includes practical examples to illustrate their implementation.

---

## **1. Context of Use Definition**

### **Activities:**

* Define the target aerospace function where AI is used (e.g., taxiway object detection AI).

* Clarify whether the AI is "learned" (frozen at deployment) or "learning" (adaptively updating during operation).

* Define scope, criticality, and risk category.

### **Trustworthy AI Attributes Addressed:**

* **Valid & Reliable**: System must operate as expected in all defined scenarios.

* **Safe**: Must prevent hazard in safety-critical contexts.

### **Example:**

A taxiway-assist AI system supports pilots during ground maneuvering. It uses fixed ML models trained on thousands of taxiway scenarios under varied lighting conditions. The AI is categorized as "Learned AI" (no post-deployment learning).

✅ *Valid & Reliable*: Performance is verified against representative scenarios.  
 ✅ *Safe*: Fail-safe override returns control to the human pilot upon uncertain input.

---

## **2. Risk Identification and Analysis**

### **Activities:**

* Identify failure modes, input anomalies (e.g., sensor noise, occlusion).

* Evaluate hazards due to integration (e.g., conflicting behavior with FMS).

* Categorize hazards by severity and likelihood.

### **Trustworthy AI Attributes Addressed:**

* **Safe**, **Secure & Resilient**, **Accountable**

### **Example:**

During a foggy taxiway scenario, the object detector AI may misclassify reflective puddles as obstacles. If the aircraft unexpectedly halts, it could delay traffic or cause rear-end collisions.

✅ *Secure & Resilient*: Sensor fusion mitigates single sensor failures.  
 ✅ *Accountable*: Logs the classification results and confidence scores for audit.

---

## **3. Design-Time Assurance**

### **Activities:**

* Train and validate the model using certified data.

* Conduct adversarial testing, edge-case simulation.

* Ensure alignment with DO-178C/DO-254 for embedded systems.

### **Trustworthy AI Attributes Addressed:**

* **Valid & Reliable**, **Explainable**, **Accountable**, **Fair**, **Privacy-Enhanced**

### **Example:**

The AI classifier is tested with both clear and adversarial inputs (e.g., puddles with leaf overlays). Developers use SHAP to identify which pixel regions influence the output.

✅ *Explainable*: SHAP analysis reveals over-reliance on shadow edges.  
 ✅ *Fair*: Performance parity verified between day/night taxi scenarios.  
 ✅ *Privacy-Enhanced*: Only anonymized video frames are used for training.

---

## **4. Operation-Time Assurance**

### **Activities:**

* Deploy with performance monitoring hooks.

* Monitor input drift, output distributions.

* Include human override/fallback.

* Enforce revalidation for adaptive models.

### **Trustworthy AI Attributes Addressed:**

* **Secure & Resilient**, **Valid & Reliable**, **Accountable**, **Safe**

### **Example:**

In a deployed system, telemetry shows higher false positive rates on rainy nights. The system notifies the operator and logs the incident.

✅ *Resilient*: System maintains critical function with degraded output.  
 ✅ *Accountable*: Logs available for failure investigation.

---

## **5. Assurance Oversight and Governance**

### **Activities:**

* Assign responsible roles (developer, auditor, certifier).

* Maintain traceable records of training data, model versions, and test results.

* Use independent audits and red-teaming.

### **Trustworthy AI Attributes Addressed:**

* **Transparent**, **Accountable**, **Valid & Reliable**

### **Example:**

Before certification, a third-party auditor reviews the assurance case package including logs, test coverage, and adversarial robustness results.

✅ *Transparent*: Full model lineage and test results disclosed.  
 ✅ *Accountable*: Safety arguments mapped to evidence in audit package.

---

## **6. Decommissioning**

### **Activities:**

* Plan model retirement and transition.

* Securely archive logs and training data.

* Revoke operational access.

### **Trustworthy AI Attributes Addressed:**

* **Accountable**, **Privacy-Enhanced**

### **Example:**

After 5 years, the taxiway AI system is replaced. Logs are archived, personal video frames deleted, and the model binary is cryptographically retired.

✅ *Accountable*: Lifecycle audit trail is complete.  
 ✅ *Privacy-Enhanced*: All PII scrubbed from historical data.

---

## **Summary Table: Attribute Satisfaction Map**

| Attribute          | Activities Addressing It                                |
| ------------------ | ------------------------------------------------------- |
| Valid & Reliable   | Context analysis, data validation, in-field monitoring  |
| Safe               | Hazard ID, fail-safe design, override logic             |
| Secure & Resilient | Sensor redundancy, drift detection, fallback routines   |
| Explainable        | Model inspection, SHAP/GradCAM visualizations           |
| Accountable        | Logs, version control, assurance cases                  |
| Transparent        | Documentation, third-party audit, open test results     |
| Privacy-Enhanced   | Anonymized training, PII removal, access control        |
| Fair               | Bias testing, demographic parity across input scenarios |

---

Would you like a DOCX, PDF, or slide version of this draft?

# **항공 시스템을 위한 Trustworthy AI 보증 절차**

## **개요**

이 문서는 FAA의 "AI 안전 보증 로드맵"을 기반으로, NIST AI RMF 1.0, ISO/IEC TR 24028:2020, SAE AIR-6988의 Trustworthy AI 속성을 통합하여 항공 시스템 내 AI 보증 절차를 구조화한 것입니다. 각 단계는 특정 신뢰성 속성과 정렬되며, 구현 사례를 통해 이를 설명합니다.

---

## **1. 사용 맥락 정의 (Context of Use Definition)**

### **수행 활동:**

* AI가 적용되는 항공 기능 정의 (예: 활주로 장애물 인식 AI)

* AI 유형 정의: "고정형(Learned)" 또는 "적응형(Learning)"

* 운용 범위, 위험 수준, 중요도 명확화

### **관련 Trustworthy AI 속성 (설명 포함):**

* **유효성과 신뢰성 (Valid & Reliable)**: 정의된 사용 조건 하에서 AI가 일관되고 예측 가능하게 작동해야 함

* **안전성 (Safe)**: 생명이나 재산에 위협을 주지 않는 방식으로 AI가 동작해야 함

### **예시:**

지상 활주 보조 AI는 조종사의 지상 이동을 지원함. 다양한 조명 조건에서 훈련된 고정형 ML 모델을 사용하며, 운용 중 학습은 없음.

✅ *유효성과 신뢰성*: 대표 시나리오에 대한 성능 검증 완료  
 ✅ *안전성*: 입력 불확실 시 조종사 수동 전환 기능 제공

---

## **2. 위험 식별 및 분석**

### **수행 활동:**

* 고장 모드, 입력 이상(센서 노이즈, 가림 등) 식별

* 통합으로 인한 위험(예: FMS와의 충돌 동작) 분석

* 위험 심각도 및 발생 가능성 등급화

### **관련 속성 (설명 포함):**

* **안전성**: 위험을 식별하고 사고를 방지하기 위한 설계 포함

* **보안성 및 복원력(Secure & Resilient)**: 외부 공격 또는 내부 오류에도 시스템이 지속적으로 안정적으로 동작해야 함

* **책임성(Accountable)**: AI 시스템의 모든 동작과 결과가 추적 가능해야 하며 책임 주체가 명확해야 함

### **예시:**

안개 낀 활주로에서 반사된 물웅덩이를 장애물로 오인할 가능성 있음 → 기체 급정지로 교통 지연 발생 가능

✅ *보안성 및 복원력*: 센서 융합으로 단일 센서 고장 완화  
 ✅ *책임성*: 분류 결과 및 신뢰도 로그 기록 → 감사 가능

---

## **3. 설계 단계 보증 (Design-Time Assurance)**

### **수행 활동:**

* 인증된 데이터로 모델 학습 및 검증

* 적대적 입력 및 극단 시나리오 테스트

* DO-178C/DO-254 등 항공 SW 인증 기준과 정렬

### **관련 속성 (설명 포함):**

* **유효성과 신뢰성**

* **설명가능성(Explainable)**: AI의 판단 근거가 사람이 이해할 수 있는 방식으로 제공되어야 함

* **책임성**

* **공정성(Fair)**: AI가 편향되지 않고 다양한 사용자나 상황에 대해 일관되게 작동해야 함

* **프라이버시 강화(Privacy-Enhanced)**: 개인 정보를 보호하며 불필요한 데이터 수집을 최소화해야 함

### **예시:**

물웅덩이에 나뭇잎이 덮인 입력 등을 포함하여 테스트 수행. SHAP 분석을 통해 예측에 영향을 주는 픽셀 영역 분석.

✅ *설명가능성*: SHAP 결과에서 그림자 경계에 과도한 의존 확인  
 ✅ *공정성*: 주야간 활주 시나리오 간 성능 균형 확인  
 ✅ *프라이버시*: 훈련에 익명화된 영상만 사용함

---

## **4. 운용 단계 보증 (Operation-Time Assurance)**

### **수행 활동:**

* 성능 모니터링 기능 내장 배포

* 입력 분포 변화, 출력 분포 모니터링

* 수동 전환/비상 모드 제공

* 적응형 모델은 재검증 체계 필수

### **관련 속성 (설명 포함):**

* **보안성 및 복원력**

* **유효성과 신뢰성**

* **책임성**

* **안전성**

### **예시:**

운용 중 비 오는 야간에 오탐율 증가 확인. 시스템은 운영자에 경고하고 로그 저장.

✅ *복원력*: 성능 저하 시에도 핵심 기능 유지  
 ✅ *책임성*: 사고 분석용 로그 확보

---

## **5. 보증 감시 및 거버넌스**

### **수행 활동:**

* 책임자(개발자, 감리자, 인증자) 지정

* 데이터/모델 버전/검증 결과 이력 관리

* 독립 감사, 레드팀 운영

### **관련 속성 (설명 포함):**

* **투명성(Transparent)**: AI 시스템 개발 및 운용 과정이 외부에서 이해 가능하고 검토 가능해야 함

* **책임성**

* **유효성과 신뢰성**

### **예시:**

인증 전 제3자 감사자가 보증 케이스, 로그, 테스트 커버리지, 적대성 내성 결과 검토

✅ *투명성*: 전체 모델 계보 및 결과 공개  
 ✅ *책임성*: 보증 주장과 근거가 문서화되어 연결됨

---

## **6. 시스템 종료 및 폐기**

### **수행 활동:**

* AI 시스템 종료 및 교체 계획 수립

* 로그, 훈련 데이터 보관 및 암호화 처리

* 운용 접근권 폐기

### **관련 속성 (설명 포함):**

* **책임성**

* **프라이버시 강화**

### **예시:**

5년 후 시스템 교체 시 로그 보관, 개인 영상 삭제, 모델 바이너리 폐기 처리

✅ *책임성*: 생애 주기 전체 감사 이력 확보  
 ✅ *프라이버시*: 개인정보 전부 제거됨

---

## **속성 충족 요약표**

| Trustworthy AI 속성 | 설명                             | 대응 활동 예시                       |
| ----------------- | ------------------------------ | ------------------------------ |
| 유효성과 신뢰성          | AI가 일관되게 동작하며 예측 가능한 결과를 도출함   | 사용 맥락 정의, 데이터 검증, 운용 중 성능 모니터링 |
| 안전성               | AI가 위험을 유발하지 않고 인명/재산을 보호함     | 위험 식별, fail-safe 설계, 수동 전환     |
| 보안성 및 복원력         | 공격이나 오류에도 지속 가능한 작동이 가능함       | 센서 중복, 입력 drift 감지, 대체 모드      |
| 설명가능성             | 결과의 이유가 인간에게 설명 가능함            | 모델 시각화, SHAP/GradCAM 분석        |
| 책임성               | 결정 및 결과에 대한 책임 주체가 명확하며 추적 가능함 | 로그 기록, 버전 관리, 보증 문서            |
| 투명성               | 개발/운용 과정이 외부에 명확하게 공개됨         | 문서화, 제3자 감사, 결과 공개             |
| 프라이버시 강화          | 개인정보를 보호하고 불필요한 수집을 최소화함       | 익명화 데이터, 개인정보 제거, 접근 제어        |
| 공정성               | 특정 집단에 편향되지 않고 균형 잡힌 처리를 보장함   | 편향 테스트, 입력 시나리오별 성능 균형         |

---

PDF 또는 슬라이드로도 제공해 드릴까요?

