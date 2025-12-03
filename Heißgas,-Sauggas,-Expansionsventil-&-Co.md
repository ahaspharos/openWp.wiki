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

### Wissen HalbSchritte / Verdichter / Vertrimmung
222 HS bei 62 Hz. 
<img alt="image" src="https://github.com/user-attachments/assets/927dc388-6a0d-4c6c-98ed-8597738e83a5" />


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
