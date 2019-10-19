### Parameter
- Learning Rate: 0.002
- dB Threshold: 2
- Window size: 1024
- Window gap: 1024
- Predictor Dense Layer dim: 100
- Shrink: 1
- Epochen: 200
- Batch size: 96
- Validation split: 0.2
- Freeze
- Seed: 596592325 (bester Run)

- Latent Space Größe: 256

**Befehl zum Erstellen der Statistik:**
```
python3 new_torch_coin.py -p <path_to_data> -m metrics --val_split 0.2 --save metrics_best_runs/cnn_enc_dec_freezed -a cnn_enc_dec --top_db 2 -s 1 --no_state_dict -fc_hd 100 --autoencoder_weights metrics_best_runs/cnn_enc_dec_freezed/0069.autoencoder.model --predictor_weights metrics_best_runs/cnn_enc_dec_freezed/0069.predictor.model --freeze --seed 596592325
```

### Overview von 3 Runs:
![](https://github.com/FelixTUD/kp_coins/blob/master/wiki_images/cnn_enc_dec_freezed_training_overview.png)

### Bester Run:
[Link](https://github.com/FelixTUD/kp_coins/tree/master/metrics_best_runs/cnn_enc_dec_freezed) zu den Ergebnissen.
- Bei Epoche 69:
    - training accuracy: 90,22%
    - validation accuracy: 89,04%
![](https://github.com/FelixTUD/kp_coins/blob/master/metrics_best_runs/cnn_enc_dec_freezed/tsne.png)
#### Confusion matrix klassisch
![](https://github.com/FelixTUD/kp_coins/blob/master/metrics_best_runs/cnn_enc_dec_freezed/confusion_classic.png)
#### Confusion matrix window majority vote
![](https://github.com/FelixTUD/kp_coins/blob/master/metrics_best_runs/cnn_enc_dec_freezed/confusion_window_majority.png)

### Rekonstruktionen:
#### Gut:
![](https://github.com/FelixTUD/kp_coins/blob/master/metrics_best_runs/cnn_enc_dec_freezed/reconstruction_good.png)
### Schlecht(er):
![](https://github.com/FelixTUD/kp_coins/blob/master/metrics_best_runs/cnn_enc_dec_freezed/reconstruction_bad.png)

### PCA
![](https://github.com/FelixTUD/kp_coins/blob/master/metrics_best_runs/cnn_enc_dec_freezed/pca.png)

#### TSNE Perplexity Vergleich:
Perplexity=10
![](https://github.com/FelixTUD/kp_coins/blob/master/metrics_best_runs/cnn_enc_dec_freezed/tsne_10.png)
Perplexity=20
![](https://github.com/FelixTUD/kp_coins/blob/master/metrics_best_runs/cnn_enc_dec_freezed/tsne_20.png)
Perplexity=30
![](https://github.com/FelixTUD/kp_coins/blob/master/metrics_best_runs/cnn_enc_dec_freezed/tsne_30.png)
Perplexity=40
![](https://github.com/FelixTUD/kp_coins/blob/master/metrics_best_runs/cnn_enc_dec_freezed/tsne_40.png)
Perplexity=50
![](https://github.com/FelixTUD/kp_coins/blob/master/metrics_best_runs/cnn_enc_dec_freezed/tsne_50.png)
Perplexity=60
![](https://github.com/FelixTUD/kp_coins/blob/master/metrics_best_runs/cnn_enc_dec_freezed/tsne_60.png)
Perplexity=70
![](https://github.com/FelixTUD/kp_coins/blob/master/metrics_best_runs/cnn_enc_dec_freezed/tsne_70.png)
Perplexity=80
![](https://github.com/FelixTUD/kp_coins/blob/master/metrics_best_runs/cnn_enc_dec_freezed/tsne_80.png)
Perplexity=90
![](https://github.com/FelixTUD/kp_coins/blob/master/metrics_best_runs/cnn_enc_dec_freezed/tsne_90.png)
Perplexity=100
![](https://github.com/FelixTUD/kp_coins/blob/master/metrics_best_runs/cnn_enc_dec_freezed/tsne_100.png)
Perplexity=110
![](https://github.com/FelixTUD/kp_coins/blob/master/metrics_best_runs/cnn_enc_dec_freezed/tsne_110.png)
Perplexity=120
![](https://github.com/FelixTUD/kp_coins/blob/master/metrics_best_runs/cnn_enc_dec_freezed/tsne_120.png)
Perplexity=130
![](https://github.com/FelixTUD/kp_coins/blob/master/metrics_best_runs/cnn_enc_dec_freezed/tsne_130.png)