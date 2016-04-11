Klient automatyczny jest programem komunikującym się przez REST API z określoną liczbą monitorów. Jego zadaniem jest wyświetlenie statystyk podsumowujących ostatnie dostępne pomiary.

Założenia początkowe:
Lista monitorów jako „base URI” powinna być określona przed uruchomieniem aplikacji – w aktualnej fazie projektowej najbardziej racjonalnym wyborem zdaje się być plik konfiguracyjny z listą monitorów, z którymi klient powinien się komunikować.

Klient automatyczny w zależności od wymagań klienta może działać w dwóch trybach:
* globalny – wyświetlanie najbardziej obciążonych procesorów czy pamięci, niezależnie od przypisania do konkretnego monitora
* lokalny – dla każdego monitora jest wyświetlane n-najbardziej obciążonych jednostek. 

Poza powyższą funkcjonalnością klient powinien mieć możliwość zdefiniowania częstotliwości odświeżania statystyk.

Takie podejście do problemu zakłada skorzystanie z dwóch metod udostępnionych przez REST API monitora:
* GET na /resources  → w celu znalezienia aktualnie pracujących sensorów (odświeżanie aktualnych resource id)
* GET na /resources/{resourceId}/measurements  → zapytanie odnoszące się do konkretnego sensora o wyniki jego pomiarów (w celu minimalizacji danych płynących przez sieć można pomyśleć o zaimplementowaniu możliwości dostępu tylko do ostatniego pomiaru danego sensora)

W przypadku wybrania zbyt częstego odświeżania pytanie o dostępne zasoby mogłoby być przeprowadzane nie podczas każdego odświeżania danych, lecz po jakimś ustalonym z góry czasie. Dla przykładu, chcemy odświeżać dane co 5 sekund jednak zakładamy, że odświeżanie ilości zasobów nie powinno być przeprowadzane częściej niż co 30 sekund (dla dużej ilości obsługiwanych sensorów odświeżanie co 5 sekund mogłoby nie być wystarczająco wydajne). Części danych w trakcie wyświetlania może zabraknąć, bądź mogą być niekompletne lecz w zamian uzyskujemy władzę nad komunikacją sieciową i nie pozwalamy na nadmierne wykorzystanie klienta automatycznego do przeładowania naszego serwera będącego monitorem. 
Testy wydajnościowe przeprowadzone na wstępnej wersji klienta powinny pozwolić nam odpowiedzieć na pytanie jaka może być minimalna częstotliwość odświeżania w zależności od ilości obsługiwanych monitorów i sensorów oraz minimalna częstotliwość co jaką możemy pytać monitor o dostępne zasoby.

Założenia technologiczne:
Planowaną technologią, w której powstanie ta część aplikacji jest język Python wraz z biblioteką requests. Wybór ten jest uwarunkowany prostym dostępem do kodów oraz zawartości zwracanej przez zapytanie do określonego serwera Http oraz znajomość członków zespołu wymienionych technologii przyspieszająca znacząco ich projektowanie oraz implementacje. 