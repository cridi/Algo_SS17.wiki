Die Daten werden wie in der Aufgabenstellung gefordert eingelesen und beschreiben die Bauteile in der Form 
```Name:Art(Pin1, Pin2).```
Es wurde eine Klasse ```Bauteil``` erstellt die diese Informationen bündelt und die Bauteile werden in einem Vektor dieser Klasse gespeichert und verarbeitet. 

```class Bauteil {```
```public:```
	```string Name;```
	```string Art;```
	```string Pin1;```
	```string Pin2;```

	```Bauteil(string Name, string Art, string Pin1, string Pin2);```
	```Bauteil();```
```};```

```Bauteil::Bauteil(string a, string b, string c, string d) {```
	```Name = a;```
	```Art = b;```
	```Pin1 = c;```
	```Pin2 = d;```
```}```

Ebenso wurde eine Klasse erstellt die das Netzwerk als ganzes beschreibt. Dies ist erforderlich um festzulegen und später festzustellen welche Knoten Ein-, Ausgäng, GND oder Intern sind.

```class Network {```
```public:```
	```string INPUT;```
	```string OUTPUT;```
	```string CMN;```
	```vector<string> INTERNALS;```

	```Network();```
	```Network(string INPUT, string OUTPUT, string CMN, vector<string> INTERNALS);```
```};```
```Network::Network() {}```
```Network::Network(string a, string b, string c, vector<string> d) {```
	```INPUT = a;```
	```OUTPUT = b;```
	```CMN = c;```
	```INTERNALS = d;```
```}```

Zur Betrachtung von Stern- oder Dreieckspunkten welche nicht durch eine Reihenschaltung/Parallelschaltung vereinfacht werden können wurde eine Azjazenzmatrix erstellt. Dazu später mehr. 