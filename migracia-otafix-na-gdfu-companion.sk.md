# Prechod z OTAFIX na GDFU bootloader – s companionom a aplikáciou GDFU

Alternatívny návod pre tých, ktorí nemajú samostatný GDFU Updater, ale iba jeden **companion**
na nRF52 (zoznam podporovaných dosiek je v [Čo budete potrebovať](#čo-budete-potrebovať)). Companion dostane **GDFU Companion bootloader**
a repeater aktualizujete z oficiálnej **mobilnej aplikácie GDFU**.

Návod platí pre repeatre na nRF52 (RAK4631, RAK3401, Seeed Xiao nRF52840, SenseCAP Solar P1,
Heltec T114, ProMicro nRF52840), ktoré dnes aktualizujete cez Bluetooth s OTAFIX bootloaderom.

## Prečo GDFU

OTAFIX aktualizuje cez **Bluetooth**, takže k repeatru musíte prísť na pár metrov.
**GDFU** aktualizuje cez **LoRa rádio (GFSK)**, takže stačí sa k repeatru priblížiť
na stovky metrov až jednotky kilometrov (pozri [Tipy pre väčší dosah](#tipy-pre-väčší-dosah)).
Mobil sa cez Bluetooth pripojí na companion a ten posiela firmvér do repeatra cez rádio.

**POZOR:** GDFU bootloader **nemá aktualizáciu cez Bluetooth**. Po prechode
repeater aktualizujete **iba cez GDFU** (alebo cez USB kábel).

**POZOR:** stock **MeshCore repeater** 1.19.0 a starší sa po `start ota` **neprepne do GDFU**,
zapne namiesto toho Bluetooth. Podpora GDFU príde v nasledujúcej verzii MeshCore
(v nightly buildoch už je). Odporúčame prejsť na **ZephCore** (1.19.0 a novší), ktorý sa
po `start ota` hneď prepne do GDFU režimu. Výhody ZephCore oproti MeshCore:

- dlhšia výdrž batérie,
- hardvérové CAD (detekcia aktivity na kanáli),
- vylepšenia stability.

Tento návod preto rovno prechádza na ZephCore (krok 3).

## Čo budete potrebovať

- Repeater s **OTAFIX 2.1 alebo novším**. Overenie na diaľku: v aplikácii MeshCore
  sa prihláste na repeater a v záložke `Command Line` pošlite `get bootloader.ver`;
  odpoveď má obsahovať OTAFIX a verziu.
- **Companion** s OTAFIX bootloaderom, pre ktorý je GDFU Companion bootloader
  vo [vydaní v2026.12.4-rc2-22dBm](https://github.com/recrof/gdfu-bootloader/releases/tag/v2026.12.4-rc2-22dBm):

  | companion | súbor (`<doska>_companion-<verzia>_…`) |
  |---|---|
  | Heltec T114 | `heltec_t114`, `s140_6.1.1` |
  | Heltec MeshNode T1 | `heltec_t1`, `s140_6.1.1` |
  | LilyGo T-Echo | `lilygo_techo`, `s140_6.1.1` |
  | Faketec / ProMicro nRF52840 | `promicro_nrf52840`, `s140_6.1.1` |
  | Elecrow ThinkNode M1 | `thinknode_m1`, `s140_6.1.1` |
  | RAK4631 | `wiscore_rak4631_board`, `s140_6.1.1` |
  | RAK WisMesh Tag | `wismesh_tag`, `s140_6.1.1` |
  | Seeed Wio Tracker L1 | `wio_tracker_l1`, `s140_7.3.0` |
  | Seeed Xiao nRF52840 | `xiao_nrf52840_ble`, `s140_7.3.0` |

  Na hardvéri je overený iba Heltec T114, ostatné sú zatiaľ iba skompilované.
- Aplikáciu **nRF DFU** v mobile (na výmenu bootloaderov).
- Aplikáciu **GDFU**:
  [Android (Google Play)](https://play.google.com/store/apps/details?id=pt.meshcore.gdfu),
  [iPhone (App Store)](https://apps.apple.com/app/gfsk-dfu-firmware-updater/id6837293282).
- **MCtoZC** v mobile, z https://github.com/recrof/MCtoZC/releases.
  **POZOR: MCtoZC má dve verzie** podľa SoftDevice v bootloaderi repeatra. Musí sedieť s verziou `s140` v názve
  GDFU bootloadera pre vašu dosku (krok 2):
  - `MeshCore_to_ZephCore_SoftDevice_v6.zip` pre s140 6.x (napr. RAK4631, Heltec T114, ProMicro),
  - `MeshCore_to_ZephCore_SoftDevice_v7.zip` pre s140 7.x (napr. Xiao nRF52840, SenseCAP Solar).

  Stiahnite `.zip`, nie `.uf2`.

**Najprv si pripravte a vyskúšajte companion (krok 1), až potom meňte bootloader
na repeatri (krok 2).** Výmena bootloadera **zmaže aplikáciu** a repeater potom čaká,
kým mu ju nahráte cez GDFU. Bez funkčného companionu by ste museli ísť k repeatru s USB káblom.

## Krok 1: GDFU Companion bootloader na companion

1. Z [vydania v2026.12.4-rc2-22dBm](https://github.com/recrof/gdfu-bootloader/releases/tag/v2026.12.4-rc2-22dBm)
   stiahnite pre svoj companion balík **`_companion-<verzia>_s140_<verzia SoftDevice>.zip`**, napr.
   `heltec_t114_companion-2026.12.4-rc2-22dBm_s140_6.1.1.zip`.
   Nie `_nosd.zip` ani `.hex`.
2. Nahrajte ho do companionu rovnako ako pri bežnej OTA aktualizácii
   (`start ota` / aplikácia nRF DFU, zariadenie `XXXXX_OTA`, `Upload`).
3. Výmena bootloadera **zmaže firmvér companionu**. Firmvér companionu potom nahrajte
   znova cez USB: MeshCore z **https://flasher.meshcore.dev**, alebo ZephCore
   z **https://zephcore.meshcore.dev**, ak ste ho na companione mali doteraz (Companion bootloader nemá USB disk
   na `.uf2`; do USB DFU ho dostanete dvojitým stlačením RESET).
4. Overte, že companion normálne nabehne a funguje ako doteraz.

Companion bootloader sa spúšťa iba na požiadanie: **podržte tlačidlo DFU a stlačte RESET**.
**Xiao nRF52840 a RAK4631** nemajú tlačidlo, ktoré by bootloader prečítal: tie prepnete
príkazom `start ota` z firmvéru companionu.
Companion sa potom v aplikácii GDFU ukáže ako `GDFU 0x<adresa>`. Obyčajný reset spustí
bežný firmvér companionu.

## Krok 2: Výmena bootloadera na repeatri (cez Bluetooth, OTAFIX)

1. Z [vydania v2026.12.4-rc2-22dBm](https://github.com/recrof/gdfu-bootloader/releases/tag/v2026.12.4-rc2-22dBm)
   stiahnite `.zip` balík pre svoju dosku a pásmo **868**, s **`_s140_<verzia SoftDevice>.zip`** na konci, napr.
   `wiscore_rak4631_board_repeater-<verzia>_868_s140_6.1.1.zip`.
   Verzia SoftDevice v názve závisí od dosky.
   - Doska musí presne sedieť (RAK4631 = `wiscore_rak4631_board`, RAK3401 = `wiscore_rak3401`,
     Xiao = `xiao_nrf52840_ble`, Solar P1 = `sensecap_solar_p1`, T114 = `heltec_t114`,
     ProMicro = `promicro_nrf52840`).
2. V aplikácii MeshCore sa prihláste na repeater, v záložke `Command Line` pošlite
   `start ota` a počkajte na OK (prípadne zopakujte).
3. V aplikácii nRF DFU pod `File` zvoľte stiahnutý `.zip` balík s bootloaderom,
   vyberte zariadenie `XXXXX_OTA` a stlačte `Upload`.
4. Počkajte na koniec. **Repeater počas toho nevypínajte.**

Po dokončení **repeater nemá aplikáciu**: ostane v GDFU bootloaderi a čaká na firmvér
cez rádio. Na sieti sa neukáže, kým nespravíte krok 3.

## Krok 3: Nahratie firmvéru do repeatra cez aplikáciu GDFU

1. Companion spustite v GDFU režime v dosahu repeatra
   (na prvý raz pokojne pár metrov od neho).
2. Otvorte aplikáciu GDFU a pripojte sa na companion `GDFU 0x…`.
3. Skontrolujte pásmo: **864,1 MHz (868)**, predvolené v tomto vydaní. Musí sedieť s pásmom bootloadera na repeatri.
4. Vyberte nájdený repeater, cez **Import zip** zvoľte stiahnutý **MCtoZC** a spustite aktualizáciu.
   Po dokončení repeater opäť čaká v GDFU režime.
5. Rovnako nahrajte **ZephCore repeater**: vyberte ho zo zoznamu firmvérov (zdroj **ZephCore**,
   repeater pre vašu dosku). Aplikácia upozorní, ak balík nesedí s doskou alebo pásmom repeatra.
   Companion držte pri sebe, kým sa repeater nereštartuje.
6. Overte, že sa repeater ukáže na sieti a že sa naň viete prihlásiť.
   V `Command Line` pošlite `get bootloader.ver`: odpoveď má začínať `gdfu-` a verziou.
7. Companion resetujte, aby nabehol do bežného firmvéru.

## Ďalšie aktualizácie

1. Na repeatri pošlite `start ota` (MeshCore app, `Command Line`). ZephCore prejde do GDFU režimu.
   Ak do 10 minút nezačnete flashovať, repeater sa sám vráti do ZephCore.
2. Companion prepnite do GDFU režimu (DFU + RESET, Xiao/RAK4631: `start ota`), v aplikácii GDFU vyberte repeater a nový firmvér.
3. Po aktualizácii companion resetujte.

## Keď niečo nejde

- **Repeater sa v aplikácii neukáže:** zlé pásmo, repeater nie je v GDFU režime, alebo je mimo dosahu.
- **Companion sa v aplikácii neukáže:** nie je v GDFU režime (podržte DFU a stlačte RESET; Xiao/RAK4631: `start ota`).
- **Návrat na OTAFIX** ide cez USB (dvakrát RESET, skopírovať OTAFIX `.uf2`),
  alebo cez GDFU nahratím OTAFIX bootloadera. Po ňom repeater stratí rádiovú aktualizáciu (GFSK).
- Rádiový prenos nie je šifrovaný ani overovaný: kým sa repeater nereštartuje, zostaňte pri ňom.
- Viac o GDFU: [meshcore.pt/en/projects/gdfu](https://www.meshcore.pt/en/projects/gdfu).

## Tipy pre väčší dosah

- **Vysielací výkon:** toto vydanie vysiela predvolene na **22 dBm** (maximum SX1262). V aplikácii GDFU ho môžete
  znížiť (10–22 dBm). Dodržte limity povolené pre vaše pásmo.
- **Smerová anténa:** na companion pripojte yagi alebo inú anténu s vysokým ziskom
  a nasmerujte ju na repeater.
