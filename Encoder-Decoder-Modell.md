# Überblick
- Netzwerk besteht aus zwei Pfaden:
    - Encoder - Decoder
    - Encoder - Predictor

![](https://github.com/FelixTUD/kp_coins/blob/master/wiki_images/nn_overview.png)

## Schritt 1: Rekonstruktion der Zeitserie
- Encoder kodiert Zeitserie in Context Vektor
- Decoder nimmt Context Vektor und rekonstruiert die Zeitserie mit Hilfe von Teacher Forcing 
![](https://github.com/FelixTUD/kp_coins/blob/master/wiki_images/nn_overview_step_1.png)

## Schritt 2: Vorhersage der Klasse
- Encoder kodiert Zeitserie in Context Vektor
- Class predictor nimmt Context Vektor und kategorisiert Zeitserie
![](https://github.com/FelixTUD/kp_coins/blob/master/wiki_images/nn_overview_step_2.png)

## Netzwerk Details:

#### LSTM Encoder Decoder:
- Hidden size: -hs (--hidden_size) Für alle Runs 100
- Nach decoder --> Time distributed fully connected layer von (Dim. Reduktion von -hs zu 1)
    - Aktivierungsfunktion: Tanh
- Loss: MSE

#### Predictor:
- Predictor hat 3 "Blöcke" mit jeweils:
    - Dense mit Anzahl Neuronen = -fc_hd (--fc_hidden_dim) (In allen Runs 100) (Aktivierungsfunktion: ReLU)
    - Danach Batch Norm
- Beim letzten Block anstatt von ReLU Sigmoid (wart ein Versuch eventuelle numerische Instabilitäten vorzubeugen aufgrund des Problems, dass Runs irgendwann immer "abstürzten")
- Loss: Cross Entropy