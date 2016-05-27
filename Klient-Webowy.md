Aktualny status projektu z podziałem na zadania:
https://docs.google.com/spreadsheets/d/19o1edWI3ta2QaZ5iT1v-hmqZwXPlO2eX8grME9p2HwQ/edit#gid=0

Klient Webowy zgodnie założeniami projektu, komunikuje się się z monitorami poprzez REST API.
Adresy URI monitorów zostaną wczytane z pliku konfiguracyjnego wraz ze startem aplikacji.
Funkcjonalność aplikacji zgodna ze specyfikacją - patrz Projekt specyfikacja PZ 2016.pdf .

Proponowane technologie, biblioteki, języki, narzędzia : 
* Java, Spring MVC, Maven, charts4j 
* Bootstrap
* JavaScript, JQuery, nvd3

Taki dobór technologii narzuca konieczność eksportu komponentu do pliku WAR 
i uruchomienia go w serwerze aplikacji np. Tomcat.
