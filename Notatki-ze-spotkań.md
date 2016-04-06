Agenda 05.04:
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
		- id uzytkownika ktory utworzyl pomiar <br>
		- id monitora na ktorym zdefiniowano pomiar <br>
	<b>MONITOR: </b><br>
		- definicja pomiaru <br>

- Sensor -> Monitor komunikacja jednokierunkowa <br>
- każdy komponent robi diagramy iterakcji z monitorem <br>
- Zapytac prowadzacego o sposob generowania id maszyny w sensorze. <br>