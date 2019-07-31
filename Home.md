## Generelles

- [Preprocessing](https://github.com/FelixTUD/kp_coins/wiki/Preprocessing)


## Beschreibung der Netzwerkarchitekturen:
- [Encoder Decoder Modell](www.google.de)
- [Simples RNN Modell](www.google.de)
- [CNN Modell](www.google.de)

## Ergebnisse der Netzwerkarchitekturen:

### **Ohne** Aufteilung der Eingabe in windows

#### Input:
- die **gesamte** Zeitsequenz nach dem Preprocessing

#### Erwartete Ausgabe:
- Rekonstruktion der Zeitsequenz (nur bei Encoder Decoder Modell)
- Klassifizierung der Zeitsequenz 

#### Ergebnisse der Modelle:
- [Encoder Decoder Modell](www.google.de)
- [Simples RNN Modell](www.google.de)

### **Mit** Aufteilung der Eingabe in windows

#### Input:
- Zeitsequenzstücke der Länge -ws (--window_size)

#### Erwartete Ausgabe:
- Rekonstruktion der Zeitsequenz (nur bei Encoder Decoder Modell)
- Klassifizierung der Zeitsequenz 

#### Ergebnisse der Modelle:
- [Encoder Decoder Modell](www.google.de)
- [Simples RNN Modell](www.google.de)
- [CNN Modell](www.google.de)

