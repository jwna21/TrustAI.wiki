# EASA와 FAA의 AI 인증 지침 및 파일럿 프로젝트 분석

## EASA (European Union Aviation Safety Agency) AI 인증 프로그램

### 1. EASA AI Roadmap 및 Trustworthiness Framework

EASA는 2020년 2월 **AI Roadmap 1.0**을 발표하고, 2023년 5월에 **AI Roadmap 2.0**으로 업데이트했습니다. EASA의 접근방식은 **인간 중심적(human-centric)** AI와 **신뢰성(trustworthiness)** 개념에 기반합니다.[^1] [^2]

#### EU Trustworthy AI 7 Requirements와의 연계

EASA AI Trustworthiness Framework는 EU 집행위원회의 Ethical Guidelines for Trustworthy AI의 7가지 요구사항을 항공 분야에 적용합니다:[^3][^4]

1. **Human Agency and Oversight** (인간 주체성 및 감독). 
2. **Technical Robustness and Safety** (기술적 견고성 및 안전성). 
3. **Privacy and Data Governance** (프라이버시 및 데이터 거버넌스). 
4. **Transparency** (투명성). 
5. **Diversity, Non-discrimination and Fairness** (다양성, 비차별 및 공정성). 
6. **Societal and Environmental Well-being** (사회적 및 환경적 웰빙). 
7. **Accountability** (책임성). 

** (H–T–P–T–D–S–A = How To Protect The Digital Society Altogether) **.   
[EU TAI 7요구사항 분석표](eutai7req). 

#### EASA AI Trustworthiness 4대 Building Blocks

EASA는 신뢰성 있는 AI를 위한 4가지 핵심 구성요소를 정의했습니다:[^5][^6]

1. **AI Trustworthiness Analysis** (AI 신뢰성 분석)
	- AI 애플리케이션 특성화
	- 안전성 평가
	- 보안성 평가
	- 윤리 기반 평가
2. **AI Safety Risk Mitigation** (AI 안전 위험 완화)
3. **AI Assurance** (AI 보증)
	- Learning Assurance (학습 보증) - W-shaped process 기반
4. **Human Factors for AI** (AI를 위한 인적 요소)

### 2. EASA AI 레벨 분류

EASA는 인간 감독 수준에 따라 AI 애플리케이션을 3개 레벨로 분류합니다:[^7][^8][^9]

- **Level 1**: Human Assistance and Augmentation (인간 지원 및 증강)
	- 1A: 일상적 작업 지원
	- 1B: 향상된 인간 지원
- **Level 2**: Human-AI Teaming (인간-AI 협력)
	- 인간이 기능을 수행하고 기계가 모니터링
	- 또는 기계가 결정/행동을 자동 실행하지만 인간이 전체 책임 유지
	- 2A, 2B 하위 분류
- **Level 3**: Full Autonomy (완전 자율)
	- 기계가 인간 개입 없이 기능 수행


### 3. EASA 주요 파일럿 프로젝트 및 이니셔티브

#### 3.1 MLEAP (Machine Learning Application Approval) Project

**기간**: 2022년 5월 - 2024년 5월 (2년)[^10][^11][^12]

**펀딩**: Horizon Europe 프로그램에서 €1,475,400 지원[^13]

**컨소시엄**:

- **Airbus Protect** (프로젝트 리더, 이전 APSYS)
- **LNE** (Laboratoire National de Métrologie et d'Essais)
- **Numalis** (프랑스 AI 신뢰성 소프트웨어 회사)
- **EASA** (기술 관리)[^14][^15][^16]

**목표**: EASA AI Concept Paper의 'Learning Assurance' 블록에 대한 구체적인 준수 수단(Means of Compliance) 식별[^17][^18]  
구체적으로는 EASA AI 로드맵에서 정의한 ML 응용 수준(레벨 1B, 레벨 2)에서의 학습보증(Learning Assurance) 블록을 구현 가능한 방식으로 전환하는 것을 목표로 했습니다.

**3대 기술 과제**:

1. **Data Representativeness and Completeness** (데이터 대표성 및 완전성) - 학습데이터가 실제 운영환경을 충분히 반영하는가   
2. **Generalization Guarantees** (일반화 보장) - 학습된 모델이 훈련환경을 넘어 운영환경에서도 기대성능을 낼 수 있는가.  
3. **Model and Learning Algorithm Robustness/Stability** (모델 및 학습 알고리즘 견고성/안정성) - 외란·노이즈·드리프트 등에 대해 모델이 견딜 수 있는가 [^19] [^20] [^21]

**Use Cases (검증 사례)**:

1. **Speech-to-Text in Air Traffic Control Communication** (관제 통신 음성-텍스트 변환)
2. **Drone Collision Avoidance (ACAS-XU)** (드론 충돌 회피)
3. **Vision-based Maintenance Inspection** (비전 기반 유지보수 검사)[^22][^23]

**주요 결과**:

- 2023년 5월: 중간 보고서 발표 (258페이지) - 3대 과제의 state-of-the-art 분석 및 유망한 방법/도구 선정[^24]  
- 2024년 5월: 최종 보고서 발표 - EASA W-shaped 개발 프로세스의 실용적 구현을 위한 일반 개발 파이프라인 제안[^25][^26]  
- 2024년 7월 3일: EASA AI Days에서 최종 결과 발표[^27][^28]  
- 보고서에서는 ML-응용 항공시스템에 대한 구체적 유스케이스가 포함되어 있으며, W-자형(W-shaped) 학습보증 프로세스가 제안  
- MLEAP가 제안한 일반적 개발 파이프라인: 요구사항 정의 → 데이터 수집/정제 → 학습모델 개발 → 검증/테스트(운영환경 시뮬레이션 포함) → 운용 후 평가/피드백.   
- ML-컴포넌트를 기존 항공 인증프로세스(예: DO-178C)와 어떻게 통합할지에 대한 방향성이 제시  

**분석 및 시사점**  
* 인증 허들 낮추기: MLEAP은 ML 기술을 항공안전 분야에 보다 수용 가능하게 만들기 위한 "허들 낮추기(hurdle reduction)" 전략으로 볼 수 있습니다. 기존에는 ML 응용이 안전성 증명 측면에서 불리했으나, MLEAP은 구체적 증거·지표·프레임워크를 제시함으로써 산업이 도전해야 할 진입장벽을 낮췄습니다.

* 체계적 학습보증 접근: 데이터 → 모델 → 검증체계라는 흐름을 명확히 하고, 특히 데이터 대표성과 모델 일반화 문제에 집중한 것은 ML 기반 시스템의 핵심 리스크를 직접적으로 겨냥한 것입니다.

* 한계: 보고서 및 연구에서는 W-자형 프로세스가 아직 강화되어야 한다는 비판도 존재합니다. 예컨대 모델 드리프트나 강화학습, 운영후 검증(lifecycle monitoring) 등에 대한 보증이 아직 충분치 않다는 지적이 있습니다. 

* 향후 인증 가이던스 기초: MLEAP의 산출물은 EASA의 룰메이킹 태스크(RMT.0742) 및 CJWG(EUROCAE WG-114) 활동에 활용되어, 향후 AI/ML 응용 항공시스템에 대한 공식 ‘허용수단(AMC)’ 또는 지침으로 발전할 가능성이 높습니다. 

**영향**: MLEAP의 초기 연구 결과는 EASA AI Concept Paper Issue 2를 강화하는 데 활용되었으며, EASA의 AI Rulemaking Task RMT.0742 및 EUROCAE WG-114 참여를 지원합니다.[^29]

#### 3.2 Daedalean-EASA Innovation Partnership Contracts (IPC)

**Daedalean 개요**: 2016년 설립된 스위스 AI 스타트업으로, eVTOL 및 항공기용 AI 기반 컴퓨터 비전 자동조종장치 개발[^30][^31][^32]

**주요 시스템**:

- Visual Traffic Detection (시각 기반 트래픽 감지)
- Visual Navigation (시각 기반 내비게이션, GNSS 독립적 위치 결정)
- Visual Landing Guidance (시각 기반 착륙 유도)[^33]

**IPC 프로젝트 시리즈**:

**CoDANN I (Concepts of Design Assurance for Neural Networks)**

- **기간**: 2019-2020
- **발표**: 2020년 3월[^34]
- **내용**:
	- 신경망의 Learning Assurance 생명주기 개념 제시
	- **W-shaped assurance cycle** 개발 (EASA AI 인증의 핵심 프로세스)[^35]
	- 딥 뉴럴 네트워크 기반 컴퓨터 비전 시스템에 중점
	- 안전 임계 애플리케이션에서 ML 알고리즘의 성능 및 안전성 평가 방법 제안[^36][^37]

**CoDANN II**

- **기간**: 2020년 7월 - 2021년 초
- **발표**: 2021년 초 (2024년 1월 버전 1.1로 업데이트)[^38][^39]
- **목표**:
	- Level 1 AI/ML 애플리케이션에 대한 고급 가이드라인 제안
	- 신경망 기반 시스템의 안전성 평가 및 "설명가능성(explainability)" 개념 구체화[^40]
	- GPU가 AMC 20-152A 및 AMC 20-193 준수 가능성 분석 (Appendix B)[^41]
- **실제 시스템 적용**: 실제 비행 시스템을 인증 궤적에 투입하여 구체적인 답변 도출[^42]

**FORMULA (Formal Methods Use for AI)**

- **협력**: EASA-Collins Aerospace IPC 프로젝트
- **발표**: 2023년 4월
- **내용**: EASA AI Concept Paper의 인증 목표 충족을 위한 형식적 방법(formal methods) 접근법 식별[^43][^44]

**현황 및 전망**:

- Daedalean은 2025년 말까지 Destinus에 인수 예정 (민간 및 군사 시장 AI 역량 확장)[^45]
- 2024년 9월: Bas Gouverneur를 새 CEO로 임명하여 상용화 전략 강화[^46]
- 2025년: Level 1 AI 시스템 인증을 목표로 진행 중[^47][^48]


#### 3.3 기타 EASA 연구 프로젝트

**Human Factors for AI Research (진행 중)**

- **목표**: Level 2 및 Level 3 AI 애플리케이션을 위한 Human Factors 목표에 대한 구체적 준수 수단 조사[^49]
- **범위**: Airworthiness, ATM/ANS, Aeromedical 진단 등 광범위한 항공 도메인[^50]
- **Use Case**: 도메인별 실규모 사용 사례 개발 (Airworthiness 및 ATM/ANS)[^51]


### 4. EASA AI 인증 일정 및 마일스톤

- **2020년 2월**: AI Roadmap 1.0 발표[^52]
- **2021년 12월**: Concept Paper "First usable guidance for Level 1 ML applications" 발표[^53][^54]
- **2023년 2월**: "Guidance for Level 1 & 2 ML applications" 공개 협의[^55]
- **2023년 5월**: AI Roadmap 2.0 발표[^56][^57]
- **2024년 4월**: AI Concept Paper Issue 2 발표[^58]
- **2024년 5월**: MLEAP 최종 보고서 발표[^59]
- **2024년 10월**: EASA, 2025년 Level 1 AI 인증 준비 완료 발표[^60]
- **2025년 목표**: **첫 Level 1 AI 시스템 인증** (인간 조작자 지원 AI 시스템)[^61][^62][^63][^64]
- **2035년 전망**: Level 2 시스템 (인간-AI 팀워크, 인간 결정 재지정 가능) 승인 시작[^65]


### 5. EASA 표준화 활동

**EUROCAE WG-114 / SAE G-34 (Joint International Committee)**

- **참여자**: 600명 이상[^66]
- **목표**: AI 기술 기반 항공제품의 개발 및 인증/승인을 지원하는 공통 표준 수립[^67]
- **범위**: 항공기(유인/무인) 및 ATM/ANS 도메인[^68]

**발표 문서**:

- **ER-022**: Statement of Concerns (2021년 발표)[^69]
- **ER-027**: AI Taxonomy (2024년 12월 발표)[^70][^71]
- **ER-xxx**: Use Cases Considerations (2025년 4분기 예정)[^72]
- **ER-xxx**: Human Factors Concerns Assessment (2025년 4분기 예정)[^73]
- **ED-324**: **Process Standard for Development and Certification/Approval of Aeronautical Products Implementing AI** (2025년 4분기 발표 예정)[^74][^75]
	- 2026년까지 민간 항공 당국이 acceptable means of compliance로 인정받는 것이 목표[^76]

**국제 협력사**: Boeing, Airbus, Embraer, NASA, FAA, EASA, TCCA, ANAC, DGAC, CAA UK, JCAB, ICAO, EUROCONTROL, Honeywell, Collins, Thales 등[^77]

---- 
---

[TAI home](https://github.com/jwna21/TrustAI/wiki)
[TAI 자료실](https://github.com/jwna21/TrustAI/wiki/%EC%9E%90%EB%A3%8C%EC%8B%A4)
[TAI 보고서](https://github.com/jwna21/TrustAI/wiki/TAI%EB%B3%B4%EA%B3%A0%EC%84%9C)

----

## FAA (Federal Aviation Administration) AI 인증 프로그램

### 1. FAA AI Safety Assurance Roadmap

**발표**: 2024년 7월[^78][^79][^80]

**목적**: 항공기 및 관련 시스템의 비행 중 운영에서 AI의 안전성을 보장하고, AI를 안전성 향상에 활용하는 경로 제공[^81][^82]

**배경**:

- 2022년 REDAC (Research, Engineering, and Development Advisory Committee)의 권고에 따라 개발[^83][^84]
- 2023-2024년 산업계와의 일련의 기술 교류 회의를 통해 정보 수집[^85]
- Executive Order 14110 (2023년 10월 30일): "Safe, Secure, and Trustworthy Development and Use of Artificial Intelligence"의 맥락 내에서 개발[^86][^87]


### 2. FAA AI 안전 보증 핵심 원칙

FAA Roadmap은 7가지 핵심 원칙(Guiding Principles)을 제시합니다:[^88][^89]

1. **Work Within the Aviation Ecosystem** (항공 생태계 내에서 작동)
	- 기존 항공 안전 요구사항 및 프로세스 활용
	- AI를 항공 맥락 내에 배치
2. **Focus on Safety Assurance and Safety Enhancements** (안전 보증 및 안전 향상에 집중)
	- 규제 프레임워크 내에서 안전성 다루기
	- 윤리적 고려사항은 FAA 권한 밖
3. **Avoid Personification** (의인화 회피)
	- AI를 인간이 아닌 알고리즘/컴퓨터로 취급
	- 안전 운영 책임의 명확성 유지
4. **Differentiate Between Learned AI and Learning AI** (학습된 AI와 학습 중인 AI 구별)
	- **Learned AI**: 운영 환경에서 정적 (사전 학습 후 고정)
	- **Learning AI**: 운영 환경에서 동적 (실시간 학습 지속)
	- 각각 다른 안전 보증 방법론 필요
5. **Take an Incremental Approach** (점진적 접근)
	- 프로젝트별 경험 축적
	- Project-specific Issue Papers 활용하여 맞춤형 기준 개발
6. **Leverage the Safety Continuum** (안전 연속체 활용)
	- 저위험 애플리케이션에서 먼저 경험 축적
	- Design Assurance Level (DAL)에 따라 점진적으로 확대
	- 실험 항공기, 소형 무인 항공기에서 시작
7. **Leverage Industry Consensus Standards** (산업 합의 표준 활용)
	- SAE ARP/4754, RTCA DO-178C, DO-254 등 기존 표준 적용 및 확장
	- SAE G-34에서 새로운 AI 표준 개발 지원[^90][^91]

### 3. FAA AI 인증 프레임워크 (진행 중)

**AI/ML Certification Framework** (개발 중)[^92][^93]

**가정 사항**:

1. 저위험/저안전성 AI/ML 기술에 집중
2. 항공기, ATM, 무인 구성요소를 지원하는 모든 유형의 AI/ML 관련 기술 및 서비스 고려
3. 하드웨어 및 비 AI/ML 소프트웨어 구성요소 인증은 기존 인증 요구사항으로 다룸[^94]

**인증 경로**:

- 새로운 FAA 주도 AI/ML 기술 개발
- COTS (Commercial-Off-The-Shelf) AI/ML 기술
- 수정된 COTS AI/ML 기술
- 이전에 인증된 AI/ML 기술의 다른 시스템 사용 또는 업데이트
- 저위험/저안전성 AI/ML 기술[^95]

**인증 방법론 3단계**:

1. **Preliminary Assessments** (예비 평가): 초기 사용성, 위험, 대응, 안전 측면 평가 → 인증 엄격도 수준 및 경로 결정
2. **Compliance** (준수): 승인에 필요한 모든 문서 정의 및 컴파일
3. **Approvals** (승인): 이해관계자와 조율하여 문서 검토 및 승인[^96]

### 4. FAA AI 안전 보증 전략

**Learned AI 시스템을 위한 2단계 전략**:[^97][^98]

**1단계 - 경험 축적**:

- 저임계성 AI 시스템으로 프로젝트 시작 권장
- Project-specific Issue Papers를 통해 맞춤형 기준 개발
- 특수 조건(Special Conditions)으로 결과 기준 문서화
- 기업이 제품 개발 초기에 FAA와 협력하여 공통 경험 구축[^99][^100]

**2단계 - 표준 및 가이던스 개발**:

- **Consensus Standards**:
	- 기존 표준 (ARP4754, DO-178C, DO-254, DO-330, DO-331) 적용 및 확장
	- SAE G-34에서 새로운 AI 표준 개발
	- NIST 등 항공 외부의 AI 안전 및 신뢰성 개발 활용[^101][^102]
- **Guidance Material**:
	- 경험 및 합의 표준을 기반으로 가이던스 자료 개발
	- 저임계성 애플리케이션 가이던스에서 시작하여 점진적으로 고안전임계 시스템으로 확대
	- 초기 가이던스는 기존 가이던스 사용 및 저임계성 학습된 ANN 모델의 고유한 측면 다룸[^103][^104]
- **Research**:
	- 기술 교류 포럼을 통해 연구 공유 촉진
	- 저임계성 애플리케이션부터 안전임계 시스템까지 잠재적 준수 수단에 대한 연구 지원[^105][^106]


### 5. FAA AI 프로젝트 및 이니셔티브

#### 5.1 산업계 인증 프로젝트 (진행 중)

**특징**:

- FAA는 개별 신청자와 **Project-specific Issue Papers**를 통해 조율[^107][^108]
- 각 프로젝트에 맞춤형 기준 적용
- 특수 조건(Special Conditions)으로 결과 문서화하여 향후 프로젝트 및 공통 기준에 정보 제공[^109][^110]

**공개된 구체적 프로젝트**:

- FAA는 기밀 유지를 위해 구체적 프로젝트 세부사항 미공개
- 항공전자 애플리케이션(avionics applications) of AI 작업 중 언급[^111]


#### 5.2 AI Use Cases 탐색

FAA Roadmap은 다음과 같은 AI 애플리케이션 유형을 고려합니다:[^112]

**AI in Aircraft Lifecycle**:

- **Design**: 모델 기반 소프트웨어 개발 도구로 AI 사용
- **Production**: 품질 관리(QC) 프레임워크의 비전 시스템 및 로봇
- **Operations**: 비행 운영 지원, 교육 시뮬레이터, 시나리오 예측
- **Maintenance**: Digital Twin, 예측 유지보수
- **Retirement Phase**: 자산 관리, 미래 설계 통찰력을 위한 역사적 운영 데이터 분석

**AI for Safety (AI를 안전성 향상에 활용)**:

- 안전 메트릭 및 핵심 성능 지표 분석
- 실시간 안전 상태 제공
- ACAS X (Aircraft Collision Avoidance System): 기존 TCAS v7.1의 시나리오 기반 알고리즘을 ML로 개발한 가중 위험 모델로 대체한 성공 사례[^113]


#### 5.3 AI Tools 도입 시범 사례

**OpenAI Technology 계약**:

- 2025년 3월: FAA가 "Azure OpenAI CDO" 서비스에 약 $80,000 계약[^114]
- 2024년 3월부터 2025년 8월까지 작업 예정[^115]
- Microsoft Azure를 통한 OpenAI 기술 도입으로 추정[^116]
- 운영 개선, 안전 조치 향상, 프로세스 간소화 목적[^117]


### 6. FAA AI 연구 프로그램

**Aviation Safety Research 영역**:[^118][^119]

1. **Aberrant Behavior** (이상 행동 연구)
	- **일정**: 4Q2025
	- **목표**: 학습된 AI 시스템의 예상치 못한 행동 유형 집계, 시스템 설계자가 이를 고려할 수 있도록 지원
2. **Systems and Testing Strategy** (시스템 및 테스트 전략)
	- **일정**: 4Q2025
	- **목표**: 블랙박스 시스템 수준 검증 및 요구사항 정의의 효과성 평가
3. **Numerical Methods** (수치적 방법)
	- **일정**: 2Q2026
	- **목표**: 학습 및 검증 중 AI 시스템 성능 분석 방법의 효과성 평가
4. **Training-based Methods** (학습 기반 방법)
	- **일정**: 4Q2024
	- **목표**: 다양한 학습 방법의 장단점 평가 및 적절한 시나리오 식별
5. **Data Analytics for Safety Lifecycle** (안전 생명주기를 위한 데이터 분석)
	- **일정**: 4Q2024
	- **목표**: 기존 방법 평가 및 안전 생명주기에 대한 적용 가능성
6. **Risk Modeling** (위험 모델링)
	- **일정**: 4Q2025
	- **목표**: 위험 모델링을 위한 ML의 효과성 평가
7. **Software Runtime Assurance** (소프트웨어 런타임 보증)
	- **일정**: 4Q2025
	- **목표**: 운영 중 AI 성능 모니터링을 위한 Digital Twin 개념의 효과성 평가
8. **Software Verification** (소프트웨어 검증)
	- **일정**: TBD
	- **목표**: 소프트웨어로 구현된 AI 알고리즘 검증을 위한 제안 표준 평가
9. **System Safety Reviews** (시스템 안전 검토)
	- **일정**: TBD
	- **목표**: 데이터 분석 및 Large Language Models로 이익을 얻을 수 있는 SSR 프로세스 영역 식별

### 7. FAA AI 인증 일정 및 마일스톤

**정책 개발**:

- **4Q2024 (Draft)**: Policy Statement - Introduction of AI in Aircraft Certification
- **4Q2024 (Draft)**: Policy Memo - Considerations for AI/ML Used in Development of Airborne Systems and Equipment

**교육 및 인력 준비**:

- **Ongoing**: AI Overview 교육 (FAA 및 산업계 인력)
- **3Q2025**: Introduction to AI Safety Assurance 교육 (FAA 및 designee 인력 대상)
- **TBD**: AI Safety Assurance Methods 교육 (표준 기관 제공)
- **Ongoing**: AI 전문가 채용 (Office of Aviation Safety)

**Certification Position Papers (CPPs)**:

- **1Q2026**: 특정 AI/ML 사용 사례에 대한 안정적 정책 문서화

**Advisory Circulars (ACs)**:

- **TBD**: 안정적 정책 및 다른 인증 당국과 조화된 가이던스 자료 개발

**표준 개발**:

- **TBD**: SAE G34/EUROCAE (Industry-developed standard for learned AI safety assurance)
- **TBD**: Black-box algorithm validation 표준

**Living Document**: FAA Roadmap은 진행 상황을 반영하고 빠르게 발전하는 AI 기술에 적응하기 위해 정기적으로 업데이트될 예정입니다.[^120][^121]

### 8. FAA의 구체적 AI 프로젝트 부재 이유

FAA는 EASA와 달리 **공개적으로 명명된 파일럿 프로젝트나 특정 기업과의 협력 프로젝트를 발표하지 않았습니다**. 이는 다음과 같은 이유 때문입니다:

1. **기밀성**: 신청자와의 구체적 프로젝트는 기밀 유지를 위해 공개하지 않음[^122]
2. **접근 방식 차이**:
	- EASA: 연구 중심의 공개 협력 프로젝트 (MLEAP, CoDANN 등)
	- FAA: 프로젝트별 Issue Papers를 통한 개별 신청자와의 비공개 협력
3. **점진적 경험 축적 전략**: 다수의 저임계성 프로젝트를 통해 경험을 쌓아 공통 기준으로 일반화하는 접근[^123][^124]

---- 

## EASA와 FAA 비교 분석

| 측면           | EASA                                          | FAA                                      |
| :----------- | :-------------------------------------------- | :--------------------------------------- |
| **접근방식**     | 연구 중심, 공개 협력 프로젝트                             | 산업 중심, 프로젝트별 비공개 협력                      |
| **주요 프레임워크** | AI Trustworthiness (EU TAI 7 Requirements 기반) | Safety Assurance (기존 항공 안전 규제 기반)        |
| **AI 분류**    | Level 1/2/3 (인간 감독 수준)                        | Learned AI vs. Learning AI (학습 방식)       |
| **핵심 개념**    | W-shaped Process, Learning Assurance          | Safety Continuum, Design Assurance Level |
| **공개 프로젝트**  | MLEAP, CoDANN I/II, FORMULA 등                 | 없음 (기밀 유지)                               |
| **산업 협력**    | Airbus Protect, Daedalean, LNE, Numalis       | 개별 신청자와 비공개 협력                           |
| **표준화 활동**   | EUROCAE WG-114 주도 (ED-324 2025 예정)            | SAE G-34 지원                              |
| **첫 인증 목표**  | 2025년 Level 1 AI 시스템                          | 명시적 시기 없음, 점진적 접근                        |
| **펀딩**       | Horizon Europe 등 EU 연구 프로그램                   | FAA 내부 R\\&D 예산                          |
| **투명성**      | 높음 (연구 보고서, 컨퍼런스 공개)                          | 낮음 (정책 문서 중심)                            |
| **규제 철학**    | Trustworthiness 중심 (윤리 포함)                    | Safety Assurance 중심 (윤리 제외)              |

**공통점**:

1. 기존 항공 안전 규제 프레임워크 활용
2. 저위험 애플리케이션에서 시작하여 점진적으로 확대
3. 산업 합의 표준 활용 (SAE G-34/EUROCAE WG-114 공동 참여)
4. 국제 조화(harmonization) 추구
5. 인간 감독 및 책임성 강조
6. Learning AI (실시간 학습)는 향후 연구 주제로 분류

---- 

## 결론 및 시사점

### EASA의 강점

1. **체계적 연구 프로그램**: MLEAP, CoDANN 등을 통해 구체적인 준수 수단(MoC) 개발
2. **투명한 협력**: 산업계-학계-규제당국 공개 협력으로 지식 공유 및 신속한 표준 개발
3. **명확한 로드맵**: 2025년 Level 1 인증이라는 구체적 목표 설정
4. **EU TAI 연계**: Trustworthy AI 7 Requirements를 항공 안전에 통합

### FAA의 강점

1. **유연한 접근**: Project-specific Issue Papers로 다양한 사용 사례에 맞춤형 기준 적용
2. **실용적 경험 축적**: 실제 인증 프로젝트를 통한 점진적 학습
3. **안전 중심**: 항공 안전 규제의 핵심에만 집중 (윤리는 권한 밖)

### DT-TAI 논문에 대한 시사점

귀하의 Digital Twin-based TAI 인증방법 제안은 다음과 같은 방식으로 EASA/FAA 프레임워크와 연계될 수 있습니다:

1. **EASA Learning Assurance (W-shaped Process)와 통합**:
	- DT 기반 시뮬레이션이 W-shaped Process의 Data Management, Training, Verification 단계에서 구체적 MoC 제공
	- MLEAP의 3대 과제(Data Representativeness, Generalization, Robustness)를 DT-FIS-FMEA로 정량화
2. **FAA Safety Continuum 및 DAL 프레임워크 활용**:
	- 저 DAL 시스템에서 DT-TAI 검증 시작 → 경험 축적 → 고 DAL 확대
	- Project-specific Issue Papers의 증거 패키지로 DT 시뮬레이션 결과 제출
3. **EU TAI 7 Requirements의 객관적 검증**:
	- 귀하의 매핑 테이블(Section 3.2)이 EASA AI Trustworthiness Analysis의 구체적 실행 방법 제공
	- Technical Robustness, Transparency, Accountability 요구사항에 대한 정량적 증거 생성
4. **EUROCAE ED-324 표준 준수**:
	- 2025년 발표 예정인 ED-324에 DT-TAI 방법론이 acceptable MoC로 포함될 가능성
	- 귀하의 항공우주 사례(AHB, Iron-Bird, X-Plane)가 표준 개발에 기여 가능
5. **Learning AI의 Runtime Assurance**:
	- FAA가 연구 중인 Digital Twin 기반 Runtime Monitoring (4Q2025)과 직접 연결
	- EASA Level 2/3 AI의 지속적 보증 요구사항 충족

귀하의 논문은 EASA/FAA가 필요로 하는 **구체적이고 실용적인 MoC 방법론**을 제공하며, 특히 **정량적, 객관적, 자동화된 증거 생성**이라는 측면에서 현재 체크리스트 기반 접근법의 한계를 극복할 수 있습니다.
<span style="display:none">[^125][^126][^127][^128][^129][^130][^131][^132][^133][^134][^135][^136][^137][^138][^139][^140][^141][^142][^143][^144][^145][^146][^147][^148][^149]</span>

---

[TAI home](https://github.com/jwna21/TrustAI/wiki)
[TAI 자료실](https://github.com/jwna21/TrustAI/wiki/%EC%9E%90%EB%A3%8C%EC%8B%A4)
[TAI 보고서](https://github.com/jwna21/TrustAI/wiki/TAI%EB%B3%B4%EA%B3%A0%EC%84%9C)

---
<div align="center">⁂</div>


[^1]:	https://www.caa.ro/uploads/pages/easa\_ai\_roadmap\_2\_0\_2023.pdf

[^2]:	https://elib.dlr.de/212205/1/Werner2025 - Ensuring the Trustworthy Development of AI Based Applications Compatible to Future EASA Regulations.pdf

[^3]:	https://www.sesarju.eu/sites/default/files/documents/sid/2024/papers/SIDs\_2024\_paper\_052%20final.pdf

[^4]:	https://www.caa.ro/uploads/pages/easa\_ai\_roadmap\_2\_0\_2023.pdf

[^5]:	https://elib.dlr.de/212205/1/Werner2025 - Ensuring the Trustworthy Development of AI Based Applications Compatible to Future EASA Regulations.pdf

[^6]:	https://www.caa.ro/uploads/pages/easa\_ai\_roadmap\_2\_0\_2023.pdf

[^7]:	https://www.aviationtoday.com/2020/02/19/easa-expects-certification-first-artificial-intelligence-aircraft-systems-2025/

[^8]:	https://aviationweek.com/air-transport/safety-ops-regulation/easa-gears-first-level-1-ai-certification-next-year

[^9]:	https://datascience.aero/certification-ai-aviation-2025/

[^10]:	https://www.easa.europa.eu/en/research-projects/machine-learning-application-approval

[^11]:	https://www.easa.europa.eu/en/newsroom-and-events/news/artificial-intelligence-easa-publishes-final-report-machine-learning

[^12]:	https://www.protect.airbus.com/mleap-stakeholders-day-2022-easa-ai-roadmap/

[^13]:	https://www.actuia.com/en/news/easa-launches-the-machine-learning-application-approval-mleap-research-project/

[^14]:	https://www.easa.europa.eu/en/newsroom-and-events/news/artificial-intelligence-easa-publishes-final-report-machine-learning

[^15]:	https://www.protect.airbus.com/mleap-stakeholders-day-2022-easa-ai-roadmap/

[^16]:	https://www.easa.europa.eu/en/research-projects/machine-learning-application-approval

[^17]:	https://www.easa.europa.eu/en/research-projects/machine-learning-application-approval

[^18]:	https://www.easa.europa.eu/en/newsroom-and-events/news/artificial-intelligence-easa-publishes-final-report-machine-learning

[^19]:	https://numalis.com/mleap-project-the-final-report/

[^20]:	https://www.easa.europa.eu/en/newsroom-and-events/news/artificial-intelligence-easa-publishes-final-report-machine-learning

[^21]:	https://www.easa.europa.eu/en/research-projects/machine-learning-application-approval

[^22]:	https://www.easa.europa.eu/en/newsroom-and-events/news/artificial-intelligence-easa-publishes-final-report-machine-learning

[^23]:	https://www.easa.europa.eu/en/research-projects/machine-learning-application-approval

[^24]:	https://www.easa.europa.eu/en/research-projects/machine-learning-application-approval

[^25]:	https://numalis.com/mleap-project-the-final-report/

[^26]:	https://www.easa.europa.eu/en/newsroom-and-events/news/artificial-intelligence-easa-publishes-final-report-machine-learning

[^27]:	https://www.easa.europa.eu/en/newsroom-and-events/news/artificial-intelligence-easa-publishes-final-report-machine-learning

[^28]:	https://numalis.com/mleap-project-the-final-report/

[^29]:	https://www.easa.europa.eu/en/newsroom-and-events/news/artificial-intelligence-easa-publishes-final-report-machine-learning

[^30]:	https://verticalmag.com/news/easa-daedalean-continue-collaboration-ai-certification/

[^31]:	https://www.easa.europa.eu/en/newsroom-and-events/news/easa-publishes-joint-report-learning-assurance-neural-networks

[^32]:	https://www.eplaneai.com/news/daedalean-advances-certification-of-machine-learning-avionics-for-evtols

[^33]:	https://www.eurocontrol.int/sites/default/files/2024-04/20240429-flyai-forum-session-2-silva.pdf

[^34]:	https://www.easa.europa.eu/en/newsroom-and-events/news/easa-publishes-joint-report-learning-assurance-neural-networks

[^35]:	https://www.easa.europa.eu/en/newsroom-and-events/news/easa-publishes-joint-report-learning-assurance-neural-networks

[^36]:	https://verticalmag.com/news/easa-daedalean-continue-collaboration-ai-certification/

[^37]:	https://www.easa.europa.eu/en/newsroom-and-events/news/easa-publishes-joint-report-learning-assurance-neural-networks

[^38]:	https://www.easa.europa.eu/en/document-library/general-publications/concepts-design-assurance-neural-networks-codann-ii

[^39]:	https://verticalmag.com/news/easa-daedalean-continue-collaboration-ai-certification/

[^40]:	https://verticalmag.com/news/easa-daedalean-continue-collaboration-ai-certification/

[^41]:	https://www.easa.europa.eu/en/document-library/general-publications/concepts-design-assurance-neural-networks-codann-ii

[^42]:	https://verticalmag.com/news/easa-daedalean-continue-collaboration-ai-certification/

[^43]:	https://www.linkedin.com/posts/robertwrose\_psa-european-aviation-regulator-easa-roadmap-activity-7336830952968474624-4EDn

[^44]:	https://www.easa.europa.eu/en/research-projects/machine-learning-application-approval

[^45]:	https://www.eplaneai.com/news/daedalean-advances-certification-of-machine-learning-avionics-for-evtols

[^46]:	https://www.eplaneai.com/news/daedalean-advances-certification-of-machine-learning-avionics-for-evtols

[^47]:	https://aviationweek.com/air-transport/safety-ops-regulation/easa-gears-first-level-1-ai-certification-next-year

[^48]:	https://www.eplaneai.com/news/daedalean-advances-certification-of-machine-learning-avionics-for-evtols

[^49]:	https://www.easa.europa.eu/sites/default/files/dfu/aviation\_authorities\_research\_agenda\_2025\_2.pdf

[^50]:	https://www.easa.europa.eu/sites/default/files/dfu/aviation\_authorities\_research\_agenda\_2025\_2.pdf

[^51]:	https://www.easa.europa.eu/sites/default/files/dfu/aviation\_authorities\_research\_agenda\_2025\_2.pdf

[^52]:	https://www.caa.ro/uploads/pages/easa\_ai\_roadmap\_2\_0\_2023.pdf

[^53]:	https://www.caa.ro/uploads/pages/easa\_ai\_roadmap\_2\_0\_2023.pdf

[^54]:	https://www.easa.europa.eu/en/research-projects/machine-learning-application-approval

[^55]:	https://www.caa.ro/uploads/pages/easa\_ai\_roadmap\_2\_0\_2023.pdf

[^56]:	https://www.easa.europa.eu/sites/default/files/dfu/aviation\_authorities\_research\_agenda\_2025\_2.pdf

[^57]:	https://www.caa.ro/uploads/pages/easa\_ai\_roadmap\_2\_0\_2023.pdf

[^58]:	https://www.easa.europa.eu/en/document-library/general-publications/easa-artificial-intelligence-concept-paper-issue-2

[^59]:	https://www.easa.europa.eu/en/newsroom-and-events/news/artificial-intelligence-easa-publishes-final-report-machine-learning

[^60]:	https://aviationweek.com/air-transport/safety-ops-regulation/easa-gears-first-level-1-ai-certification-next-year

[^61]:	https://datascience.aero/certification-ai-aviation-2025/

[^62]:	https://www.aviationtoday.com/2020/02/19/easa-expects-certification-first-artificial-intelligence-aircraft-systems-2025/

[^63]:	https://www.linkedin.com/posts/robertwrose\_psa-european-aviation-regulator-easa-roadmap-activity-7336830952968474624-4EDn

[^64]:	https://aviationweek.com/air-transport/safety-ops-regulation/easa-gears-first-level-1-ai-certification-next-year

[^65]:	https://www.linkedin.com/posts/robertwrose\_psa-european-aviation-regulator-easa-roadmap-activity-7336830952968474624-4EDn

[^66]:	https://www.icao.int/sites/default/files/EURNAT/MeetingDocs/Safety workshops/2025 Safety - ICAO workshop on use of artificial intelligence for safety data processing and analysis/3-EUROCAE-WG-114-ICAO\_AI-Workshop.pdf

[^67]:	https://www.icao.int/sites/default/files/EURNAT/MeetingDocs/Safety workshops/2025 Safety - ICAO workshop on use of artificial intelligence for safety data processing and analysis/3-EUROCAE-WG-114-ICAO\_AI-Workshop.pdf

[^68]:	https://www.icao.int/sites/default/files/EURNAT/MeetingDocs/Safety workshops/2025 Safety - ICAO workshop on use of artificial intelligence for safety data processing and analysis/3-EUROCAE-WG-114-ICAO\_AI-Workshop.pdf

[^69]:	https://www.icao.int/sites/default/files/EURNAT/MeetingDocs/Safety workshops/2025 Safety - ICAO workshop on use of artificial intelligence for safety data processing and analysis/3-EUROCAE-WG-114-ICAO\_AI-Workshop.pdf

[^70]:	https://www.sesarju.eu/sites/default/files/documents/sid/2024/papers/SIDs\_2024\_paper\_052%20final.pdf

[^71]:	https://www.icao.int/sites/default/files/EURNAT/MeetingDocs/Safety workshops/2025 Safety - ICAO workshop on use of artificial intelligence for safety data processing and analysis/3-EUROCAE-WG-114-ICAO\_AI-Workshop.pdf

[^72]:	https://www.icao.int/sites/default/files/EURNAT/MeetingDocs/Safety workshops/2025 Safety - ICAO workshop on use of artificial intelligence for safety data processing and analysis/3-EUROCAE-WG-114-ICAO\_AI-Workshop.pdf

[^73]:	https://www.icao.int/sites/default/files/EURNAT/MeetingDocs/Safety workshops/2025 Safety - ICAO workshop on use of artificial intelligence for safety data processing and analysis/3-EUROCAE-WG-114-ICAO\_AI-Workshop.pdf

[^74]:	https://www.sesarju.eu/sites/default/files/documents/sid/2024/papers/SIDs\_2024\_paper\_052%20final.pdf

[^75]:	https://www.icao.int/sites/default/files/EURNAT/MeetingDocs/Safety workshops/2025 Safety - ICAO workshop on use of artificial intelligence for safety data processing and analysis/3-EUROCAE-WG-114-ICAO\_AI-Workshop.pdf

[^76]:	https://www.icao.int/sites/default/files/Meetings/a42/Documents/WP/wp\_489\_en.pdf

[^77]:	https://www.icao.int/sites/default/files/EURNAT/MeetingDocs/Safety workshops/2025 Safety - ICAO workshop on use of artificial intelligence for safety data processing and analysis/3-EUROCAE-WG-114-ICAO\_AI-Workshop.pdf

[^78]:	https://babl.ai/faa-unveils-roadmap-for-ensuring-ai-safety-in-aviation-industry/

[^79]:	https://www.faa.gov/aircraft/air\_cert/step/roadmap\_for\_AI\_safety\_assurance

[^80]:	https://www.faa.gov/media/82891

[^81]:	https://www.faa.gov/aircraft/air\_cert/step/roadmap\_for\_AI\_safety\_assurance

[^82]:	https://www.faa.gov/media/82891

[^83]:	https://www.faa.gov/about/office\_org/headquarters\_offices/ang/redac/REDAC-Roadmap-to-AI-ML-at-the-FAA-SAS-Briefing-202302

[^84]:	https://www.faa.gov/aircraft/air\_cert/step/roadmap\_for\_AI\_safety\_assurance

[^85]:	https://www.faa.gov/aircraft/air\_cert/step/roadmap\_for\_AI\_safety\_assurance

[^86]:	https://www.faa.gov/media/82891

[^87]:	https://www.faa.gov/aircraft/air\_cert/step/roadmap\_for\_AI\_safety\_assurance

[^88]:	https://www.faa.gov/media/82891

[^89]:	https://www.faa.gov/aircraft/air\_cert/step/roadmap\_for\_AI\_safety\_assurance

[^90]:	https://www.faa.gov/aircraft/air\_cert/step/roadmap\_for\_AI\_safety\_assurance

[^91]:	https://www.faa.gov/media/82891

[^92]:	https://www.faa.gov/about/office\_org/headquarters\_offices/ang/redac/REDAC\_508.05\_Fall\_2024\_NAS\_Ops\_Briefing\_AIML\_Cert\_Framework-v3

[^93]:	https://www.faa.gov/about/office\_org/headquarters\_offices/ang/redac/redac-nasops-202403-CertFrameworkAITech

[^94]:	https://www.faa.gov/about/office\_org/headquarters\_offices/ang/redac/REDAC\_508.05\_Fall\_2024\_NAS\_Ops\_Briefing\_AIML\_Cert\_Framework-v3

[^95]:	https://www.faa.gov/about/office\_org/headquarters\_offices/ang/redac/REDAC\_508.05\_Fall\_2024\_NAS\_Ops\_Briefing\_AIML\_Cert\_Framework-v3

[^96]:	https://www.faa.gov/about/office\_org/headquarters\_offices/ang/redac/REDAC\_508.05\_Fall\_2024\_NAS\_Ops\_Briefing\_AIML\_Cert\_Framework-v3

[^97]:	https://www.faa.gov/media/82891

[^98]:	https://www.faa.gov/aircraft/air\_cert/step/roadmap\_for\_AI\_safety\_assurance

[^99]:	https://www.faa.gov/aircraft/air\_cert/step/roadmap\_for\_AI\_safety\_assurance

[^100]:	https://www.faa.gov/media/82891

[^101]:	https://www.faa.gov/media/82891

[^102]:	https://www.faa.gov/aircraft/air\_cert/step/roadmap\_for\_AI\_safety\_assurance

[^103]:	https://www.faa.gov/aircraft/air\_cert/step/roadmap\_for\_AI\_safety\_assurance

[^104]:	https://www.faa.gov/media/82891

[^105]:	https://www.faa.gov/media/82891

[^106]:	https://www.faa.gov/aircraft/air\_cert/step/roadmap\_for\_AI\_safety\_assurance

[^107]:	https://www.faa.gov/aircraft/air\_cert/step/roadmap\_for\_AI\_safety\_assurance

[^108]:	https://www.faa.gov/media/82891

[^109]:	https://www.faa.gov/media/82891

[^110]:	https://www.faa.gov/aircraft/air\_cert/step/roadmap\_for\_AI\_safety\_assurance

[^111]:	https://www.faa.gov/aircraft/air\_cert/step/roadmap\_for\_AI\_safety\_assurance

[^112]:	https://www.faa.gov/aircraft/air\_cert/step/roadmap\_for\_AI\_safety\_assurance

[^113]:	https://www.faa.gov/aircraft/air\_cert/step/roadmap\_for\_AI\_safety\_assurance

[^114]:	https://jdasolutions.aero/blog/ai-small-step-to-faa-but/

[^115]:	https://jdasolutions.aero/blog/ai-small-step-to-faa-but/

[^116]:	https://jdasolutions.aero/blog/ai-small-step-to-faa-but/

[^117]:	https://jdasolutions.aero/blog/ai-small-step-to-faa-but/

[^118]:	https://www.faa.gov/media/82891

[^119]:	https://www.faa.gov/aircraft/air\_cert/step/roadmap\_for\_AI\_safety\_assurance

[^120]:	https://www.faa.gov/media/82891

[^121]:	https://www.faa.gov/aircraft/air\_cert/step/roadmap\_for\_AI\_safety\_assurance

[^122]:	https://www.faa.gov/aircraft/air\_cert/step/roadmap\_for\_AI\_safety\_assurance

[^123]:	https://www.faa.gov/media/82891

[^124]:	https://www.faa.gov/aircraft/air\_cert/step/roadmap\_for\_AI\_safety\_assurance

[^125]:	https://it.scribd.com/document/694131414/EASA-Expects-Certification-of-First-Artificial-Intelligence-for-Aircraft-Systems-by-2025

[^126]:	https://www.easa.europa.eu/sites/default/files/dfu/2023-05-16\_easa\_ai\_days\_slideware\_day1\_final.pdf

[^127]:	https://www.beca.com/ignite-your-thinking/ignite-your-thinking/march-2025/can-machine-learning-systems-be-certified-on-aircraft

[^128]:	https://www.easa.europa.eu/en/domains/research-innovation/ai

[^129]:	https://www.eurocontrol.int/sites/default/files/2021-04/flyai-4-easa\_0.pdf

[^130]:	https://www.easa.europa.eu/en/light/topics/artificial-intelligence-and-aviation-0

[^131]:	https://www.easa.europa.eu/en/newsroom-and-events/press-releases/easa-publishes-survey-results-ethics-artificial-intelligence

[^132]:	https://www.easa.europa.eu/en/document-library/terms-of-reference-and-rulemaking-group-compositions/tor-rmt0742

[^133]:	https://www.easa.europa.eu/en/document-library/general-publications/ethics-artificial-intelligence-aviation

[^134]:	https://webmanuals.aero/resources/blog/trustworthy-ai-for-aviation

[^135]:	https://horizoneuropencpportal.eu/sites/default/files/2025-01/easa-aviation-authorities-research-agenda-topics-for-he-wp-2025-2027-2024.pdf

[^136]:	https://www.isaca.org/resources/news-and-trends/isaca-now-blog/2024/navigating-ai-in-aviation-a-roadmap-for-risk-and-security-management-professionals

[^137]:	https://inflightpilottraining.com/ai-and-future-pilots/

[^138]:	https://www.linkedin.com/pulse/charting-course-innovation-faa-introduces-landmark-ai-kalea-texeira-pycee

[^139]:	https://smartdev.com/ai-use-cases-in-aviation/

[^140]:	https://www.koreascience.kr/article/JAKO202427039979706.page

[^141]:	https://www.faa.gov/aircraft/air\_cert/step/disciplines/artificial\_intelligence

[^142]:	https://dronelife.com/2025/07/25/faa-faces-tough-questions-are-ai-and-job-cuts-threatening-airspace-safety/

[^143]:	https://www.transportation.gov/sites/dot.gov/files/2024-08/AMRP FY2024-2025 FAA\_2.pdf

[^144]:	https://www.morganlewis.com/pubs/2025/06/executive-order-puts-us-aviation-technology-on-fast-track

[^145]:	https://www.faa.gov/regulations\_policies/orders\_notices/index.cfm/go/document.information/documentID/1043604

[^146]:	https://ntrs.nasa.gov/api/citations/20240009355/downloads/FAA\_AI\_ML\_July\_2024\_STRIVES.pdf

[^147]:	https://www.daedalean.ai/certification/approach

[^148]:	https://www.protect.airbus.com/project-mleap/

[^149]:	https://www.daedalean.ai/certification/ailumina-vista

---
[TAI home](https://github.com/jwna21/TrustAI/wiki)
[TAI 자료실](https://github.com/jwna21/TrustAI/wiki/%EC%9E%90%EB%A3%8C%EC%8B%A4)
[TAI 보고서](https://github.com/jwna21/TrustAI/wiki/TAI%EB%B3%B4%EA%B3%A0%EC%84%9C)
