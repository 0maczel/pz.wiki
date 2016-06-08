1. [Klient automatyczny](#klient-automatyczny)
2. [Klient webowy](#klient-webowy)
3. [Monitor](#monitor)
4. [Sensor](#sensor)

# Klient automatyczny

Program klient automatyczny uruchamiamy z poziomu linii poleceń.
Domyślne polecenie służące do jego uruchomienia wygląda w następujący sposób (uruchamiamy je w katalogu głównym aplikacji):

`python main.py`

Takie uruchomienie spowoduje przypisanie domyślnych parametrów - wyświetlanych jest 10 najbardziej obciążonych maszyn bez podziału na monitory oraz posortowane po pierwszej z metryk (kryterium wartości maksymalnej). 

Program udostępnia możliwość dostosowania parametrów, aby bardziej dopasować go do preferencji użytkownika.

Wpisując w konsoli:

`python main.py --help`

można poznać wszystkie parametry wspierane przez aplikację wraz z ich krótkim opisem.
```
python main.py --help
usage: main.py [-h] [--sort SORT] [--monitor MONITOR] [--limit LIMIT]

Wyswietla dane z monitorow

optional arguments:
  -h, --help         show this help message and exit
  --sort SORT        Nazwa metryki po ktorej maja byc sortowane wyniki
  --monitor MONITOR  Nazwa monitora dla ktorego maja byc wyswietlone wyniki
  --limit LIMIT      Ilosc wypisywanych wynikow
```

Parametry można między sobą łączyć. Poniżej przedstawione zostaną przykładowe użycia dla kilku z nich:

+ Filtrowanie ze względu na nazwę monitora:

`python main.py --monitor "MONITOR-2"`

[[images/monitor_option_used.PNG]]

+ Filtrowanie ze względu na nazwę metryki po której sortujemy:

`python main.py --sort "RAM Utilization"`

[[images/sort_option_used.PNG]]


+ Limitowanie ilości najbardziej obciążonych maszyn

`python main.py --limit 3`

[[images/limit_option_used.PNG]]

# Klient webowy
coming soon

# Monitor
coming soon

# Sensor
Uruchomienie sensora możliwe jest na 2 sposoby:

* z poziomu eksploratora Windows, we wcześniej pobranym folderze StartSensor, uruchamiamy plik wsadowy "sensor.bat"

![Sensor w eksploratorze](https://github.com/0maczel/pz/blob/master/dokumentacja/SensoryPodrecznik/01.jpg)

* z poziomu konsoli, znajdując się w folderze StartSensor wpisując komendę:

![Sensor w konsoli](https://github.com/0maczel/pz/blob/master/dokumentacja/SensoryPodrecznik/02.jpg)

`java -Djava.library.path=C:\hyperic-sigar-1.6.4\sigar-bin\lib -jar PZSensor-1.0-SNAPSHOT-jar-with-dependencies.jar config.txt`

Po uruchomieniu sensora, pojawi się nam proste GUI, w którym należy uzupełnić kolejno:

- Interval (czas)- podawany w sekundach, oznacza co ile sekund sensor będzie wysyłał dane

- Host name (nazwa hosta)- opcjonalne pole pozwalające identyfikować nasze pomiary w bazach monitorów

- Monitor URL (adres URL lub IP monitora)- adres monitora, do którego sensor będzie wysyłał informacje

![Sensor GUI](https://github.com/0maczel/pz/blob/master/dokumentacja/SensoryPodrecznik/03.jpg)

Pole "Monitor URL" jest obowiązkowe, bez uzupełnienia tego pola nie możemy uruchomić sensora. Jeśli nie podamy czasu, jak często sensor ma wysyłać dane, przyjmie on domyślną wartość 5s. Nie uzupełnienie pola "Host name" spowoduje pobranie tej nazwy z systemu (nazwa komputera).

W folderze, z którego uruchamiamy sensor, tj. StartSensor, powinien znajdować się plik config.txt, z którego następnie pobierane są dane. Jeśli plik nie istnieje, zostanie on utworzony po wciśnięciu przycisku "Start sensor".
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

Po wciśnięciu przycisku "Start sensor", w razie wprowadzenia zmian zostanie nadpisany plik konfiguracyjny i sensor zacznie działać i wysyłać dane do monitora.

![Działanie sensora](https://github.com/0maczel/pz/blob/master/dokumentacja/SensoryPodrecznik/04.jpg)

Od tego momentu nasze parametry są już dostępne w monitorze, a więc i z poziomu klienta webowego.