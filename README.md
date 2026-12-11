# Kafka 컨슈머 지연 첫 10분 진단 · 무료 실습

같은 1분 구간에서 파티션별 끝 오프셋과 커밋 오프셋을 비교해 지연이 늘어난 이유를 추론하는 한국어 실습입니다.

[무료 샘플 ZIP](https://github.com/youdozi/kafka-lag-workbook-sample/releases/download/v1.0.0/kafka-lag-free-sample.zip)을 풀고 PDF의 문제를 먼저 읽으세요. 이어서 CSV를 스프레드시트에서 열거나 PDF 표의 수치를 직접 계산하고 마지막 쪽의 해설로 채점하세요. Kafka 설치는 필요 없습니다.

- `kafka-lag-free-sample.pdf` · 시작 안내, 사례 A, 자가 채점 해설
- `case-a.csv` · 연습용 가상 오프셋 15행

배경 설명은 [Kafka 이벤트 스트리밍 글](https://youdozi.github.io/ko/posts/2026-10-31-kafka-event-streaming/)에서 읽을 수 있습니다.
