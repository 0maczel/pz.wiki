1. [Klient automatyczny](#klient-automatyczny)
2. [Monitor](#monitor)

# Klient automatyczny
W celu uruchomienia aplikacji Klient Automatyczny trzeba wyposażyć środowisko w dwie rzeczy:
* Interpreter języka Python w wersji 2.7 dla swojej platformy, który można pobrać z oficjalnej strony

    https://www.python.org/downloads/
* Biblioteka requests

    a) w przypadku posiadania dostępu do internetu na maszynie dostępu do internetu i instalatora pakietów:

      ````````` pip install requests`````````
    
    b) instalacja z wykorzystaniem repozytorium Git ze źródeł jest opisana na stronie twórców pakietu:

       http://docs.python-requests.org/en/master/user/install/#install

Po spełnieniu powyższych zależności można przystąpić do pobrania kodu aplikacji Klienta Automatycznego ze strony projektu na platformie Github: 
https://github.com/0maczel/pz/tree/master/KlientAutomatyczny/KlientAutomatyczny


Ostatnim krokiem potrzebnym do poprawnego uruchomienia aplikacji jest wypełnienie pliku konfiguracyjnego. Znajduję się on w głównym katalogu pod nazwą _ka_config.ini_ . 

Plik ten posiada strukturę zgodną z poniższym zapisem:
`````````
[KlientAutomatyczny]
Monitor-1 = http://127.0.0.1:8080
Monitor-2 = http://127.0.0.1:8080
Odswiezanie = 10
`````````

Każdy monitor, który chcemy wyświetlić musi posiadać swoją unikatową nazwę rozpoczynającą się od _Monitor_. Każdemu musimy przypisać adres URL, pod którym dostępny jest monitor.

Parametr _Odswiezanie_ odpowiada za czas w sekundach pomiędzy kolejnymi wyświetleniami listy (również pobieraniem danych). W przypadku podania niepoprawnej wartości bądź jej braku odświeżanie następuje co 5 sekund.

# Monitor
Paczkę z monitorem można pobrać z [tego adresu](https://github.com/0maczel/pz/blob/master/monitor/Monitor.zip).
Zip należy rozpakować, a jego zawartość uruchomić poleceniem:

java -jar monitor-server.jar

W pliku monitor.properties znajduje się konfiguracja aplikacji. Należy się upewnić, że na maszynie nie działa już jakaś aplikacja na tym samym porcie na którym ma wystartować monitor.