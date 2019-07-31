### Nutzung der Funktion [rosa.effects.trim](https://librosa.github.io/librosa/generated/librosa.effects.trim.html):
- Wegschneiden der Stille am Anfang und Ende jedes Audiofiles
- parametrisiert durch --top_db 
    - Verwendeter Wert bei allen runs: 2dB

Hier sind alle preprocessing Schritte aufgeführt:

### Downsampling der Zeitreihe:
- parametrisiert durch -s (--shrink) (s >= 1, Ganzzahl)
- dadurch wird nur jeder s-te Wert verwendet

### Normalisierung der Daten:
- Normalisierung aller Samples einzeln auf die Range [-1, 1]

### Zerschneiden in Windows:
- nur für wenn mit Parameter --use_windows gefordert oder implizit durch Nutzung der CNN Architektur
- parametrisiert durch -ws (--window_size):
    - Die Größe eines Windows
- parametrisiert durch -wg (--window_gap):
    - Der Abstand zwischen zwei aufeinander folgenden Windows
- Wenn ws = wg --> Windows überlappen sich nicht
- Für die Aufteilung von Training / Validation Set werden hierbei **alle** Windows einer Zeitreihe zu entweder Training oder Validation Set hinzugefügt
    - Vermeidung von Training Bias im Validation Set

### Reihenfolge der preprocessing Schritte:
1. Trimmen
2. Schrinken
3. Normalisieren 
4. Aufteilen in Windows (Optional)