# Cele i marzenia

Aplikacja webowa na iPhone'a do zapisywania celów i marzeń. Cele wiszą jak chwyty na ścianie wspinaczkowej: rzeczy codzienne na dole, cele z terminem wyżej, marzenia na górze. Rzeczy codzienne odhacza się na ścianie, a cele z krokami albo kwotą mają pasek postępu. Zakładka Zakupy ma dwie listy: „Muszę kupić” i „Chciałbym kupić”. Dopisuje się na nich od razu, także wklejając kilka linii naraz.

1. Otwórz [Cele i marzenia](https://dominikwlodarczyk2002-ship-it.github.io/cele-web/) w Safari na iPhonie.
2. Stuknij „...” przy adresie, potem „Udostępnij”, „Pokaż więcej” i „Do ekranu głównego”.
3. Zostaw włączone „Otwórz jako aplikację www”, stuknij „Dodaj” i uruchom Cele z ekranu głównego.

Dane zapisują się tylko na telefonie (`localStorage`, klucz `cele:dane`). Aplikacja startuje pusta. W zakładce Dane można dopisać wpisy do obecnych, zastąpić wszystko kopią, skopiować wszystkie cele albo zapisać je jako plik JSON.

Przycisk „Claude” w nagłówku zamienia podyktowany tekst na propozycje: nowe cele i zakupy oraz zmiany w obecnych. Zapisują się tylko zaznaczone, a nowe wpisy można przed zapisem poprawić. Niezapisany tekst czeka w telefonie 7 dni (`cele:szkic`), chyba że wspomina o sekretnych. Propozycje przychodzą z prywatnej usługi na Macu właściciela (adres i hasło podaje się w zakładce Dane, zostają w telefonie i nie trafiają do kopii) albo ręcznie, przez aplikację Claude: skopiuj polecenie, wklej odpowiedź. Do Claude idzie tekst i lista niezakończonych wpisów, bez sekretnych.

Wpisy oznaczone jako sekretne są zaszyfrowane kluczem z PIN-u (PBKDF2, AES-GCM), także w kopii. Odsłania je kłódka w nagłówku, a wyjście z aplikacji chowa je z powrotem. Zapomnianego PIN-u nie da się odzyskać.

**To repozytorium jest publiczne.** Nie dodawaj do niego kopii danych ani przykładów z prawdziwymi celami.

Całość to `index.html` bez kroku budowania. GitHub Pages publikuje z gałęzi `main`, z folderu `/` (root). Aby wydać nową wersję, podbij `WERSJA` w `sw.js`, zrób commit i wypchnij go na `main`.
