# CleanYourTV-Xiaomi

Bezpieczny build testowego APK launchera [CleanYourTV](https://github.com/Gathin23/cleanyourtv) dla Xiaomi TV Box S (3. generacja).

## Zakres
- GitHub Actions **jedynie kompiluje APK** z kodu upstream i udostępnia je jako artefakt.
- Nie łączy się z urządzeniem, nie wykonuje ADB, debloatu ani zmiany launchera HOME.
- Wersja źródłowa upstream: `f63a1ebcdcd63aae1ec1b6f62aa4d2a6858c116b`; aplikacja upstream: 3.6, `com.gathin.tvhome`.
- APK jest podpisane kluczem debug Gradle zgodnie z konfiguracją upstream; nadaje się do lokalnego testowania, nie do publikacji w sklepie. **Runner GitHub może wygenerować nowy klucz debug przy każdej kompilacji. Instalacja v3.6 na istniejącej v3.5 może zostać odrzucona z powodu różnic podpisu. Nie odinstalowuj v3.5 bez zabezpieczenia ustawień.** Artefakt zawiera `APK-SIGNATURE.txt` z odciskiem certyfikatu nowego APK.

## Budowanie
1. Otwórz [Actions](https://github.com/piotrcz85-sys/CleanYourTV-Xiaomi/actions).
2. Wybierz **Build CleanYourTV APK (test only)**, następnie **Run workflow** (lub sprawdź automatyczne uruchomienie po dodaniu workflow).
3. Po zakończeniu ze statusem **Success** otwórz run i pobierz artefakt **CleanYourTV-Xiaomi-test-v3.6**.
4. Rozpakuj ZIP na telefonie i wybierz `CleanYourTV-Xiaomi-test-v3.6.apk` w Xiaomi TV Manager > Instalator APK.

Nie wolno uruchamiać upstream `launcher/build-and-install.sh` jako części testu: może wprowadzać zmiany HOME. APK należy instalować wyłącznie jako dodatkową aplikację.

## Bezpieczna weryfikacja przez ADB
Przed instalacją w Xiaomi TV Manager > Konsola ADB zapisz wyniki:
```sh
cmd package resolve-activity --user 0 --brief -a android.intent.action.MAIN -c android.intent.category.HOME
pm list packages -d --user 0
```
Po instalacji:
```sh
pm list packages com.gathin.tvhome
cmd package resolve-activity --user 0 --brief -a android.intent.action.MAIN -c android.intent.category.HOME
```
Nie zmieniaj domyślnego HOME. W razie okna wyboru pozostaw Android TV Home jako domyślny. W niektórych systemach dodanie kolejnego kandydata HOME może wywołać okno wyboru pomimo braku zmian w ustawieniach.

## Usuwanie wyłącznie testowego launchera
Po potwierdzeniu identyfikatora pakietu:
```sh
pm uninstall --user 0 com.gathin.tvhome
```
Nie wyłączaj Google TV Home, Android TV Home ani setupwraith jako części tego testu.

Kod CleanYourTV należy do jego autorów. Informacje licencyjne są dostępne w repozytorium upstream.
