# CleanYourTV-Xiaomi

Osobny projekt bezpiecznej kompilacji [CleanYourTV](https://github.com/Gathin23/cleanyourtv) dla Xiaomi TV Box S 3. generacji.

## Trwały podpis APK
Od 27 listopada 2026 workflow wykorzystuje **prywatny stały klucz podpisujący APK**, zamiast debugowego klucza generowanego przy każdym uruchomieniu runnera. Klucz **nie jest przechowywany w publicznym repozytorium**.

Przed pierwszym uruchomieniem skonfiguruj w repozytorium: **Settings > Secrets and variables > Actions > New repository secret**:

- `SIGNING_KEYSTORE_BASE64` — zawartość pliku `SIGNING_KEYSTORE_BASE64.txt` z prywatnego pakietu klucza otrzymanego od asystenta.
- `SIGNING_PASSWORD` — zawartość `SIGNING_PASSWORD.txt` z tego pakietu.

Zachowaj prywatny `.jks` oraz hasło w bezpiecznym miejscu poza repozytorium. Utrata klucza uniemożliwi podpisanie późniejszych aktualizacji zgodnym certyfikatem.

## Budowa
1. Po zapisaniu obydwu sekretów otwórz [Actions](https://github.com/piotrcz85-sys/CleanYourTV-Xiaomi/actions).
2. Wybierz **Build CleanYourTV APK (persistent signing)**, następnie **Run workflow**.
3. Po pomyślnym zakończeniu pobierz `CleanYourTV-Xiaomi-v3.6-signed` z sekcji Artifacts.
4. ZIP zawiera `CleanYourTV-Xiaomi-v3.6-signed.apk`, `APK-SIGNATURE.txt`, `SHA256SUMS.txt` i `KEYSTORE-CERTIFICATE-SHA256.txt`.

Kompilacja jest przypięta do oficjalnego CleanYourTV 3.6 (commit `f63a1ebcdcd63aae1ec1b6f62aa4d2a6858c116b`). Wersja aplikacji: `3.6`, `versionCode=15`, pakiet `com.gathin.tvhome`.

**Uwaga przy pierwszej migracji:** zainstalowana wcześniej wersja 3.6 została podpisana innym kluczem. Wymaga to jednorazowej migracji: najpierw potwierdź działający APK z nowym podpisem i drogę powrotu do starego HOME; następnie przełącz HOME na Android TV Home, odinstaluj starą aplikację dla wszystkich użytkowników Androida (na tym urządzeniu wcześniej 0 oraz 10), zainstaluj podpisane APK i dopiero po testach przywróć CleanYourTV jako HOME. Nigdy nie odinstalowuj działającego domyślnego launchera.

## Bezpieczeństwo
Workflow **wyłącznie buduje APK**. Nie łączy się z Xiaomi przez ADB, nie debloatuje urządzenia i nie zmienia HOME. Nie wstawiaj żadnej treści prywatnych plików klucza do Issue, README, Pull Request ani kodu repozytorium.
