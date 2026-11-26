---
publish: true
title: References
tags:
  - references
  - web
  - ui-ux
  - architecture
---

내가 서비스를 직접 만들거나 설계할 때 참고할 완성도 높은 프로덕트의 UI/UX, 인터랙션, 시스템 아키텍처 벤치마킹 모음.

---

## 📌 주요 벤치마킹 영역
* **System Architecture**: 웹 기반 실시간 협업(Figma CRDT), 엣지 라우팅, 계층별 테스트 전략
* **B2B SaaS UX**: 키보드 단축키 인터랙션(Linear), 결제 및 에러 피드백(Stripe), 대시보드 온보딩
* **Web Interaction**: 마이크로 인터랙션, 다크 모드 시각 계층, 타이포그래피

---

## 📖 추천 아티클 & 아키텍처 분석
* 📱 **[[references/free-ui-screenshot-libraries|Mobbin 유료화 대안: 무료 UI/UX 스크린샷 & 유저 플로우 라이브러리 8선]]**: Pixlpin, Banani, VP0 등 목적별(풀 플로우, AI 코드 추출, 국내 앱, 마이크로 인터랙션) 무료 UI 레퍼런스 큐레이션
* 🎨 **[[references/ai-design-systems|AI 시대의 React 디자인 시스템 6선: Astryx부터 MUI까지]]**: Agent-Ready(MCP·CLI·`llms.txt`) 관점에서 비교한 주요 React UI 디자인 시스템 & 실전 선택 가이드 (스크린샷 포함)
* 📐 **[[references/state-diagram|상태 다이어그램(State Diagram): 기획과 화면의 구멍을 없애는 설계도]]**: 엣지 케이스와 화면 에러 상태를 사전에 박멸하는 실전 상태 모델링 가이드
* 🏛️ **[[references/test-pyramid-strategy|테스트 피라미드는 왜 여전히 유효한가: 실제 QA로 뜯어본 계층별 테스트 전략]]**: 초기 B2B 멀티테넌트 SaaS의 14건 결함 분석과 계층별 방어선 구축 가이드
