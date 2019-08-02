### Parameter
- Learning Rate: 0.002
- dB Threshold: 2
- Encoder Decoder hidden dim: 100
- Predictor Dense Layer dim: 100
- Shrink: 16
- Epochen: 200
- Batch size: 96
- Validation split: 0.2
- Seed: 3873906479 (bester Run)

### Overview von 3 Runs:
![](https://github.com/FelixTUD/kp_coins/blob/master/wiki_images/enc_dec_training_overview.png)

### Bester Run (grau):
[Link](https://github.com/FelixTUD/kp_coins/tree/master/metrics_best_runs/enc_dec) zu den Ergebissen.
- Bei Epoche 116:
    - training accuracy: 98.9%
    - validation accuracy: 84.63%
![](https://github.com/FelixTUD/kp_coins/blob/master/metrics_best_runs/enc_dec/tsne.png)
![](https://github.com/FelixTUD/kp_coins/blob/master/metrics_best_runs/enc_dec/confusion.png)

#### TSNE Perplexity Vergleich:
Perplexity=10
![](https://github.com/FelixTUD/kp_coins/blob/master/metrics_best_runs/enc_dec/tsne_10.png)
Perplexity=20
![](https://github.com/FelixTUD/kp_coins/blob/master/metrics_best_runs/enc_dec/tsne_20.png)
Perplexity=30
![](https://github.com/FelixTUD/kp_coins/blob/master/metrics_best_runs/enc_dec/tsne_30.png)
Perplexity=40
![](https://github.com/FelixTUD/kp_coins/blob/master/metrics_best_runs/enc_dec/tsne_40.png)
Perplexity=50
![](https://github.com/FelixTUD/kp_coins/blob/master/metrics_best_runs/enc_dec/tsne_50.png)
Perplexity=60
![](https://github.com/FelixTUD/kp_coins/blob/master/metrics_best_runs/enc_dec/tsne_60.png)
Perplexity=70
![](https://github.com/FelixTUD/kp_coins/blob/master/metrics_best_runs/enc_dec/tsne_70.png)
Perplexity=80
![](https://github.com/FelixTUD/kp_coins/blob/master/metrics_best_runs/enc_dec/tsne_80.png)
Perplexity=90
![](https://github.com/FelixTUD/kp_coins/blob/master/metrics_best_runs/enc_dec/tsne_90.png)
Perplexity=100
![](https://github.com/FelixTUD/kp_coins/blob/master/metrics_best_runs/enc_dec/tsne_100.png)
Perplexity=110
![](https://github.com/FelixTUD/kp_coins/blob/master/metrics_best_runs/enc_dec/tsne_110.png)
Perplexity=120
![](https://github.com/FelixTUD/kp_coins/blob/master/metrics_best_runs/enc_dec/tsne_120.png)
Perplexity=130
![](https://github.com/FelixTUD/kp_coins/blob/master/metrics_best_runs/enc_dec/tsne_130.png)