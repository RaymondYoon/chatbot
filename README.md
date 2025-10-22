# 🧠 Local LLM Chatbot (RAG + Function Calling + SQL Integration)

> **FastAPI 기반 로컬 LLM 챗봇 시스템**  
> Hugging Face 모델(`Bllossom LLaMA 3.2 Korean`, `BAAI bge-m3`)을 로컬에서 로드하고,  
> RAG 검색・SQL 질의・Function Calling・일반 대화를 통합적으로 처리합니다.

---

## 🚀 주요 기능

| 기능 | 설명 |
|------|------|
| 💬 일반 대화 | LLaMA 3.2 기반 자연스러운 한국어 대화 |
| 🔍 RAG 검색 | FAISS + SentenceTransformer(`bge-m3`) 기반 문서 검색 및 요약 응답 |
| 🧩 Function Calling | JSON 기반 함수 호출 및 시각화 함수 실행 |
| 🗄️ SQL 질의 | 자연어 → SQL 변환 → DB 조회 → 결과 기반 NLG 응답 |
| 🧠 LoRA 어댑터 | 도메인별 어댑터 적용 및 캐싱 (선택적) |
| 📜 히스토리 관리 | `data/chat_history.json` 기반 최근 대화 저장 및 복원 |

---

## 🧱 프로젝트 구조

