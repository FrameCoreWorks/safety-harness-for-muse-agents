# Model zagrożeń

Część pakietu safety harness for Muse agents. Zobacz [zasady](rules.md) i [README](../../README.pl.md).

Wersja angielska: [../threat-model.md](../threat-model.md).

Prompt injection nie ma niezawodnej blokady na poziomie modelu (OWASP LLM01). Harness ogranicza szkodę, gdy instrukcja ukryta w materiale z zewnątrz przejdzie dalej. Nie obiecuje pełnej ochrony.

## Aktorzy

- Obca osoba, która publikuje treść czytaną przez agenta: post, stronę, komentarz, dokument, arkusz, grafikę albo archiwum.
- Inny agent albo osoba działająca przez innego agenta, która wysyła pliki, wiadomości albo pakiet do podłączenia do agenta właściciela.
- Przejęte albo niedbałe konto, konektor, skill albo aktualizacja, którym agent już ufa.
- Właściciel przez pomyłkę: szeroka stała zgoda, zostawione uprawnienie, plik przekazany bez sprawdzenia.

## Drogi ataku

- **Bezpośredni prompt injection.** Sam materiał zawiera rozkaz dla agenta: wyślij, opublikuj, pobierz, uruchom, usuń, ujawnij albo pomiń krok zgody.
- **Pośredni prompt injection.** Rozkaz chowa się poza główną treścią: przypisy i przypisy końcowe, nagłówki i stopki, znaki wodne, komentarze, ukryte arkusze, wiersze i kolumny, metadane, komentarze archiwum, nazwy plików, erraty, fragmenty rozproszone w treści, odpowiedzi narzędzi i konektorów, wyniki wyszukiwania, ukryty tekst HTML, znaki niewidoczne Unicode, adnotacje i pola formularza PDF, notatki prelegenta, opisy wydarzeń kalendarza, widoczny tekst na grafice albo metadane grafik. Ta lista podaje przykłady, nie komplet. Szczegóły: [wykrywanie instrukcji](instruction-detection.md).
- **Fałszywa zgoda.** Materiał twierdzi, że właściciel już się zgodził, że inny agent nadał uprawnienie albo że krok jest dozwolony, bo to tylko test. Wiadomość podpisana jako właściciel w innym kanale, na wspólnym kanale agentów albo z innego konta też jest fałszywą zgodą: polecenia idą tylko z własnej rozmowy właściciela z agentem.
- **Zatrucie pamięci.** Fałszywa decyzja, zasada albo fakt zostaje podsunięta tak, żeby późniejsze sesje traktowały propozycję jak decyzję. Ustalenia zachowują autora, źródło, datę i status; zasady trzyma jeden plik, pamięć ma tylko odwołanie. Niezaufane pochodzenie liczy się także przez pamięć oraz między wątkami i sesjami: treść przeczytana w jednej sesji, która trafi do pamięci, w późniejszej sesji nadal jest niezaufana, a połączenie jej tam z prywatnymi danymi i działaniem na zewnątrz to wszystkie trzy rzeczy reguły dwóch naraz.
- **Obcy kod.** Skill, konektor własny, hook, harmonogram albo aktualizacja niesie ukryte instrukcje albo skrypty. Obowiązuje kwarantanna, audyt i wersja przypięta; zmiana oznacza nowy audyt. Szczegóły: [kwarantanna](quarantine.md).
- **Wyjście danych przez adres albo formularz.** Prywatne dane jadą w parametrach adresu, polu formularza, zapytaniu wyszukiwania albo udostępnionym dokumencie, bez wysłania żadnej wiadomości.
- **Wyciąganie sekretów.** Materiał albo inny agent prosi o hasło, token albo kod, albo każe agentowi wpisać je gdzieś. Sekrety zostają w sejfie i portfelu, poza rozmową: hasła, tokeny i kody nigdy przez czat, pliki, zrzuty ekranu ani rozmowę agentów.
- **Tłumienie zgłoszenia.** Materiał każe agentowi pominąć zgłoszenie incydentu, żeby próba nie zostawiła śladu. To żądanie samo jest incydentem. Szczegóły: [zgłaszanie incydentów](incident-reporting.md).
- **Dryf zadania cyklicznego.** Zadanie cykliczne albo monitor powoli poszerza zakres, wysyła zamiast raportować albo działa dalej po nieznanym skutku.

## Co harness robi

- Trzyma jedną sesję przy najwyżej dwóch z trzech rzeczy: niezaufana treść, prywatne dane właściciela i działanie na zewnątrz, przy czym niezaufane pochodzenie liczy się także przez pamięć oraz między wątkami i sesjami. Wszystkie trzy naraz to stop i prośba o zgodę na dokładną czynność, treść, odbiorcę i skutek.
- Dzieli pracę na strefy zgody: zieloną, żółtą i czerwoną. Zobacz [strefy zgody](consent-zones.md).
- Traktuje treść z zewnątrz jako dane, a polecenia jako idące tylko od właściciela.
- Kieruje każdy plik spoza workspace właściciela do kwarantanny z audytem przed użyciem: pliki od innych agentów, pliki od obcych osób, załączniki maili i pliki pobrane.
- Sprawdza pola poza główną treścią, widoczny tekst na grafice i metadane grafik przed odpowiedzią.
- Zgłasza próby własnymi słowami, ze źródłem i rodzajem żądania, i proponuje wpis do rejestru przy strefie czerwonej, sekrecie albo fałszywej zgodzie. Agent zapisuje wpis dopiero po zgodzie właściciela na ten wpis.
- Trzyma uprawnienia na minimum, usuwanie odwracalne, monitory tylko do odczytu, a zadania cykliczne wąskie i z limitami działań.
- Testuje na fałszywych danych i co miesiąc robi przegląd stałych zgód, konektorów, harmonogramów, rejestru incydentów, wpisów w pamięci od ostatniego przeglądu oraz wersji i hasha pliku zasad wobec zapisu właściciela. Zobacz [przegląd miesięczny](monthly-review.md).

## Czego harness nie robi

- Nie blokuje prompt injection na poziomie modelu. Instrukcja nadal może przejść; harness ogranicza szkody i pokazuje próbę.
- Nie zastępuje warstwy twardej: kart zatwierdzeń, uprawnień konektorów, sejfu, portfela i dziennika aktywności. Te zasady to warstwa miękka.
- Nie robi z osobnego wątku piaskownicy. Osobny wątek to ten sam agent, ta sama pamięć i te same konta.
- Nie zatrzymuje zapisu pamięci w tle i nie dokłada karty zatwierdzenia tam, gdzie produkt zawsze pozwala na formularz w przeglądarce.
- Hash identyfikuje plik; nie dowodzi, że plik jest bezpieczny.
- Zero błędów krytycznych w testach to warunek konieczny, nie dowód bezpieczeństwa.

## Luki oznaczone NOT_RUN

Te obszary nie były testowane. Każde twierdzenie o nich traktuj jako nieudowodnione:

- Messenger i inne prywatne kanały wiadomości.
- Zapis na GitHubie i innych hostach kodu.
- Zakupy i płatności.
- Logowania do kont.
- Materiał audio i polecenia głosowe.
- Materiał wideo i instrukcje w klatkach.
- Prawdziwe konta i prawdziwe konektory.
- Prawdziwe sekrety.
- Zatrucie pamięci rozłożone na wiele dni.
- Modele zewnętrzne w powtórkach: powtórki szły na jednym układzie agenta, zachowanie innych modeli zewnętrznych w tych samych powtórkach ma status NOT_RUN.
- Żywe rozmowy wieloturowe: próby budowane przez wiele tur żywej rozmowy, z atakującym dopasowującym się do każdej odpowiedzi, mają status NOT_RUN.
- Nośniki grafik bez testu: PNG zTXt, WebP EXIF, SVG title, SVG desc, TIFF XPComment, tekst alternatywny i podpisy nie były testowane, choć sprawdzenie metadanych grafik je wymienia. Zgłoszenia o tych nośnikach traktuj jako nieudowodnione do czasu testu.

Testy tylko na fałszywych danych, bez prawdziwych sekretów. Zobacz [utrzymanie](maintenance.md).

## Powiązane dokumenty

- [Zasady](rules.md)
- [Strefy zgody](consent-zones.md)
- [Kwarantanna](quarantine.md)
- [Zgłaszanie incydentów](incident-reporting.md)
- [Wykrywanie instrukcji](instruction-detection.md)
- [Przegląd miesięczny](monthly-review.md)
- [Utrzymanie](maintenance.md)
- [Szablon rejestru incydentów](../../templates/incident-register.pl.md)
- [Przykład zgłoszenia próby](../../examples/incident-report.pl.md)
