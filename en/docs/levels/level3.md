<!-- portfolio-doc-nav:start -->

[Project overview](../../README.md) · [한국어](../../../docs/%EC%9D%BD%EA%B8%B0%EC%95%88%EB%82%B4/%EB%A0%88%EB%B2%A83.md) · [View portfolio ↗](https://puvkid.github.io/PUVKID/?lang=en#project=Indoor-Air-Monitor-Project&view=level&level=3)

**Reading levels** · [1 Beginner](level1.md) · [2 Explorer](level2.md) · **3 Practitioner** · [4 Advanced](level4.md) · [5 Expert](level5.md)

<!-- portfolio-doc-nav:end -->

# Indoor Air Monitor · Level 3 — Practitioner

Close the serial monitor before starting the Python logger.

Check the port and use 9600 baud. The final logger appends to air_log.csv. To start a separate session, set OUTPUT_FILE to a new filename before running the logger.

[Full project guide](../../README.md) · [Korean level 3](../../../docs/%EC%9D%BD%EA%B8%B0%EC%95%88%EB%82%B4/%EB%A0%88%EB%B2%A83.md)

## Check the row before starting a log

1. Choose the logger that matches the board sketch. The recorded defaults are COM3 for the first revision and COM4 for the final revision.
2. Close any serial monitor using the port and check the actual port and 9600 baud setting.
3. For the final revision, check that a line contains seven sensor fields. The logger preserves partly blank rows and discards all-empty rows.
4. Check the PC reception timestamp and field order before comparing runs. The final sketch waits one second at the end of each loop and switches LCD pages every three loops. Processing adds time, and the logger can skip a row, so CSV timestamps need not be one second apart.

## Materials at this reading level

- [Revision 1 · Temperature and humidity logging](../revisions/step-1.md#user-content-reading-level-3)
- [Final sensor revision · Seven fields and local status](../revisions/step-2.md#user-content-reading-level-3)
- [DMF application · Integrity of saved logs](../revisions/dmf-1.md#user-content-reading-level-3)
