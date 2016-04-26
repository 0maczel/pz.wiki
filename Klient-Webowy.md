projekt jest dostępny tutaj : https://github.com/niemar/pz-web-client

Klient Webowy zgodnie założeniami projektu, komunikuje się się z monitorami poprzez REST API.
Adresy URI monitorów zostaną wczytane z pliku konfiguracyjnego wraz ze startem aplikacji.
Funkcjonalność aplikacji zgodna ze specyfikacją - patrz Projekt specyfikacja PZ 2016.pdf .

Dodatkowe uwagi :
* Konieczność uwierzytelnienia, brak możliwości korzystania z aplikacji przez niezalogowanych użytkowników.
* Rejestracja konta użytkownika w wybranym monitorze, brak dostępu do zasobów na innych monitorach wymagających uwierzytelnienia i autoryzacji.

Proponowane technologie, biblioteki, języki, narzędzia : 
* Java, Spring MVC, Maven, charts4j 
* Bootstrap
* JavaScript, JQuery, nvd3

Taki dobór technologii narzuca konieczność eksportu komponentu do pliku WAR 
i uruchomienia go w serwerze aplikacji np. Tomcat.
