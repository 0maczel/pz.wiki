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
* **Opis:** Użytkownicy w przeglądarce widzą listę kilku najnowszych wartości udostępnionych przez Monitor. 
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