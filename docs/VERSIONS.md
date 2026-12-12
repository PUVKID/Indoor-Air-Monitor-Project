<!-- ky-reader:start -->
<p align="center"><a href="../README.md"><img src="../assets/ky/mark.svg" alt="Home" width="24"/></a> &nbsp; <a href="VERSIONS.md">한국어</a> &nbsp; · &nbsp; <a href="../en/README.md">English overview</a> &nbsp; · &nbsp; <a href="https://puvkid.github.io/PUVKID/?lang=ko#project=Indoor-Air-Monitor-Project&amp;view=doc&amp;file=docs%2FVERSIONS.md"><strong>웹에서 보기 ↗</strong></a></p>
<p align="center"><a href="%EC%9D%BD%EA%B8%B0%EC%95%88%EB%82%B4/%EB%A0%88%EB%B2%A81.md"><img src="../assets/ky/l1.svg" alt="Level 1 · Beginner" width="16%"/></a> <a href="%EC%9D%BD%EA%B8%B0%EC%95%88%EB%82%B4/%EB%A0%88%EB%B2%A82.md"><img src="../assets/ky/l2.svg" alt="Level 2 · Explorer" width="16%"/></a> <a href="%EC%9D%BD%EA%B8%B0%EC%95%88%EB%82%B4/%EB%A0%88%EB%B2%A83.md"><img src="../assets/ky/l3.svg" alt="Level 3 · Practitioner" width="16%"/></a> <a href="%EC%9D%BD%EA%B8%B0%EC%95%88%EB%82%B4/%EB%A0%88%EB%B2%A84.md"><img src="../assets/ky/l4.svg" alt="Level 4 · Advanced" width="16%"/></a> <a href="%EC%9D%BD%EA%B8%B0%EC%95%88%EB%82%B4/%EB%A0%88%EB%B2%A85.md"><img src="../assets/ky/l5.svg" alt="Level 5 · Expert" width="16%"/></a></p>
<p align="center"><img src="../assets/ky/rule.svg" alt="" width="560"/></p>
<!-- ky-reader:end -->

<a name="️-현재-공개-자료"></a>

# 현재 공개 자료

| 차수·위치 | 파일 수 | 자료 |
| :---: | ---: | :---: |
| **코드 1차** | 3 | [열기](../%EC%BD%94%EB%93%9C/1%EC%B0%A8) |
| **코드 최종** | 6 | [열기](../%EC%BD%94%EB%93%9C/%EC%B5%9C%EC%A2%85) |

[모든 차수·파일별 차이](REVISION_INDEX.md)를 함께 확인할 수 있습니다. 표의 파일 수는 각 경로의 전체 공개 파일입니다.

<a name="-차수별-의미와-근거"></a>

<img src="../assets/ky/section.svg" width="46" height="5" alt=""/>

## 차수별 의미와 근거

| 차수 | 실제 경로 | 목적과 내용 | 근거 |
| :---: | :--- | :--- | :---: |
| **[1차](versions/first.md)** | `코드/1차` | DHT11 온습도 두 값의 측정·표시·PC 기록을 연결합니다. | [자료](../%EC%BD%94%EB%93%9C/1%EC%B0%A8/dht_lcd_rgb_csv/dht_lcd_rgb_csv.ino) |
| **[최종](versions/latest.md)** | `코드/최종` | AM1008W-K를 더해 일곱 센서 값과 세 LCD 화면·종합 RGB 등급을 구성합니다. | [자료](../%EC%BD%94%EB%93%9C/%EC%B5%9C%EC%A2%85/%EC%95%84%EB%91%90%EC%9D%B4%EB%85%B8%20%EC%BD%94%EB%93%9C/dht_am1008w_lcd_csv/dht_am1008w_lcd_csv.ino) |

각 안내는 자료의 역할과 실행·평가 범위를 설명합니다. 새 실험은 수행하지 않았습니다.

<a name="️-코드-기능-비교"></a>

<img src="../assets/ky/section.svg" width="46" height="5" alt=""/>

## 코드 기능 비교

| 항목 | 코드/1차 | 코드/최종 |
| :---: | :--- | :--- |
| **센서와 표시** | DHT11 온습도·LCD·온도에 따른 RGB | DHT11과 AM1008W-K, LCD 세 화면 순환·센서별 최악 등급 RGB |
| **시리얼·저장** | 두 값을 전송하고 `dht_log.csv`에 시간과 함께 기록 | 일곱 값의 형식을 검사하고 `air_log.csv`에 시간과 함께 기록 |
| **실패 처리** | 센서 읽기 실패 시 전송하지 않음 | 센서 실패는 해당 열을 비워 표현하고 전부 빈 행은 저장하지 않음 |

[1차 스케치](../코드/1차/dht_lcd_rgb_csv/dht_lcd_rgb_csv.ino) · [최종 스케치](../코드/최종/아두이노%20코드/dht_am1008w_lcd_csv/dht_am1008w_lcd_csv.ino) · [최종 수집기](../코드/최종/CSV%20파이썬%20코드/pc_csv_logger.py). 1차 COM3와 최종 COM4는 코드의 기본 설정이며 연결 포트에 맞춰 확인해야 합니다.


<a name="-연구개발-자료"></a>

<img src="../assets/ky/section.svg" width="46" height="5" alt=""/>

## 연구·개발 자료

**자료와 안내:** [1차](versions/first.md)

**자료의 성격:** 센서 초기 구현

**구체적인 차이와 연결:** 온습도 두 필드가 최종의 일곱 센서 필드로 확장되는 출발점입니다.

**자료와 안내:** [최종](versions/latest.md)

**자료의 성격:** 센서 통합 구현

**구체적인 차이와 연결:** 센서 두 필드 →일곱 필드, 단순 열 개수 검사 →값 형식 검사, dht_log.csv →air_log.csv로 바뀝니다. 기존 CSV를 덮어 쓰는 마이그레이션은 아닙니다.


각 안내에는 해당 주장의 파일·함수·노트북 셀 또는 원고 쪽수를 연결했습니다. 위 파일 수 표의 경로 비교와 이 표의 의미 비교는 집계 단위가 다릅니다.
