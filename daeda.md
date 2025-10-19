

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

<meta charset="utf-8"><b style="font-weight:normal;" id="docs-internal-guid-0bdb5e21-7fff-fb02-c727-d1526ab91a93"><div dir="ltr" style="margin-left:0pt;" align="left">
요구사항 | Daedalean의 대응 요소 | 비고
-- | -- | --
① 인간 주체성·감독성 (Human agency & oversight) | 조종사/운항자 보조형 AI로 설계됨 (“상황인식 → 조종사 결단 보조”) Daedalean+1 | 완전 자동화가 아니라 인간-AI 팀(HAT) 형태임
② 기술적 견고성·안전성 (Technical robustness & safety) | ML/NN 기능이 안전중요 시스템 맥락에서 검증되도록 설계됨. 문서화된 개발·검증 절차 존재 Daedalean+1 | 아직 최종 인증완료 단계는 아님
③ 프라이버시·데이터 거버넌스 (Privacy & data governance) | 명시된 내용은 제한적이나, 데이터 품질·훈련데이터 구조·검증데이터 분리 등 언급됨 Daedalean | 개인정보/데이터 거버넌스 측면에 대한 공개된 자료는 적음
④ 투명성 (Transparency) | 문서화된 개발·검증 프로세스를 강조하고 있으며, 규제기관과의 협업 내역 공개됨 Daedalean | 설명가능성(XAI) 기능에 대한 세부 공개는 제한적

</div></b>요구사항
Daedalean의 대응 요소
비고
① 인간 주체성·감독성 (Human agency & oversight)
조종사/운항자 보조형 AI로 설계됨 (“상황인식 → 조종사 결단 보조”)[ Daedalean+1](https://www.daedalean.ai/tpost/8g1nlh6om1-high-performance-low-swap-and-certifiabl?utm_source=chatgpt.com)
완전 자동화가 아니라 인간-AI 팀(HAT) 형태임
② 기술적 견고성·안전성 (Technical robustness & safety)
ML/NN 기능이 안전중요 시스템 맥락에서 검증되도록 설계됨. 문서화된 개발·검증 절차 존재[ Daedalean+1](https://www.daedalean.ai/tpost/h9t6it5yj1-behind-the-scenes-ensuring-safety-and-ce?utm_source=chatgpt.com)
아직 최종 인증완료 단계는 아님
③ 프라이버시·데이터 거버넌스 (Privacy & data governance)
명시된 내용은 제한적이나, 데이터 품질·훈련데이터 구조·검증데이터 분리 등 언급됨[ Daedalean](https://www.daedalean.ai/certification/approach?utm_source=chatgpt.com)
개인정보/데이터 거버넌스 측면에 대한 공개된 자료는 적음
④ 투명성 (Transparency)
문서화된 개발·검증 프로세스를 강조하고 있으며, 규제기관과의 협업 내역 공개됨[ Daedalean](https://www.daedalean.ai/certification/ailumina-vista?utm_source=chatgpt.com)
설명가능성(XAI) 기능에 대한 세부 공개는 제한적


 요구사항 | Daedalean의 대응 요소 | 비고
-- | -- | --
① 인간 주체성·감독성 (Human agency & oversight) |
조종사/운항자 보조형 AI로 설계됨 (“상황인식 → 조종사 결단 보조”)[ Daedalean+1](https://www.daedalean.ai/tpost/8g1nlh6om1-high-performance-low-swap-and-certifiabl?utm_source=chatgpt.com) |
완전 자동화가 아니라 인간-AI 팀(HAT) 형태임
② 기술적 견고성·안전성 (Technical robustness & safety) |
ML/NN 기능이 안전중요 시스템 맥락에서 검증되도록 설계됨. 문서화된 개발·검증 절차 존재[ Daedalean+1](https://www.daedalean.ai/tpost/h9t6it5yj1-behind-the-scenes-ensuring-safety-and-ce?utm_source=chatgpt.com) |
아직 최종 인증완료 단계는 아님
③ 프라이버시·데이터 거버넌스 (Privacy & data governance)|
명시된 내용은 제한적이나, 데이터 품질·훈련데이터 구조·검증데이터 분리 등 언급됨[ Daedalean](https://www.daedalean.ai/certification/approach?utm_source=chatgpt.com)|
개인정보/데이터 거버넌스 측면에 대한 공개된 자료는 적음
④ 투명성 (Transparency)|
문서화된 개발·검증 프로세스를 강조하고 있으며, 규제기관과의 협업 내역 공개됨[ Daedalean](https://www.daedalean.ai/certification/ailumina-vista?utm_source=chatgpt.com)|
설명가능성(XAI) 기능에 대한 세부 공개는 제한적

⑤ 다양성·공정성 (Diversity, non-discrimination & fairness)|
직접적인 언급은 자료상 적음. 다만 “비협조 비행체 탐지” 등 다양한 환경 대응 능력 강조됨[ airmedandrescue.com](https://www.airmedandrescue.com/latest/news/daedalean-announces-integration-its-ai-enabled-avionics-systems?utm_source=chatgpt.com)|
공정성·편향에 대한 체계적 접근은 아직 명시적이지 않음
⑥ 사회·환경적 복지 (Societal & environmental well-being)|
항공안전 향상을 통한 공공이익 측면을 강조함 (“조종사의 부담 감소, 비협조 트래픽 탐지”)[ Aviation International News](https://www.ainonline.com/aviation-news/general-aviation/2025-06-03/situational-intelligence-certifiable-ai-empowering-pilots?utm_source=chatgpt.com)|
환경지표(배출/소음) 등은 공개적 자료 없음
⑦ 책임성 (Accountability)|
인증 준비 프로세스에서 규제기관과 단계적 협업 + 문서화 강조됨 (“SOI audits”, “공인 절차 준비”)[ Daedalean](https://www.daedalean.ai/certification/ailumina-vista?utm_source=chatgpt.com)|
내부 책임구조나 투명한 내부 거버넌스에 관한 세부는 공개되지 않음

