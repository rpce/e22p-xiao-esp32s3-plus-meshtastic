# E22P-868M30S + XIAO ESP32-S3 Plus — wariant Meshtastic / Meshtastic variant

**[🇵🇱 Polski](#polski) · [🇬🇧 English](#english)**

**Pomysłodawca projektu / Project originator:** Rafał Cichosz (rpc)  
Co-Authored-By: Claude Opus 5.5 <noreply@anthropic.com>

![Płytka v1.8.1 / PCB v1.8.1](viz_A.png)

---

## Polski

Node Meshtastic zbudowany z modułu **Ebyte E22P-868M30S** (1 W, LNA, filtr SAW) i płytki **Seeed XIAO ESP32-S3 Plus** (połączenia przez boczne otwory XIAO, pady od spodu nie są używane). W repozytorium: wariant firmware, instrukcja montażu, projekt PCB z gerberami i pliki STL uchwytów do montażu w puszce.

Wariant firmware: **`E22P-868M30S_XIAO-ESP32S3-PLUS_DIV`** (Meshtastic 2.8.x). Wariant nie ma własnego kodu w `src/` — tylko `variant.h`, `pins_arduino.h` i `platformio.ini`.

### Dokumentacja

Pełna instrukcja montażu ze zdjęciami, tabelą połączeń, pomiarami mocy i noise floor oraz uwagami do montażu na maszcie:

- **[Montaz_E22P-868M30S_XIAO-ESP32-S3-Plus_PL.pdf](Montaz_E22P-868M30S_XIAO-ESP32-S3-Plus_PL.pdf)** (polski)
- **[Assembly_E22P-868M30S_XIAO-ESP32-S3-Plus_EN.pdf](Assembly_E22P-868M30S_XIAO-ESP32-S3-Plus_EN.pdf)** (English)

### Zawartość repozytorium

| Plik | Opis |
|---|---|
| `e22p_xiao_s3_plus_variant.patch` | wariant firmware: `variant.h`, `pins_arduino.h`, `platformio.ini` (EN przez `SX126X_POWER_EN`) — **zalecany** |
| `e22p_xiao_s3_plus_variant_en8s.patch` | starsza wersja: EN załączany w `variant.cpp` po 8 s od startu |
| `Montaz_E22P-868M30S_XIAO-ESP32-S3-Plus_PL.pdf` | instrukcja montażu (PL) |
| `Assembly_E22P-868M30S_XIAO-ESP32-S3-Plus_EN.pdf` | instrukcja montażu (EN) |
| `E22P_XIAO_S3_Plus_v1.8.1.zip` | projekt PCB KiCad + gerbery (JLCPCB) |
| `uchwyty_komplet.zip` | STL: klocek SMA, grzebienie przód/tył (3 warianty przesunięcia szczelin), pliki źródłowe |
| `wspornik_sma.stl` | prosty wspornik pod gniazdo SMA (montaż bez puszki) |
| `*.png` | schemat połączeń i podglądy 3D |

### Połączenia

![Schemat połączeń](e22p_xiao_s3_plus_wiring.png)

| E22P | Funkcja | XIAO | GPIO |
|---|---|---|---|
| NRST | reset | D0 | 1 |
| DIO1 | przerwanie | D1 | 2 |
| NSS | SPI CS | D2 | 3 |
| EN | LNA + przełącznik RF | D3 | 4 |
| BUSY | status | D7 | 44 |
| SCK | SPI zegar | D8 | 7 |
| MISO | SPI dane z radia | D9 | 8 |
| MOSI | SPI dane do radia | D10 | 9 |
| T/R CTRL | TX/RX | mostek z DIO2 | — |
| VCC / GND | zasilanie | 5V / GND | — |

- Rezystor 10 kΩ z EN do GND (radio wyłączone do startu firmware).
- Przy VCC kondensatory: polimer 470 µF / 16 V, ceramiczny 10 µF, 100 nF.
- I2C (czujnik): SDA = D4 (GPIO5), SCL = D5 (GPIO6), zasilanie 3,3 V z XIAO.
- D6 (GPIO43) wolny — przy starcie ROM wypisuje na nim log.

### Płytka PCB v1.8.1

Dwuwarstwowa, 40 × 73 mm, 1,6 mm FR4. Gniazdo SMA na krawędzi (Amphenol 132289), E22P lutowany SMD (wszystkie 22 piny), XIAO na goldpinach z wycięciem pod radiator, kondensatory i rezystor EN w wersji THT, ścieżka RF 50 Ω (GCPW) z przelotkami masy, mostek DIO2–T/R CTRL na płytce. Dodatkowo: otwory na przewody 5 V / GND, złącze kątowe 1×4 na czujnik SHT31 (VIN, GND, SCL, SDA) i otwór na przewód GPIO43.

![Widok od spodu](viz_spod.png)

### Montaż w puszce

Płytka wisi na przelotce N → SMA w ściance puszki; klocek SMA (PETG) przykręcony do płytki odciąża nóżki gniazda, a dwa grzebienie przód/tył trzymają płytkę nad dnem. Grzebienie mają szczeliny co 3 mm w trzech wariantach przesunięcia (0/1/2 mm), co razem daje regulację wysokości co 1 mm. Drukować z PETG (PLA mięknie w puszce na słońcu).

![Klocek SMA](podglad_klocek_sma.png)
![Klocek SMA i grzebienie](podglad_komplet.png)

### Szybki start

```bash
git clone https://github.com/meshtastic/firmware.git meshtastic-firmware
cd meshtastic-firmware
git submodule update --init --recursive
git apply ../e22p_xiao_s3_plus_variant.patch
pio run -e E22P-868M30S_XIAO-ESP32S3-PLUS_DIV -t upload
```

Pierwsze wgranie na czysty XIAO: `esptool erase_flash`, potem `./device-install.sh -f firmware-...factory.bin`.  
Aktualizacje (zachowują konfigurację): `-t upload` albo OTA przez WiFi plikiem `firmware-...bin` (nie `factory.bin`).

### Moc nadawania

Wariant zawiera tabelę wzmocnienia PA zmierzoną dla E22P (ok. 19 dB przy niskich mocach, nasycenie ok. 30,4 dBm), więc w aplikacji wpisuje się **realną moc na wyjściu modułu**. Limit EU (869,4–869,65 MHz): 27 dBm ERP. Przy antenie 5 dBi: `lora.tx_power 24`.

Kontrola w logu: `Requested Tx power: 24 dBm`, `Device LoRa Tx gain: 19 dB`, `Final Tx power: 5 dBm`.

### Najważniejsze zasady

- Nigdy nie zasilaj radia bez anteny albo obciążenia 50 Ω.
- EN modułu stale w stanie wysokim (steruje nim firmware przez `SX126X_POWER_EN`); nie podpinaj go jako `SX126X_RXEN`.
- Na liniach sterujących tylko 3,3 V; 5 V wyłącznie na VCC modułu.
- Noise floor ok. –92 dBm na obciążeniu 50 Ω to normalny punkt zerowy (Meshtastic nie odejmuje wzmocnienia LNA); porównuj SNR, nie noise floor, między różnymi typami nodów.

---

## English

A Meshtastic node built from an **Ebyte E22P-868M30S** module (1 W, LNA, SAW filter) and a **Seeed XIAO ESP32-S3 Plus** board (wired to the XIAO side through-holes only; the bottom pads are not used). The repository contains the firmware variant, the assembly guide, the PCB design with Gerbers and STL files of holders for mounting in an enclosure.

Firmware variant: **`E22P-868M30S_XIAO-ESP32S3-PLUS_DIV`** (Meshtastic 2.8.x). The variant has no custom code in `src/` — just `variant.h`, `pins_arduino.h` and `platformio.ini`.

### Documentation

Full assembly guide with photos, wiring table, power and noise floor measurements, and notes on mast mounting:

- **[Assembly_E22P-868M30S_XIAO-ESP32-S3-Plus_EN.pdf](Assembly_E22P-868M30S_XIAO-ESP32-S3-Plus_EN.pdf)** (English)
- **[Montaz_E22P-868M30S_XIAO-ESP32-S3-Plus_PL.pdf](Montaz_E22P-868M30S_XIAO-ESP32-S3-Plus_PL.pdf)** (Polish)

### Repository contents

| File | Description |
|---|---|
| `e22p_xiao_s3_plus_variant.patch` | firmware variant: `variant.h`, `pins_arduino.h`, `platformio.ini` (EN via `SX126X_POWER_EN`) — **recommended** |
| `e22p_xiao_s3_plus_variant_en8s.patch` | older version: EN switched on in `variant.cpp` 8 s after boot |
| `Assembly_E22P-868M30S_XIAO-ESP32-S3-Plus_EN.pdf` | assembly guide (EN) |
| `Montaz_E22P-868M30S_XIAO-ESP32-S3-Plus_PL.pdf` | assembly guide (PL) |
| `E22P_XIAO_S3_Plus_v1.8.1.zip` | KiCad PCB project + Gerbers (JLCPCB) |
| `uchwyty_komplet.zip` | STL: SMA block, front/rear combs (3 slot-offset variants), source files |
| `wspornik_sma.stl` | simple SMA connector bracket (for use without an enclosure) |
| `*.png` | wiring diagram and 3D previews |

### Wiring

![Wiring diagram (Polish labels)](e22p_xiao_s3_plus_wiring.png)

Wire colours on the diagram: biały = white, brązowy = brown, zielony = green, żółty = yellow, szary = grey, różowy = pink, niebieski = blue, czerwony = red.

| E22P | Function | XIAO | GPIO |
|---|---|---|---|
| NRST | reset | D0 | 1 |
| DIO1 | interrupt | D1 | 2 |
| NSS | SPI CS | D2 | 3 |
| EN | LNA + RF switch | D3 | 4 |
| BUSY | status | D7 | 44 |
| SCK | SPI clock | D8 | 7 |
| MISO | SPI data from radio | D9 | 8 |
| MOSI | SPI data to radio | D10 | 9 |
| T/R CTRL | TX/RX | bridged to DIO2 | — |
| VCC / GND | power | 5V / GND | — |

- 10 kΩ resistor from EN to GND (radio off until the firmware starts).
- Capacitors at VCC: 470 µF / 16 V polymer, 10 µF ceramic, 100 nF.
- I2C (sensor): SDA = D4 (GPIO5), SCL = D5 (GPIO6), 3.3 V supply from the XIAO.
- D6 (GPIO43) is free — the ROM prints its boot log on it.

### PCB v1.8.1

Two-layer, 40 × 73 mm, 1.6 mm FR4. Edge-mount SMA connector (Amphenol 132289), E22P soldered SMD (all 22 pins), XIAO on pin headers with a cutout for a heatsink, THT capacitors and EN resistor, 50 Ω RF trace (GCPW) with ground via fences, DIO2–T/R CTRL bridge on the board. Also: holes for 5 V / GND wires, a right-angle 1×4 socket for an SHT31 sensor (VIN, GND, SCL, SDA) and a hole for a GPIO43 wire.

![Bottom view](viz_spod.png)

### Mounting in an enclosure

The board hangs on an N → SMA bulkhead adapter in the enclosure wall; a PETG SMA block screwed to the board relieves the connector legs, and two front/rear combs hold the board above the floor. The combs have slots every 3 mm in three offset variants (0/1/2 mm), giving 1 mm height adjustment overall. Print in PETG (PLA softens in an enclosure in the sun).

![SMA block](podglad_klocek_sma.png)
![SMA block and combs](podglad_komplet.png)

### Quick start

```bash
git clone https://github.com/meshtastic/firmware.git meshtastic-firmware
cd meshtastic-firmware
git submodule update --init --recursive
git apply ../e22p_xiao_s3_plus_variant.patch
pio run -e E22P-868M30S_XIAO-ESP32S3-PLUS_DIV -t upload
```

First flash on a blank XIAO: `esptool erase_flash`, then `./device-install.sh -f firmware-...factory.bin`.  
Updates (keep configuration): `-t upload` or OTA over WiFi with `firmware-...bin` (not `factory.bin`).

### Transmit power

The variant includes a PA gain table measured for the E22P (approx. 19 dB at low power, saturating at approx. 30.4 dBm), so you enter the **real module output power** in the app. EU limit (869.4–869.65 MHz): 27 dBm ERP. With a 5 dBi antenna: `lora.tx_power 24`.

Log check: `Requested Tx power: 24 dBm`, `Device LoRa Tx gain: 19 dB`, `Final Tx power: 5 dBm`.

### Key rules

- Never power the radio without an antenna or a 50 Ω load.
- Module EN permanently high (driven by the firmware via `SX126X_POWER_EN`); do not wire it as `SX126X_RXEN`.
- Only 3.3 V on control lines; 5 V only on the module's VCC.
- A noise floor of approx. –92 dBm on a 50 Ω load is this node's normal baseline (Meshtastic does not subtract the LNA gain); compare SNR, not noise floor, across different node types.

---

## Licencja / License

MIT
