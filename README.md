# ORNEO

금융, 주거, 학습 목표를 세우고 매일의 선택을 기록하며 관리하는 웹 서비스입니다.<br>
공공 데이터와 LLM을 활용해 의사결정에 필요한 정보를 함께 제공합니다.

## 기간

- 2026.04 ~ 2026.05

## 주요 기능

- 대시보드
  - 목표 진행률과 기록 습관을 종합한 점수
  - 오늘 할 일과 핵심 질문 추천
- 의사결정 일지
  - 결정의 배경을 기록하고 나중에 복기
  - AI 요약과 선택지별 시나리오 비교
- 뉴스 브리핑
  - 한국과 미국 시장의 산업별 뉴스 분석
  - 분석 과정을 실시간으로 표시
- 공공 데이터
  - 아파트 실거래가
  - 기업 공시
  - K-MOOC 강좌
- 주간 리포트
  - 한 주의 목표와 기록을 정리해 자동 생성

## 구성

- `frontend`
  - Next.js 화면
- `backend`
  - Django API
  - Celery 예약 작업
- `ai_service`
  - FastAPI 기반 AI 서버
  - LangGraph 뉴스 분석

## 사용 기술

- 화면
  - Next.js
  - TypeScript
  - Tailwind CSS
- 서버
  - Django
  - FastAPI
  - Celery
- 데이터
  - PostgreSQL
  - Redis
- LLM
  - Ollama
  - LangGraph
- 실행 환경
  - Docker Compose

## 실행

`.env.example`을 `.env`로 복사하고 필요한 값을 설정합니다.

```
./dc.sh dev build
./dc.sh dev up
./dc.sh dev migrate
```
