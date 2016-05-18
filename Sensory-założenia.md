Sensory komunikują się z monitorami poprzez REST API. Adresy URI monitorów zostaną wczytane z pliku konfiguracyjnego wraz ze startem aplikacji.

Sensory rejestrują się w Monitorze następnie co pewien czas (również konfigurowalny) wysyłają do monitora pomiary. Zgodnie ze specyfikacją projektu.

Proponowane technologie Java + biblioteka SIGAR.

Do uruchomienia sensora potrzebna jest biblioteka SIGAR binarki można pobrać np. [stąd](https://sourceforge.net/projects/sigar/?source=typ_redirect)

Aby uruchomić (Windows) należy w wierszu poleceń podać:<br><br>
java -Djava.library.path=<sciezka_do_sigar>/sigar-bin/lib -jar PZSensor-1.0-SNAPSHOT-jar-with-dependencies.jar plik_konfiguracyjny


Np. dla katalogu z biblioteką sigar umieszczonego na dysku C: i z plikiem konfiguracyjnym config.txt:<br><br>
java -Djava.library.path=C:\hyperic-sigar-1.6.4\sigar-bin\lib -jar PZSensor-1.0-SNAPSHOT-jar-with-dependencies.jar config.txt