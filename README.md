# Cele i marzenia

Aplikacja webowa na iPhone'a do zapisywania celów i marzeń. Cele wiszą jak chwyty na ścianie wspinaczkowej: rzeczy codzienne na dole, cele z terminem wyżej, potem plany, a marzenia na górze. Pasek pod nagłówkiem pokazuje całą ścianę albo tylko cele, plany, marzenia lub rzeczy codzienne. Rzeczy codzienne odhacza się na ścianie, a cele z krokami albo kwotą mają pasek postępu. Zakładka Zakupy ma dwie listy: „Muszę kupić” i „Chciałbym kupić”. Dopisuje się na nich od razu, także wklejając kilka linii naraz.

Plany to rzeczy do zrobienia kiedyś, bez postępu i kroków. Wystarczy nazwa wpisana w widoku „Plany”, a w środku można dodać planowaną datę, opis i dowolnie wiele komentarzy. „Zamień na cel” przenosi plan do celów razem z komentarzami.

Zakładka Nauka zbiera to, czego chcesz się nauczyć, w dwóch listach: „Chcę się nauczyć” i „Kiedyś”. Wpis otwiera się stuknięciem i ma kroki, pasek postępu oraz „Po co mi to”. „Zaczynam się uczyć” przenosi go z „Kiedyś” na pierwszą listę, a „Umiem to” do Zrobionych.

Plany, marzenia i nauka mogą mieć etykietę „Bardzo ważne”, „Ważne” albo „Może poczekać”. Ustawia się ją w środku wpisu, a stuknięta drugi raz znika. Ważniejsze wpisy są wyżej, a te bez etykiety stoją przed „Może poczekać”.

1. Otwórz [Cele i marzenia](https://dominikwlodarczyk2002-ship-it.github.io/cele-web/) w Safari na iPhonie.
2. Stuknij „...” przy adresie, potem „Udostępnij”, „Pokaż więcej” i „Do ekranu głównego”.
3. Zostaw włączone „Otwórz jako aplikację www”, stuknij „Dodaj” i uruchom Cele z ekranu głównego.

Aplikacja startuje pusta, a dane zapisuje w pamięci urządzenia (`localStorage`, klucz `cele:dane`). Bez połączenia z Makiem same nie wychodzą poza telefon. W zakładce Dane można dopisać wpisy do obecnych, zastąpić wszystko kopią, skopiować wszystkie cele albo zapisać je jako plik JSON.

## Telefon i komputer

Prywatna usługa na Macu właściciela (repo `nawyki-most`) łączy telefon z przeglądarką na tym Macu.

1. W telefonie: zakładka Dane, „Połączenie z Makiem”, adres usługi i hasło.
2. Na Macu: otwórz `http://127.0.0.1:7697/cele/` i wpisz to samo hasło. Aplikacja czeka tam na dane z telefonu, a hasło z aplikacji Nawyki przyjmuje sama.

- **Gdzie są dane:** w telefonie (główna kopia), w przeglądarce na Macu i w magazynie usługi, razem z kopiami z 30 dni. Na GitHub nie trafiają. Sekretne są wszędzie zaszyfrowane, ale wpis schowany dopiero później zostaje jawny w kopiach sprzed schowania.
- **Bez połączenia** oba urządzenia działają normalnie, a zmiany dołączają później.
- **Sprzeczne zmiany:** różne pola, kroki i odhaczenia łączą się same. Gdy to samo pole dostało w obu miejscach różne wartości, obowiązuje telefon, a pasek pod nagłówkiem pozwala wybrać drugą wersję.
- **Sekretne:** sejf jest zaszyfrowany, więc zmieniony w obu miejscach łączy się dopiero po wpisaniu PIN-u. Po schowaniu jawnego wpisu zostaje znacznik z samym id (pole `ukryte`), żeby drugie urządzenie nie przywróciło jawnej wersji. Jeśli w tym samym czasie ktoś zmienił ten wpis na drugim urządzeniu, aplikacja pyta, czy pokazać zmianę w osobnym wpisie.
- **Tylko na swoim urządzeniu** zostają: adres i hasło (`cele:most`), niezapisany tekst dla Claude, data ostatniej kopii, wybrany widok ściany (`cele:widok`) i poprzedni stan sprzed zastąpienia (`cele:dane:poprzednie`).
- Strona z GitHub Pages otwarta w zwykłej przeglądarce komputera się nie synchronizuje.

Zmiany scala moduł `Sync`, wklejony do `index.html` z `nawyki-most/klient/sync.js`. Kopii nie poprawia się ręcznie, wstawia ją `node klient/wstaw.mjs` w repo usługi.

## Claude

Przycisk „Claude” w nagłówku zamienia podyktowany tekst na propozycje: nowe cele, plany, naukę i zakupy oraz zmiany w obecnych. Zapisują się tylko zaznaczone, a nowe wpisy można przed zapisem poprawić. Niezapisany tekst czeka w telefonie 7 dni (`cele:szkic`), chyba że wspomina o sekretnych. Propozycje przychodzą z usługi na Macu (adres i hasło nie trafiają do kopii) albo ręcznie, przez aplikację Claude: skopiuj polecenie, wklej odpowiedź. Do Claude idzie tekst i lista niezakończonych wpisów, bez sekretnych.

## Sekretne

Wpisy oznaczone jako sekretne są zaszyfrowane kluczem z PIN-u (PBKDF2, AES-GCM), także w kopii. Odsłania je kłódka w nagłówku, a wyjście z aplikacji chowa je z powrotem. Zapomnianego PIN-u nie da się odzyskać.

## Repozytorium

**To repozytorium jest publiczne.** Nie dodawaj do niego kopii danych ani przykładów z prawdziwymi celami.

Całość to `index.html` bez kroku budowania. GitHub Pages publikuje z gałęzi `main`, z folderu `/` (root). Aby wydać nową wersję, podbij `WERSJA` w `sw.js`, zrób commit i wypchnij go na `main`.
