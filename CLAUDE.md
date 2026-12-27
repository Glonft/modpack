# Paczka MelinaSMP – instrukcja dla agentów

Paczka modów, manifest dla launchera i strona serwera. Właściciel: Glonft. Rozmawiamy po polsku.
**To repo jest publiczne.**

**Uwaga: każdy push na `main` od razu publikuje paczkę i stronę. Gracze dostają zmiany przy następnym „GRAJ”.**

## Zasady pracy (obowiązują zawsze)

1. **Pomysł to jeszcze nie zlecenie.** Zapisz go i potwierdź. Nic nie zmieniaj.
2. **„zrób”** = zmień lokalnie i przetestuj. Nie wypychaj.
3. **„wydaj”** = wypchnij na GitHub.
4. Nie commituj sekretów (klucze, tokeny, hasła) i nie wklejaj ich do czatu.

## Co gdzie leży

- `pack/pack.json` – adres serwera, wersja gry, silnik, ustawienia launchera
- `pack/external.json`, `pack/optional.json` – mody i dodatki opcjonalne
- `news.md` – newsy
- `own/mods/` – własne pliki modów
- `site/` – strona https://glonft.github.io/modpack/
- `tools/generate-manifest.js` – buduje `manifest.json`, który czyta launcher

Treść paczki (`pack/`, `news.md`, grafiki w `site/launcher` i `site/news`) normalnie zmienia się z **panelu admina**,
który sam robi commity do tego repo. Ręcznie ruszaj te pliki tylko na wyraźną prośbę. Kod generatora i strony
zmienia się tutaj.

## Przed wypchnięciem

```sh
git pull                                    # panel też commituje; bez push --force
node tools/generate-manifest.js pack public https://glonft.github.io/modpack   # musi przejść bez błędów
```

Folder `public/` to wynik testu i jest w `.gitignore`. Po pushu sprawdź w Actions, czy publikacja się udała.

## Zgodność

Nowe pole w manifeście nie może zepsuć starszych launcherów. Zwykle wymaga też zmian w panelu
(zapis i walidacja) i w `Glonft/launcher` (`src-tauri/src/manifest.rs`, `renderer/`).
Zmiana wersji gry lub silnika musi iść razem z serwerem na IceHost.
