<!-- portfolio-doc-nav:start -->

[Project overview](../../README.md) · [한국어](../../../docs/%EC%9D%BD%EA%B8%B0%EC%95%88%EB%82%B4/%EB%A0%88%EB%B2%A82.md) · [View portfolio ↗](https://puvkid.github.io/PUVKID/?lang=en#project=Indoor-Air-Monitor-Project&view=level&level=2)

**Reading levels** · [1 Beginner](level1.md) · **2 Explorer** · [3 Practitioner](level3.md) · [4 Advanced](level4.md) · [5 Expert](level5.md)

<!-- portfolio-doc-nav:end -->

# Indoor Air Monitor · Level 2 — Explorer

The Arduino reads two temperature and humidity sources.

CO₂, VOC and PM2.5 come from the AM1008W-K. The LED follows the worst available reading.

[Full project guide](../../README.md) · [Korean level 2](../../../docs/%EC%9D%BD%EA%B8%B0%EC%95%88%EB%82%B4/%EB%A0%88%EB%B2%A82.md)

## Follow the two-field and seven-field formats

| Stage | What is sent and saved |
| --- | --- |
| First revision | Two DHT values are sent at 9600 baud. The PC adds a reception timestamp, creating a three-column log. |
| Final sensor revision | Seven readings are sent: DHT temperature and humidity, AM temperature and humidity, CO₂, VOC level and PM2.5. The PC writes them with a timestamp as the eighth column. |

For CO₂, the recorded unit is ppm. For PM2.5, it is µg/m³. VOC is the sensor’s level reading.

## Materials at this reading level

- [Revision 1 · Temperature and humidity logging](../revisions/step-1.md#user-content-reading-level-2)
- [Final sensor revision · Seven fields and local status](../revisions/step-2.md#user-content-reading-level-2)
- [DMF application · Integrity of saved logs](../revisions/dmf-1.md#user-content-reading-level-2)
