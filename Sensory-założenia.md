Sensory komunikują się z monitorami poprzez REST API. Adresy URI monitorów zostaną wczytane z pliku konfiguracyjnego wraz ze startem aplikacji.

Sensory rejestrują się w Monitorze następnie co pewien czas (również konfigurowalny) wysyłają do monitora pomiary. Zgodnie ze specyfikacją projektu.

Po uruchomieniu sensora, pojawi się nam proste GUI, w którym należy uzupełnić kolejno:

- Interval (czas)- podawany w sekundach, oznacza co ile sekund sensor będzie wysyłał dane
- Host name (nazwa hosta)- opcjonalne pole pozwalające identyfikować nasze pomiary w bazach monitorów
- Monitor URL (adres URL lub IP monitora)- adres monitora, do którego sensor będzie wysyłał informacje

![Sensor GUI](https://github.com/0maczel/pz/blob/master/dokumentacja/SensoryPodrecznik/03.jpg)

Pole "Monitor URL" jest obowiązkowe, bez uzupełnienia tego pola nie możemy uruchomić sensora. Jeśli nie podamy czasu, jak często sensor ma wysyłać dane, przyjmie on domyślną wartość 5s. Nie uzupełnienie pola "Host name" spowoduje pobranie tej nazwy z systemu (nazwa komputera). Sensor może zostać uruchomiony na 2 sposoby, opisane poniżej.

Proponowane technologie Java + biblioteka SIGAR.

Do uruchomienia sensora potrzebna jest biblioteka SIGAR binarki można pobrać np. [stąd](https://sourceforge.net/projects/sigar/?source=typ_redirect)

Aby uruchomić (Windows) należy w wierszu poleceń podać:<br><br>
java -Djava.library.path=<sciezka_do_sigar>/sigar-bin/lib -jar PZSensor-1.0-SNAPSHOT-jar-with-dependencies.jar plik_konfiguracyjny


Np. dla katalogu z biblioteką sigar umieszczonego na dysku C: i z plikiem konfiguracyjnym config.txt:<br><br>
java -Djava.library.path=C:\hyperic-sigar-1.6.4\sigar-bin\lib -jar PZSensor-1.0-SNAPSHOT-jar-with-dependencies.jar config.txt

W celu ułatwienia użycia sensora, udostępniona została paczka z wszystkimi potrzebnymi plikami [StartSensor](https://github.com/0maczel/pz/tree/master/StartSensor). Po pobraniu folderu, wykonujemy w nim plik "sensor.bat", który uruchomi proste GUI sensora i pozwoli na uruchomienie sensora.

Sensor wykorzystuje plik konfiguracyjny config.txt, z którego pobiera dane. Jeśli plik nie istnieje, zostanie on utworzony po wciśnięciu przycisku "Start sensor".
Akceptowane przez system są 2 wersje pliku konfiguracyjnego:

`{
    "interval": "5",
    "monitorURL": "http://localhost:8080",
    "metrics": [
        {"metricName": "CPU"}, 
        {"metricName": "MEM"}
    ]
}`

lub

`{
    "interval": "5",
    "hostName": "zeus",
    "monitorURL": "http://localhost:8080",
    "metrics": [
        {"metricName": "CPU"}, 
        {"metricName": "MEM"}
    ]
}`

Po wciśnięciu przycisku "Start sensor", w razie wprowadzenia zmian zostanie nadpisany plik konfiguracyjny.