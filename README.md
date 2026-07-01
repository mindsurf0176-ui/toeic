# 토익 (TOEIC) 학습앱 (iOS)

TOEIC 어휘·문법(Part 5)·리스닝(LC)을 학습하는 iOS 앱. [코토바](https://github.com/mindsurf0176-ui/kotoba)의 학습 코어를 재사용해 빠르게 구축.

> 코드는 비공개(상용 앱). 이 저장소는 프로젝트 설명·스크린샷입니다.

<p>
  <img src="screenshots/01_home.png" width="200">
  <img src="screenshots/02_listening.png" width="200">
  <img src="screenshots/03_part5.png" width="200">
</p>

## 핵심
- **검증된 코어 재사용** — 코토바의 FSRS SRS·학습모드·통계 엔진을 그대로 가져와 도메인만 교체(코드 재사용 전략)
- **온디바이스 영어 음원** — LC(리스닝) 지문을 neural TTS로 기기 내 생성, 오프라인 재생
- **Part 5 문법 + 어휘 + LC** — TOEIC 유형별 문제·해설

## 기술
Swift 6 · SwiftUI · SwiftData · FSRS · ONNX Runtime(온디바이스 TTS)

## 상태
MVP 동작 (어휘 + Part 5 + LC), 코토바 파이프라인 공유
