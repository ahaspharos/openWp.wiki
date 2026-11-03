# IDO
Bezieht sich auf diese Hardware https://github.com/ahaspharos/openWp/wiki/Hardware

## Externer AT Sensor mit DigiPoti ansteuern

### Regelung
Der ESP hört auf ein MQTT Topic, über dessen Payload er einen Widerstand am Poti stellt.

Das funktioniert nicht, da es ein Delay von ca 2Minuten gibt:

~~Wenn eine Heizkurve benutzt wird, muss diese entsprechend dem Unterschied der am Poti gestellten Temperatur und der realen Außentemperatur geändert werden.
Die Kurve muss letztendlich nur seitlich verschoben werden.~~

~~Da der neue AT-Wert evtl. ein wenig Zeit benötigt um relevant zu werden wird kurz gewartet und erst nach setzen des Potis die Differenz zur Außentemperatur berechnet und die Kurve per Heishamon verschoben.~~


```c#

    //set at resistance
    try
    {
        await _mqttClientLimit.PublishAsync(new MqttApplicationMessageBuilder().WithTopic("panasonic_heat_pump/setAt")
                                  .WithPayload(newValue)
                                  .Build());

    }
    catch { }
    //wait some time to get updated outside temp from at sensor
    Task.Delay(12000).Wait();
    //outside temp
    var outsideTempreal = Convert.ToDecimal(_topics["panasonic_heat_pump/outside/temperature"]);
    //outside temmp heatpump
    var outsideTempHp = Convert.ToDecimal(_topics["panasonic_heat_pump/main/Outside_Temp"]);

    var shiftDelta = outsideTempHp - outsideTempreal;

    //shift curve by delta
    try
    {
        await _mqttClientLimit.PublishAsync(new MqttApplicationMessageBuilder().WithTopic("panasonic_heat_pump/commands/SetCurves")
                                  .WithPayload("{\r\n  \"zone1\": {\r\n    \"heat\": {\r\n           \"outside\": {\r\n        \"high\": " + (6 + shiftDelta) + ",\r\n        \"low\": " + (-3 + shiftDelta) + "\r\n      }\r\n    }    \r\n  }\r\n}")
                                  .Build());

    }
    catch { }

```

### Kennfeld Poti Schritt / AT

| Poti (Wiper/Schritt)  |  Außentemperatur |
| ---                   | ---              |
| 11                    |   20             |
| 12                    |   18             |
| 13                    |   16             |
| 14                    |   15             |
| 15                    |   13              |
| 16                    |   12             |
| 17                    |   10/11          |
| 18                    |   9              |
| 19                    |   8              |
| 20                    |   7              |
| 21                    |   6              |
| 22                    |   5              |
| 23                    |   4              |
| 24                    |   3              |
| 25                    |   2              |
| 29                    |   0              |
| 34                    |   -3             |
| 35                    |   -4             |
| 41                    |   -6             |
| 45                    |   -8             |
| 48                    |   -10            |
| 63                    |   -15            |
| 78                    |   -18            |


### Hardware
Falsch ist es den digiPoti an 3,3v anzuschließen, er muss an den 5v pin des ESP angeschlossen werden,
dadie Panasonic ihre NTC Fühler mit 5V beaufschlagt: siehe https://github.com/ahaspharos/openWp/wiki/Pana-Sensoren

<img alt="image" src="https://github.com/user-attachments/assets/9821c69f-4c41-4eae-af8d-709c32662860" />


# ODU

## Funktionen
* mit eigenen Anlegefühlern Verdampfer Eingang/Ausgang messen, und Temperaturabstürze registrieren
* Mit Relais und DigiPoti eine parallele Vertrimmung zum Heißgassensor schalten
* Ventilatorcontroller(Hurzi) ansteuern
* Außentemperatur, Luftfeuchtigkeit messen
* Taupunkt berechnen
* Sensorwerte per Mqtt versenden

## Heißgas Sensor Manipulation

### Regelung
#### Dipkiller
* 1hz Abtastung Verdampfer Eingang & Ausgang (Differenz = SGÜ(**S**aug**G**as**Ü**berhitzung))
* SGÜ >6k ? -> Dipkiller
* Dipkiller = DigiPoti parallel zu **H**eiß**G**as-Sensor per Relais dazuschalten und 6kohm stellen.
* SGÜ Überwachen, wenn <=6k Dipkiller beenden.

## EEV Treiber

```rust
const HALF_STEP: [[bool; 4]; 8] = [
    [true,  false, false, false], // 1000
    [true,  true,  false, false], // 1100
    [false, true,  false, false], // 0100
    [false, true,  true,  false], // 0110
    [false, false, true,  false], // 0010
    [false, false, true,  true ], // 0011
    [false, false, false, true ], // 0001
    [true,  false, false, true ], // 1001
];

struct Stepper {
    state: usize,
}

impl Stepper {
    fn set_outputs(&self, pattern: [bool; 4]) {
        // GPIOs setzen
        // A,B,C,D -> ULN IN1..IN4
    }

    fn step_open(&mut self) {
        self.state = (self.state + 1) % 8;
        self.set_outputs(HALF_STEP[self.state]);
    }

    fn step_close(&mut self) {
        self.state = (self.state + 7) % 8;
        self.set_outputs(HALF_STEP[self.state]);
    }

    fn open_steps(&mut self, count: usize) {
        for _ in 0..count {
            self.step_open();

            // Dennis hat ~25ms zwischen den Schritten gemessen
            std::thread::sleep(std::time::Duration::from_millis(25));
        }
    }
}

let mut eev = Stepper { state: current_state };

eev.open_steps(20);
```
