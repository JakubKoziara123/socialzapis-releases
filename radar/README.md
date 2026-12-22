# Radar Blisko

[**Pobierz Radar Blisko 1.4.3 na Androida**](1.4.3/Radar-Blisko-1.4.3.apk?raw=true)

Od wersji 1.4.2 Radar sprawdza aktualizacje przy otwieraniu aplikacji. Gdy pojawi się nowsza wersja, wybierz przycisk aktualizacji i potwierdź instalację w Androidzie. Przejście z 1.4.1 na 1.4.2 wymaga pobrania APK z powyższego linku.

SHA-256 APK `44d15eac436bdaf20378f668c6091e27b12ebe4bad56b4a024bbcb73a47e023a`

Wersja 1.4.3 dodaje trzysekundową animację alarmu oraz przycisk „Pokaż próbny alarm”.

## Publikacja następnych wersji

Publikuj każdą aktualizację Radaru w katalogu `radar/<wersja>/` na gałęzi `main`, aktualizując odsyłacz i sumę kontrolną na tej stronie. W tym samym commicie zaktualizuj `radar/update.json` z polami `version`, `versionCode`, `sizeBytes` i `sha256` podpisanego APK. Wydania GitHub w tym repozytorium obsługują aktualizacje Socjopaty.

Zachowuj identyfikator aplikacji `pl.blisko.radar.field.export` i zwiększaj `versionCode`. Przed publikacją zweryfikuj podpis poleceniem `apksigner verify --print-certs` oraz porównaj odcisk certyfikatu SHA-256 z wartością poniżej.

`23361fe97c6d837fc702080db02044face71f2b9e40b4d298c3d1ac874908265`

Właściciel przechowuje zaszyfrowany klucz `Radar-Blisko-podpis.p12` i hasło w prywatnych plikach. Alias klucza to `radar`. Pliki podpisu i hasła trzymaj poza repozytorium. Jeśli brakuje klucza, odzyskaj kopię przed wydaniem aktualizacji.
