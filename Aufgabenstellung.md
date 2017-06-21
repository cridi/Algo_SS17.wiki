PROBLEMBESCHREIBUNG

Die Komplexe Übertragungsfunktion von RCL-Netzwerken kann beim Vorliegen bestimmter Strukturen ohne die Lösung von Gleichungssystemen ermittelt werden. Dazu soll ein solches Netzwerk als Graph abgebildet werden und durch sukzessive Zusammenfassung von Bauelementen entsprechend der Reihenschaltungs- bzw. der Parallelschaltungsregeln zusammengefasst werden. Blöcke, die nicht zusammengefasst werden können, sollen in einem eigenständigen Teilgraphen zusammengefasst werden, der dann als eigenständige Einheit in einem weiteren Reduzierungsschritt aufgefasst werden kann. Hauptanliegen ist jedoch die Zusammenfassung der Gesamtschaltung in Form einer rationalen Funktion. [1]

EINGABEDATEN

Nets: a:IN; b:Out; c: CMN; d,e: Internal; //CMN entspricht Masse 
R1:R ( a, d); 
C2:C ( d, b); 
L4:L ( b, c ); [1]

AUSGABE

Es sollen die einzelnen Schritte der Zusammenfassungsoperationen und eine textuelle Form der Resultatsfunktion ausgegeben werden. Zur besseren Darstellung der Transferfunktion soll auch eine Bruchrepräsentation mit der grafischen Oberfläche GDE erzeugt werden. [1]

[1] Quelle: Prof Schäfer - [ADS_Aufgws1617.pdf]
