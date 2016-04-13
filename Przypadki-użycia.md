# UC001
* **Opis:** Użytkownik ma możliwość rejestracji konta w systemie.
* **Aktorzy:** Użytkownik, Twórcy, Prowadzący
* **Cel:** Stworzenie nowego konta w systemie.
* **Warunki początkowe:** Otworzenie strony web systemu w przeglądarce.
* **Warunki końcowe:** Utworzenie nowego konta użytkownika oraz możliwość zalogowania się do systemu.
* **Założenia:** System działa zdalnie, potrzebne połączenie z internetem.
* **Częstotliwość:** Rzadziej niż raz na tydzień.
* **Podstawowy przebieg:**
    1. Użytkownik przechodzi na stronę web systemu w przeglądarce.
    2. Użytkownik przechodzi do rejestracji konta w systemie.
    3. Użytkownik uzupełnia poprawnie formularz rejestracji.
    4. System zapisuje użytkownika w bazie danych.
    5. Użytkownik otrzymuje informację o pozytywnym utworzeniu konta.
* **Problemy:**
    + Brak dostępu do internetu.
    + Błędnie uzupełniony formularz.
    + Podane dane znajdują się już w bazie.

# UC002
* **Opis:** Użytkownik ma możliwość zalogowania się do systemu.
* **Aktorzy:** Użytkownik, Twórcy, Prowadzący
* **Cel:** Zalogowanie się do systemu i uzyskanie dostępu do dóbr systemu.
* **Warunki początkowe:** Użytkownik posiada konto w systemie.
* **Warunki końcowe:** Użytkownik otrzymuje dostęp do funkcjonalności systemu.
* **Założenia:** System działa zdalnie, potrzebne połączenie z internetem. Użytkownik posiada konto w systemie.
* **Częstotliwość:** Co najmniej raz dziennie.
* **Podstawowy przebieg:**
    1. Użytkownik przechodzi na stronę web systemu w przeglądarce.
    2. Użytkownik loguje się do systemu przy pomocy loginu i hasła.
    3. System sprawdza dane konta.
    4. System loguje użytkownika przenosząc go na stronę główną systemu z dostępem do wszystkich funkcjonalności.
    5. Użytkownik korzysta z funkcjonalności systemu.
* **Problemy:**
    + Brak dostępu do internetu.
    + Błędnie podane dane logowania.
    + Podane dane nie znajdują się w bazie.

# UC00X
* **Opis:** Klient ma możliwość pobrania z Monitora listy wszystkich monitorowanych zasobów i dostarczanych dla nich
* pomiarów.
* **Aktorzy:** Użytkownik, Twórcy, Prowadzący
* **Cel:** Pobranie listy wszystkich monitorowanych zasobów i pomiarów.
* **Warunki początkowe:** Zalogowanie się do systemu w przeglądarce.
* **Warunki końcowe:** Wyświetlenie wszystkich monitorowanych zasobów i pomiarów.
* **Założenia:** System działa zdalnie, potrzebne połączenie z internetem.
* **Częstotliwość:** Raz dziennie.
* **Podstawowy przebieg:**
    1. Użytkownik wykonuje żądanie pobrania pomiarów poprzez przeglądarkę.
    2. Serwer GUI wysyła zapytanie do Monitorów.
    3. Monitor pobiera dane z bazy danych.
    4. Monitor wysyła dane do Serwera.
    5. Dane zostają wyświetlone w przeglądarce użytkownika.
* **Problemy:**
    + Brak dostępu do internetu.
    + Brak danych w bazie danych.

# UC00X
* **Opis:** Klient ma możliwość przeszukiwania monitora używając prostych zapytań.
* **Aktorzy:** Użytkownik, Twórcy, Prowadzący
* **Cel:** Znalezienie i pobranie monitorowanych zasobów spełniających warunki zapytania użytkownika.
* **Warunki początkowe:** Wpisanie zapytania w wyszukiwarce.
* **Warunki końcowe:** Wyświetlenie wszystkich monitorowanych zasobów i pomiarów spełniających warunki zapytania.
* **Założenia:** System działa zdalnie, potrzebne połączenie z internetem. Zadane przez użytkownika kryterium musi znajdować się w bazie.
* **Częstotliwość:** Raz dziennie.
* **Podstawowy przebieg:**
    1. Użytkownik wpisuje zapytanie w wyszukiwarce, dostępnej w przeglądarce.
    2. Serwer GUI wysyła zapytanie do Monitorów.
    3. Monitor przeszukuje bazę w poszukiwaniu zasobów spełniających zapytanie.
    4. Monitor wysyła dane do Serwera.
    5. Dane zostają wyświetlone w przeglądarce użytkownika.
* **Problemy:**
    + Brak dostępu do internetu.
    + Brak danych w bazie danych odpowiadających zapytaniu.

# UC00X
* **Opis:** Wyświetlenie w przeglądarce listy kilku najnowszych wartości udostępnionych przez Monitor. 
* **Aktorzy:** Użytkownik, Twórcy, Prowadzący
* **Cel:** Wyświetlenie najnowszych pomiarów dostarczonych przez sensory do monitora.
* **Warunki początkowe:** Użytkownik loguje się do systemu
* **Warunki końcowe:** W przeglądarce widoczne jest kilka najnowszych pomiarów dostępnych w monitorze.
* **Założenia:** Wymagane połączenie z internetem. Użytkownik musi się zalogować.
* **Częstotliwość:** Kilka razy dziennie.
* **Podstawowy przebieg:**
    1. Użytkownik loguje się do systemu
    2. Monitor uzyskuje informacje o zalogowaniu użytkownika.
    3. Monitor pobiera kilka ostatnich wartości, dostarczonych mu przez sensory, z bazy.
    4. Monitor wysyła pobrane wartości.
    5. Dane zostają wyświetlone w przeglądarce jako lista wartości. 
* **Problemy:**
    + Brak dostępu do internetu
    + Brak dostępnych pomiarów

# UC00X
* **Opis:** Wyświetlenie w przeglądarce wybranych pomiarów na dynamicznym wykresie.
* **Aktorzy:** Użytkownik, Twórcy, Prowadzący
* **Cel:** Graficzna prezentacja pomiarów na dynamicznym wykresie.
* **Warunki początkowe:** Użytkownik wybiera przedstawienie wybranych pomiarów na wykresie.
* **Warunki końcowe:** W przeglądarce wyświetlany jest wykres z wybranymi pomiarami aktualizowany co 5s.
* **Założenia:** Wymagany dostęp do internetu. Musi działać choć 1 sensor.
* **Częstotliwość:** Kilka razy dziennie.
* **Podstawowy przebieg:**
    1. Użytkownik wybiera pomiary.
    2. Użytkownik wybiera graficzną prezentację danych (na wykresie)
    3. Serwer GUI wysyła zapytanie do Monitorów.
    4. Monitor pobiera dane z bazy danych.
    5. Monitor wysyła dane do Serwera.
    6. Dane zostają wyświetlone w przeglądarce użytkownika w postaci wykresu.
    7. Wykonywane są punkty 3-6 do czasu anulowania przez użytkownika.
* **Problemy:**
    + Brak dostępu do internetu.
    + Brak działających sensorów.
    + Brak danych w bazie danych.

# UC00X
* **Opis:** Klient ma możliwość stworzenia nowego złożonego pomiaru w Monitorze.
* **Aktorzy:** Użytkownik, Twórcy, Prowadzący
* **Cel:** Klient tworzy pomiar złożony: agregację przez obliczenie średniej ruchomej.
* **Warunki początkowe:** Użytkownik wybiera tworzenie pomiaru złożonego z poziomu przeglądarki.
* **Warunki końcowe:** W przeglądarce wyświetlona zostaje lista wartości.
* **Założenia:** Dostęp do internetu. Użytkownik zalogował się do systemu.
* **Częstotliwość:** Raz na tydzień.
* **Podstawowy przebieg:**
    1. Użytkownik loguje się do systemu.
    2. Użytkownik z poziomu przeglądarki tworzy nowy pomiar złożony.
    3. Serwer GUI wysyła zapytanie do Monitorów.
    4. Monitor tworzy pomiar złożony zgodnie z wyborem użytkownika.
    5. Monitor wysyła dane do Serwera.
    6. Dane zostają wyświetlone w przeglądarce w postaci listy wartości.
* **Problemy:**
    + Brak dostępu do internetu.
    + Brak danych do stworzenia pomiaru.

# UC00X
* **Opis:** Monitor zapisuje pomiary złożone do bazy.
* **Aktorzy:** Użytkownik, Twórcy, Prowadzący
* **Cel:** Archiwizacja pomiarów przez Monitory.
* **Warunki początkowe:** Użytkownik tworzy nowy pomiar złożony.
* **Warunki końcowe:** W bazie danych dostępne są pomiary złożone użytkowników.
* **Założenia:** Dostęp do internetu. Użytkownik tworzy pomiar złożony.
* **Częstotliwość:** Raz na tydzień.
* **Podstawowy przebieg:**
    1. Użytkownik tworzy nowy pomiar.
    2. Serwer GUI wysyła informacje do Monitorów.
    3. Monitor tworzy pomiar złożony zgodnie z wyborem użytkownika.
    4. Monitor zapisuje pomiar złożony w bazie danych.
* **Problemy:**
    + Brak dostępu do internetu.
    + Brak danych do stworzenia pomiaru.

# UC00X
* **Opis:** Klient ma możliwość usunięcia pomiaru złożonego z Monitora.
* **Aktorzy:** Użytkownik, Twórcy, Prowadzący
* **Cel:** Klient usuwa pomiar złożony z Monitora.
* **Warunki początkowe:** Użytkownik wybiera pomiar złożony do usunięcia.
* **Warunki końcowe:** Monitor usuwa pomiar z bazy danych.
* **Założenia:** Dostęp do internetu. Użytkownik stworzył wcześniej pomiar złożony. Użytkownik może usunąć tylko pomiar który sam stworzył.
* **Częstotliwość:** Rzadziej niż raz na tydzień.
* **Podstawowy przebieg:**
    1. Użytkownik loguje się do systemu.
    2. Użytkownik z poziomu przeglądarki wybiera pomiary złożone.
    3. Użytkownik wybiera pomiar złożony do usunięcia.
    4. Serwer GUI wysyła informacje do Monitorów.
    5. Monitor usuwa wybrany przez użytkownika pomiar złożony z bazy danych.
    6. Monitor wysyła listę dostępnych pomiarów złożonych do Serwera.
    7. Dane zostają wyświetlone w przeglądarce w postaci listy wartości.
* **Problemy:**
    + Brak dostępu do internetu.
    + Brak danych do stworzenia pomiaru.

# UC00X
* **Opis:** Użytkownik może tworzyć wykresy wielu historycznych pomiarów.
* **Aktorzy:** Użytkownik, Twórcy, Prowadzący
* **Cel:** Prezentacje graficzna archiwizowanych pomiarów.
* **Warunki początkowe:** Użytkownik posiada w bazie stworzone przez siebie pomiary złożone.
* **Warunki końcowe:** W przeglądarce wyświetlone są pomiary w postaci wykresu.
* **Założenia:** Użytkownik zalogował się do systemu. Na wykresie może znajdować się wiele pomiarów (wspólna oś X, wiele osi Y).
* **Częstotliwość:** Rzadziej niż raz na tydzień. 
* **Podstawowy przebieg:**
    1. Użytkownik w przeglądarce wybiera pomiary złożone.
    2. Serwer GUI wysyła zapytanie do Monitorów.
    3. Monitor pobiera pomiary złożone stworzone przez użytkownika.
    4. Monitor wysyła dane do Serwera.
    5. Dane zostają wyświetlone w przeglądarce w postaci listy wartości. 
    6. Użytkownik wybiera pomiary do wyświetlenia na wykresie.
    7. Dane zostają wyświetlone w przeglądarce użytkownika w postaci wykresu.
* **Problemy:**
    + Brak dostępu do internetu.
    + Brak zapisanych pomiarów.

# UC00X
* **Opis:** Klient automatyczny wyświetlający 10 najbardziej obciążonych maszyn w systemie. 
* **Aktorzy:** Użytkownik, Twórcy, Prowadzący
* **Cel:** Wyświetlenie informacji o najbardziej obciążonych maszynach.
* **Warunki początkowe:** Klient jest podłączony do monitora.
* **Warunki końcowe:** Klient prezentuje 10 najbardziej obciążonych maszyn w systemie.
* **Założenia:** Klient może podłączyć się do kilku monitorów jednocześnie. Klient odświeża informacje w regularnych odstępach czasu.
* **Częstotliwość:** Działanie ciągłe. 
* **Podstawowy przebieg:**
    1. Klient wysyła zapytanie do monitora.
    2. Monitor pobiera dane z bazy danych.
    3. Monitor wysyła dane do Klienta automatycznego.
    4. Klient automatyczny wypisuje 10 najbardziej obciążonych maszyn.
* **Problemy:**
    + Brak dostępu do internetu
    + Brak maszyn w systemie