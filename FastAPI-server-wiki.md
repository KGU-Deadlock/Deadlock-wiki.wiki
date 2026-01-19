# STT Model List Up

## 유료 모델
### Google cloud
> 매월 한시간 무료 그 이후 결제 필요
### Naver Clover

## 무료 모델
### OpenAI - whisper
한국어 지원, WER : 10.32
### Nvidia - canary
한국어 지원 x, WER : 5.63(현재 OpenSource 모델 중 가장 정확성이 좋음)

** WER(Word Error Rate, 단어 오차율) : 사람이 말한 문장과 AI가 인식한 문장의 편집 거리를 계산하여 나타내는 지표(낮을수록 좋음)**

# LLM Model List Up

## 유료 모델
### GPT-4o-mini
일반 문제 채점, 간단한 텍스트 피드백 용도
### DeepSeek-V3
복잡한 CS 개념 설명, 모의면접 로직 용도
## 무료 모델
### Gemini 1.5 Flash
분당 15회, 분당 100만 토큰까지 무료

# MVP

## 속도 빠른 무료 모델들로 핵심 로직 구현
### STT : ETRI API, Groq Whisper(무료티어)
### LLM : Gemini 1.5 Flash


