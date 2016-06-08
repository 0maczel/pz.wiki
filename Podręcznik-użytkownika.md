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
-z poziomu eksploratora Windows, klikając we wcześniej pobranym folderze StartSensor plik sensor.bat
![Sensor w eksploratorze](https://github.com/0maczel/pz/blob/master/dokumentacja/SensoryPodrecznik/01.jpg)
-z poziomu konsoli, znajdując się w folderze StartSensor wpisując komendę:

