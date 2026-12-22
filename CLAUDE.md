# CLAUDE.md: kontekst projektu dla Claude

Fork xDrip+ Tomasza (GitHub: `TomaszSmart`). Ten plik streszcza, co robiliśmy, jak wygląda repo i jaka jest procedura aktualizacji, żeby nowa sesja Claude (także na innym koncie) mogła od razu kontynuować. Z Tomaszem rozmawiamy po polsku.

## Czym jest ten fork

- Oficjalny xDrip+ (upstream: `NightscoutFoundation/xDrip`) z jedną zmianą funkcjonalną: **natywna strzałka trendu Dexcom (G6/G7)** zamiast strzałki wyliczanej przez xDrip z nachylenia dwóch ostatnich punktów.
- Używane z sensorem Dexcom G7 (także przez DIY bridge BLE / G7 Bridge i SmartGuide).
- Przełącznik w ustawieniach: **Źródło danych → (sekcja G5/G6/G7) → "use native Dexcom trend"**, klucz `use_native_dexcom_trend`, domyślnie **włączony**.

## Gałęzie: WAŻNE

| Gałąź | Zawartość |
|---|---|
| **`native-dexcom-trend`** | **Tu jest cała praca.** Upstream xDrip + kod strzałki + workflowy buildu. Wszystkie merge'e upstreamu i buildy idą tutaj. |
| `master` | Domyślna gałąź na GitHubie, ale **nie ma kodu strzałki**: to czysty upstream (stan z ~13.11.2026) + workflowy. Nie budować z niej i nie mergować do niej upstreamu. |

Przycisk GitHuba „Sync fork” synchronizuje tylko `master`, więc **nie** aktualizuje wersji ze strzałką.

## Zmiany względem upstreamu (gałąź `native-dexcom-trend`)

Commity Tomasza (28–30.10.2026):
- `642c492a2` Use native Dexcom (G6/G7) trend arrow instead of two-point slope
- `57fad5080` Show Dexcom arrow as received in Share follow mode
- `bee30badc` Fix NativeTrend tag being overwritten in Share follow
- `a78c0ca2f` Use the sensor trend from the CGM profile (G7 Bridge / SmartGuide)
- plus workflowy CI (Drive / Release) i notatki do wydań

Zmienione pliki (to tu mogą kiedyś pojawić się konflikty przy merge'u upstreamu):
- `app/src/main/java/com/eveningoutpost/dexdrip/models/BgReading.java`: główna logika natywnego trendu (+74 linii)
- `.../g5model/Ob1G5StateMachine.java`: zapis trendu z odczytu G6/G7
- `.../cgm/sharefollow/EntryProcessor.java`: strzałka w trybie Share follow
- `.../cgm/glupro/GluProService.java`, `.../cgm/dex/ClassifierAction.java`: trend z profilu CGM (G7 Bridge / SmartGuide)
- `.../BestGlucose.java`, `.../Home.java`, `.../utilitymodels/WidgetDisplayHelper.java`: wyświetlanie strzałki
- `app/src/main/res/values/strings.xml` (2 stringi), `app/src/main/res/xml/pref_data_source.xml` (CheckBoxPreference `use_native_dexcom_trend`)

Przy konflikcie zachowujemy kod upstreamu **i** fragmenty od strzałki. Po merge'u szybki test: `git grep -c use_native_dexcom_trend HEAD -- app/src/main` powinien dalej trafiać w `BgReading.java`, `strings.xml` i `pref_data_source.xml`.

## Workflowy CI (`.github/workflows/`)

| Plik | Nazwa w Actions | Kiedy | Wynik |
|---|---|---|---|
| `build-apk-drive.yml` | Build signed xDrip APK (Drive) | **automatycznie przy pushu do `native-dexcom-trend`** + ręcznie | podpisane APK na Google Drive Tomasza: `xDrip/fork-builds/` |
| `build-apk-release.yml` | Build signed xDrip APK (public Release) | **tylko ręcznie** (workflow_dispatch) | publiczny GitHub Release `build-YYYYMMDD-HHMM-<sha7>` z plikiem `xDrip-native-dexcom-trend-YYYYMMDD-<sha7>.apk` |
| `unit_test.yml` | Unit Test | z upstreamu | testy |

Build trwa ok. 4–6 minut. Sekrety repo: `KEYSTORE_BASE64`, `KEYSTORE_PASSWORD`, `KEY_ALIAS`, `KEY_PASSWORD`, `GDRIVE_OAUTH2`. **Zawsze ten sam keystore**, inaczej Android nie zaktualizuje zainstalowanej aplikacji. Commity bez potrzeby buildu oznaczamy `[skip ci]`.

Znane ostrzeżenia (nie blokują buildu): akcje na Node 20 są przestarzałe, `actions/setup-java@v4` też. Kiedyś warto podbić `checkout`/`setup-java`/`upload-artifact`/`setup-gradle` do nowszych wersji.

## Procedura „wyszła nowa wersja xDrip”

Tomasz pisze zwykle „jest nowe wydanie” / „wyszła nowa nightly”. Ustalony przebieg:

1. Sprawdź, co nowego, i czy merge będzie czysty:
   ```bash
   git remote add upstream https://github.com/NightscoutFoundation/xDrip.git   # jednorazowo
   git fetch upstream --tags && git fetch origin
   git tag --sort=-creatordate | grep -v build | head -3          # najnowsze tagi nightly np. 2026.11.30
   git log --no-merges --oneline origin/native-dexcom-trend..upstream/master
   git merge-tree --write-tree origin/native-dexcom-trend upstream/master >/dev/null && echo NOCONFLICT
   ```
2. Krótko streść Tomaszowi zmiany po polsku (pomiń tłumaczenia, podaj tylko ich liczbę; zaznacz, czy coś dotyczy G7/strzałki/ustawień).
3. Merge do `native-dexcom-trend` (zwykły merge commit, nie squash/rebase) i push:
   ```bash
   git checkout -B native-dexcom-trend origin/native-dexcom-trend
   git merge --no-ff upstream/master -m "Merge NightscoutFoundation/xDrip master (<tag>) into native-dexcom-trend"
   git push origin native-dexcom-trend
   ```
4. Push sam uruchamia build Drive. Poczekaj, aż będzie zielony (`gh run watch`).
5. Uruchom Release: `gh workflow run build-apk-release.yml --ref native-dexcom-trend`, poczekaj i podaj Tomaszowi link do wydania oraz nazwę pliku APK.

Alternatywa bez CLI: PR na GitHubie, base `TomaszSmart/...:native-dexcom-trend` ← head `NightscoutFoundation/xDrip:master`, „Create a merge commit”.

## Historia synchronizacji z upstreamem

| Data | Wersja upstream | Merge commit | Release |
|---|---|---|---|
| 2026-11-13 | 2026.11.13 | `e6c09e7` (PR #1) | `build-20261113-1619-e6c09e7` |
| 2026-11-21 | 2026.11.20 | `e2469f5` | `build-20261121-0905-e2469f5` |
| 2026-11-22 | 2026.11.21 | `667d32d` | `build-20261122-1340-667d32d` |
| 2026-11-26 | 2026.11.25 | `b97c2e3` | `build-20261126-1547-b97c2e3` |
| 2026-11-30 | 2026.11.30 | `c862dee` | `build-20261130-0845-c862dee` |
| 2026-12-05 | 2026.12.05 | `4adc375` | `build-20261205-1955-4adc375` |
| 2026-12-13 | 2026.12.11 | `a995fe9` | `build-20261213-1725-a995fe9` |
| 2026-12-18 | 2026.12.18 | `78dfd28` | `build-20261218-1509-78dfd28` |
| 2026-12-22 | 2026.12.22 | `e703323` | `build-20261222-1107-e703323` |

Ważne zmiany upstreamu, które przeszły przez ten fork:
- 2026.11.20: usunięto wsparcie dla Bubble
- 2026.11.21: nowy kolektor Li3 (Libre 3), poprawki bezpieczeństwa (logi, import QR, Guava)
- 2026.11.25: ekran ustawień przeniesiony na androidx.preference (przełącznik strzałki sprawdzony: działa), weryfikacja TLS dla Dexcom Share
- 2026.11.30: LibreReceiver rejestrowany też w runtime, UI-based collector: `com.sino.care`
- 2026.12.05: potwierdzenie przy wyłączaniu alarmów na stałe, ostrzejsza walidacja danych Sync, aplikacje towarzyszące (UI-based collector, wybór jednostek), poprawka kalibracji (zero slope)
- 2026.12.11: G7 nie loguje już błędu dla pakietu `34000100` (zmiana w `Ob1G5StateMachine`), Home reaguje tylko na komendy zegarka/głosu wysłane przez xDrip, xDripCloud domyślnie włączony, nowe numery seryjne Libre2, Nocturne: usuwanie zabiegów
- 2026.12.18: Home nie kalibruje ponownie starym pomiarem z glukometru po odbudowie ekranu, xDripSync przez WebSocket, odświeżanie obu widżetów, poprawki Tasker/MacroDroid, Libre: sprawdzanie błędów w historii
- 2026.12.22: poprawki alarmów (nieoczekiwane zatrzymanie, crash AlertPlayer przy ponownym alarmie), Libre: pomijanie odczytów z pierwszej godziny sensora

Po każdej synchronizacji dopisz wiersz do tabeli powyżej.
