

# Daedalean 프로젝트 개요
## 회사 및 기술 개요
Daedalean은 스위스 취리히 기반 항공 인공지능 벤처로, “AI-강화 항공전자(avionics) 시스템”을 설계하며 **“certifiable, trustworthy and reliable AI-based avionics systems”**을 목표로 하고 있습니다.[ Daedalean+2Aviation International News+2](https://www.daedalean.ai/?utm_source=chatgpt.com)


주요 응용기능으로는 “시각기반 트래픽 탐지(visual traffic detection)”, “착륙장소 추천 및 착륙 유도(landing site finder)”, “비협조 비행체 탐지(non-cooperative traffic)” 등이 포함되어 있습니다.[ Daedalean+1](https://www.daedalean.ai/tpost/8g1nlh6om1-high-performance-low-swap-and-certifiabl?utm_source=chatgpt.com)


인증 준비 측면에서, EASA(European Union Aviation Safety Agency) 및 FAA(Federal Aviation Administration) 양쪽과 STC(Supplemental Type Certificate) 또는 유사 인증절차 진입중인 것으로 알려져 있습니다.[ Daedalean+2Aviation International News+2](https://www.daedalean.ai/certification/ailumina-vista?utm_source=chatgpt.com)

## 인증 준비 및 개발 흐름
Data-driven ML/NN(신경망) 기반 시스템임에도 불구하고, 항공전자 시스템의 전통적인 설계보증(Design Assurance) 흐름을 준수하고자 내부 개발절차를 체계화하고 있습니다. 예컨대 DO-178C/DO-254 수준의 문서·검증·품질절차를 AI/ML 기능 주위에 마련했다는 언급이 있습니다.[ Daedalean+1](https://www.daedalean.ai/tpost/h9t6it5yj1-behind-the-scenes-ensuring-safety-and-ce?utm_source=chatgpt.com)

사례로, Daedalean의 Ailumina Vista visual traffic detection system이 CS 23/CS 27 등 항공기 인증분류 아래 EASA 및 FAA와 STC 준비 중이라는 발표가 있습니다.[ Daedalean](https://www.daedalean.ai/certification/ailumina-vista?utm_source=chatgpt.com)

또한 산업협업 측면에서 Moog, Leonardo, AEE Aircraft Electronic Engineering GmbH 등 항공전자 및 시스템 통합기업과 제휴하여 비행시험 및 시스템 통합검증을 진행 중입니다.[ Vertical Mag+1](https://verticalmag.com/press-releases/daedalean-aee-aircraft-electronic-engineering-gmbh-partner-in-ai-driven-avionics-development/?utm_source=chatgpt.com)

## 7대 TAI 요구사항 대비 Daedalean의 추진 현황
아래는 EU에서 제시한 7대 Trustworthy AI 요구사항을 기준으로, Daedalean이 공개한 정보에서 확인 가능한 대응 요소를 정리한 것입니다.

 요구사항 | Daedalean의 대응 요소 | 비고
-- | -- | --
① 인간 주체성·감독성 (Human agency & oversight) | 조종사/운항자 보조형 AI로 설계됨 (“상황인식 → 조종사 결단 보조”)[ Daedalean+1](https://www.daedalean.ai/tpost/8g1nlh6om1-high-performance-low-swap-and-certifiabl?utm_source=chatgpt.com) | 완전 자동화가 아니라 인간-AI 팀(HAT) 형태임
② 기술적 견고성·안전성 (Technical robustness & safety) | ML/NN 기능이 안전중요 시스템 맥락에서 검증되도록 설계됨. 문서화된 개발·검증 절차 존재[ Daedalean+1](https://www.daedalean.ai/tpost/h9t6it5yj1-behind-the-scenes-ensuring-safety-and-ce?utm_source=chatgpt.com)|아직 최종 인증완료 단계는 아님
③ 프라이버시·데이터 거버넌스 (Privacy & data governance)|명시된 내용은 제한적이나, 데이터 품질·훈련데이터 구조·검증데이터 분리 등 언급됨[ Daedalean](https://www.daedalean.ai/certification/approach?utm_source=chatgpt.com)|개인정보/데이터 거버넌스 측면에 대한 공개된 자료는 적음
④ 투명성 (Transparency)|문서화된 개발·검증 프로세스를 강조하고 있으며, 규제기관과의 협업 내역 공개됨[ Daedalean](https://www.daedalean.ai/certification/ailumina-vista?utm_source=chatgpt.com)|설명가능성(XAI) 기능에 대한 세부 공개는 제한적
⑤ 다양성·공정성 (Diversity, non-discrimination & fairness)|직접적인 언급은 자료상 적음. 다만 “비협조 비행체 탐지” 등 다양한 환경 대응 능력 강조됨[ airmedandrescue.com](https://www.airmedandrescue.com/latest/news/daedalean-announces-integration-its-ai-enabled-avionics-systems?utm_source=chatgpt.com)|공정성·편향에 대한 체계적 접근은 아직 명시적이지 않음
⑥ 사회·환경적 복지 (Societal & environmental well-being)|항공안전 향상을 통한 공공이익 측면을 강조함 (“조종사의 부담 감소, 비협조 트래픽 탐지”)[ Aviation International News](https://www.ainonline.com/aviation-news/general-aviation/2025-06-03/situational-intelligence-certifiable-ai-empowering-pilots?utm_source=chatgpt.com)|환경지표(배출/소음) 등은 공개적 자료 없음
⑦ 책임성 (Accountability)|인증 준비 프로세스에서 규제기관과 단계적 협업 + 문서화 강조됨 (“SOI audits”, “공인 절차 준비”)[ Daedalean](https://www.daedalean.ai/certification/ailumina-vista?utm_source=chatgpt.com)|내부 책임구조나 투명한 내부 거버넌스에 관한 세부는 공개되지 않음

시사점 및 제언
Daedalean은 항공전자 AI 응용 분야에서 실질적 인증 흐름을 추진 중인 대표적 사례로, “AI 기반 항공전자 기능을 인증 가능한 형태로 만들겠다”는 전략을 분명히 제시하고 있습니다.

다만, 7대 TAI 요구사항 전부에 대해 공개된 증거나 세부절차가 완비된 상태는 아니며, 특히 공정성(Fairness), 환경 복지(Well-being), 프라이버시(Data Governance) 측면에서는 정보가 상대적으로 부족합니다.

연구·표준화 관점에서 보면, Daedalean이 활용한 “데이터 품질/훈련-추론환경 연속성/문서화된 설계보증체계” 등의 접근은 우리 연구 분야에서도 매우 참고가 됩니다.


따라서 본교의 신인성·신뢰성 연구에서는 다음을 고려하는 것이 좋습니다:

Daedalean의 인증 준비체계(예: SOI audit 단계, ML-NN 설계보증 문서) 자료 수집 및 분석

7대 TAI 요구사항 중 미공개 영역(예: 공정성, 환경)과 Daedalean이 갖는 갭을 정리하고, 이에 대한 보완방법 제안

우리 연구가 제안하는 **디지털 트윈 기반 신인성 보증체계(DT-DAF)**와 Daedalean의 실제 흐름을 비교하여 실무 적용 가능성 및 차별점 도출


좋습니다. 아래는 Concepts of Design Assurance for Neural Networks (CoDANN) 및 CoDANN II 프로젝트의 핵심 요약, 주요 항목별 체크리스트 초안 및 7대 TAI 요구사항과의 대응 가능성 분석입니다. 이후 귀하의 논문이나 연구 설계에 바로 활용 가능한 형태입니다.

---

## 1. CoDANN I / CoDANN II 프로젝트 요약

### CoDANN I

* 명칭: Concepts of Design Assurance for Neural Networks (CoDANN) – EASA + Daedalean AG 공동 파일럿 프로젝트. ([EASA][1])
* 기간/출판: 2020년 3월 공표. ([EASA][2])
* 목적: 안전중요 항공전자 시스템에서 신경망(Neural Networks, NN)/머신러닝(ML)을 사용할 때 기존 설계보증(Development Assurance, DA) 체계가 갖지 못한 리스크(데이터 대표성, 일반화, 블랙박스성 등)를 어떻게 보완할지 탐색. ([sUAS News][3])
* 주요 산출물/핵심 개념:

  * “학습보증(Learning Assurance)” 개념 도입—데이터→모델→추론환경의 전주기 보증 모델. ([EASA][1])
  * W-자형(W-shaped) 개발보증 사이클 제안(기존 V-모델 한계에 대응) ([Daedalean][4])
* 한계/미해결 과제: 구현·추론환경(하드웨어/소프트웨어)적용, 설명가능성(Explainability) 적용 방법, 운영환경 드리프트 대응 등이 추가 연구 필요로 지적됨. ([EASA][1])
* 적용 예시: 착륙장 비전시스템(Visual Landing Guidance) 케이스 스터디 포함. ([sUAS News][3])

### CoDANN II

* 명칭: Concepts of Design Assurance for Neural Networks II – EASA + Daedalean 공동 후속 연구. ([EASA][5])
* 출판: 2021년 5월 측후반 공개. ([Daedalean][6])
* 목적: CoDANN I에서 남겨둔 과제 해결 및 학습보증 개념의 성숙화. 특히 구현/추론환경(Inference)·설명가능성·시스템 안전평가 통합 측면. ([Skybrary][7])
* 주요 산출물/핵심 개념:

  * W-모델의 “구현 및 추론(Implementation & Inference)” 단계 상세화. ([Avionics International][8])
  * 설명가능성(Explainability)의 역할 정의 및 데이터셋/하드웨어 리스크 평가 확대. ([EASA][5])
  * 안전평가(Safety Assessment) 절차에서 ML/NN 통합 시 리스크 식별 및 정량화 제안. ([Skybrary][7])
* 특징: 항공기 인증체계와의 접점 탐색(예: GPU/FPGA 사용 시 인증 리스크). ([EASA][5])

---

## 2. 체크리스트 초안: CoDANN 기반 ML/AI 시스템 설계보증

아래는 CoDANN I/II 보고서 및 관련 문헌을 바탕으로 한 체크리스트 형태입니다. 논문이나 실무 적용 시 검증 항목으로 활용할 수 있습니다.

| 단계              | 체크 항목                                 | 설명                                            |
| --------------- | ------------------------------------- | --------------------------------------------- |
| **요구사항 정의**     | • 시스템 기능 요구사항 명세화                     | ML/NN 사용 목적과 기대값을 정량 및 구조화해야 함                |
|                 | • 운영설계영역(ODD) 정의                      | 항공/자동차 등 적용 환경·범위 명시                          |
| **데이터셋 설계**     | • 데이터 대표성 확보                          | 운영환경을 충분히 반영하는 학습/검증/시험 데이터 확보 필요 ([EASA][1]) |
|                 | • 데이터 편향(Bias) 검토 및 완화                | 극단값, 희귀 케이스 등이 누락되지 않도록 설계                    |
|                 | • 학습/검증/시험 데이터 독립성 유지                 | 학습셋과 검증/시험셋 간 중복·의존 방지                        |
| **모델 설계 및 학습**  | • 모델 구조 및 하이퍼파라미터 명세                  | 학습환경·모델버전·훈련기록 문서화                            |
|                 | • 일반화 보증(Generalisation Guarantee) 계획 | 미학습 데이터 대비 성능 일관성 확보 ([EASA][1])              |
|                 | • 강건성(Robustness) 설계                  | 외란, 노이즈, 왜곡, 드리프트 대응 설계 포함                    |
| **추론·운용환경**     | • 하드웨어/소프트웨어 플랫폼 명세                   | COTS GPU/FPGA/ASIC 리스크 식별 ([EASA][5])         |
|                 | • 실시간성/메모리/성능 제약 고려                   | 항공전자 환경 특성 반영                                 |
|                 | • 설명가능성 설계 및 인터페이스                    | XAI 적용 여부 및 인간 감독자 인터페이스 명시                   |
| **검증·시험**       | • 학습 주입 오류(Fault injection) 및 시나리오 검증 | W-모델 상 “하강계단” 검증체계 구현 ([Daedalean][6])        |
|                 | • 내부 검증/외부 시험 독립성 확보                  | 모델 일관성·재현 가능성 확보                              |
|                 | • 안전평가 리스크 매트릭스 확보                    | ML/NN 통합 후 시스템 리스크 정량화 포함                     |
| **운용 후 모니터링**   | • 모델 성능 저하/드리프트 감지 체계                 | 데이터·환경 변화에 대응                                 |
|                 | • 변경이력 및 재인증 절차 마련                    | 구성관리 및 감사가능성 확보                               |
| **문서화 및 증거패키지** | • 요구-시험-결과 매핑 문서화                     | 추적가능한 자료 구성                                   |
|                 | • 로그 및 증거보존 체계 구축                     | 인증기관 제출 가능하게 설계                               |

---

## 3. 7대 TAI 요구사항과 CoDANN 체크리스트 연계

아래 매핑은 7대 TAI(Trustworthy AI) 요구사항과 위 체크리스트 항목을 연계한 해석입니다.

| TAI 요구사항             | CoDANN 체크리스트 항목         | 비고                                   |
| -------------------- | ----------------------- | ------------------------------------ |
| **① 인간 주체성·감독성**     | 설명가능성 설계·운용환경 인터페이스 항목  | XAI 및 인간-AI 팀(HAT) 모델을 통해 구현 가능      |
| **② 기술적 견고성·안전성**    | 강건성 설계·학습주입 시험·리스크 매트릭스 | CoDANN II가 강건성·하드웨어 리스크를 집중 다룸       |
| **③ 프라이버시·데이터 거버넌스** | 데이터 대표성·편향검토·데이터 관리체계   | 직접적으로 많이 논의되진 않았으나 체크리스트로 포함 가능      |
| **④ 투명성**            | 요구-시험-결과 매핑 문서·로그 보존    | 문서화·증거보존을 통한 감사가능성 확보                |
| **⑤ 다양성·공정성**        | 데이터 편향검토·모델 일반화 보증      | CoDANN에서는 편향·분포검토 항목 언급됨 ([EASA][1]) |
| **⑥ 사회·환경적 복지**      | 운용환경 정의(ODD)·운용후 모니터링   | 항공 특성상 안전·이익 측면으로 해석 가능              |
| **⑦ 책임성**            | 변경이력·재인증절차·구성관리체계       | “문서화 및 증거패키지” 항목이 활용됨                |

---

## 4. 활용 제언

* 이 체크리스트를 귀하의 논문이나 연구 설계의 **부록으로 삽입**하면 “CoDANN 기반 검증항목”임을 명시해 신뢰도를 높일 수 있습니다.
* 논문 본문 혹은 표로 **TAI 요구사항 ↔ 체크리스트 ↔ 실증지표** 형태로 정리하면 독자 및 인증기관에 명확한 흐름을 제시할 수 있습니다.
* 또한, 귀하가 제안하신 **디지털 트윈 기반 보증체계(DT-DAF)**와 이 체크리스트를 병합하여 “DT-모델링 → CoDANN 체크리스트/지표 → 증거패키지” 흐름을 설계하면 매우 설득력 있는 구조가 됩니다.

---

필요하시면 체크리스트를 **엑셀파일(.xlsx)** 형태로도 제공해 드릴 수 있고, 각 항목에 대해 **정량 지표 예시(탐지율, 오류율, 재훈련 주기 등)**를 추가해 드릴 수도 있습니다. 그렇게 준비해드릴까요?

[1]: https://www.easa.europa.eu/en/document-library/general-publications/concepts-design-assurance-neural-networks-codann?utm_source=chatgpt.com "Concepts of Design Assurance for Neural Networks (CoDANN) - EASA"
[2]: https://www.easa.europa.eu/sites/default/files/dfu/EASA-DDLN-Concepts-of-Design-Assurance-for-Neural-Networks-CoDANN.pdf?utm_source=chatgpt.com "[PDF] Concepts of Design Assurance for Neural Networks (CoDANN) - EASA"
[3]: https://www.suasnews.com/2020/04/easa-and-daedalean-created-concepts-of-design-assurance-for-neural-networks/?utm_source=chatgpt.com "EASA and Daedalean Created Concepts of Design Assurance for ..."
[4]: https://www.daedalean.ai/tpost/pxl6ih0yc1-explaining-w-shaped-learning-assurance?utm_source=chatgpt.com "Explaining W-shaped Learning Assurance - Daedalean AI"
[5]: https://www.easa.europa.eu/en/document-library/general-publications/concepts-design-assurance-neural-networks-codann-ii?utm_source=chatgpt.com "Concepts of Design Assurance for Neural Networks (CoDANN) II"
[6]: https://www.daedalean.ai/tpost/mou9nieca1-neural-networks-design-assurance-with-ea?utm_source=chatgpt.com "Neural Networks Design Assurance with EASA: The Second Report ..."
[7]: https://skybrary.aero/bookshelf/concepts-design-assurance-neural-networks-codann-ii-public-extract?utm_source=chatgpt.com "Concepts of Design Assurance for Neural Networks (CoDANN) II ..."
[8]: https://www.aviationtoday.com/2021/05/24/second-easa-joint-report-explains-key-elements-w-development-model-machine-learning-avionics-software/?utm_source=chatgpt.com "Second EASA Joint Report Explains Key Elements of W ..."

---
[TAI home](https://github.com/jwna21/TrustAI/wiki)
[TAI 자료실](https://github.com/jwna21/TrustAI/wiki/%EC%9E%90%EB%A3%8C%EC%8B%A4)
[TAI 보고서](https://github.com/jwna21/TrustAI/wiki/TAI%EB%B3%B4%EA%B3%A0%EC%84%9C)



