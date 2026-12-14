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
| `E22P_XIAO_S3_Plus_v1.8.2.zip` | projekt PCB KiCad v1.8.2 (wersja poprawiona) |
| `E22P_XIAO_S3_Plus_v1.8.1.zip` | projekt PCB KiCad v1.8.1 + gerbery (JLCPCB), wymaga poprawek przy montażu |
| `uchwyty_komplet.zip` | STL: klocek SMA, grzebienie przód/tył (3 warianty przesunięcia szczelin), pliki źródłowe |
| `wspornik_sma.stl` | prosty wspornik pod gniazdo SMA (montaż bez puszki) |
| `*.png`, `*.jpg` | schemat połączeń, podglądy 3D i zdjęcia płytki |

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

### Płytka PCB v1.8.1 / v1.8.2

Dwuwarstwowa, 40 × 73 mm, 1,6 mm FR4. Gniazdo SMA na krawędzi (Amphenol 132289), E22P lutowany SMD (wszystkie 22 piny), XIAO na goldpinach z wycięciem pod radiator, kondensatory i rezystor EN w wersji THT, ścieżka RF 50 Ω (GCPW) z przelotkami masy, mostek DIO2–T/R CTRL na płytce. Dodatkowo: otwory na przewody 5 V / GND, złącze kątowe 1×4 na czujnik SHT31 (VIN, GND, SCL, SDA) i otwór na przewód GPIO43.

**v1.8.1 — poprawki przy montażu:**
- moduł E22P ustaw o 1 mm bliżej SMA niż obrys;
- zamiast goldpinu D3 wlutuj rezystor **100 Ω THT 0204** (1/8 W, ok. Ø1,6 × 3,3 mm) między pinem D3 XIAO a padem D3 płytki — chroni pin XIAO, gdyby EN w module zwarło się do masy (ok. 22 mA zamiast 50–60 mA);
- przy antenie bez zwarcia DC (np. Alfa) dolutuj na gnieździe SMA R3 10–47 kΩ (SMD 1206 albo THT 0204 z krótkimi nóżkami) między pinem środkowym a GND;
- przed pierwszym włączeniem zmierz EN ↔ GND: ok. 10 kΩ; kilka omów = zwarcie w module.

**v1.8.2 — wersja poprawiona:** pady E22P przesunięte o 1 mm, R2 100 Ω THT na EN ze zworką JP1 (EN z D3 albo z 3V3 — nigdy nie łącz wszystkich trzech padów), C4 100 pF i R3 10–47 kΩ (opcje), szczelina 1 mm przy pinie środkowym SMA, wartości elementów na sitodruku.

**R3 10–47 kΩ (rdzeń SMA → GND) — po co:** daje antenie drogę do masy dla prądu stałego. Antena zawieszona wysoko (maszt, komin) ładuje się elektrostatycznie od wiatru, deszczu, śniegu i pyłu, a ładunek indukuje się też przy pobliskich wyładowaniach. Jeśli pin środkowy anteny nie ma połączenia DC z masą, ładunek nie ma gdzie spłynąć i w końcu rozładowuje się iskrą do wejścia odbiornika (LNA / SX1262), co może je uszkodzić. Rezystor powoli i bezpiecznie go odprowadza, a na 868 MHz nie wpływa na sygnał (jego impedancja jest setki razy większa niż 50 Ω toru).

- **Potrzebny** przy antenach bez zwarcia DC, np. Alfa AOA-868-5ACM.
- **Niepotrzebny** przy antenach ze zwarciem DC do masy, np. Interline — antena sama odprowadza ładunek.
- **Jak sprawdzić:** omomierz na antenie odłączonej od noda, pin środkowy ↔ obudowa złącza: ok. 0 Ω = zwarcie DC, przerwa = dołóż R3.
- Na v1.8.1: SMD 1206 albo THT 0204 z krótkimi nóżkami między pinem środkowym SMA a polem GND obok złącza; na v1.8.2 ma swoje miejsce. To nie jest ochrona odgromowa.

| Płytka v1.8.1 od góry (zmontowana i goła) | Płytka v1.8.1 od spodu (zmontowana i goła) |
|---|---|
| ![PCB od góry](pcb_v1.8.1_gora.jpg) | ![PCB od spodu](pcb_v1.8.1_spod.jpg) |

![Widok od spodu](viz_spod.png)

### Montaż w puszce

Płytka wisi na przelotce N → SMA w ściance puszki; klocek SMA (PETG) przykręcony do płytki odciąża nóżki gniazda, a dwa grzebienie przód/tył trzymają płytkę nad dnem. Grzebienie mają szczeliny co 3 mm w trzech wariantach przesunięcia (0/1/2 mm), co razem daje regulację wysokości co 1 mm. Drukować z PETG (PLA mięknie w puszce na słońcu).

![Klocek SMA](podglad_klocek_sma.png)
![Klocek SMA i grzebienie (przykład szpary 16 mm)](podglad_komplet.png)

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
| `E22P_XIAO_S3_Plus_v1.8.2.zip` | KiCad PCB project v1.8.2 (corrected version) |
| `E22P_XIAO_S3_Plus_v1.8.1.zip` | KiCad PCB project v1.8.1 + Gerbers (JLCPCB), needs fixes during assembly |
| `uchwyty_komplet.zip` | STL: SMA block, front/rear combs (3 slot-offset variants), source files |
| `wspornik_sma.stl` | simple SMA connector bracket (for use without an enclosure) |
| `*.png`, `*.jpg` | wiring diagram, 3D previews and PCB photos |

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

### PCB v1.8.1 / v1.8.2

Two-layer, 40 × 73 mm, 1.6 mm FR4. Edge-mount SMA connector (Amphenol 132289), E22P soldered SMD (all 22 pins), XIAO on pin headers with a cutout for a heatsink, THT capacitors and EN resistor, 50 Ω RF trace (GCPW) with ground via fences, DIO2–T/R CTRL bridge on the board. Also: holes for 5 V / GND wires, a right-angle 1×4 socket for an SHT31 sensor (VIN, GND, SCL, SDA) and a hole for a GPIO43 wire.

**v1.8.1 — fixes during assembly:**
- place the E22P module 1 mm closer to the SMA than the outline;
- instead of the D3 header pin, solder a **100 Ω THT 0204** resistor (1/8 W, approx. Ø1.6 × 3.3 mm) between the XIAO D3 pin and the D3 board pad — it protects the XIAO pin if EN shorts to ground inside the module (approx. 22 mA instead of 50–60 mA);
- with an antenna that is not DC-grounded (e.g. Alfa), add R3 10–47 kΩ at the SMA connector (SMD 1206 or THT 0204 with short leads) between the centre pin and GND;
- before first power-up measure EN ↔ GND: approx. 10 kΩ; a few ohms = short in the module.

**v1.8.2 — corrected version:** E22P pads shifted by 1 mm, R2 100 Ω THT on EN with jumper JP1 (EN from D3 or from 3V3 — never bridge all three pads), C4 100 pF and R3 10–47 kΩ (optional), 1 mm gap at the SMA centre pin, component values on the silkscreen.

**R3 10–47 kΩ (SMA centre → GND) — why:** it gives the antenna a DC path to ground. An antenna mounted high up (mast, chimney) charges up electrostatically from wind, rain, snow and dust, and charge is also induced by nearby lightning. If the antenna centre pin has no DC connection to ground, the charge has nowhere to go and eventually discharges as a spark into the receiver input (LNA / SX1262), which can damage it. The resistor drains it slowly and safely, and at 868 MHz it does not affect the signal (its impedance is hundreds of times higher than the 50 Ω of the line).

- **Needed** with antennas that are not DC-grounded, e.g. Alfa AOA-868-5ACM.
- **Not needed** with DC-grounded antennas, e.g. Interline — the antenna drains the charge itself.
- **How to check:** ohmmeter on the antenna disconnected from the node, centre pin ↔ connector body: approx. 0 Ω = DC-grounded, open = add R3.
- On v1.8.1: SMD 1206 or THT 0204 with short leads between the SMA centre pin and the GND area next to the connector; v1.8.2 has a footprint for it. It is not lightning protection.

| PCB v1.8.1, top (assembled and bare) | PCB v1.8.1, bottom (assembled and bare) |
|---|---|
| ![PCB top](pcb_v1.8.1_gora.jpg) | ![PCB bottom](pcb_v1.8.1_spod.jpg) |

![Bottom view](viz_spod.png)

### Mounting in an enclosure

The board hangs on an N → SMA bulkhead adapter in the enclosure wall; a PETG SMA block screwed to the board relieves the connector legs, and two front/rear combs hold the board above the floor. The combs have slots every 3 mm in three offset variants (0/1/2 mm), giving 1 mm height adjustment overall. Print in PETG (PLA softens in an enclosure in the sun).

![SMA block](podglad_klocek_sma.png)
![SMA block and combs (example 16 mm gap)](podglad_komplet.png)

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
