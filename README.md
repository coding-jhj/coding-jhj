# 정환주 · AI Developer

문서 AI, 온디바이스 객체 탐지, GPU 음성 합성을 개발했습니다. Python·FastAPI로 AI 기능을 서버에 연결하고, Kotlin으로 스마트폰에서 동작하는 안내 앱을 만들었습니다.

**제8회 K-디지털 트레이닝 해커톤 장려상(고용노동부장관상)** · 슬기로운 계약생활 팀장

**핵심 기술** · `Python` `FastAPI` `RAG` `Kotlin` `YOLO / TFLite` `Qwen3 TTS`

[슬기로운 계약생활](#슬기로운-계약생활) · [VoiceGuide](#voiceguide) · [Rainbow Bridge](#rainbow-bridge)

## 대표 프로젝트

### 슬기로운 계약생활

**첫 전월세 계약 점검 웹앱** · 3인 팀장, AI/LLM 개발

사용자가 확인한 계약서 추출값을 Python 규칙 엔진에 연결했습니다. 특약에 맞는 법령 조항을 찾는 RAG와 검색 평가를 구현했습니다.

- **문서 추출 232/240 (96.7%) · 규칙 상태 판정 97/100** — 합성 문서 10건, Gemini 추출값을 판정에 사용
- **특약 근거 정밀도 66.7% → 77.8%** — 정답이 있는 특약 6건의 출처+조항 Top-3 평균, BM25 단독과 하이브리드 검색·재정렬 비교

<p><img src="assets/profile/lease-companion-02-result.png" width="360" alt="슬기로운 계약생활의 계약 점검 결과. 임대인과 등기 소유자 확인 항목, 확인 질문, 공식 근거가 표시된 화면."></p>

**사용 기술** · Python · FastAPI · Gemini API · BM25 · ChromaDB · Cohere Rerank · RAGAS

[저장소](https://github.com/coding-jhj/Lease-Companion) · [AI 구조](https://github.com/coding-jhj/Lease-Companion/blob/main/docs/architecture/ai-pipeline.md) · [평가 결과](https://github.com/coding-jhj/Lease-Companion/blob/main/ppt-assets/02-evaluation-summary.csv)

### VoiceGuide

**시각장애인 보행 보조 Android 앱** · 5인 팀장, Android 및 서버 개발

스마트폰에서 장애물을 감지해 음성과 진동으로 알리고, GPS와 탐지 이력은 Cloud Run 대시보드에 연결했습니다.

- **모델 테스트 mAP50 0.772** — YOLO11n 320 체크포인트
- **일반 안내에 5초 간격 적용** — 같은 물체에 대한 음성 반복을 줄이고, 긴급 안내는 반복 간격 제한에서 제외

<p><img src="assets/profile/voiceguide-05-dashboard.jpeg" width="560" alt="VoiceGuide 대시보드 시연. 이동 경로와 탐지된 객체의 위험도 분석을 표시한 화면."></p>

**사용 기술** · Kotlin · CameraX · YOLO · TensorFlow Lite · FastAPI · SSE · Google Cloud Run

[저장소](https://github.com/coding-jhj/VoiceGuide) · [안내 정책 코드](https://github.com/coding-jhj/VoiceGuide/commit/6b792d234dc4cf56c5a908aaea543fa1465741d0) · [모델 평가](https://github.com/coding-jhj/VoiceGuide/blob/main/docs/contest_model_evaluation_2026-05-22.md)

### Rainbow Bridge

**반려동물 추모 서비스** · 6인 팀, AI 엔지니어 및 GPU 서버 담당

Qwen3 GPU 서버를 비동기 방식으로 바꾸고, 진행 상태 조회와 실패 시 대체 TTS 경로를 연결했습니다. ChromaDB 검색과 평가 도구도 구현했습니다.

- **586자 추모 편지 1건, 204초에 합성 완료** — GPU 서버의 장문 합성 제한을 150초에서 300초로 조정한 뒤 확인
- **검색 Hit@1 12/12** — 데모 문서 15개에 대해 표현을 바꾼 질의 12개로 평가

<p><img src="assets/profile/rainbow-bridge-home.png" width="260" alt="Rainbow Bridge 사후 회복 홈. 감정 체크인, 오늘의 미션, 추모 편지, 선물함 메뉴가 표시된 화면."></p>

**사용 기술** · Python · FastAPI · Qwen3 TTS · Google Cloud TTS · Redis · ChromaDB · faster-whisper

[개인 기여 브랜치](https://github.com/mosejong/Rainbow-Bridge/tree/jeonghwanju) · [GPU 서버 코드](https://github.com/mosejong/Rainbow-Bridge/blob/jeonghwanju/ai/tts/server.py) · [검색 평가](https://github.com/mosejong/Rainbow-Bridge/blob/jeonghwanju/ai/rag/eval/README.md)
