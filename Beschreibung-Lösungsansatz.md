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
Buzzer hinzufügen (digital/analog)
Spieler 2 kann nachziehen für Unentschieden
Wechsel von Spieler 2 auf Spieler 1, auch wegen der Punkteverteilung. (Bool Funktion)
