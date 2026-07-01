# CANash - ESP32 TWAI (CAN Bus) Rx/Tx Node

Firmware scris în C (ESP-IDF / PlatformIO) pentru implementarea unui nod de comunicație pe magistrala CAN (TWAI) folosind perifericul nativ al microcontrolerului ESP32. Proiectul acoperă configurarea driverului low-level, filtrarea hardware a ID-urilor specifice din rețeaua auto (RPM, viteză) și injecția de pachete în magistrală.

## Funcționalități

* **Inițializare driver TWAI:** Configurat la viteza nativă a magistralei vehiculului (configurare regiștri prin API-ul ESP-IDF).
* **Filtrare hardware pe ID-uri:** Setarea măștilor de filtrare direct în periferic pentru a intercepta doar pachetele de interes (ex: date ABS, turație motor) și a reduce overhead-ul pe CPU.
* **Transmisie de date (Tx):** Funcții pentru construirea cadrelor de date (CAN frames) și trimiterea lor controlată în rețea.
* **Gestiune asincronă:** Utilizarea FreeRTOS pentru a rula citirea buffer-ului de recepție (Rx) într-un task dedicat, prevenind pierderea de cadre (frame drops) în momentele cu trafic intens pe magistrală.

## Structura proiectului

* `src/main.c` - Conține inițializarea structurilor `twai_general_config_t`, `twai_timing_config_t` și `twai_filter_config_t`, task-urile FreeRTOS de procesare și logica de Rx/Tx.
* `src/CMakeLists.txt` - Configurația locală de build pentru înregistrarea componentei în ESP-IDF.
* `platformio.ini` - Definirea mediului de dezvoltare, a plăcii și a flag-urilor de compilare.

## Configurare hardware

Pentru conectarea la rețeaua CAN este necesar un transceiver extern (ex: TJA1050 / MCP2551) legat la pinii selectați în cod:
* CAN_TX -> Transceiver TXD
* CAN_RX -> Transceiver RXD

## Mod de utilizare

1. Se deschide folderul proiectului în VSCode cu extensia PlatformIO instalată.
2. În `src/main.c` se verifică configurarea pinilor GPIO și a vitezei bitrate (ex: `TWAI_TIMING_CONFIG_500KBITS`).
3. Compilează și încarcă codul folosind comanda standard din PlatformIO (`Upload`).
