# PRZEKAZANIE — strona meshcoresouth.pl (MeshCore Południe, wersja PHP)

Dokument do wklejenia na start nowego czatu razem z paczką plików (`meshcoresouth-przekazanie.zip`).
Stan: koniec dotychczasowych prac nad stroną główną + sekcją Mapper.

## 1. Czym jest projekt

Strona społeczności **MeshCore Południe** (sieć LoRa mesh off-grid, preset **SF6**, południe Polski).
Jedna długa strona z sekcjami-kotwicami + podstrona `statystyki.php` (w budowie).
Styl odtworzony z działającej wcześniej wersji strony (React): granat `#0A0E17` + szmaragdowa zieleń `#10B981`,
fonty Manrope / Inter / JetBrains Mono, karty w stylu dashboardu. Niebieski (`#6C7BFF`) tylko na przycisku „Dołącz do Społeczności".

## 2. Środowisko i sposób pracy

- Hosting: **zwykły hosting PHP (bez VPS)**, pliki wgrywane ręcznie (FTP/panel). Bez Node, bez builda.
- Po każdej zmianie: oddaj **zip z całym projektem** i wypisz **dokładnie, które pliki wgrać**.
  Częściowe wgranie to realne ryzyko: raz wgrano `index.php` bez `assets/style.css` i sekcja Mapper wyglądała na zepsutą.
- Cache: `header.php` i `footer.php` doklejają `?v=filemtime(...)` do `style.css` i `rpt-map.js`, więc po wgraniu wystarczy zwykłe odświeżenie.
- Kontener roboczy Claude’a się resetuje: trzeba rozpakować zip, a do lintu `apt-get update && apt-get install -y php-cli`.
  Do zrzutów ekranu działa Playwright (Chromium) + `php -S 127.0.0.1:PORT`.

## 3. Struktura plików

```
index.php                strona główna (całość treści)
statystyki.php           placeholder „w budowie"
favicon.svg              (w głównym katalogu na serwerze; NIE ma go w paczce — użytkownik ma własny)
includes/
  config.php             WSZYSTKIE linki i stałe presetu — edytuj tylko tu
  header.php             <head>, favicon, nawigacja (wersjonowany style.css)
  footer.php             stopka + <script rpt-map.js> (wersjonowany)
  map-svg.php            render_coverage_map(): 16 województw jako osobne <path class="voi">
  voivodeships.json      granice województw (dane simplemaps.com / Map-of-Poland, MIT)
api/rpt.php              serwerowy proxy do nodes.json + migawka awaryjna
assets/
  style.css              wszystkie style
  rpt-map.js             pobieranie węzłów, rysowanie mapy, podświetlanie województw
README.md                krótka instrukcja uruchomienia/dodawania stron
```

Nowa podstrona = plik `.php`: ustaw `$page_title`/`$page_description`, `require includes/header.php`, treść, `require includes/footer.php`.

## 4. Menu i sekcje strony głównej

Menu: Co to jest? · Jak zacząć? · Pobierz · Sprzęt · Konfiguracja · **Zasięg** · **Mapper** (kotwica `/#mapper`) · Statystyki (`/statystyki.php`) · przycisk „Mapa ↗".

Kolejność sekcji w `index.php`: hero („Sieć, której nikt nie wyłączy." + przyciski + karta **Parametry sieci**) → Co to jest MeshCore (6 kart) → Jak zacząć (3 kroki) → Pobierz aplikację (6 kart) → Rekomendowany sprzęt (companiony i repeatery) → Centrum konfiguracji (3 narzędzia + panel „Ustawienia radia SF6") → Dlaczego SF6, a nie SF8? → **Zasięg** (`#zasieg`: mapa Polski) → **Mapper** (`#mapper`: karty Android/iOS + przycisk mapy Mappera).

## 5. Ustalone treści i decyzje

- Preset (z `config.php`): **869.618 MHz · SF6 · BW 62.5 kHz · CR8 · ID 2 bytes**; plakietka „PRESET: POŁUDNIE SF6".
- Stopka: „MeshCore Południe SF6 — niezależna komunikacja off-grid." + GitHub / Dokumentacja / Kontakt (mailto).
- „Dołącz do Społeczności" → grupa na Facebooku (`URL_COMMUNITY`). Discord (`URL_DISCORD`) zostaje w configu, ale nieużywany.
- Usunięte na prośbę użytkownika: karty „Status sieci", „Pogoda", „Infrastruktura regionu", formularz kontaktowy, przycisk „Analiza & Symulator" (nie istnieje), opis z listą regionów.
- Tekst „Dlaczego SF6" jest wpisany dokładnie według użytkownika (zawiera tezę o „nawet 500 nodach" — jego sformułowanie, nie weryfikowane przeze mnie).
- Mapa w menu i „Otwórz Mapę ↗" → `URL_LIVE_MAP` = **https://meshcorekk.xyz/** (zmienione ostatnio).
- Sekcja Mapper: APK → `https://meshcoresouth.pl/mapper/apk/`, iOS → TestFlight `https://testflight.apple.com/join/er4ZSaRm`,
  przycisk „Otwórz mapę Mappera ↗" → `https://meshcoresouth.pl/mapper` (osobna aplikacja; tego kodu w tym projekcie nie ma). Ikony Android/iOS to inline SVG.
- Przycisk „Mapper ↓" w sekcji Zasięg przewija do `#mapper`.

## 6. Mapa zasięgu i dane węzłów (najważniejsza i najwrażliwsza część)

- Źródło: `https://stats.meshcoresouth.pl/nodes.json` (to **własna** strona użytkownika, nie ma tam teraz dostępu do zmian). Rekord:
  `city, id_byte, id_full, last_advert, lat, lon, name, role` (`role`: `REPEATER` / `ROOMSERVER`).
- Filtr: tylko role pasujące do `/repeat/i`. Napis pod mapą: „N węzłów RPT · dane z 24h · na żywo" (przy migawce: „migawka · źródło chwilowo niedostępne").
- **Ścieżka A (działa):** `rpt-map.js` robi `fetch` prosto z przeglądarki do `nodes.json?t=<timestamp>` co 30 s. CORS na `stats.meshcoresouth.pl` jest poprawny (potwierdzone w produkcji).
- **Ścieżka B (nie działa na tym hostingu):** `api/rpt.php` próbuje pobrać plik serwer→serwer. Diagnostyka z produkcji:
  `curl_errno 7 "Couldn't connect to server"` po ~200 ms, `fopen: Network is unreachable`, `curl_available:true`, `allow_url_fopen:true`;
  wymuszenie IPv4 nie pomogło → blokada ruchu wychodzącego po stronie hostingu. Nie da się tego obejść kodem PHP.
  Endpoint zwraca wtedy **wbudowaną migawkę** (225 rekordów z 2026-09-16) i `fallback:true`, plus pole `debug` z przyczyną.
- **Uwaga:** migawka jest już nieaktualna (na żywo było 281 węzłów w październiku). Warto ją odświeżyć albo usunąć, jeśli ścieżka A wystarcza.
- Rzutowanie lat/lon → piksele SVG (viewBox 1000×950): `x=|lon−14.07|·(1000/10.20)`, `y=|lat−54.90|·(950/5.90)` — ten sam wzór w `config.php` (`project_lat_lon`) i w `rpt-map.js`.
- Podświetlanie województw jest automatyczne: `isPointInFill` sprawdza, w którym polygonie leży repeater; aktywne województwo dostaje klasę `voi-active` i jest przenoszone na wierzch DOM (inaczej sąsiad zasłania kontur).
  Nieaktywne mają szary kontur, aktywne zielony kontur + półprzezroczyste wypełnienie.

## 7. Stan na koniec i otwarte sprawy

1. **Informacja o aplikacjach (Android APK / iOS TestFlight) w instrukcji Mappera oraz na stronie Mappera w wersji desktop** — prośba użytkownika;
   wymaga plików aplikacji Mapper (osobny projekt, `meshcoresouth.pl/mapper`). Do zrobienia po wgraniu jego kodu/instrukcji HTML.
2. **Strona Statystyki** — na razie placeholder; docelowo dane z bota (użytkownik zapowiedział „później").
3. Migawka w `api/rpt.php` do odświeżenia lub usunięcia; ewentualnie zapytać hosting o odblokowanie ruchu wychodzącego do `stats.meshcoresouth.pl`.
4. Sekcje „Pobierz" i „Konfiguracja" prowadzą na zewnętrzne adresy (liamcottle, flasher.meshcore.io, meshcoresouth.pl/rpt/) — warto okresowo sprawdzić, czy wersje plików (np. v1.42.0) nie są nieaktualne.
5. Nie testowano ostatnich zmian na żywym serwerze użytkownika (tylko lokalnie: lint PHP + zrzut ekranu sekcji Mapper).

## 8. Ścieżka bezpieczeństwa przy zmianach

- Zmiany tekstów/linków: tylko `index.php` i `includes/config.php`.
- Zmiany wyglądu: `assets/style.css` (po zmianie wgraj też `includes/header.php`, jeśli ruszano link do arkusza).
- Przed oddaniem: `php -l` na zmienionych plikach, `node --check assets/rpt-map.js`, w razie zmian wizualnych zrzut przez Playwright.

## 9. Flasher SF6 (dodany 2026-11-11)

- Strona `flasher.php` + `assets/flasher.js` (+ style `.fl-*` na końcu `assets/style.css`), link „Flasher” w menu, karta „Web Flasher” w Konfiguracji prowadzi teraz na `/flasher.php` (`URL_FLASHER`; oficjalny flasher został w `URL_FLASHER_OFFICIAL`).
- Dane: `/flasher/manifest.json` + `/flasher/firmware/<rola>/<wersja>/…` — NIE są w tej paczce. Wgrywa je automatycznie repo
  `aventurovan/meshcore-sf6-firmware` (GitHub Actions, co 3 h sprawdza oficjalne wydania MeshCore, buduje wszystkie płytki z `sf6.conf`, wgrywa przez FTP).
- ESP32: wgrywanie przez esptool-js (Web Serial), aktualizacja 0x10000 / czysta instalacja merged 0x0.
- Rola „Companion + Mapper SF6” (Wio Tracker L1, T-Echo z ekranem): nasz firmware z repo meshcore-sf6-mapper-firmware (wydanie latest-build), synchronizowany raz dziennie workflow „Firmware Companion + Mapper SF6” (index/companion-mapper.json, pliki w /flasher/firmware/companion-mapper/).
- Opcja „Najpierw wyczyść całą pamięć urządzenia”: ESP32 – erase all + obraz merged od 0x0; nRF52 – najpierw DFU programu `assets/nrf52-erase-s140v6/v7.bin` (źródło w repo `tools/nrf52-erase`), który kasuje aplikację i dane i wraca do DFU, potem automatycznie DFU MeshCore.
- nRF52: wgrywanie z przeglądarki przez bootloader (serial DFU jak adafruit-nrfutil, paczka .zip) – `assets/nrf-dfu.js`; najpierw 1200 bps touch, potem wybór nowego portu DFU. Zapasowo: tryb DFU + przeciągnięcie .uf2. RP2040: tryb DFU + .uf2.
- Room Server usunięty z flashera i z automatycznych buildów (decyzja 2026-11-12).
- Karta „Baza Prefiksów” usunięta (prefix.meshcoresouth.pl nie istnieje); zamiast niej karta „Prefiks 2 bajty (ID)” i blok #rpt-config w sekcji Konfiguracja: `set path.hash.mode 1` dla RPT + ścieżka w aplikacji dla companionów.
- Podstrona instrukcja.php: zakładki Companion / Repeater (#companion, #repeater), komendy RPT z presetu w config.php (set radio, tx 22 = max, path.hash.mode 1, advert 60 min, flood 12 h), miejsce na przyszłe „regiony”. Link w menu „Instrukcja”, w kroku 3 „Jak zacząć” i w bloku #rpt-config. Menu chowa się poniżej 1000 px (brak menu mobilnego).
- Menu: 3 rozwijane grupy (Sieć / Start / Aplikacje) + Flasher, definiowane w tablicy `$menu` w includes/header.php; poniżej 1000 px przycisk ☰ z pełnym menu mobilnym.
- Podstrona meshspeed.php: strona produktowa aplikacji MeshSpeed w kolorach aplikacji (style `.ms-*`, fonty IBM Plex z /meshspeed/fonts). Wersję APK odczytuje sama z /meshspeed/apk/. Link TestFlight: stała URL_MESHSPEED_IOS w config.php (dopóki brak – karta „Wkrótce”).
- Instrukcja repeatera: najpierw konfiguracja w aplikacji na telefonie (tabela ustawień), potem CLI.
- Podstrona mapper-sf6.php: strona produktowa Mappera SF6 w kolorach aplikacji Mapper (style `.mp-*`, granat + błękit). Wersję APK odczytuje sama z /mapper/apk/. Menu Aplikacje → Mapper SF6 i sekcja #mapper na głównej („Więcej o Mapperze ›”) prowadzą tutaj.
- 2026-11-12: strona główna w nowym, jasnym stylu edukacyjnym (index.php ustawia `$body_class = 'theme-light'`; header.php dokłada wtedy fonty Nunito i klasę na <body>; style `.theme-light` i `.hl-*` na końcu style.css). Pozostałe podstrony nadal w ciemnym stylu. Licznik repeaterów: element #rpt-count uzupełniany przez rpt-map.js. Kotwice (#co-to-jest, #jak-zaczac, #pobierz, #sprzet, #konfiguracja, #rpt-config, #zasieg, #mapper) zachowane. Poprzednia wersja index.php jest w historii repo.
- Region w tekstach strony: zawsze „Południe Polski” (nie wymieniać Śląska, Podbeskidzia i Małopolski).
- 2026-11-12: wszystkie podstrony w jasnym stylu edukacyjnym – header.php domyślnie ustawia `$body_class = 'theme-light'`. Style podstron (.fl-*, .in-*, .ms-*, .mp-*) dostają jasne kolory przez nadpisanie zmiennych w sekcji „PODSTRONY w jasnym stylu” na końcu style.css. MeshSpeed i Mapper zachowują swój akcent (pomarańczowy / błękitny), a makiety telefonów zostają w ciemnych kolorach aplikacji.
- 2026-11-14: Konfigurator RPT przebudowany: `rpt/index.php` (header/footer strony, jasny styl, klasy `.rp-*` w style.css) + `assets/rpt.js`. Stary `rpt/index.html` zastąpiony przekierowaniem na `/rpt/index.php`, `rpt/.htaccess` = `DirectoryIndex index.php index.html`. Bez Tailwind/lucide; zostają tweetnacl 1.0.3 (generator klucza) i Leaflet 1.9.4 (mapa). CLI repeatera nie ma promptu: każda komenda czeka na linię „  -> ” (timeout 1,5 s). Poprawki względem starej wersji: zamykanie mapy, odczyt BW/SF/duty cycle, maskowanie hasła i klucza prywatnego w terminalu, etykiety ACL (0=usuń/gość, 1=odczyt, 2=odczyt+zapis, 3=admin; pełny klucz 64 hex), wykrywanie płytki po USB VID, zegar spieszący się → clkreboot, przycisk „Szybka konfiguracja Południe SF6” (radio, tx 22, hash 1, advert 60 min/12 h, flood.max 32 + weryfikacja odczytem), walidacja nazwy/haseł/advertów/tx, potwierdzenie OTA i zmiany klucza, generator nie tworzy ID 00/FF, eksport pyta o klucz prywatny. Na serwerze zostały stare `rpt/index3.html`, `rpt/index4.html`, pusty `rpt/rpt.zip`.
- 2026-11-14 (2): /rpt/ przebudowany na „pulpit B + kreator A” (makiety na kanwie projektu). Przed połączeniem ekran startowy; po połączeniu: ciemna karta repeatera z wynikiem zgodności 0–6 (radio SF6, prefiks 2 B, moc 22, adverty 60/12/32, lokalizacja, zegar) i „Napraw wszystko”, kafelki z przyciskami Popraw, panel „Na żywo” (stats-core, stats-radio, stats-packets, power, neighbors – co 30 s), zakładki ustawień, dziennik jako oś czasu + rozwijana konsola CLI z gotowymi komendami i pobraniem .txt, GPS przy lokalizacji, kreator 5 kroków (preset, nazwa i miejsce, hasła, zegar, restart; zegar do przodu → clkreboot). Stare rpt/index3.html, index4.html, rpt.zip usunięte z FTP (workflow „Podgląd plików FTP” ma teraz pole delete).
- 2026-11-15: Flasher: rola „MeshSpeed (ThinkNode M9)” z repo thinknode-m9-sf6 (wydanie latest-build) – workflow „Firmware MeshSpeed (ThinkNode M9)” co 6 h, scripts/m9_sync.py, index/meshspeed.json, pliki w flasher/firmware/meshspeed-m9/<wersja>/. Aktualizacja bez kasowania wgrywa app pod 0x10000 i czyści otadata (0xe000), żeby po aktualizacji przez WiFi uruchamiała się nowa wersja; z kasowaniem: pełny obraz od 0x0.
- 2026-11-15: Android: flasher i konfigurator RPT na Androidzie używają WebUSB (assets/web-serial-polyfill.js, Google, Apache-2.0) zamiast Web Serial – działa z płytkami z natywnym USB (CDC: ESP32-S3/C3/C6, nRF52, RP2040), nie z CP2102/CH340. Komunikat #flAndroid we flasherze.
- 2026-11-15: Flasher: rola „Własny firmware” (dla zaawansowanych) – plik z dysku: ESP32 .bin (wykrywa pełny obraz → 0x0 / aplikację → 0x10000, adres do zmiany, opcja czyszczenia otadata, kasowanie), nRF52 paczka DFU .zip (ta sama ścieżka DFU co oficjalne, z kasowaniem), .uf2 – tylko włączenie trybu DFU.

## Wersja bazowa MeshCore we flasherze (15.11.2026)
- `scripts/base_version.py`: dla Mappera i MeshSpeed czyta `MESHCORE_REF` z `build.yml` ich repo i dopasowuje do tagów meshcore-dev/MeshCore (np. `v1.18.0`); gdy to nie tag – `FIRMWARE_VERSION` z MyMesh.h + skrót commita. Pole `base` w index/*.json i w manifeście, flasher pokazuje „na bazie oficjalnego MeshCore …”.
- Workflowy firmware robią checkout `ref: github.ref` (najnowszy stan), bo równoległe uruchomienia nadpisywały manifest starym indeksem (stąd zła data Mappera).

## Statystyki (15.11.2026)
- `statystyki.php` + `assets/statystyki.js`: kafelki (aktywne węzły, repeatery, obserwatorzy online, łącza 24 h, pakiety/min, /h, /24 h, zajęcie kanału), wykres ruchu godzinowego 24 h, top 10 repeaterów, rozkład skoków. Odświeżanie co minutę z przeglądarki.
- Źródło: `URL_LIVE_STATS` = https://live.meshcoresouth.pl/api/export/statystyki.json (endpoint w repo aventurovan/live-mesh-map-pl, cache 60 s, CORS *). `URL_OUR_LIVE_MAP` = https://live.meshcoresouth.pl/. `URL_LIVE_MAP` (menu „Mapa ↗”, „Otwórz mapę”) = https://live.meshcoresouth.pl/ (od 16.11.2026, wcześniej meshcorekk.xyz).
- Style: sekcja `.st-*` na końcu `assets/style.css`.

## loop.detect (16.11.2026: moderate, 17.11.2026 cofnięte na minimal)
- 17.11.2026: na prośbę użytkownika wszystko z powrotem na **minimal** (sf6.conf `LOOP_DETECT=minimal`, /rpt/, instrukcja, szablon mapy). Poniżej opis mechanizmu – wartość docelowa to teraz minimal.
- Firmware: `sf6.conf` → `LOOP_DETECT=moderate`; `apply-sf6.py` zmienia domyślne `_prefs.loop_detect` w `examples/simple_repeater/MyMesh.cpp` (wszystkie płytki RPT; oficjalnie `minimal`). Działa przy czystej instalacji / z kasowaniem.
- /rpt/: 7. kafelek „Wykrywanie pętli” (`get loop.detect`), w presecie i „Napraw wszystko” (`set loop.detect moderate`); na firmware bez tej komendy kafelek „brak w tym firmware” i preset ją pomija.
- instrukcja.php: `set loop.detect moderate` w komendach repeatera. Mapa na żywo: szablon „Repeater podstawowy (Południe SF6)” ma loop.detect moderate.

## Zasięg sieci – ludność (19.11.2026)
- statystyki.php: sekcja „Zasięg sieci” (po kafelkach): % mieszkańców strefy w zasięgu, pasek dobry (≥10 dB) / na granicy (0–10 dB) / poza, miasta/miasteczka/wsie/przysiółki, największe miejscowości w zasięgu i poza nim.
- Źródło: `URL_LIVE_POPULATION` = https://live.meshcoresouth.pl/api/export/ludnosc.json (w repo live-mesh-map-pl: to samo obliczenie co /api/ludnosc-zasieg, ale z CORS, bez diagnostyki, liczone najwyżej raz na 30 min). Strona odpytuje co 10 min.

## Statystyki – poprawki (19.11.2026)
- Usunięta żółta notka „Dane dopiero się zbierają…” i zdanie o odświeżaniu co minutę; „Wiadomości na kanałach”: „ostatnia doba”.
- Odświeżanie wszystkich danych co godzinę (stan „na żywo · co godzinę”).
- Dymek z liczbą po najechaniu na słupek (ruch w ciągu doby i historia) – `.st-tip`, atrybut `data-tip` na `.st-col`.
- Kafelek „Pokrycie strefy”: liczba repeaterów była 0 (błąd w mapie: `r.sites` → `r.noeuds`, poprawione w live-mesh-map-pl) + przycisk „zobacz strefę ↗” → okno (`<dialog id="stStrefa">`) z mapą Polski ze strony głównej (`render_coverage_map()`), podświetlone województwa strefy (z `strefa.opis` w statystyki.json) i repeatery. Nazwy województw porównywane bez polskich znaków (w voivodeships.json jest „ślaskie”).
- 19.11.2026 (2): z „Zasięgu sieci” usunięte rodzaje miejscowości i listy największych w/poza zasięgiem; pod „Najczęściej używane repeatery” nowa lista „Najwyżej położone repeatery” (TOP 10, `najwyzsze` w statystyki.json: wysokość terenu z modelu w miejscu repeatera, repeatery słyszane w 7 dniach).
- 19.11.2026 (3): dane statystyk zapisywane co godzinę: workflow „Statystyki – zapis danych” (`.github/workflows/statystyki-dane.yml`, cron :00) pobiera statystyki.json, statystyki-historia.json i ludnosc.json z live.meshcoresouth.pl i wgrywa je przez FTP do `/dane/` na hostingu. statystyki.js czyta `/dane/*.json` (od razu po wejściu), mapę na żywo tylko awaryjnie. Gdy mapa nie odpowie, na serwerze zostaje poprzedni plik.

## Alerty sieci (19.11.2026)
- `alerty.php` + `assets/alerty.js` (menu Sieć → Alerty sieci): krytyczne i pozostałe problemy, kafelki z liczbą (klik = filtr), filtr rodzaju, „od kiedy”, link „na mapie”.
- Dane: `/dane/alerty.json` (workflow „Statystyki – zapis danych”, co godzinę), awaryjnie `URL_LIVE_ALERTS` = https://live.meshcoresouth.pl/api/export/alerty.json. Eksport w live-mesh-map-pl: alerty MeshCore bez stanu companiona mapy i usług serwera, komunikaty tłumaczone na polski po stronie serwera (`src/tlumacz-pl.js`, słownik i18n-pl.json).
- 19.11.2026: alerty.php – wyszukiwanie repeatera (nazwa i treść, bez polskich znaków) i sortowanie: od najstarszych / od najnowszych / nazwa A–Z / Z–A.

## Instrukcja MeshSpeed (24.11.2026)
- `meshspeed-instrukcja.php`: instrukcja aplikacji z README repo aventurovan/meshspeed (15 rozdziałów, w tym „Kody QR i linki” i „Funkcje testowe” (USB, OTAFIX, aktualizacja repeatera przez Bluetooth), spis treści, ekrany w ramkach telefonu, powiększanie po kliknięciu, „Ostatnie wersje” z CHANGELOG.md, tylko X.Y.0, bez linku do prywatnego repo). Link: chip „Wersja X · instrukcja ›” na meshspeed.php.
- Ekrany i lista zmian (`*.webp`, `zrzuty.json`, `zmiany.json`) robi workflow **„Zrzuty do instrukcji”** w repo aventurovan/meshspeed (`.github/workflows/zrzuty-instrukcji.yml`, ręcznie, po większych zmianach w aplikacji; repo prywatne, więc workflow musi być tam): pobiera `scripts/meshspeed_zrzuty.py` z tego repo, uruchamia www/ z atrapą radia (tests/mock-ble.js, podmienione nazwy węzłów), prawdziwe mapy/teren/pomiary Mappera tylko do odczytu (zapisy do bazy przechwytywane) i wgrywa do `meshspeed/instrukcja/` na serwerze. Strona bierze ekrany stamtąd; `strona/assets/msi/` to zapas zrobiony lokalnie bez map.
- Gdy zmieni się wygląd/ID elementów w aplikacji, kroki w skrypcie mogą wymagać poprawki (nieudany krok = workflow czerwony, lista w logu). Tekst instrukcji jest w PHP – przy nowych funkcjach dopisać ręcznie na podstawie README.
- meshspeed.php: w makiecie telefonu „Kasia” → „Sylwia”.
- Flasher – przebieg na stronie (24.11.2026): lista kroków `#flSteps` (obiekt `UI` w flasher.js: begin/run/ok/user/fail, `timer` = odliczanie znanego czasu, `elapsed` = ile trwa / ile zwykle) i podpis paska `#flBarLbl`; `nrf-dfu.js` zgłasza fazy przez `onPhase` (open, erase, send, commit, activate). Poprawki: przyciski odblokowywały się w trakcie wgrywania (`lockUi(false); return nrfFlash(…)` w try/finally) – stąd równoległe OTAFIX + firmware i „port is already open”; teraz `await` + `busyGuard()`. `openPort`/`releaseAll` w nrf-dfu.js zamykają port zostawiony przez poprzednią próbę. „Wgraj od razu” / „Wgraj teraz firmware SF6” na urządzeniu bez trybu DFU samo robi 1200 bps i ponawia. `explain()` tłumaczy typowe błędy portu.
- Flasher + RPT – bootloader i następny krok (24.11.2026): `readCli(port, cmds)` i `describeBootloader(v)` w nrf-dfu.js (CLI `ver`, `board`, `get bootloader.ver` przez USB; OTAFIX ≥ 2.2 = OK). Flasher nRF52: krok „Odczyt urządzenia” przed trybem DFU; w sekcji OTAFIX przycisk „Sprawdź bootloader przez USB” (`otafixCheck`, tylko odczyt). Po udanym wgraniu roli repeater pole `#flNext` z przyciskiem do `/rpt/`. Konfigurator `/rpt/`: `readBootloader()` po odczycie ustawień – `#info_bl` w nagłówku i zdarzenie OTAFIX / bez OTAFIX.
- Flasher – panel „Przebieg” (24.11.2026): krok 3 ma dwie kolumny (`.fl-s3grid`): akcje po lewej, po prawej przyklejony panel `#flRun` z krokami, paskiem, statusem, jednym przyciskiem `#flCont` („Kontynuuj – wybierz port DFU”, `setCont(fn)` – wspólny dla firmware, kasowania i OTAFIX) i zawsze widocznym dziennikiem `#flLog`. Na wąskim ekranie panel jest pod akcjami, a przy starcie strona przewija do niego. `inDfu(port)`: VID 0x239a/0x2886 bez bitu 0x8000 w PID = bootloader – wtedy bez restartu 1200 bps i bez ponownego wyboru portu.
- Konfigurator RPT – MeshCore 1.19 (03.12.2026): zakładka Dostęp ma trzecie pole „Hasło tylko do odczytu” (`set ro.password`; `get ro.password` – na 1.18 odpowiada „??:”, wtedy pole jest wyłączone z dopiskiem „wymaga firmware 1.19+”), przycisk „Wyłącz hasło tylko do odczytu” (`set ro.password` bez wartości), kontrola, że hasła admin/gość/odczyt są różne (firmware 1.19 odrzuca takie same), maskowanie w dzienniku. Po połączeniu `checkFwUpdate()` porównuje wersję z `/flasher/manifest.json` (rola repeater) i pokazuje „Dostępny nowszy firmware” albo „Firmware aktualny”.
- Flasher – „Co nowego” (03.12.2026): przy wersji przycisk „Co nowego w X ›” otwiera okno z najważniejszymi zmianami po polsku. Treść w `strona/assets/fw-zmiany.json` (klucz = numer oficjalnego MeshCore, np. "1.19.0"; `data`, `zrodlo`, `sekcje[{tytul, pkt[]}]`, HTML dozwolony). Przy każdym nowym wydaniu dopisać wpis na górze (z release notes i commitów między tagami). Przycisk pokazuje się, gdy wersja roli albo jej baza ma wpis; starsze wersje są w oknie pod „Wcześniejsze wersje”.
- Flasher – tryb DFU (06.12.2026): `inDfu()` rozpoznaje port bootloadera tylko po znanych PID-ach (`BOOT_PIDS`: 0x239a → 0x0029/0x002a/0x0071, 0x2886 → 0x0044/0x0045). Wcześniej „PID bez bitu 0x8000 = DFU” – Wio Tracker L1 (0x1667), ThinkNode M1/M3/M4/M6/M8 (0x4405), Heltec MeshPocket i inne były brane za tryb DFU i flasher nie robił restartu 1200 bps (trzeba było resetować ręcznie, np. z MeSAR). Dodatkowo: gdy port wyglądał na DFU, a bootloader nie odpowiada, firmware i OTAFIX same robią 1200 bps i próbują jeszcze raz.
- Konfigurator RPT – pozycja w advercie (09.12.2026): `readAdvLoc()` czyta `get advert.loc` (1.19) albo `gps advert` (starsze z GPS). Gdy polityka ≠ prefs, a lat/lon są ustawione – kontrolka „Lokalizacja” jest czerwona („nie idzie w advercie”), przycisk „Włącz w advercie” wysyła `set advert.loc prefs` + `advert`; zapis nazwy i miejsca oraz import dopisują to samo. Przyczyna: w pamięci repeatera zostaje `none` (np. po starszych wersjach), wtedy `get lat/lon` pokazuje pozycję, a advert idzie bez niej (por. MeshCore PR #3800).
- Instrukcja MeshSpeed – „Najważniejsze zmiany” (17.12.2026): sekcja 16 na dole strony, duże numery wersji (tylko wydania X.Y.0, 8 ostatnich, do 5 punktów, bez linii „Test/Testy”, długie punkty skrócone do pierwszego zdania – `msi_pkt()`), dane z `zmiany.json` (skrypt zrzutów czyta teraz też nagłówki CHANGELOG bez daty, do 60 wersji). Nowe zrzuty: `rpt-bateria`, `rpt-obserwacja`, `rpt-sasiedzi`, `rpt-sasiedzi-mapa` (krok `nowosci`). Workflow w meshspeed pobiera skrypt po SHA (`ZRZUTY_SHA`) – po zmianie skryptu trzeba je podbić.
