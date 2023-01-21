**Lösungsansatz für Microvic Projekt:**

So wollten wir zu Beginn vorgehen:
1.	Definition der Lichtmuster. Erstellen einer Funktion, die einen zufälligen X oder Kreis generiert und diesen wie ein Zufallsgenerator zurückgibt.
2.	Erstellen einer Schleife, die den ersten Spieler auffordert, ein X oder einen Kreis zu raten.
3.	Dann die zuvor erstellte Funktion, um einen tatsächlichen X oder Kreis anzuzeigen.
4.	Vergleichen des vom Spieler gemachter Vermutung mit dem tatsächlich generierten Symbol. 
5.	Punkt über einen Knopf A an den Spieler verteilen, wenn er richtig geraten hat, um den Punktescore zu erhöhen und über den zweiten Knopf B keinen Punkt ausgeben. 
6.	Für den zweiten Spieler die Schritte 2-4 wiederholen.
7.	Die Schleife so lange ausführen, bis ein Spieler den maximalen Punktescore von 5 erreicht hat und damit 5 richtige Vermutungen angestellt hat (oder eine bestimmte Anzahl Runden vordefinieren, damit das Spiel beendet werden soll).
8.	Den Gewinner des Spiels anzeigen lassen.

Was für Probleme oder Änderungen haben wir gehabt:

Die Erstellung der Lichtmuster mit dem Zufallsgenerator ist uns ohne weitere Schwierigkeiten geglückt. Wo wir zu beginn weg Probleme hatten war der Spielerwechsel, da es immer angenommen hat es existiere nur ein Spieler. So haben wir mit der Bool Funktion Zustände definieren können, sodass der MicroBit wusste wann Spieler 1 oder Spieler 2 an der Reihe war. 

Bei der Punkteverteilung konnten wir beide Knöpfe nutzen. Den Timer für einen automatischen Wechsel ohne Eingabe haben wir weggelassen. Der Spielerwechsel findet somit erst beim Betätigen eines Knopfes statt. Dafür läuft ein Countdown von 5 Sekunden nach der Tasteneingabe, sodass der nächste Spieler Zeit hat eine Vermutung für das nächste Muster anstellen zu können. 

Aufgefallen ist uns auch, dass Spieler 2 benachteiligt ist, weil er nicht nachziehen konnte wenn Spieler 1 bereits 5 Punkte hatte. Wir wollten das Spieler 2 seinen Zug noch ausführen kann, um ein Unentschieden zu ermöglichen. So haben wir einen dritten Zustand (/Winner) hinzugefügt, welcher nach jeder Tasteingabe hinterfragt, ob jemand schon 5 Punkte hat. 

Zuletzt wollten wir einen Buzzer implementieren, welcher ertönt sobald ein Sieger oder Unentschieden feststeht. Hierbei versuchten wir über den DigitalValue 0 & 1 den Buzzer ein- beziehungsweise auszuschalten. Was aber nicht funktionierte, so haben wir es über die AnalogValue mit 512/0 versucht. Hier ertönte auch der Buzzer und wir legten fest, dass dieser nach 1 Sekunde aus gehen soll.

Muss: Abgesehen von dem Hintergrund-Timer, welcher nicht viel Sinn machte, sind alle Muss-Punkte eingehalten worden.

Soll: 
* Ein Knopf für Punktevergabe und 1  Knopf für Spielzugwechsel ohne Punktevergabe. 
*  Countdown zum raten. (Neu 5s anstatt 10s)
* Muster wird zufallsgeneriert angezeigt
* Punktemaximum wurde festgelegt
* Beenden des Spiels bei Erreichen der Punktzahl
* Sieger anzeigen lassen
* Melodie(Buzzer) Ton bei Siegeranzeige


Uns kamen beim probieren immer mehr Ideen auf, welche wir gut genutzt haben um die entstandenen Ninjas zu bekämpfen. 👍 
