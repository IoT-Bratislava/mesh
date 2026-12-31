# Prechod z OTAFIX na GDFU bootloader – s GDFU Updaterom

Alternatívny návod pre tých, ktorí majú samostatný **GDFU Updater**.
Základný postup s jedným companionom a aplikáciou GDFU je v [hlavnom návode](migracia-otafix-na-gdfu.sk.md).

Návod pre repeatre na nRF52 (RAK4631, RAK3401, Seeed Xiao nRF52840, Sensecap Solar P1, Heltec T114, ProMicro nRF52840),
ktoré dnes aktualizujete cez Bluetooth s OTAFIX bootloaderom
(pozri [OTA pre nRF52 (Bluetooth)](https://mesh.om3kff.sk/settings.html#ota-pre-nrf52-bluetooth)).

## Prečo GDFU

OTAFIX aktualizuje cez **Bluetooth**, takže k repeatru musíte prísť na pár metrov.
**GDFU** aktualizuje cez **LoRa rádio (GFSK)**, takže stačí sa k repeatru priblížiť
na stovky metrov až jednotky kilometrov (pozri [Tipy pre väčší dosah](#tipy-pre-väčší-dosah)). Firmvér do repeatra posiela
**GDFU Updater**: malá LoRa doska, ktorú ovládate z mobilu alebo počítača cez Bluetooth.

**POZOR:** GDFU bootloader **nemá aktualizáciu cez Bluetooth**. Po prechode
repeater aktualizujete **iba cez GDFU Updater** (alebo cez USB kábel).

**POZOR:** stock **MeshCore repeater** 1.19.0 a starší sa po `start ota` **neprepne do GDFU**,
zapne namiesto toho Bluetooth. Podpora GDFU príde v nasledujúcej verzii MeshCore
(v nightly buildoch už je). Odporúčame prejsť na **ZephCore** (1.19.0 a novší), ktorý sa
po `start ota` hneď prepne do GDFU režimu. Výhody ZephCore oproti MeshCore:

- dlhšia výdrž batérie,
- hardvérové CAD (detekcia aktivity na kanáli),
- vylepšenia stability.

Tento návod preto rovno prechádza na ZephCore (kroky 2–4).

## Čo budete potrebovať

- Repeater s **OTAFIX 2.1 alebo novším**. Overenie na diaľku: v aplikácii MeshCore
  sa prihláste na repeater a v záložke `Command Line` pošlite `get bootloader.ver`;
  odpoveď má obsahovať OTAFIX a verziu.
- Aplikáciu **nRF DFU** v mobile (ako pri doterajších OTA aktualizáciách).
- **Dosku pre GDFU Updater**, napr. Seeed Wio Tracker L1, RAK4631, Seeed Xiao nRF52840 + Wio-SX1262,
  Xiao ESP32S3 + Wio-SX1262, Heltec V3, Heltec V4, Heltec T096, Heltec Wireless Stick Lite V3
  (úplný zoznam je v [README](https://github.com/recrof/GDFU_updater#updater-boards)).
- **Počítač s Chrome alebo Edge** (prvé nahratie firmvéru do updatera ide cez USB, Web Serial).
- **Chrome na Androide alebo počítači** na správu updatera cez Bluetooth.
  Firefox, Safari a **iPhone nemajú Web Bluetooth**, s nimi to nepôjde.

**Najprv si pripravte a vyskúšajte updater (krok 1 a 2), až potom meňte bootloader
na repeatri (krok 3).** Výmena bootloadera cez rádio **zmaže aplikáciu** (MeshCore)
a repeater potom čaká, kým mu ju nahráte cez GDFU. Bez funkčného updatera
by ste museli ísť k repeatru s USB káblom.

## Krok 1: Nahratie firmvéru do GDFU Updatera

Toto spravíte raz, doma pri počítači.

1. Otvorte webového klienta **https://recrof.github.io/GDFU_updater/** v Chrome alebo Edge na počítači.
   Nič sa neinštaluje; ak chcete, môžete ho pridať ako aplikáciu (PWA) a funguje aj offline.
2. Pripojte dosku updatera cez USB.
3. Stlačte **Update updater**, vyberte svoju dosku a sériový port, stlačte **Flash newest**.
   Klient stiahne posledné vydanie, overí ho, nahrá a dosku reštartuje.
   Ak to nejde, pozri [Keď niečo nejde](#keď-niečo-nejde).

Zlyhanie pri aktualizácii nie je problém, môžete ju kedykoľvek zopakovať.

## Krok 2: Nastavenie updatera

1. V webovom klientovi stlačte **Connect** a vyberte updater. V zozname sa ukáže
   ako napr. `Wio Tracker L1 Updater`.
2. Stlačte **Upload** a nahrajte dva `.zip` súbory pre váš repeater:
   - **MCtoZC** z https://github.com/recrof/MCtoZC/releases.
     **POZOR: MCtoZC má dve verzie** podľa SoftDevice v bootloaderi repeatra. Musí sedieť s verziou `s140` v názve
     GDFU bootloadera pre vašu dosku (krok 3):
     - `MeshCore_to_ZephCore_SoftDevice_v6.zip` pre s140 6.x (napr. RAK4631, Heltec T114, ProMicro),
     - `MeshCore_to_ZephCore_SoftDevice_v7.zip` pre s140 7.x (napr. Xiao nRF52840, SenseCAP Solar).

     Nahrajte `.zip` (súbory `.uf2` updater neprijme).
   - **ZephCore repeater** zo **https://zephcore.meshcore.dev/**.

   Tie repeater dostane po výmene bootloadera.

## Krok 3: Výmena bootloadera na repeatri (cez Bluetooth, OTAFIX)

1. Zo stránky [vydaní gdfu-bootloader](https://github.com/recrof/gdfu-bootloader/releases)
   stiahnite `.zip` balík pre svoju dosku, s **`_s140_<verzia SoftDevice>.zip`** na konci, napr.
   `sensecap_solar_p1_repeater-<verzia>-22dBm_868_s140_7.3.0.zip`.
   Verzia SoftDevice v názve závisí od dosky.
   - Doska musí presne sedieť (RAK4631 = `wiscore_rak4631_board`, RAK3401 = `wiscore_rak3401`,
     Xiao = `xiao_nrf52840_ble`, Solar P1 = `sensecap_solar_p1`, T114 = `heltec_t114`,
     ProMicro = `promicro_nrf52840`).
2. V aplikácii MeshCore sa prihláste na repeater, v záložke `Command Line` pošlite
   `start ota` a počkajte na OK (prípadne zopakujte).
3. Pod `File` zvoľte stiahnutý `.zip` balík s bootloaderom, vyberte zariadenie `XXXXX_OTA` a stlačte `Upload`.
4. Počkajte na koniec. Nahráva sa SoftDevice aj bootloader, trvá to dlhšie ako bežná aktualizácia.
   **Repeater počas toho nevypínajte.**

Po dokončení **repeater nemá aplikáciu**: MeshCore je zmazaný a repeater ostane
v GDFU bootloaderi a čaká na firmvér cez rádio. Na sieti sa neukáže, kým nespravíte krok 4.

## Krok 4: Nahratie ZephCore cez GDFU

1. Updater zapnite v dosahu repeatra (na prvý raz pokojne pár metrov od neho).
2. Vo webovom klientovi stlačte **Scan**. Repeater sa ukáže ako `GDFU <doska> <ID>`,
   napr. `GDFU wiscore_rak4631_board 1A2B3C4D`, so silou signálu.
   - Ak sa neukáže nič, pozri [Keď niečo nejde](#keď-niečo-nejde).
3. Vyberte repeater a súbor **MCtoZC** a spustite flash.
   Po dokončení repeater opäť čaká v GDFU režime.
4. Rovnako nahrajte súbor **ZephCore repeater**.
5. Priebeh vidíte v banneri (cca 1–2 minúty na súbor).
6. Po dokončení sa repeater reštartuje do ZephCore. Overte, že sa ukáže na sieti a že sa naň viete prihlásiť.
   V `Command Line` pošlite `get bootloader.ver`: odpoveď má začínať `gdfu-` a verziou.

## Ďalšie aktualizácie

Odteraz každá aktualizácia repeatra vyzerá takto:

1. Nahrajte nový ZephCore `.zip` do GDFU Updatera (webový klient, **Upload**).
2. Na repeatri pošlite `start ota` (MeshCore app, `Command Line`). ZephCore prejde do GDFU režimu.
   Ak do 10 minút nezačnete flashovať, repeater sa sám vráti do ZephCore.
3. Prineste updater do rádiového dosahu a spustite **Flash** / **Scan**.

Flashovať sa dá aj bez mobilu:

- **Updater s displejom** (Wio Tracker L1, Heltec V3/V4, Heltec T096): na doske vyberte repeater,
  potom súbor, potvrďte a priebeh sledujte na displeji
  (Heltec: krátke stlačenie = ďalej, dlhšie podržanie = potvrdiť).
- **Automaticky:** v Config nastavte `auto_flash=1` a `ble_firmware_mapping`.
  Updater potom po zapnutí sám čaká na cieľ a naflashuje ho.

## Keď niečo nejde

- **„no target found“**: zlé pásmo (`gdfu_profile`), cieľ mimo dosahu, slabý signál pod `min_rssi`,
  alebo `ble_firmware_mapping` neobsahuje pravidlo pre meno cieľa. **Scan** tieto prípady rozlíši.
- **Nahratie firmvéru do updatera (krok 1) nejde:**
  - **nRF52 dosky** (Wio Tracker L1, RAK4631, Xiao nRF52840): dvakrát stlačte RESET
    a na USB disk, ktorý sa objaví, skopírujte `merged.uf2`
    z [posledného vydania](https://github.com/recrof/GDFU_updater/releases).
  - **ESP32-S3 dosky** (Xiao ESP32S3, Heltec): držte **BOOT** (Heltec: **PRG**),
    stlačte RESET, pustite BOOT a skúste znova.
- **Log** v klientovi číta logy updatera, **Watch log** ich ukazuje naživo.
- **Návrat na OTAFIX** ide cez USB (dvakrát RESET, skopírovať OTAFIX `.uf2`),
  alebo cez GDFU nahratím OTAFIX bootloadera. Po ňom repeater stratí rádiovú aktualizáciu (GFSK).
- Úplný opis updatera (anglicky): [README](https://github.com/recrof/GDFU_updater#readme).

## Tipy pre väčší dosah

- **Vyšší vysielací výkon:** v **Config** zvýšte `gdfu_tx_power` (10–22 dBm, predvolene 10).
  Repeater dostane pokyn vysielať rovnakým výkonom. Dodržte limity povolené pre vaše pásmo.
- **Smerová anténa:** na updater pripojte yagi alebo inú anténu s vysokým ziskom
  a nasmerujte ju na repeater.
- **Updater so zosilňovačom a LNA:** dosky s rádiovým front-endom (napr. Heltec V4, Heltec T096)
  vysielajú silnejšie a vďaka LNA lepšie počujú aj slabú odpoveď repeatra.
