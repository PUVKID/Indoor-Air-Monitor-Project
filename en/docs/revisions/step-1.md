# Revision 1 · Temperature and humidity logging

[Project overview](../../README.md#browse-revisions-and-materials) · [한국어](../../../docs/revisions/step-1.md)

[1 Beginner](#user-content-reading-level-1) · [2 Explorer](#user-content-reading-level-2) · [3 Practitioner](#user-content-reading-level-3) · [4 Advanced](#user-content-reading-level-4) · [5 Expert](#user-content-reading-level-5)

<div id="reading-level-1"></div>

## LEVEL 1 · Beginner

The original prototype reads temperature and humidity from the DHT sensor, displays the readings and saves them on a PC.

[Same level in Korean](../../../docs/revisions/step-1.md#user-content-reading-level-1) · [Next · Final sensor revision](step-2.md#user-content-reading-level-1)

<div id="reading-level-2"></div>

## LEVEL 2 · Explorer

The board sends two fields at 9600 baud. The original logger uses COM3 by default, adds the PC timestamp and writes dht_log.csv.

[Same level in Korean](../../../docs/revisions/step-1.md#user-content-reading-level-2) · [Next · Final sensor revision](step-2.md#user-content-reading-level-2)

<div id="reading-level-3"></div>

## LEVEL 3 · Practitioner

Read the matching sketch and logger before choosing the serial port. Confirm the LCD address and serial field order for the original revision.

[Same level in Korean](../../../docs/revisions/step-1.md#user-content-reading-level-3) · [Next · Final sensor revision](step-2.md#user-content-reading-level-3)

<div id="reading-level-4"></div>

## LEVEL 4 · Advanced

The initial logger accepts lines with two fields. The final logger’s seven-field parsing rules belong to the later revision.

[Same level in Korean](../../../docs/revisions/step-1.md#user-content-reading-level-4) · [Next · Final sensor revision](step-2.md#user-content-reading-level-4)

<div id="reading-level-5"></div>

## LEVEL 5 · Expert

The recorded PC time identifies reception rather than a sensor clock. The original three-column log and final eight-column log have different schemas.

[Same level in Korean](../../../docs/revisions/step-1.md#user-content-reading-level-5) · [Next · Final sensor revision](step-2.md#user-content-reading-level-5)
