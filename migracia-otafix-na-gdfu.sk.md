# Prechod z OTAFIX na GDFU bootloader

Na aktualizáciu stačí jeden **companion** na nRF52 (zoznam podporovaných dosiek je
v [Čo budete potrebovať](#čo-budete-potrebovať)). Companion dostane **GDFU Companion bootloader**
a repeater aktualizujete z oficiálnej **mobilnej aplikácie GDFU**.

Ak máte samostatný **GDFU Updater** (napr. na flashovanie bez mobilu), pozri [alternatívny návod s GDFU Updaterom](migracia-otafix-na-gdfu-updater.sk.md).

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
- **Companion** pripojiteľný cez USB, pre ktorý existuje GDFU Companion bootloader
  (OTAFIX na companione netreba, nahráva sa cez USB):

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
- Flasher [zephcore-sk.meshcore.dev](https://zephcore-sk.meshcore.dev): po výbere dosky odtiaľ všetko potrebné nahráte cez USB (najprv **Vstúpiť do režimu DFU**,
  potom **Nahrať!** ▾)
  alebo stiahnete (**Stiahnuť** ▾). V ponuke sú sekcie **ZephCore firmware**,
  **MeshCore to ZephCore migration** (MCtoZC), **OTAFIX bootloader** a **GDFU Slovakia bootloader**.
  Flasher ponúka súbory iba pre vybranú dosku, takže správnu verziu MCtoZC (v6/v7)
  a bootloadera vyberie sám.

**Najprv si pripravte a vyskúšajte companion (krok 1), až potom meňte bootloader
na repeatri (krok 2).** Výmena bootloadera **zmaže aplikáciu** a repeater potom čaká,
kým mu ju nahráte cez GDFU. Bez funkčného companionu by ste museli ísť k repeatru s USB káblom.

## Krok 1: GDFU Companion bootloader na companion

1. Companion pripojte cez USB, otvorte [zephcore-sk.meshcore.dev](https://zephcore-sk.meshcore.dev) a vyberte svoj companion.
   V ponuke pri **Nahrať!** ▾ zvoľte zo sekcie **GDFU Slovakia bootloader** súbor
   `<doska>_companion-…_s140_….zip`, stlačte **Vstúpiť do režimu DFU** a potom **Nahrať!**.
2. Výmena bootloadera **zmaže firmvér companionu**. Potom nahrajte
   zo sekcie **ZephCore firmware** súbor `<doska>-companion-….zip` (opäť cez
   **Vstúpiť do režimu DFU**, prípadne dvojitým stlačením RESET). Ak chcete ostať na MeshCore, nahrajte ho
   z [flasher.meshcore.dev](https://flasher.meshcore.dev).
3. Overte, že companion normálne nabehne a funguje ako doteraz.

Companion bootloader sa spúšťa iba na požiadanie: **podržte tlačidlo DFU a stlačte RESET**.
**Xiao nRF52840 a RAK4631** nemajú tlačidlo, ktoré by bootloader prečítal: tie prepnete
príkazom `start ota` z firmvéru companionu.
Companion sa potom v aplikácii GDFU ukáže ako `GDFU 0x<adresa>`. Obyčajný reset spustí
bežný firmvér companionu.

## Krok 2: Výmena bootloadera na repeatri (cez Bluetooth, OTAFIX)

1. V mobile otvorte [zephcore-sk.meshcore.dev](https://zephcore-sk.meshcore.dev), vyberte dosku **repeatra** a cez **Stiahnuť** ▾ stiahnite:
   - zo sekcie **GDFU Slovakia bootloader**: `<doska>_repeater-…_868_s140_….zip`
     (napr. `wiscore_rak4631_board_repeater-2026.12.4-rc5-22dBm_868_s140_6.1.1.zip`),
   - zo sekcie **MeshCore to ZephCore migration**: `MeshCore_to_ZephCore_SoftDevice_v….zip`,
   - zo sekcie **ZephCore firmware**: `<doska>-repeater-….zip` (nie `.uf2`).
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
5. Rovnako nahrajte **ZephCore repeater**: vyberte ho zo zoznamu firmvérov v aplikácii (zdroj **ZephCore**,
   repeater pre vašu dosku), alebo cez **Import zip** zvoľte stiahnutý `<doska>-repeater-….zip`. Aplikácia upozorní, ak balík nesedí s doskou alebo pásmom repeatra.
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
