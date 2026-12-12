<!-- ky-reader:start -->
<p align="center"><a href="../../../README.md"><img src="../../../assets/ky/mark.svg" alt="Home" width="24"/></a> &nbsp; <a href="DMF_%EC%A0%81%EC%9A%A9%EB%B3%B4%EA%B3%A0%EC%84%9C.md">한국어</a> &nbsp; · &nbsp; <a href="../../../en/README.md">English overview</a> &nbsp; · &nbsp; <a href="https://puvkid.github.io/PUVKID/?lang=ko#project=Indoor-Air-Monitor-Project&amp;view=doc&amp;file=DMF+%EC%A0%81%EC%9A%A9%2F1%EC%B0%A8%2F%EC%8B%A4%ED%96%89%EA%B2%B0%EA%B3%BC%2FDMF_%EC%A0%81%EC%9A%A9%EB%B3%B4%EA%B3%A0%EC%84%9C.md"><strong>웹에서 보기 ↗</strong></a></p>
<p align="center"><a href="../../../docs/%EC%9D%BD%EA%B8%B0%EC%95%88%EB%82%B4/%EB%A0%88%EB%B2%A81.md"><img src="../../../assets/ky/l1.svg" alt="Level 1 · Beginner" width="16%"/></a> <a href="../../../docs/%EC%9D%BD%EA%B8%B0%EC%95%88%EB%82%B4/%EB%A0%88%EB%B2%A82.md"><img src="../../../assets/ky/l2.svg" alt="Level 2 · Explorer" width="16%"/></a> <a href="../../../docs/%EC%9D%BD%EA%B8%B0%EC%95%88%EB%82%B4/%EB%A0%88%EB%B2%A83.md"><img src="../../../assets/ky/l3.svg" alt="Level 3 · Practitioner" width="16%"/></a> <a href="../../../docs/%EC%9D%BD%EA%B8%B0%EC%95%88%EB%82%B4/%EB%A0%88%EB%B2%A84.md"><img src="../../../assets/ky/l4.svg" alt="Level 4 · Advanced" width="16%"/></a> <a href="../../../docs/%EC%9D%BD%EA%B8%B0%EC%95%88%EB%82%B4/%EB%A0%88%EB%B2%A85.md"><img src="../../../assets/ky/l5.svg" alt="Level 5 · Expert" width="16%"/></a></p>
<p align="center"><img src="../../../assets/ky/rule.svg" alt="" width="560"/></p>
<!-- ky-reader:end -->

# ICT 안전 수업 · 공기질 프로젝트 DMF 적용보고서

ICT 안전 수업에서 개발한 실내 공기질 프로젝트의 코드와 측정 원본을 보존하고, DMF의 해시·머클·버전·Restrict·감사 라이브러리를 실제 적용했습니다.

**원본 세 파일의 바이트 보존을 검증했습니다.** v1·v2는 이번 적용 묶음에서 생성한 로컬 버전이며 기존 프로젝트 차수나 과거 편집 기록이 아닙니다.

<img src="../../../assets/ky/section.svg" width="46" height="5" alt=""/>

## 적용 대상과 흐름

| 구간 | 실제 구성 | DMF 적용 |
| :---: | :--- | :--- |
| **수집** | DHT11·AM1008W-K → Arduino → LCD·RGB LED | 원본 스케치 그대로 봉인 |
| **기록** | USB 9600 baud → Python → air_log.csv | 수집기와 CSV 원문 바이트 보존 |
| **검증** | 원본 → 스냅샷 → CSV 재분석 → 버전·감사 대조 | 로컬 실행형 적용 산출물 |

<img src="../../../assets/ky/section.svg" width="46" height="5" alt=""/>

## 실제 기록 범위

| 항목 | 관측값 | 해석 |
| :--- | ---: | :--- |
| **전체 데이터 행** | 692182 | 헤더 제외, 원본 전체 순회 |
| **유효 / 분석 제외** | 692182 / 0 | 원본은 제외 행도 그대로 보존 |
| **첫 기록 / 마지막 기록** | 2026-10-03 00:29:31 / 2026-10-14 14:44:49 | 파일 순서 기준, 시간대 미기록 |
| **1초 초과 인접 간격** | 47462 | 연속 측정 보장을 뜻하지 않음 |
| **시간 역행 / 인접 같은 시각** | 0 / 0 | 유효 행의 인접 시각 비교 |

<img src="../../../assets/ky/section.svg" width="46" height="5" alt=""/>

## 센서별 관측값

| 항목 | CSV 열 | 단위 | 숫자 행 | 결측 행 | 최솟값 | 최댓값 |
| :---: | :--- | :---: | ---: | ---: | ---: | ---: |
| **DHT 온도** | dht_temp_C | °C | 692182 | 0 | 17.1 | 27.0 |
| **DHT 상대습도** | dht_humi_pct | % | 692182 | 0 | 16.0 | 59.0 |
| **AM 온도** | am_temp_C | °C | 691887 | 295 | 0.0 | 26.9 |
| **AM 상대습도** | am_humi_pct | % | 691887 | 295 | 27.9 | 99.0 |
| **CO₂** | co2_ppm | ppm | 691887 | 295 | 813 | 2760 |
| **VOC 단계** | voc_level | 센서 단계 | 691887 | 295 | 0 | 3 |
| **PM2.5** | pm25_ugm3 | µg/m³ | 691887 | 295 | 1 | 887 |

<img src="../../../assets/ky/section.svg" width="46" height="5" alt=""/>

## 원본 보존

| 파일 | 바이트 | SHA-256 |
| :--- | ---: | :--- |
| **아두이노 코드/dht_am1008w_lcd_csv/dht_am1008w_lcd_csv.ino** | 6894 | 02f2d255b51b88ac0a281aa07fd02f084617e0a25bfb6cb92119683dd536223a |
| **CSV 파이썬 코드/pc_csv_logger.py** | 2265 | dfa31ebcbd9c9cac22ded7ebf55585364af4b969873891c12eec8bac09358dbd |
| **CSV 파이썬 코드/air_log.csv** | 34551203 | 3e3584574c83d8fe56a69d263862194f5dab620308e8b133d00eb14b4be40bcc |

<img src="../../../assets/ky/section.svg" width="46" height="5" alt=""/>

## 버전과 제한 검사

| 로컬 버전 | 실제 생성 내용 | manifest_root |
| :---: | :--- | :--- |
| **v1** | 원본 세 파일과 처리 규칙의 최초 봉인 | 1f4a09bbca53eca6e9252f94cabd63a672241e55d3314b8b2c83d12a746d6e6c |
| **v2** | 같은 원본에 실측 CSV 분석 추가 | 4c561f3c3900ec4374fc792ab2855dfbc312320b2b5c306319011e989b7de82f |

<img src="../../../assets/ky/section.svg" width="46" height="5" alt=""/>

## 프로젝트 코드 등급 재현

| 등급 | 유효 행 수 | 판정 근거 |
| :---: | ---: | :--- |
| **좋음** | 30 | 읽힌 센서 항목 중 가장 높은 코드 등급 |
| **보통** | 165 | 읽힌 센서 항목 중 가장 높은 코드 등급 |
| **나쁨** | 96 | 읽힌 센서 항목 중 가장 높은 코드 등급 |
| **매우 나쁨** | 691891 | 읽힌 센서 항목 중 가장 높은 코드 등급 |

<img src="../../../assets/ky/section.svg" width="46" height="5" alt=""/>

## 검증 범위

| 검사 | 결과 |
| :--- | :--- |
| **고정 의존성 커밋·원문 해시** | 통과 |
| **원본 3파일 크기·SHA-256** | 통과 |
| **원본·스냅샷 바이트 일치** | 통과 |
| **처리 규칙 봉인** | 통과 |
| **CSV 재분석 대조** | 통과 |
| **동일 문서·연속 버전** | 통과 |
| **manifest·seal·version 재계산** | 통과 |
| **Restrict·위험도** | 통과 |
| **모듈 포함 증명** | 통과 |
| **감사 개수·연결·고정 head** | 통과 |
| **보고서·검증 JSON 일치** | 통과 |
| **도구 생성 파일 전체 크기·SHA-256** | 통과 |

<img src="../../../assets/ky/section.svg" width="46" height="5" alt=""/>

## 감사 이력

| 순서 | 실제 작업 | UTC 작업시각 |
| :---: | :--- | :--- |
| **1** | source.snapshot | 2026-11-20T07:00:11.224669Z |
| **2** | analysis.generated | 2026-11-20T07:00:11.224669Z |

원본·처리 규칙은 IMMUTABLE_CORE, 추가 분석은 MUTABLE입니다. v1에서 v2로의 Restrict 위반은 없고 위험도 하한은 R1입니다. 이 값은 실제 사람의 승인이나 공식 배포를 뜻하지 않습니다.

숫자 통계는 저장값의 Decimal 문자열을 보존하며 결측 집계의 분모는 유효 행입니다. PDF가 함께 제공되는 경우 HTML의 별도 인쇄 파생본이며 도구 빌드·DMF 체인·파일_무결성.json 범위에서 제외됩니다.

PDF 해시는 별도 제출 파일 목록에서 확인합니다.

<img src="../../../assets/ky/section.svg" width="46" height="5" alt=""/>

## 적용 범위와 남은 한계

- 실제 센서 재측정·장치 업로드·보정 정확도를 검사한 결과가 아닙니다.
- CSV 시각에는 시간대가 없으며 기록 범위가 연속 측정을 뜻하지 않습니다.
- 프로젝트 LED 등급을 재현했으며 공인 안전·의료 판정을 수행하지 않습니다.
- DMF 서버·API·승인·권한·Shadow/Official 승격은 구현하지 않았습니다.
- 외부 서명·타임스탬프·WORM이 없어 증거 전체를 다시 작성할 수 있는 주체까지 탐지하지 못합니다.
- DMF 라이선스가 확인되지 않아 외부 소스를 동봉하지 않고 별도 체크아웃을 사용합니다.

<img src="../../../assets/ky/section.svg" width="46" height="5" alt=""/>

## 재현과 출처

[사용안내](../사용안내.md)에서 build·읽기 전용 verify 명령을 확인할 수 있습니다.

DMF 출처: [cf550e3b2ceb0946ba89f64e43b7d6c2f5164383](https://github.com/leecursion/DMF/tree/cf550e3b2ceb0946ba89f64e43b7d6c2f5164383). 고정 커밋의 Git blob 7개를 SHA-256으로 검증한 뒤 메모리에서 실행합니다. 작업트리 수정은 실행에 반영되지 않습니다.

파일별 원문 바이트 수와 전체 SHA-256은 [파일_무결성.json](파일_무결성.json), 모듈 포함 증명은 [모듈_증명.json](모듈_증명.json)에 있습니다.
