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
