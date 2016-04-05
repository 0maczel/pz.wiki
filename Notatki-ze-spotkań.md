Agenda 05.04:
1) Kto idzie w czwartek (14.04) - przedstawiciele zespołów
	a) Weba - Marcin
	b) Monitora - Łukasz
	c) Sensory - Paweł
	d) Klient aut - Darek
	e) Dokumentacja -Misiek
2)Diagramy interakcji-  
	a) Weba - monitor : ? Do ustalenia (Marcin?)
	c) Sensory - monitor :  Paweł
	d) Klient aut - monitor - Darek+Krzysztof	

3)Komponenty - projekty komponentów na WIKI 
	a) Web
	b) Monitora + modyfikacja Rest API
	c) Sensory
	d) Klient

----------------------------------
Inne ustalenia projektowe:
- Monitor jest nieświadomy użytkownika
- Pomiar złożony jest przechowywany przez serwer GUI i Monitor
	SERWER GUI:
		- id pomiaru
		- id uzytkownika ktory utworzyl pomiar
		- id monitora na ktorym zdefiniowano pomiar
	MONITOR:
		- definicja pomiaru

- Sensor -> Monitor komunikacja jednokierunkowa
- każdy komponent robi diagramy iterakcji z monitorem
- Zapytac prowadzacego o sposob generowania id maszyny w sensorze.