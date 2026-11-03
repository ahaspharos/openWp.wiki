## Chip Platine Außeneinheit RX66T
[Renesas RX66T](https://www.renesas.com/en/products/rx66t)

### EEV
```
- Dennis sagte, die spulen werden auf GND gezogen zum aktivieren, heißt wenn Signal unten, dann spule aktiv.
- 50 ms pro Unterteilung
- Signal ist in weit unter 5ms stabil
- Zeit von Spule zu Spule sind 25ms
```
<img width="1386" height="1352" alt="image" src="https://github.com/user-attachments/assets/40978493-37d4-4d6f-9b73-bc6ae0f362f9" />


## Daikin EEV Logik
Aus Daikin Service Manual:

<img alt="image" src="https://github.com/user-attachments/assets/b776a757-ff77-4d2e-b7e7-fe14e835f720" />
Fritz dazu: 

```
Ja genau. Das ist das, was ich neulich bei den komisch hohen SGÜ/HGÜ bei Verdichter 42Hz vermutet hatte:
einen sprunghaften Anstieg der ZielHGÜ von 7K auf 14K bei Hub>39K.
```


## Heißgas

### Sensormanipulation ODU
#### Dipkiller (Bazooka) 
6kohm, 90 Sekunden.
#### perma Trim
300kohm, dauerhaft.


### HGÜ - Heißgasüberhitzung


## Sauggas

### SGÜ - Sauggasüberhitzung

Fritz:

```

Als Abhilfe dagegen habe ich mir überlegt die max. Stellung von 30 Halbschritten wie folgt auszunutzen:
TwinBooster: 15kOhm Vertrimmung +30 HS, 90s warten, 6kOhm +30 HS, 90 s warten, Vertrimmung entfernen. Max. -30 Hs
Im Ergebnis sollten +30+30-30=+30 Halbschritte übrig bleiben, obwohl keine Vertrimmung mehr anliegt.

```

## Expansionsventil

### Wissen HalbSchritte / Verdichter / Vertrimmung
222 HS bei 62 Hz. 
<img alt="image" src="https://github.com/user-attachments/assets/927dc388-6a0d-4c6c-98ed-8597738e83a5" />

```

Messung vom 17.11. Twinbooster. 
Die Messung zeigt überraschenderweise,
dass von den 2*30HS nur -30HS wieder zurück genommen wurden. 
Das, obwohl die Widerstände nacheinander weggeschaltet wurden und nicht gleichzeitig (Twinbooster+).

Ich schiebe das auf falsche Darstellung wegen Netzwerkproblemen. 
Ich finde diese Variante eigentlich am besten, weil 

a) am Ende HG wieder den Wert vom Anfang hat,
b) man die gleiche Show nochmal abziehen kann mit am Ende wieder +30HS.

```

<img alt="image" src="https://github.com/user-attachments/assets/f5d567ae-1e5a-404c-adf3-0e4781d3a5eb" />

```

2 Twinboostermessungen gestern. 
Dass beim ersten Twinbooster+ keine 2*30 HS geöffnet wurden, 
liegt an dem hohen HG Temperaturniveau zum Zeitpunkt der Vertrimmung. 

Offensichtlich ist nur der D-Anteil des Reglers. Der P-Anteil des Reglers führt dazu, 
dass beim zweiten Twinbooster nur -11 HS weggenommen wurden als 6 kOhm -> 15 kOhm.

```

<img alt="image" src="https://github.com/user-attachments/assets/59113b0e-6797-418a-a3de-6ecd6a1c7774" />


Fritz
```
Normalerweise öffnet das Expansionsventil nach dem Abtauen um genau +30 Halbschritte. 
Das reicht, um etwa 10Hz mehr Verdichter als vor der Abtauung dipfrei zu bedienen.
Mit dem "Bagbaghack" öffnet das Expansionsventil nach dem Abtauen auf eine feste Postition (ca. 245),
so wie nach einem regulären Verdichterstart. 
Das können dann schon ca. +140 Halbschritte sein.

Für mich gibt es 2 Gründe die dagegen sprechen:

Wenn man nicht mit einer hohen Verdichterfrequenz nach dem Abtauen wieder anfährt,
gibt es keine Dips und der Kältekreis ist wieder sehr nahe am optimalen Arbeitspunkt. 
Mit dem Hack dauert es wieder Stunden bis dieser Punkt endlich erreicht ist. 
Etwas schlechtere Effizienz ist die Folge. 
Insofern regelt das Expansionsventil nicht wirklich schneller sondern nur mehr.
```
