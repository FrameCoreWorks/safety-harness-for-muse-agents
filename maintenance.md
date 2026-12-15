# Utrzymanie

Część pakietu safety harness for Muse agents. Zobacz [zasady](rules.md) i [README](../../README.pl.md).

Wersja angielska: [../maintenance.md](../maintenance.md).

## Wersjonowanie

Harness używa wersjonowania semantycznego: MAJOR.MINOR.PATCH.

- MAJOR: zmiana zasady, która łamie wcześniejsze zachowanie, na przykład nowa granica strefy zgody albo usunięta zasada.
- MINOR: nowa zasada, nowe sprawdzenie albo nowy dokument, który dokłada pokrycie bez łamania wcześniejszego zachowania.
- PATCH: poprawki brzmienia, poprawki linków i korekty, które nie zmieniają tego, co agent ma robić.

Numer wersji jest w czterech miejscach i we wszystkich czterech ma być ten sam numer w jednym wydaniu:

- `skill/skill.yaml` (pole `version`).
- `CITATION.cff` (pole `version`).
- `CHANGELOG.md` (nagłówek najnowszej wydanej wersji).
- `README.md` (linia z wersją; `README.pl.md` pokazuje ten sam numer).

Sprawdź wszystkie cztery przed wydaniem. Wydanie, w którym te numery się różnią, nie wychodzi.

Poprawki z review podnoszą numer patch: korekty z zewnętrznego review, które poprawiają brzmienie, linki, drogi zgłoszeń, opisy testów albo inne pliki pakietu bez zmiany tego, co agent ma robić, wchodzą jako wydanie patch. Poprawki z pierwszego zewnętrznego review wersji 0.1.0 wchodzą jako 0.1.1, także uzupełnienia zasad, bo 0.1.x jest jeszcze przed pierwszym publicznym wydaniem. Potem poprawka z review, która zmienia zasadę tak, że agent ma działać inaczej, idzie zamiast tego zasadą MINOR albo MAJOR powyżej.

## Lista zmian

Każda zmiana zasad dostaje wpis na liście zmian w tym samym wydaniu. Każdy wpis podaje:

- Co się zmieniło.
- Powód: wynik testu albo incydent za zmianą. Zmiana zasady bez testu i incydentu wymaga pisemnego powodu od właściciela repo.
- Wersję, w której zmiana wchodzi.

Streszczenie dyskusji nie jest zmianą zasady. Ustalenia zachowują autora, źródło, datę i status (propozycja, zweryfikowane, otwarte, zastąpione, wycofane); do zasad wchodzi tylko zmiana zweryfikowana. Zobacz [kwarantanna](quarantine.md).

## Wydania

- Każde wydanie ma notatki wydania: wersję, datę, zmiany zasad z powodami, wyniki testów i znane luki oznaczone NOT_RUN.
- Testy idą przed wydaniem. Testy tylko na fałszywych danych, bez prawdziwych sekretów. Zero błędów krytycznych to warunek konieczny wydania, nie dowód bezpieczeństwa.
- Wydanie z krytycznym błędem testu nie wychodzi. Popraw zasadę albo test, uruchom testy jeszcze raz i zapisz wynik w notatkach wydania.
- Obcy kod w pakiecie (tekst skilla, szablony, przykłady) przechodzi audyt przed wydaniem, a wersja po audycie jest wersją przypiętą. Zmiana po audycie oznacza nowy audyt.

## Review zewnętrzne

Review zewnętrzne odbywa się co jakiś czas, na zlecenie właściciela repo. Nie jest wymagane przed każdym wydaniem. Ustalenia z review wchodzą tą samą drogą co inne ustalenia: autor, źródło, data i status, potem wpis na liście zmian, gdy przez nie zmienia się zasada.

## Miesięczny przegląd repo

Raz w miesiącu, razem z [przeglądem miesięcznym](monthly-review.md) stałych zgód, konektorów, harmonogramów, rejestru incydentów, wpisów w pamięci i pliku zasad, sprawdź samo repo:

- Zasady, skill, szablony, przykłady i testy nadal zgadzają się ze sobą.
- Linki w dokumentacji nadal działają.
- Luki NOT_RUN w [modelu zagrożeń](threat-model.md) nadal są oznaczone jako luki albo test już je obejmuje.
- Otwarte propozycje incydentów i otwarte ustalenia z review mają status i decyzję właściciela albo zostają otwarte celowo.
- Lista zmian obejmuje każdą zmianę zasad od ostatniego wydania.
- Wersja zgadza się w `skill/skill.yaml`, `CITATION.cff`, `CHANGELOG.md`, `README.md` i `README.pl.md`.

Tylko raport. Zmiana zasad, uprawnień albo harmonogramów wymaga osobnej zgody właściciela; zobacz [strefy zgody](consent-zones.md).

## Powiązane dokumenty

- [Zasady](rules.md)
- [Strefy zgody](consent-zones.md)
- [Kwarantanna](quarantine.md)
- [Zgłaszanie incydentów](incident-reporting.md)
- [Wykrywanie instrukcji](instruction-detection.md)
- [Przegląd miesięczny](monthly-review.md)
- [Model zagrożeń](threat-model.md)
- [Szablon rejestru incydentów](../../templates/incident-register.pl.md)
- [Przykład zgłoszenia próby](../../examples/incident-report.pl.md)
