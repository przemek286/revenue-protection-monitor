# Revenue Protection Monitor: praktyczny przewodnik po polsku

Ten przewodnik jest przeznaczony dla właścicieli sklepów WooCommerce, administratorów i agencji. Wyjaśnia, jak rozumieć monitoring sklepu, alerty, techniczne SEO oraz lokalną kopię danych bez mylenia obserwacji z gwarancją działania. Aktualną ofertę i ewentualne oficjalne pobranie sprawdź na [stronie produktu Revenue Protection Monitor](https://signalneural.com/revenue-protection-monitor/).

Repozytorium zawiera wyłącznie dokumentację, bez kodu i pliku instalacyjnego wtyczki. Opis przygotowano 3 grudnia 2026 r. na podstawie lokalnego kandydata rozwojowego 0.34.3. Nie oznacza to, że ta wersja została publicznie wydana. Kontekst komunikatów canonical oraz dalsza weryfikacja działania zamówień i odtwarzania były w toku; połączenie konta i rozliczenia także były poprawiane. Przed działaniem sprawdź rzeczywiście zainstalowaną wersję i jej możliwości.

## 1. Czym jest monitoring przychodów?

Sklep może pozornie działać, a mimo to część klientów może mieć problem z koszykiem, formularzem zamówienia lub bramką płatności. RPM pomaga zauważać wybrane sygnały i porządkować informacje o incydencie. Nie obserwuje jednak wszystkich przeglądarek, metod płatności, krajów i scenariuszy zakupowych. Brak alarmu nie jest dowodem, że każdy klient może zapłacić.

Podobnie pojedynczy błąd nie dowodzi utraty sprzedaży. Odrzucona karta może wynikać z decyzji banku, a mała liczba zamówień z sezonowości, braku ruchu albo zakończenia kampanii. Dane o incydencie są początkiem analizy. Weryfikuj je z osobą odpowiedzialną za sklep, hosting i operatora płatności, a nie z samą nazwą alarmu.

Ustal także niezależny monitoring dostępności z zewnątrz. Jeżeli serwer, WordPress albo zadania w tle nie działają, lokalna wtyczka może nie wykonać kontroli ani nie wysłać powiadomienia. Jeden system nie powinien być jedynym źródłem wiedzy o własnej awarii.

## 2. Przygotowanie i instalacja

Najpierw wskaż właściciela sklepu, administratora technicznego oraz środowisko testowe. Zapisz wersje WordPressa, PHP, WooCommerce, motywu i ważnych bramek, ale nie zapisuj w dokumencie haseł. Kandydat deklaruje co najmniej WordPress 6.5 i PHP 8.1, a dla funkcji WooCommerce — WooCommerce 8.0. Są to deklaracje w źródle, nie potwierdzenie zgodności z każdą nowszą konfiguracją. Wymagania faktycznego wydania mogą się różnić.

Jeśli oficjalna strona udostępnia autoryzowany pakiet, sprawdź jego wersję oraz opublikowaną dla niego sumę kontrolną, jeżeli jest dostępna. W tym repozytorium nie ma instalatora ani potwierdzonego adresu konkretnego pliku. Przed instalacją przygotuj niezależną kopię całego sklepu poza hostingiem i sprawdź jej odtworzenie na środowisku testowym. Lokalny mechanizm RPM nie zastępuje takiej kopii.

Administrator może użyć standardowego ekranu WordPressa **Wtyczki → Dodaj nową → Wyślij wtyczkę**, wybrać autoryzowany ZIP, zainstalować go i aktywować. Najpierw wykonaj tę operację na stagingu. Zadbaj, aby staging nie wysyłał prawdziwych wiadomości do klientów i nie pobierał płatności. Kandydat opisuje aktywację pojedynczej witryny; nie zakładaj obsługi aktywacji sieciowej ani kopii multisite.

Po aktywacji przejrzyj przewodnik konfiguracji, włącz monitoring zgodnie z decyzją właściciela i ustaw uprawnionego odbiorcę alarmów. Weryfikacja adresu może być wymagana. Uruchomienie kontroli może zapisywać wyniki i wykonywać żądania sieciowe, dlatego nie jest czynnością całkowicie tylko do odczytu. Zapisz czas i zakres pierwszej obserwacji, w tym wyniki nieznane.

Przy aktualizacji sprawdź wersję bieżącą i docelową, informacje o wydaniu, możliwość wycofania zmiany oraz niezależną kopię. Najpierw przetestuj aktualizację na stagingu, a po zatwierdzeniu użyj standardowego procesu aktualizacji WordPressa. Sprawdź komunikaty, wiek wyników i kolejkę. Nie usuwaj danych wtyczki jako sposobu na pominięcie migracji. Opcjonalna kopia RPM przed aktualizacją nie stanowi pełnej kopii sklepu, a jej błąd nie musi zatrzymać aktualizacji.

## 3. Kontrola koszyka i zamówienia

W analizowanym kandydacie kontrola sprawdza wybrane ustawienia metod płatności, istnienie i odpowiedź stron koszyka oraz zamówienia, a także wybrane informacje o przepływie zamówień. Odpowiedź HTTP wskazująca sukces nie dowodzi poprawnego działania formularza, obliczenia dostawy, płatności czy wiadomości do klienta. Kontrola nie składa zamówienia i nie obciąża karty.

Klasyczny checkout i Checkout Blocks wykorzystują różne ścieżki. Wykrycie bloku albo shortcode na stronie nie oznacza pełnego monitorowania wszystkich działań klienta. Zakres zależy od użytych integracji i haków, motywu, wersji rozszerzeń oraz sposobu korzystania z przeglądarki. Dla danego sklepu przygotuj macierz testów: rodzaj checkoutu, najważniejsze bramki, urządzenia, kraje, waluty, dostawy i kody rabatowe. Nie przedstawiaj jej jako automatycznie pokrytej przez RPM.

Test pełnej ścieżki wykonuj po zatwierdzeniu przez właściciela w środowisku testowym, na danych syntetycznych i z użyciem trybu testowego operatora płatności. Prawdziwe zamówienie lub płatność wymagają odrębnej zgody, określenia kosztu oraz sposobu rozliczenia i uporządkowania danych. Agent AI nie powinien wykonywać ich samodzielnie.

Dedykowany adapter w sprawdzonym kandydacie dotyczy oficjalnej wtyczki WooCommerce Stripe Payment Gateway w wersjach **11.2.x**. Jest to ograniczenie kodu, a nie certyfikat zgodności konkretnego sklepu. Nie zakładaj obsługi innych wersji, innych rozszerzeń Stripe ani pozostałych operatorów przez ten adapter. Zwykłe odrzucenie karty nie jest automatycznie awarią systemu płatności.

## 4. Jak obsłużyć incydent

Zacznij od ustalenia czasu, środowiska, wersji, rodzaju checkoutu i zakresu objawów. Wskaż osobę prowadzącą oraz kanał kolejnej aktualizacji. Rozróżnij fakt, hipotezę i brak danych. Przykład: „O 14:05 kontrola strony zwróciła błąd; wpływ na klientów nieznany; sprawdzamy hosting” jest lepszy niż „wszystkie płatności nie działają”.

Sprawdź, czy wynik jest świeży i czy zadania w tle działają. Następnie porównaj zagregowane informacje o zamówieniach z typowym ruchem, pamiętając o dniach wolnych, zmianach reklam, stanach magazynowych i strefach czasowych. Jeśli masz uprawnienia, poproś człowieka o porównanie z panelem operatora płatności. Nie kopiuj numerów kart, danych klientów, identyfikatorów dostępowych ani pełnych żądań do publicznego zgłoszenia.

Przed zmianą bramki, motywu, DNS, konfiguracji poczty lub wtyczek przygotuj plan odwrócenia i uzyskaj zgodę. Jeżeli to możliwe, odtwórz problem na stagingu. Po poprawce sprawdź świeże dane z niezależnych źródeł. Zamknij incydent dopiero po określeniu, co rzeczywiście potwierdzono, a czego nadal nie wiadomo.

## 5. Szacowanie przychodów i waluty

Kwota związana z incydentem może być modelem lub sumą zamówień powiązanych w czasie, a nie udowodnioną stratą. Klient mógł ponowić próbę, zapłacić później albo zrezygnować z innego powodu. Prognoza oparta na historii sprzedaży nie mierzy dokładnie nieistniejących zamówień. Do rozliczeń używaj księgowości i danych operatora płatności.

Zawsze zapisz okres, statusy zamówień, walutę, datę obserwacji i założenia. Nie dodawaj kwot w różnych walutach bez uzgodnionej metody przeliczenia i daty kursu. W badanym kandydacie część kwot jest ukrywana, gdy wykryto mieszane lub brakujące informacje o walucie. Brak kwoty nie oznacza zerowego wpływu; oznacza brak wystarczającej podstawy do jej pokazania.

## 6. Alerty, poczta i zadania w tle

Wariant Free obejmuje lokalne alerty e-mail dla kwalifikujących się incydentów krytycznych P0, o ile monitoring, poczta, uprawniony i zweryfikowany odbiorca oraz zadania w tle są prawidłowo skonfigurowane. Raport tygodniowy jest osobną funkcją: w badanym kandydacie jest domyślnie wyłączony i wymaga włączenia. Nie ma automatycznego okresu próbnego. Aktualnej oferty nie należy wyprowadzać z dawnych cen ani z niezweryfikowanego procesu płatności.

Przyjęcie żądania przez `wp_mail` nie oznacza dostarczenia wiadomości. Należy osobno sprawdzić przetwarzanie kolejki, zdarzenia u dostawcy poczty oraz skrzynkę i spam. Bezpośrednia wiadomość testowa, odebrana przez jednego adresata, nie dowodzi działania kolejki incydentów ani przyszłej dostarczalności. Test wysyła prawdziwą wiadomość, dlatego wymaga zgody.

WP-Cron planuje zadania, ale rzeczywisty czas wykonania zależy od działającego mechanizmu wyzwalania i hostingu. Porównuj plan z czasem ostatniego wykonania i zaległościami. Uruchomienie pracownika kolejki, ponowienie zadań, zmiana harmonogramu lub SMTP mogą mieć skutki uboczne. Nawet wejście do administracji WordPressa albo uruchomienie narzędzia wiersza poleceń może inicjować migrację lub planowanie zdarzeń. Przy ścisłym trybie tylko do odczytu korzystaj najpierw z istniejących, zanonimizowanych raportów i uzgodnij dostęp z administratorem.

## 7. Techniczne SEO i canonical

Canonical URL to deklaracja preferowanego adresu reprezentującego stronę. Nie jest nakazem indeksacji ani gwarancją pozycji w Google. Monitorowana jest ograniczona pula publicznych stron; obszary prywatne sklepu nie powinny być traktowane jak zwykłe strony SEO. Wynik nieznany lub nieaktualny nie jest ani dowodem poprawności, ani dowodem błędu.

Gdy pojawi się podejrzenie problemu, wybierz jeden publiczny adres zatwierdzony przez właściciela. Porównaj jego faktyczną odpowiedź i element canonical z oczekiwanym adresem, przekierowaniami oraz zasadami indeksacji. Sprawdź, czy przekierowanie do innej strony jest celowe, czy w szablonie nie występują sprzeczne deklaracje i czy pamięć podręczna nie pokazuje starej wersji. Zapisz datę obserwacji i usuń dane wrażliwe z notatki.

Nie otwieraj automatycznie dowolnego adresu znalezionego w treści strony, zwłaszcza adresu wewnętrznego lub prywatnego. Nie zmieniaj konfiguracji SEO ani przekierowań bez zgody. Ulepszenia kontekstu canonical były w toku, więc nie obiecujemy, że wydanie wskaże konkretny adres albo pokaże docelową diagnostykę. Mapa witryny jest wskazówką odkrywania stron, a nie gwarancją ich indeksacji.

## 8. Kopia lokalna i bezpieczne odtwarzanie

Badany kandydat tworzy ograniczone, zaszyfrowane archiwa bazy na tym samym hostingu. Awaria hostingu może zniszczyć zarówno sklep, jak i lokalną kopię. Obsługa bazy ma ograniczenia dotyczące rodzaju tabel, kluczy i rozmiaru; kopia bazy multisite nie jest wspierana. Eksperymentalne przechwytywanie plików jest domyślnie wyłączone, a RPM nie odtwarza plików.

Administrator musi zapewnić prywatny katalog poza katalogiem WordPressa i publicznym katalogiem serwera, bez aliasu udostępniającego go przez WWW. Archiwum może zawierać dane wrażliwe. Utrata wymaganych soli uwierzytelniania WordPressa lub identyfikatora klucza może uniemożliwić odczyt kopii. Nie publikuj ścieżek, kluczy, archiwów ani danych klientów.

Wbudowane odtwarzanie bazy w badanym kandydacie dotyczy wyłącznie jednej tabeli zasobów SEO należącej do RPM. Nie przywraca zamówień, klientów, płatności, magazynu ani całej witryny. Weryfikacja archiwum może sprawdzać integralność i wykonać ograniczoną próbę na tabelach tymczasowych; nie potwierdza pełnego odtworzenia sklepu. Dalsza weryfikacja działania restore pozostawała w toku.

Przed odtwarzaniem ustal cel i właściciela decyzji, zabezpiecz bieżący stan, sprawdź zakres archiwum i przećwicz procedurę na izolowanym stagingu. Produkcyjne odtworzenie wymaga oddzielnej zgody, planu wycofania oraz właściwych uprawnień. Jeśli wynik po zamianie tabel jest niepewny, zachowaj stan i przekaż sprawę do ręcznej analizy; nie ponawiaj i nie usuwaj tabel automatycznie. Dla pełnego odzyskania sklepu korzystaj z niezależnej, sprawdzonej kopii poza hostingiem.

## 9. Organizacja pracy agencji

Dla każdego klienta zapisz zakres odpowiedzialności, godziny wsparcia, kontakty awaryjne, kanał eskalacji, sposób zatwierdzania zmian i właściciela niezależnej kopii. Regularnie sprawdzaj wiek wyników, dostarczalność alarmów za zgodą, stan zadań oraz ograniczenia konkretnych bramek. Zapisuj luki jako luki, a nie jako funkcje „wkrótce dostępne”.

Po incydencie sporządź krótką oś czasu: obserwacja, wpływ potwierdzony, hipotezy, zatwierdzona reakcja, wynik i zadania otwarte. Dane klientów, hasła, tokeny, surowe logi i kopie trzymaj w zatwierdzonych systemach klienta. Dokumenty [o incydentach](checkout-incidents.md), [alertach](alerts-operations.md) i [kopiach](backup-recovery.md) rozwijają te tematy w języku angielskim.
