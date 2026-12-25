<!-- portfolio-doc-nav:start -->

[Project overview](../../README.md) · [한국어](../../../docs/%EC%9D%BD%EA%B8%B0%EC%95%88%EB%82%B4/%EB%A0%88%EB%B2%A84.md) · [View portfolio ↗](https://puvkid.github.io/PUVKID/?lang=en#project=Indoor-Air-Monitor-Project&view=level&level=4)

**Reading levels** · [1 Beginner](level1.md) · [2 Explorer](level2.md) · [3 Practitioner](level3.md) · **4 Advanced** · [5 Expert](level5.md)

<!-- portfolio-doc-nav:end -->

# Indoor Air Monitor · Level 4 — Advanced

Trace the seven values from the serial frame to the timestamped row.

Keep missing sensor values blank. A zero is a measurement.

[Full project guide](../../README.md) · [Korean level 4](../../../docs/%EC%9D%BD%EA%B8%B0%EC%95%88%EB%82%B4/%EB%A0%88%EB%B2%A84.md)

## Separate the I²C frame from the CSV checks

The final sketch checks the AM1008W-K response at address 0x28 for 25 bytes, header 0x16 and the XOR checksum. The PC logger separately checks the serial field count and parses nonblank values as Python floats. That parser can accept `nan` or `inf`, so a parsed field still needs a finite-value check before using it in a calculation. Keep missing readings blank and preserve an observed zero.

## Materials at this reading level

- [Revision 1 · Temperature and humidity logging](../revisions/step-1.md#user-content-reading-level-4)
- [Final sensor revision · Seven fields and local status](../revisions/step-2.md#user-content-reading-level-4)
- [DMF application · Integrity of saved logs](../revisions/dmf-1.md#user-content-reading-level-4)
