## Struktur:
- 4 Convolutional Layer:
    - alle mit 64 Filtern, kernel size 3
- danach average pooling:
    - kernel size 64, padding 32
- Flatten
- mit Hilfe von einem Dense Layer mapping auf Anzahl Coin Klassen
- danach Batch Norm 
- danach sigmoid
- Loss: Cross Entropy