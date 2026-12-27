# Final sensor revision · Seven fields and local status

[Project overview](../../README.md#browse-revisions-and-materials) · [한국어](../../../docs/revisions/step-2.md)

[1 Beginner](#user-content-reading-level-1) · [2 Explorer](#user-content-reading-level-2) · [3 Practitioner](#user-content-reading-level-3) · [4 Advanced](#user-content-reading-level-4) · [5 Expert](#user-content-reading-level-5)

<div id="reading-level-1"></div>

## LEVEL 1 · Beginner

The later sketch adds AM1008W-K readings to the DHT values. The local screen cycles through readings and the RGB indicator uses the highest warning grade among successful reads.

[Same level in Korean](../../../docs/revisions/step-2.md#user-content-reading-level-1) · [Previous · Revision 1 temperature and humidity logging](step-1.md#user-content-reading-level-1) · [Next · DMF log integrity audit](dmf-1.md#user-content-reading-level-1)

<div id="reading-level-2"></div>

## LEVEL 2 · Explorer

The seven fields are the two DHT readings, two AM temperature/humidity readings, CO₂ in ppm, the sensor’s VOC level and PM2.5 in µg/m³. Temperature and humidity use the conversions defined in the sketch.

[Same level in Korean](../../../docs/revisions/step-2.md#user-content-reading-level-2) · [Previous · Revision 1 temperature and humidity logging](step-1.md#user-content-reading-level-2) · [Next · DMF log integrity audit](dmf-1.md#user-content-reading-level-2)

<div id="reading-level-3"></div>

## LEVEL 3 · Practitioner

The default logger opens COM4 at 9600 baud with a two-second read timeout. It waits two seconds, clears the input buffer, then appends seven sensor values after the PC reception timestamp. For a separate session, set OUTPUT_FILE to a new filename. The final sketch waits one second per loop and changes the LCD page every three loops. The timings describe code settings; use the saved reception timestamps to measure the actual logging interval. Partial blanks are retained and all-empty rows are discarded.

[Same level in Korean](../../../docs/revisions/step-2.md#user-content-reading-level-3) · [Previous · Revision 1 temperature and humidity logging](step-1.md#user-content-reading-level-3) · [Next · DMF log integrity audit](dmf-1.md#user-content-reading-level-3)

<div id="reading-level-4"></div>

## LEVEL 4 · Advanced

At I²C address 0x28, the sketch checks the 25-byte response length, header 0x16 and XOR checksum. If both sensors fail, the indicator turns off.

[Same level in Korean](../../../docs/revisions/step-2.md#user-content-reading-level-4) · [Previous · Revision 1 temperature and humidity logging](step-1.md#user-content-reading-level-4) · [Next · DMF log integrity audit](dmf-1.md#user-content-reading-level-4)

<div id="reading-level-5"></div>

## LEVEL 5 · Expert

The serial decoder skips invalid UTF-8 bytes before passing a line to the logger. The logger checks every nonblank field with Python’s `float()`, which also accepts `nan` and `inf`. This format check does not establish finite values, sensor calibration, or safe exposure.

[Same level in Korean](../../../docs/revisions/step-2.md#user-content-reading-level-5) · [Previous · Revision 1 temperature and humidity logging](step-1.md#user-content-reading-level-5) · [Next · DMF log integrity audit](dmf-1.md#user-content-reading-level-5)
