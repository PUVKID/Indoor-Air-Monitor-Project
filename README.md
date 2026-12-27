<!-- ky-reader:start -->
<a name="indoor-air-monitor-project"></a>
<p><a href="https://puvkid.github.io/PUVKID/?lang=ko#project=Indoor-Air-Monitor-Project"><img alt="PUVKID" src="https://raw.githubusercontent.com/PUVKID/PUVKID/main/assets/pages-style/v1/logo.svg" width="38" /></a></p>
<h1 id="project-title">실내 공기질 모니터링</h1>

<!-- portfolio-doc-nav:start -->

[한국어](README.md) · [English](en/README.md) · [포트폴리오에서 보기 ↗](https://puvkid.github.io/PUVKID/?lang=ko#project=Indoor-Air-Monitor-Project&view=rounds)

**읽기 수준** · [1 입문](docs/%EC%9D%BD%EA%B8%B0%EC%95%88%EB%82%B4/%EB%A0%88%EB%B2%A81.md) · [2 초급](docs/%EC%9D%BD%EA%B8%B0%EC%95%88%EB%82%B4/%EB%A0%88%EB%B2%A82.md) · [3 중급](docs/%EC%9D%BD%EA%B8%B0%EC%95%88%EB%82%B4/%EB%A0%88%EB%B2%A83.md) · [4 고급](docs/%EC%9D%BD%EA%B8%B0%EC%95%88%EB%82%B4/%EB%A0%88%EB%B2%A84.md) · [5 전문가](docs/%EC%9D%BD%EA%B8%B0%EC%95%88%EB%82%B4/%EB%A0%88%EB%B2%A85.md)

<!-- portfolio-doc-nav:end -->
<p>온습도와 공기질을 측정하고 실시간 표시와 CSV 기록을 연결합니다.</p>
<p><a href="https://puvkid.github.io/PUVKID/?lang=ko#project=Indoor-Air-Monitor-Project">포트폴리오에서 보기 ↗</a> &nbsp;·&nbsp; <a href="https://puvkid.github.io/PUVKID/?lang=ko#project=Indoor-Air-Monitor-Project&amp;view=rounds">전체 차수</a> &nbsp;·&nbsp; <a href="https://puvkid.github.io/PUVKID/?lang=ko#project=Indoor-Air-Monitor-Project&amp;view=docs">문서</a> &nbsp;·&nbsp; <a href="README.md">한국어</a> &nbsp;·&nbsp; <a href="en/README.md">English</a></p>
<p><picture><source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/PUVKID/PUVKID/main/assets/pages-style/v1/Indoor-Air-Monitor-Project-dark.svg" /><img alt="온습도·공기질 센서 → Arduino 측정 → LCD·RGB LED → 시리얼 데이터 수신 → 시간과 함께 CSV 저장" src="https://raw.githubusercontent.com/PUVKID/PUVKID/main/assets/pages-style/v1/Indoor-Air-Monitor-Project-light.svg" width="540" /></picture></p>
<p>온습도·공기질 센서 → Arduino 측정 → LCD·RGB LED → 시리얼 데이터 수신 → 시간과 함께 CSV 저장</p>
<p><strong>읽기 수준</strong> &nbsp; <a href="docs/%EC%9D%BD%EA%B8%B0%EC%95%88%EB%82%B4/%EB%A0%88%EB%B2%A81.md">1 입문</a> &nbsp;·&nbsp; <a href="docs/%EC%9D%BD%EA%B8%B0%EC%95%88%EB%82%B4/%EB%A0%88%EB%B2%A82.md">2 초급</a> &nbsp;·&nbsp; <a href="docs/%EC%9D%BD%EA%B8%B0%EC%95%88%EB%82%B4/%EB%A0%88%EB%B2%A83.md">3 중급</a> &nbsp;·&nbsp; <a href="docs/%EC%9D%BD%EA%B8%B0%EC%95%88%EB%82%B4/%EB%A0%88%EB%B2%A84.md">4 고급</a> &nbsp;·&nbsp; <a href="docs/%EC%9D%BD%EA%B8%B0%EC%95%88%EB%82%B4/%EB%A0%88%EB%B2%A85.md">5 전문가</a></p>
<!-- ky-reader:end -->

<a name="-indoor-air-monitor-project"></a>

Arduino 기반 실내 공기질 측정과 PC 기록 프로젝트입니다.

<!-- project-levels:start -->

## 읽는 수준 선택

| 수준 | 이 안내에서 읽을 내용 |
| :--- | :--- |
| **[레벨 1 · 입문](docs/읽기안내/레벨1.md)** | LCD의 온습도 표시에서 PC에 저장되는 CSV까지 따라갑니다. |
| **[레벨 2 · 초급](docs/읽기안내/레벨2.md)** | DHT와 AM1008W-K의 측정값과 LED가 표시하는 경보 등급을 살펴봅니다. |
| **[레벨 3 · 중급](docs/읽기안내/레벨3.md)** | 시리얼 모니터를 닫고 포트와 전송 속도를 맞춘 뒤 새 CSV에 기록합니다. |
| **[레벨 4 · 고급](docs/읽기안내/레벨4.md)** | 센서 응답 검사와 PC의 필드 검사에서 빈값과 측정값 0을 구분합니다. |
| **[레벨 5 · 전문가](docs/읽기안내/레벨5.md)** | DMF 보존 로그의 누락값과 PC 수신 시각 간격을 검토합니다. |
<!-- project-levels:end -->

**기술 분류:** 임베디드·IoT › 센서 통신 › I²C·UART·표시·CSV

`Arduino`
`Python`
`CSV`
`PBL`

[빠른 시작](#quick-start) · [하드웨어 연결](#hardware) · [데이터 구성](#data-settings)

[핵심 구성](#input-processing-output)

<a name="implementation-details"></a>

<a name="-센서-프레임에서-csv-한-행까지"></a>

## 센서 프레임에서 CSV 한 행까지

Arduino는 DHT11과 AM1008W-K를 읽어 LCD·RGB LED·시리얼로 출력하고, PC의 `pc_csv_logger.py`는 수신 시각을 붙여 저장합니다.

1차는 온도와 습도 2개 값, 최종은 DHT 온습도·AM 온습도·CO₂·VOC·PM2.5의 7개 측정값을 다룹니다. 최종 CSV는 timestamp를 앞에 붙인 8열이며 air_log.csv로 분리해 저장합니다.

최종 `readAM1008W`는 주소 0x28의 25바이트 응답에서 헤더 0x16·길이·XOR 체크섬을 확인합니다.

LCD 0x27·16×2와 같은 I²C 버스를 사용하고 DHT는 2번 핀, RGB는 9/10/11번입니다.

화면은 DHT →AM 온습도 →공기질을 3초씩 순환하고 16 칸 공백 채움으로 잔상을 지웁니다.

RGB LED는 읽기에 성공한 항목 중 코드에 정한 가장 나쁜 표시 등급을 보여 줍니다. 두 센서 모두 읽기에 실패하면 LED를 끕니다.

- **수신 검사**: PC `parse_line`은 쉼표로 나눈 일곱 칸이 비어 있거나 Python `float()`로 읽히는지 확인합니다. 헤더·깨진 열 수·모두 빈 행은 저장하지 않고 일부 실패는 빈칸으로 남깁니다. 빈칸이 아닌 값의 형식 검사에는 `nan`과 `inf`도 통과할 수 있습니다. 수신 중 해독할 수 없는 UTF-8 바이트는 형식 검사 전에 건너뜁니다. 이 검사로 센서값이 유한하거나 측정이 정확하다고 판단할 수는 없습니다.
- **연결과 저장**: 기본 COM4·9600 baud·2초 timeout으로 열고 2초 대기와 버퍼 초기화 뒤 기록합니다. UTF-8 추가 모드에서 빈 파일일 때만 헤더를 만들고 매 행 flush합니다.
- **종료와 제약**: 기록 중 `Ctrl+C`를 누르면 `finally`에서 포트를 닫으며 자동 포트 재연결은 구현되어 있지 않습니다.

준비할 때 센서 배선·보드·DHT/LCD 라이브러리·pyserial·실제 PORT를 확인하고 시리얼 모니터와 PC 수집기가 같은 포트를 동시에 점유하지 않게 합니다.

새 측정의 `OUTPUT_FILE`을 분리하면 이전 기록을 보존할 수 있습니다.

PC 시각은 센서 자체 시각이 아니며, 저장된 예시 CSV를 새 공간의 측정 결과로 해석하지 않습니다.

표시 등급의 경곗값과 오류 처리 함수는 최종 차수 설명에서 확인할 수 있습니다.

[각 차수의 코드·조건·관측·전체 비교](docs/REVISION_INDEX.md)

## DMF 적용 자료

기존 센서 측정·CSV 기록을 보존하면서 [DMF](https://github.com/leecursion/DMF)의 데이터 관리 개념을 적용한 별도 실습 자료입니다.

외부 DMF 체크아웃을 사용하므로 해당 소스는 이 저장소에 포함하지 않습니다.

센서 장치의 새 측정이나 공식 DMF 배포를 뜻하지 않습니다. 적용 보고서는 [HTML](DMF%20적용/1차/실행결과/DMF_적용보고서.html) · [PDF](DMF%20적용/1차/실행결과/DMF_적용보고서.pdf) · [Markdown](DMF%20적용/1차/실행결과/DMF_적용보고서.md)으로 읽을 수 있습니다. [최종 제출 묶음](DMF%20적용/최종/ICT%20안전%20PBL_DMF%20적용_제출자료.zip)도 제공합니다.

| 입력 | 처리 | 확인 자료 |
| :--- | :--- | :--- |
| **기존 센서 코드와 측정 CSV** | 원본 해시·버전·제한 조건과 감사 이력 확인 | [DMF 적용 1차](docs/revisions/dmf-1.md) · [English](en/docs/revisions/dmf-1.md) · [자료 폴더](DMF%20적용/1차) · [전체 비교](docs/revisions/dmf-1.patch) |

<a name="️-차수와-자료-둘러보기"></a>

## 차수와 자료 둘러보기

[**전체 차수·파일별 변화 보기 →**](docs/REVISION_INDEX.md) · [English revision index](en/docs/REVISION_INDEX.md)

| 차수·자료 | 자료 |
| :---: | :--- |
| **1차** | 자료 폴더·원본 [자료 폴더](%EC%BD%94%EB%93%9C/1%EC%B0%A8)<br>상세 설명 [상세 설명](docs/revisions/step-1.md) · [English](en/docs/revisions/step-1.md)<br>직전 비교·범위 [전체 비교·범위](docs/revisions/step-1.patch) |
| **최종** | 자료 폴더·원본 [자료 폴더](%EC%BD%94%EB%93%9C/%EC%B5%9C%EC%A2%85)<br>상세 설명 [상세 설명](docs/revisions/step-2.md) · [English](en/docs/revisions/step-2.md)<br>직전 비교·범위 [전체 비교·범위](docs/revisions/step-2.patch) |
| **DMF 적용 1차** | 자료 폴더 [자료 폴더](DMF%20적용/1차) · **상세** [설명](docs/revisions/dmf-1.md) · [English](en/docs/revisions/dmf-1.md) · 비교 [전체 비교](docs/revisions/dmf-1.patch) |
| **DMF 적용 최종** | 1차 납품 묶음·[자료 폴더](DMF%20적용/최종) · [상세 설명](docs/revisions/dmf-1.md) · [English](en/docs/revisions/dmf-1.md) · [전체 비교](docs/revisions/dmf-1.patch) |

<a name="overview"></a>

<a name="‍-제가-구현한-부분"></a>

## 제가 구현한 부분

DHT11·AM1008W-K 센서 수집, LCD·RGB LED 표시, Arduino 시리얼 출력과 Python CSV 수집기를 작성했습니다.

이 저장소에는 제가 구현한 센서·기록 코드와 측정 자료를 정리합니다.

<a name="-주요-개발-내용"></a>

## 주요 개발 내용

AM1008W-K를 더해 일곱 센서 값과 세 LCD 화면·종합 RGB 등급을 구성합니다.

최종 수집기는 형식 검사와 시간 기록을 포함합니다. 센서·배선과 라이브러리를 준비한 뒤 실행합니다.

- DHT에 AM1008W 온습도·CO₂·VOC·PM2.5를 추가하여 LCD 순환 표시와 센서별 표시 등급을 종합합니다.
- parse_line이 일곱 칸이 비어 있거나 Python `float()`로 읽히는지 확인합니다. 일부 센서 실패는 빈 칸으로 남기고 전부 빈 행은 제외합니다.
- 포트 기본값은 COM4로 바뀌고 air_log.csv를 UTF-8로 저장합니다. PC 수신 시각을 앞에 붙여 총 여덟 열을 기록합니다.

**자료별 안내:** [1차](docs/versions/first.md) · [최종](docs/versions/latest.md) · [전체 기록](docs/VERSIONS.md)

<a name="preview"></a>

<div id="input-processing-output"></div>

<a name="-입력처리출력"></a>

## 입력·처리·출력

| 단계 | 이 프로젝트에서 다루는 내용 |
| :---: | :--- |
| **입력** | DHT11·AM1008W-K 측정값 |
| **처리** | Arduino I²C 센싱·LCD·LED, UART 수신 검사 |
| **출력** | 측정 화면·RGB 표시·타임스탬프 CSV |

---

<a name="introduction"></a>

<a name="-프로젝트-소개"></a>

## 프로젝트 소개

센서로 읽은 실내 환경을 화면과 불빛으로 확인하고 PC에 기록하는 프로젝트입니다.

DHT11과 AM1008W-K의 측정값을 아두이노에서 읽어 실내 환경을 확인하는 프로젝트입니다. 16×2 LCD는 세 화면을 순환하며 값을 표시하고, RGB LED는 읽기에 성공한 항목 중 가장 높은 표시 등급을 색으로 보여 줍니다.

PC에서는 Python 프로그램이 시리얼 데이터를 받아 수신 시각과 함께 CSV에 저장합니다.

<a name="-프로젝트-연계와-담당-범위"></a>

### 프로젝트 연계와 담당 범위

이 코드는 [ICT-IndoorAD 실내 환경 프로젝트](https://github.com/ICT-IndoorAD)에 참여하면서 곽윤석(Kwak Yunsuk)이 직접 작성한 담당 부분을 정리한 것입니다. 아두이노 센서 측정·LCD·RGB LED 제어와 Python 시리얼·CSV 기록 코드를 차수별로 담았습니다.

- [ICT-IndoorAD 프로젝트 전체](https://github.com/ICT-IndoorAD): 함께 진행한 프로젝트와 참여자별 저장소를 확인할 수 있습니다.
- [ICT-IndoorAD 개인 담당 저장소](https://github.com/ICT-IndoorAD/Yunsuk-Kwak): 프로젝트 안에서 작성한 개인 담당 코드의 연결 경로입니다.

이 저장소의 설명과 구현 범위는 위 개인 담당 코드에 한정합니다. 공동 프로젝트의 다른 참여자가 작성한 부분은 각 참여자의 저장소에서 확인해 주세요.

| 기능 | 동작 |
| :---: | :--- |
| **온습도 측정** | DHT11과 AM1008W-K에서 각각 온도·습도 수집 |
| **공기질 측정** | AM1008W-K의 CO₂, VOC 단계, PM2.5 수집 |
| **LCD 표시** | DHT → AM 온습도 → 공기질 화면을 약 3초마다 전환 |
| **LED 표시** | 좋음·보통·나쁨·매우 나쁨을 색으로 구분 |
| **데이터 기록** | 약 1초 간격의 시리얼 데이터를 CSV에 누적 저장 |
| **오류 처리** | 실패한 센서 항목은 빈칸으로 전송, 모든 값이 빈 행은 저장 제외 |

![흐름도 · DHT11 온습도 → Arduino → AM1008W-K 공기질 → 16×2 LCD → RGB LED → Python 수집기 → air_log.csv](docs/images/portfolio-flow/684ff0b1659316bf.png)

<details>
<summary>Mermaid 원문</summary>

```mermaid
flowchart LR
    A[DHT11 온습도] --> C[Arduino]
    B[AM1008W-K 공기질] --> C
    C --> D[16×2 LCD]
    C --> E[RGB LED]
    C -->|USB · 9600 baud| F[Python 수집기]
    F --> G[air_log.csv]
```

</details>

<a name="repository-structure"></a>

<a name="-저장소-구성"></a>

## 저장소 구성

**초기 온습도 실험과 공기질 센서를 추가한 최종 코드를 함께 보관합니다.**

주요 경로는 다음과 같습니다.

```text
.
├── README.md
├── CHANGELOG.md
├── docs/
│   └── VERSIONS.md
└── 코드/
    ├── 1차/
    │   ├── pc_csv_logger.py
    │   └── dht_lcd_rgb_csv/
    │       └── dht_lcd_rgb_csv.ino
    └── 최종/
        ├── requirements.txt
        ├── 아두이노 코드/dht_am1008w_lcd_csv/dht_am1008w_lcd_csv.ino
        └── CSV 파이썬 코드/pc_csv_logger.py
```

- [아두이노 스케치](코드/최종/아두이노%20코드/dht_am1008w_lcd_csv/dht_am1008w_lcd_csv.ino): 센서 읽기, LCD 표시, LED 등급 판정, CSV 전송.
- [Python 수집기](코드/최종/CSV%20파이썬%20코드/pc_csv_logger.py): 데이터 형식 검사 및 타임스탬프를 포함한 CSV 저장.
- 1차 `dht_log.csv`와 최종 `air_log.csv`를 전체 원문으로 보관합니다. [측정 기록의 행·열·시각](docs/DATA.md)을 확인할 수 있습니다. 새 측정은 기존 파일과 다른 이름으로 기록하세요.

<div id="hardware"></div>

<a name="-하드웨어-연결"></a>

## 하드웨어 연결

**센서를 연결하기 전에 보드 종류를 확인하세요.**

아래 핀은 현재 스케치 설정이며 A4/A5는 Arduino Uno 계열 기준입니다. 다른 보드에서는 해당 보드의 SDA/SCL 핀을 사용하세요.

| 부품 | 연결 / 설정 |
| :---: | :--- |
| **DHT11** | 데이터 핀 D2, 코드의 `DHTTYPE = DHT11` |
| **AM1008W-K** | I²C 버전, SDA → A4 / SCL → A5, 주소 `0x28` |
| **16×2 I²C LCD** | SDA → A4 / SCL → A5, 주소 `0x27` |
| **RGB LED** | R → D9 / G → D10 / B → D11 |
| **PC 연결** | USB 시리얼, `9600 baud` |

AM1008W-K와 LCD는 같은 I²C 버스를 공유합니다. 전원 전압은 각 부품 사양에 맞추고 GND를 공통으로 연결하세요. LED에는 적절한 전류 제한 저항을 사용하세요.

현재 LED 제어는 HIGH에서 켜지는 방식이므로 공통 애노드 LED는 제어 논리를 반전해야 합니다.

<div id="quick-start"></div>

<a name="-빠른-시작"></a>

## 빠른 시작

<a name="-1-아두이노에-스케치-업로드"></a>

### 1. 아두이노에 스케치 업로드

1. Arduino IDE에서 `코드/최종/아두이노 코드/dht_am1008w_lcd_csv/dht_am1008w_lcd_csv.ino`를 엽니다.
2. `DHT sensor library`와 해당 라이브러리가 요구하는 의존성, `LiquidCrystal_I2C` 라이브러리를 설치합니다. LCD 라이브러리는 `init()`와 `backlight()`를 지원하는 버전을 사용하세요.
3. 보드와 포트를 선택한 뒤 업로드합니다.
4. 시리얼 모니터를 `9600 baud`로 열어 CSV 출력 여부를 확인하고, Python 실행 전에는 시리얼 모니터를 닫습니다.

DHT22를 사용하면 `DHTTYPE`을 `DHT22`로 바꾸세요. LCD 주소가 다르면 `LiquidCrystal_I2C lcd(0x27, 16, 2)`의 주소를 실제 장치 주소로 수정하세요.

<a name="-2-python-환경-준비"></a>

### 2. Python 환경 준비

저장소 최상위 폴더에서 실행합니다.

```powershell
python -m pip install -r "코드/최종/requirements.txt"
```

<a name="-3-포트-설정-및-기록-시작"></a>

### 3. 포트 설정 및 기록 시작

`pc_csv_logger.py`의 `PORT`를 실제 아두이노 포트로 바꿉니다. 기본값은 `COM4`입니다.

```python
PORT = "COM4"
BAUD = 9600
OUTPUT_FILE = "air_log.csv"
```

```powershell
cd "코드/최종/CSV 파이썬 코드"
python pc_csv_logger.py
```

`Ctrl+C`로 종료합니다. 파일은 현재 작업 폴더에 생성되며, 기존 파일이 있으면 이어서 저장합니다. 기존 측정과 새 기록을 분리하려면 실행 전에 `OUTPUT_FILE`을 다른 이름으로 지정하세요.

<div id="data-settings"></div>

<a name="-데이터-구성"></a>

## 데이터 구성

CSV는 PC 수신 시각과 센서 값 7개로 구성됩니다. `timestamp`는 PC의 로컬 시각이며 시간대 정보는 포함하지 않습니다.

| 열 | 의미 | 단위 |
| :---: | :--- | :---: |
| `timestamp` | PC에서 데이터를 수신한 시각 | `YYYY-MM-DD HH:MM:SS` |
| `dht_temp_C` | DHT 온도 | °C |
| `dht_humi_pct` | DHT 상대습도 | % |
| `am_temp_C` | AM1008W-K 온도 | °C |
| `am_humi_pct` | AM1008W-K 상대습도 | % |
| `co2_ppm` | CO₂ | ppm |
| `voc_level` | VOC 단계 | 센서 단계 값 |
| `pm25_ugm3` | PM2.5 | µg/m³ |

수집기는 헤더, 열 개수가 잘못된 행, 숫자 또는 빈칸 이외의 값이 있는 행을 건너뜁니다. 일부 센서가 실패한 행은 정상 항목을 보존합니다. 측정 날짜·행 수·연속성은 직접 수집한 파일을 기준으로 확인하세요.

<a name="led-thresholds"></a>

<a name="-led-표시-기준"></a>

## LED 표시 기준

**현재 코드에 구현된 프로젝트 LED 표시 기준입니다.** 색상은 장치의 표시 규칙이며 센서 교정이나 실내 안전 판정을 대신할 수 없습니다.

각 항목을 평가한 뒤 가장 나쁜 등급을 최종 색으로 표시합니다. 아래 범위는 서로 겹치지 않도록 코드의 판정 순서를 반영했습니다.

| 항목 | 초록 좋음 | 노랑 보통 | 빨강 나쁨 | 보라 매우 나쁨 |
| :--- | :--- | :--- | :--- | :--- |
| **온도 (°C)** | 20 이상 26 미만 | 18 이상 20 미만 / 26 이상 28 미만 | 15 이상 18 미만 / 28 이상 30 미만 | 15 미만 / 30 이상 |
| **습도 (%)** | 40–60 | 30 이상 40 미만 / 60 초과 70 이하 | 20 이상 30 미만 / 70 초과 80 이하 | 20 미만 / 80 초과 |
| **CO₂ (ppm)** | 800 미만 | 800 이상 1000 미만 | 1000 이상 1500 미만 | 1500 이상 |
| **VOC 단계** | 0–1 | 2 | 3 이상 | 해당 없음 |
| **PM2.5 (µg/m³)** | 15 이하 | 15 초과 35 이하 | 35 초과 75 이하 | 75 초과 |

모든 센서 읽기가 실패하면 LED는 꺼집니다. 이 표는 코드 동작을 설명하며 공식 환경·건강 판정 기준을 제시하는 표가 아닙니다.

<a name="troubleshooting"></a>

<a name="️-문제-해결"></a>

## 문제 해결

| 증상 | 확인할 내용 |
| :--- | :--- |
| **시리얼 포트를 열 수 없음** | `PORT` 설정, USB 연결, 다른 프로그램의 포트 사용 여부 |
| **LCD에 글자가 나오지 않음** | I²C 주소, SDA/SCL 연결, 대비 조절 |
| `AM1008W Error` 표시 | I²C 버전 여부, 주소 `0x28`, 배선·전원, 프레임 및 체크섬 |
| `DHT Sensor Error` 표시 | 데이터 핀 D2, 센서 종류, 배선 |
| **CSV에 일부 값이 빈 칸** | 해당 센서 읽기 실패 여부 |
| **LED 색상이 예상과 다름** | 모든 측정 항목 중 가장 나쁜 등급, LED 종류 및 배선 |

---

<div align="center">

**측정 → 표시 → 기록**<br>
실내 환경 센싱 프로젝트

</div>

<a name="-측정-원본과-프로젝트-문서"></a>

## 측정 원본과 프로젝트 문서

| 자료 | 파일 |
| :---: | :---: |
| **1차 측정** | [dht_log.csv](코드/1차/dht_log.csv) |
| **최종 측정** | [air_log.csv](코드/최종/CSV%20파이썬%20코드/air_log.csv) |

CSV는 저장된 전체 기록입니다. 파일의 처음과 마지막 시각 사이가 중단 없는 연속 측정을 뜻하지는 않습니다. 큰 CSV는 내려 받아 확인합니다. AM 센서의 다섯 항목이 모두 비어 있는 행은 295개였습니다. 이 행에도 DHT 값 두 개는 기록돼 있습니다. 인접한 PC 수신 시각 간격 692,181개 중 47,462개가 1초를 넘었습니다. 이 중 47,460개는 2초였고, 나머지 두 간격은 251초와 261,828초였습니다. 이 수는 로그 사이의 간격 건수이며 센서 측정 누락 횟수를 보여주지는 않습니다.

[**측정 행 수·시각·열 구성 확인 →**](docs/DATA.md)
