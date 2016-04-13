# Agenda 15.03:
- Przygotowanie do 7 kwietnia projektu całego systemu - najważniejszy draft REST API, do umieszczenia na github'ie.
- Podział na podzespoły (podział dostępny na wiki)
     - Podzespół zajmujący się częścią Web-ową projektu +GUI
     - Podzespół zajmujący się częścią Monitorów
     - Podzespół zajmujący się częścią Sensorów
     - Podzespół zajmujący się klientem automatycznym
- Każdy podzespół - czyli Sensory, Monitory itp. są odpowiedzialne za projekt tych komponentów- określenie w podzespołach osoby kontaktowej, w celu kontaktu z innymi podzespołami.
- Podzespoły pracują ze sobą dzięki czemu nie musimy zwoływać się wszyscy razem co tydzień.
- Każdy podzespół określa w jakiej technologii pracuje.
- Całą komunikację robimy na REST
- Dokumentacja powinna być robiona na wiki na github'ie


# Agenda 05.04:
- Kto idzie w czwartek (14.04) - przedstawiciele zespołów <br>
	a) Weba - Marcin <br>
	b) Monitora - Łukasz <br>
	c) Sensory - Paweł <br>
	d) Klient aut - Darek <br>
	e) Dokumentacja -Misiek <br>
- Diagramy interakcji  
	a) Weba - monitor : ? Do ustalenia (Marcin?) <br>
	c) Sensory - monitor :  Paweł <br>
	d) Klient aut - monitor : Darek+Krzysztof <br>
- Komponenty - projekty komponentów na WIKI <br>
	a) Web <br>
	b) Monitora + modyfikacja Rest API <br>
	c) Sensory <br>
	d) Klient <br>

----------------------------------
Inne ustalenia projektowe: <br>
- Monitor jest nieświadomy użytkownika
- Pomiar złożony jest przechowywany przez serwer GUI i Monitor <br>
	<b>SERWER GUI: </b><br>
		- id pomiaru <br>
		- id użytkownika który utworzył pomiar <br>
		- id monitora na którym zdefiniowano pomiar <br>
	<b>MONITOR: </b><br>
		- definicja pomiaru <br>

- Sensor -> Monitor komunikacja jednokierunkowa <br>
- każdy komponent robi diagramy interakcji z monitorem <br>
- Zapytać prowadzącego o sposób generowania id maszyny w sensorze. <br>