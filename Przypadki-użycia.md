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
* **Opis:** Klient ma możliwość usunięcia pomiaru złożonego z Monitora.
* **Aktorzy:** Użytkownik, Twórcy, Prowadzący
* **Cel:** Klient usuwa pomiar złożony z Monitora.
* **Warunki początkowe:** Użytkownik wybiera pomiar złożony do usunięcia.
* **Warunki końcowe:** Monitor usuwa pomiar z bazy danych.
* **Założenia:** Dostęp do internetu. Użytkownik stworzył wcześniej pomiar złożony.
* **Częstotliwość:** Rzadziej niż raz na tydzień.
* **Podstawowy przebieg:**
    1. Użytkownik loguje się do systemu.
    2. Użytkownik z poziomu przeglądarki wybiera pomiary złożone.
    3. Użytkownik wybiera pomiar złożony do usunięcia.
    3. Serwer GUI wysyła informacje do Monitorów.
    4. Monitor usuwa wybrany przez użytkownika pomiar złożony z bazy danych.
    5. Monitor wysyła listę dostępnych pomiarów złożonych do Serwera.
    6. Dane zostają wyświetlone w przeglądarce w postaci listy wartości.
* **Problemy:**
    + Brak dostępu do internetu.
    + Brak danych do stworzenia pomiaru.

# UC00X
* **Opis:** 
* **Aktorzy:** Użytkownik, Twórcy, Prowadzący
* **Cel:** 
* **Warunki początkowe:** 
* **Warunki końcowe:** 
* **Założenia:** 
* **Częstotliwość:** 
* **Podstawowy przebieg:**
    1. 
* **Problemy:**
    + 


# UC00X
* **Opis:** 
* **Aktorzy:** Użytkownik, Twórcy, Prowadzący
* **Cel:** 
* **Warunki początkowe:** 
* **Warunki końcowe:** 
* **Założenia:** 
* **Częstotliwość:** 
* **Podstawowy przebieg:**
    1. 
* **Problemy:**
    + 