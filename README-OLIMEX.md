# Frank-Prince v2.0 pentru Olimex RP2350PC / Frank-Prince v2.0 for Olimex RP2350PC

**v2.0-olimex** — motorul **frank-prince v2.00** (frank-sdk), HW-validat pe
placa **Olimex RP2350PC**: video HDMI stabil, sunet pe jack (ES8311),
**tastatură Bluetooth** (adaptor ESP32 pe PS/2) și **pad PS4** (flux NES/Dendy).

The **v2.00 frank-prince engine** (frank-sdk), hardware-validated on the
**Olimex RP2350PC**: stable HDMI video, headphone output (ES8311),
**Bluetooth keyboard** (ESP32 adapter on PS/2) and a **PS4 pad** (NES/Dendy
stream).

## Ce e nou față de v1.04 / What's new vs v1.04

- Motor **frank-prince v2.00** pe frank-sdk (liste de niveluri, browser,
  setări F12, meniu peste jocul pus pe pauză).
- **F6** salvează rapid (quick save), **F12** deschide setările,
  **SDLPoP.ini** funcționează corect.
- **Tastatură BT** prin adaptor ESP32 (PS/2 pe GPIO2/3) și **pad PS4**
  (flux NES/Dendy, doi controale).
- The **v2.00 frank-prince engine** on frank-sdk (level-set browser, F12
  settings, menu over the paused game); **F6** quick save, **F12** settings,
  **SDLPoP.ini** fixed; **BT keyboard** (ESP32 adapter on PS/2, GPIO2/3) and
  a **PS4 pad** (NES/Dendy stream, two controllers).

## Conectare / Wiring (conform frank-sdk `boards/ol.yaml`)

| Semnal / Signal | GPIO | Note |
|---|---:|---|
| PS/2 tastatură — ceas / keyboard clock | **2** | adaptor ESP32 (BT → PS/2) |
| PS/2 tastatură — date / keyboard data | **3** | adaptor ESP32 (BT → PS/2) |
| Pad — DATA 1 (controller 1) | **4** | flux NES/Dendy |
| Pad — DATA 2 (controller 2) | **5** | al doilea controler / second pad |
| Pad — CLK | **6** | |
| Pad — LATCH | **7** | |

Adaptorul ESP32 stă pe **UEXT1** (alimentare 3V3 + cele 6 semnale de mai
sus). Schema completă: PDF-urile de conectare din Release
(`OLIMEX-CONEXIUNI-ESP32.pdf`, `OLIMEX-ADDON-CONEXIUNI-FINALE.pdf`).

The ESP32 adapter sits on **UEXT1** (3V3 + the six signals above). Full
diagrams: the wiring PDFs attached to the Release
(`OLIMEX-CONEXIUNI-ESP32.pdf`, `OLIMEX-ADDON-CONEXIUNI-FINALE.pdf`).

## Firmware-ul adaptorului / The adapter firmware

- **[bluepad32-kbd](https://github.com/nicolaebizi/bluepad32-kbd)** —
  varianta cu **ceas RISING** (commit **`7562b78`**); asset-ul **v1.1 FULL**
  din Release-urile repo-ului. / the **RISING-clock** variant (commit
  **`7562b78`**); the **v1.1 FULL** release asset of that repo.

## REGULA DE ORDINE LA PORNIRE / BOOT-ORDER RULE (important!)

1. Pornește jocul cu adaptorul ESP32 **inactiv** (fără niciun dispozitiv BT
   conectat la pornirea jocului).
2. După ce jocul a pornit (ecranul de bun venit), asociază tastatura / pad-ul
   (pair).
3. Un dispozitiv BT conectat **înainte** de pornire blochează citirea
   LATCH a driverului nespad (jocul nu mai răspunde la pad).

1. Power the game with the ESP32 adapter **idle** (no BT device connected
   at boot).
2. Pair the keyboard / pad **after** the game is up (welcome screen).
3. A BT device connected **at boot** hangs the nespad latch read (the pad
   stops responding).

## Build

```bash
git submodule update --init frank-sdk
./build.sh OL
# sau / or, explicit:
cmake -S . -B build -DFRANK_BOARD=OL -DCMAKE_BUILD_TYPE=Release
cmake --build build -j8
```

frank-sdk rezolvă `PICO_BOARD=frank_ol`, HDMI pe backend **HSTX**, consola
pe UART. Profilul CPU: **378 MHz** (ceasuri sigure 378/66/66 la pornire;
setările pot ridica ulterior). frank-sdk resolves `PICO_BOARD=frank_ol`,
HDMI on the **HSTX** backend, console on UART. CPU profile: **378 MHz**
(safe 378/66/66 clocks at boot; the settings may raise them afterwards).

### Reproducibilitate / Reproducibility

- frank-sdk (submodul): commit **`5ae5ed1b17869659b28825f566bee027e3fc2594`**
  ([github.com/nicolaebizi/frank-sdk](https://github.com/nicolaebizi/frank-sdk),
  baza `153b6952` upstream + integrarea input OLIMEX).
- Firmware-ul validat pe HW: `frank-prince-olimex-v2.uf2`,
  SHA-256 `933144aae38a58e7454240b5c086945f60b9e749b98337261355c3ee6705f435`.
- The HW-validated firmware: `frank-prince-olimex-v2.uf2`, SHA-256
  `933144aae38a58e7454240b5c086945f60b9e749b98337261355c3ee6705f435`.

## Flash

1. Ține apăsat **BOOT1** + apasă **RESET** → apare unitatea **RPI-RP2**.
2. Copiază `frank-prince-olimex-v2.uf2` (din Release).
3. Placa repornește cu firmware-ul. Video: HDMI 640×480@60; audio: jack.

## DATELE JOCULUI / GAME DATA — NU sunt incluse (©)

**Română:** acest repo conține DOAR firmware și documentație. Datele jocului
(`prince.zip` — sprite-uri, muzică, midis) sunt **protejate de copyright și
NU sunt incluse**. Descarcă-le manual din
[github.com/rh1tech/frank-prince](https://github.com/rh1tech/frank-prince),
dezarhivează și copiază folderul `prince` pe cardul SD formatat FAT32.

**English:** this repository contains firmware and documentation only. The
game data (`prince.zip` — sprites, music, midis) is **copyrighted and NOT
included**. Download it manually from
[github.com/rh1tech/frank-prince](https://github.com/rh1tech/frank-prince),
unzip, and copy the `prince` folder to a FAT32-formatted SD card.

## Credits

- **frank-prince / FRANK / frank-sdk** — Mikhail Matveev (rh1tech)
- **SDLPoP** — David Nagy și contributorii
- **Prince of Persia (1989)** — © Jordan Mechner / Broderbund
- **bluepad32-kbd** (adaptorul ESP32 BT) — Ricardo Quesada (bluepad32) +
  integrarea PS/2-kbd a repo-ului

Licențe: vezi `LICENSE` și sursele respective. Portarea Olimex se respectă
aceleași licențe ca proiectul de bază.
