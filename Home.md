## Generelles

- [Preprocessing](https://github.com/FelixTUD/kp_coins/wiki/Preprocessing)


## Beschreibung der Netzwerkarchitekturen:
- [Encoder Decoder Modell](https://github.com/FelixTUD/kp_coins/wiki/Encoder-Decoder-Modell)
- [Simples RNN Modell](https://github.com/FelixTUD/kp_coins/wiki/Simples-RNN-Modell)
- [CNN Modell](https://github.com/FelixTUD/kp_coins/wiki/CNN-Modell)

## Ergebnisse der Netzwerkarchitekturen:

### Box Plot
- Jede Methode wurde 20 mal ausgeführt
![](https://github.com/FelixTUD/kp_coins/blob/master/wiki_images/box_plot.png)

- Enc Dec und Simple RNN sind Runs ohne die Verwendung von Windows (alle anderen Runs mit Windows)
- 1024/4096 sind Window Sizes
- s1/s4 ist der Shrink Faktor

#### Vocoder RNN

![](https://github.com/FelixTUD/kp_coins/blob/master/wiki_images/box_plot_vocoder.png)

#### Vocoder CNN

![](https://github.com/FelixTUD/kp_coins/blob/master/wiki_images/box_plot_vocoder_cnn.png)

### **Ohne** Aufteilung der Eingabe in windows

#### Input:
- die **gesamte** Zeitsequenz nach dem Preprocessing

#### Erwartete Ausgabe:
- Rekonstruktion der Zeitsequenz (nur bei Encoder Decoder Modell)
- Klassifizierung der Zeitsequenz 

#### Ergebnisse der Modelle:
- [Encoder Decoder Modell](https://github.com/FelixTUD/kp_coins/wiki/Encoder-Decoder-Modell-No-Windows-Ergebnisse)
- [Simples RNN Modell](https://github.com/FelixTUD/kp_coins/wiki/Simples-RNN-Modell-No-Windows-Ergebnisse)

***

### **Mit** Aufteilung der Eingabe in windows

#### Input:
- Zeitsequenzstücke der Länge -ws (--window_size)

#### Erwartete Ausgabe:
- Rekonstruktion der Zeitsequenz (nur bei Encoder Decoder Modell)
- Klassifizierung der Zeitsequenz 

#### Zusätzliche Validierungsmethode nach Window Majority:
- Alle Windows eines Coins werden nacheinander predicted
- Die Mehrheit der Votes wird dann mit der Ground-Truth verglichen

#### Ergebnisse der Modelle:
- [Encoder Decoder Modell](https://github.com/FelixTUD/kp_coins/wiki/Encoder-Decoder-Modell-Windowed-Ergebnisse)
- [Simples RNN Modell](https://github.com/FelixTUD/kp_coins/wiki/Simples-RNN-Modell-mit-Windows-Ergebnisse)
- [CNN Modell](https://github.com/FelixTUD/kp_coins/wiki/CNN-Modell-mit-Windows-Ergebnisse)
- [CNN Autoencoder Modell](https://github.com/FelixTUD/kp_coins/wiki/CNN-Autoencoder-mit-Windows-Ergebnisse)
