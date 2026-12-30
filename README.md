**Python Backend / Applied AI**

Python과 FastAPI를 중심으로 백엔드 개발과 응용 AI를 학습합니다.

## Personal Projects

### [Rehearsal Planner](https://github.com/alsgh2030/rehearsal-planner)
**2026.12 · 개인 프로젝트 · MVP**

합주 멤버의 가능 시간을 모아 가장 많은 인원이 참석할 수 있는 일정을 추천하는 서비스입니다.

- 30분 단위 연속 가능 시간 계산 및 참석 인원 기준 추천 로직
- 시간 선택 UI, 추천 일정 생성, MySQL 저장 및 링크 조회 구현

`React` `FastAPI` `MySQL` `SQLAlchemy`

### [AI Class Q&A](https://github.com/alsgh2030/ai-class-qa)
**2026.12 · 개인 프로젝트 · MVP**

PDF·TXT를 등록하고 문서 검색 결과를 바탕으로 답변과 출처를 제공하는 로컬 RAG 웹서비스입니다.

- 문서 로딩·청크 분할, Ollama Nomic 임베딩 및 Chroma 벡터 검색 구현
- Qwen 사전학습 모델 로컬 추론, 근거 기반 프롬프트 및 FastAPI 질문 API 구현
- React 업로드·질문 UI 연결, 실제 모델 응답과 브라우저 연동 검증

`Python` `FastAPI` `PyTorch` `LangChain` `Ollama` `Chroma` `React`

### [Japanese Speech Coach](https://github.com/alsgh2030/japanese-speech-coach)
**2026.12 · 개인 프로젝트 · 개발 중**

일상 일본어의 문법·표현, 피치 악센트와 문장 억양을 연습하는 음성 학습 서비스입니다.

- WAV 음성 로드·재생, 샘플레이트 및 녹음 길이 확인
- Librosa pYIN 기반 기본 주파수(F0) 추출, 파형·F0 시각화 및 Jupyter 실행 검증
- 다음 단계: Whisper 일본어 전사, 문법·표현 피드백, 기준 음성과 억양 비교

[음성 분석 실습 노트북](https://github.com/alsgh2030/japanese-speech-coach/blob/main/notebooks/01_speech_analysis.ipynb)

`Python` `Librosa` `NumPy` `Matplotlib` `Jupyter` `FastAPI`

## Team Projects

### [Python Console RPG](https://github.com/jin0105/mini-teamproject)
**2026.09 · 팀 프로젝트**

터미널에서 실행되는 텍스트 기반 RPG 게임입니다.

- 담당: 게임 내 상점 및 사우나 기능 구현

`Python`

### [React Team Project](https://github.com/alsgh2030/react-team-project)
**2026.10 · 팀 프로젝트**

영화 검색·감상평·별점·회원 페이지를 제공하는 영화 리뷰 웹앱입니다.

- 담당: 영화 제목 검색 및 자동완성, 다크 모드, 0.5점 단위 별점
- 영화 상세 화면 연동, 리뷰 페이지 이동 및 삭제 오류 수정

`React` `React Router` `Tailwind CSS` `Vite`

### [Nakwon Records](https://github.com/PerfumesYung/Record_Team_Project)
**2026.11–12 · 팀 프로젝트**

앨범을 탐색하고 구매할 수 있는 온라인 레코드 쇼핑몰입니다.

- 담당: 장바구니 담기·수량 변경·삭제, 주문서 및 주문 내역 화면
- 주문 생성·조회·취소 API와 취소 시 재고 복구 처리

`React` `FastAPI` `MySQL` `SQLAlchemy`

## Tech stack

| Backend | Frontend | AI & Data |
| :--- | :--- | :--- |
| Python · FastAPI | JavaScript · React | PyTorch · scikit-learn |
| MySQL · SQLAlchemy | Vite · Tailwind CSS | Pandas · NumPy · Transformers |
| REST API · Pydantic | Axios · Lucide | LangChain · Ollama · Chroma |
| | | Librosa · Matplotlib · Jupyter |

Git · Linux · Docker

<sub>Learning by building, testing, and understanding the code.</sub>
