<!-- portfolio-doc-nav:start -->

[Project overview](../../README.md) · [한국어](../../../docs/%EC%9D%BD%EA%B8%B0%EC%95%88%EB%82%B4/%EB%A0%88%EB%B2%A85.md) · [View portfolio ↗](https://puvkid.github.io/PUVKID/?lang=en#project=Indoor-Air-Monitor-Project&view=level&level=5)

**Reading levels** · [1 Beginner](level1.md) · [2 Explorer](level2.md) · [3 Practitioner](level3.md) · [4 Advanced](level4.md) · **5 Expert**

<!-- portfolio-doc-nav:end -->

# Indoor Air Monitor · Level 5 — Expert

Inspect time gaps and the number of valid samples per hour before comparing hourly means.

The timestamp records PC reception time.

[Full project guide](../../README.md) · [Korean level 5](../../../docs/%EC%9D%BD%EA%B8%B0%EC%95%88%EB%82%B4/%EB%A0%88%EB%B2%A85.md)

## Read the evidence of the preserved log

The DMF record analyzes 692,182 saved rows. The same 295 rows have blanks in all five AM fields. Both DHT values are present in those rows. Of 692,181 intervals between adjacent PC reception timestamps, 47,462 exceed one second. Of those, 47,460 are two seconds long. The other two are 251 and 261,828 seconds. The number of gaps does not establish how many sensor samples were missed. A gap is measured between PC reception timestamps. The stored timestamp has no time-zone information. These figures describe the archived data and documented file-integrity checks. They supply no new readings or sensor calibration result.

## Materials at this reading level

- [Revision 1 · Temperature and humidity logging](../revisions/step-1.md#user-content-reading-level-5)
- [Final sensor revision · Seven fields and local status](../revisions/step-2.md#user-content-reading-level-5)
- [DMF application · Integrity of saved logs](../revisions/dmf-1.md#user-content-reading-level-5)
