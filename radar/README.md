# Śledzik

[**Pobierz Śledzika 1.4.5 na Androida**](1.4.5/Radar-Blisko-1.4.5.apk?raw=true)

Od wersji 1.4.2 Radar sprawdza aktualizacje przy otwieraniu aplikacji. Gdy pojawi się nowsza wersja, wybierz przycisk aktualizacji i potwierdź instalację w Androidzie. Przejście z 1.4.1 na 1.4.2 wymaga pobrania APK z powyższego linku.

SHA-256 APK `f719d2cb7259bc374031c31100824d4c521bc69e7c2245485efa1cb73fa4eaa9`

Wersja 1.4.3 dodaje trzysekundową animację alarmu oraz przycisk „Pokaż próbny alarm”.

Wersja 1.4.4 uruchamia czuwanie po przyznaniu wyjątku od optymalizacji baterii. Pauza trwa 24 godziny i można ją zakończyć wcześniej przyciskiem „Wznów teraz”.

Od wersji 1.4.5 aplikacja Radar Blisko nosi nazwę Śledzik. Aktualizacja zachowuje ustawienia i historię aplikacji.

## Publikacja następnych wersji

Publikuj każdą aktualizację Radaru w katalogu `radar/<wersja>/` na gałęzi `main`, aktualizując odsyłacz i sumę kontrolną na tej stronie. Nazwę pliku APK w katalogu wydania zachowaj w formacie `Radar-Blisko-<wersja>.apk`, którego używa aktualizator. W tym samym commicie zaktualizuj `radar/update.json` z polami `version`, `versionCode`, `sizeBytes` i `sha256` podpisanego APK. Wydania GitHub w tym repozytorium obsługują aktualizacje Socjopaty.

Zachowuj identyfikator aplikacji `pl.blisko.radar.field.export` i zwiększaj `versionCode`. Przed publikacją zweryfikuj podpis poleceniem `apksigner verify --print-certs` oraz porównaj odcisk certyfikatu SHA-256 z wartością poniżej.

`23361fe97c6d837fc702080db02044face71f2b9e40b4d298c3d1ac874908265`

Właściciel przechowuje zaszyfrowany klucz `Radar-Blisko-podpis.p12` i hasło w prywatnych plikach. Alias klucza to `radar`. Pliki podpisu i hasła trzymaj poza repozytorium. Jeśli brakuje klucza, odzyskaj kopię przed wydaniem aktualizacji.
