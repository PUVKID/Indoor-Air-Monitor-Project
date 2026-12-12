<a name="-측정-csv-원본"></a>

# 측정 CSV 원본

[프로젝트](../README.md) · [차수별 변화](REVISION_INDEX.md)

| 단계 | 내용 |
| :---: | :--- |
| **1차** | **기록 행** 552,505<br>**크기** 17,127,691 B<br>**첫 기록** 2026-09-23 16:46:17<br>**마지막 기록** 2026-09-30 14:03:04<br>**원본** [CSV](../%EC%BD%94%EB%93%9C/1%EC%B0%A8/dht_log.csv) |
| **최종** | **기록 행** 692,182<br>**크기** 34,551,203 B<br>**첫 기록** 2026-10-03 00:29:31<br>**마지막 기록** 2026-10-14 14:44:49<br>**원본** [CSV](../%EC%BD%94%EB%93%9C/%EC%B5%9C%EC%A2%85/CSV%20%ED%8C%8C%EC%9D%B4%EC%8D%AC%20%EC%BD%94%EB%93%9C/air_log.csv) |

<a name="-열-구성"></a>

<img src="../assets/ky/section.svg" width="46" height="5" alt=""/>

## 열 구성

### 1차

`timestamp`, `temperature_C`, `humidity_%`

### 최종

`timestamp`, `dht_temp_C`, `dht_humi_pct`, `am_temp_C`, `am_humi_pct`, `co2_ppm`, `voc_level`, `pm25_ugm3`

**첫 기록과 마지막 기록은 파일에 보존된 순서 기준입니다.**

중단 없는 연속 측정이나 기록 사이의 일정한 간격을 보증하는 범위가 아닙니다. PC 수신 시각이 포함된 파일의 시각은 로컬 시각이며 시간대 열은 별도로 없습니다.

원본을 보존하므로 새 기록은 다른 파일명으로 저장하는 편이 비교에 편리합니다.
