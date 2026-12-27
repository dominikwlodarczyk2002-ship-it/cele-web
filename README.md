# Cele i marzenia

Aplikacja webowa na iPhone'a do zapisywania celów i marzeń. Cele wiszą jak chwyty na ścianie wspinaczkowej: rzeczy codzienne na dole, cele z terminem wyżej, marzenia na górze.

1. Otwórz [Cele i marzenia](https://dominikwlodarczyk2002-ship-it.github.io/cele-web/) w Safari na iPhonie.
2. Stuknij „...” przy adresie, potem „Udostępnij”, „Pokaż więcej” i „Do ekranu głównego”.
3. Zostaw włączone „Otwórz jako aplikację www”, stuknij „Dodaj” i uruchom Cele z ekranu głównego.

Dane zapisują się tylko na telefonie (`localStorage`, klucz `cele:dane`). Aplikacja startuje pusta. W zakładce Dane można wczytać kopię, skopiować wszystkie cele albo zapisać je jako plik JSON.

**To repozytorium jest publiczne.** Nie dodawaj do niego kopii danych ani przykładów z prawdziwymi celami.

Całość to `index.html` bez kroku budowania. GitHub Pages publikuje z gałęzi `main`, z folderu `/` (root). Aby wydać nową wersję, podbij `WERSJA` w `sw.js`, zrób commit i wypchnij go na `main`.
