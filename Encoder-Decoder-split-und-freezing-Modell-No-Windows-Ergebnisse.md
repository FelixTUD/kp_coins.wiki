### Parameter
- Learning Rate: 0.002
- dB Threshold: 2
- Encoder Decoder hidden dim: 100
- Predictor Dense Layer dim: 100
- Shrink: 16
- Epochen: 200
- Batch size: 96
- Validation split: 0.2
- Split
- Freeze
- Seed: 2519762617 (bester Run)

**Befehl zum Erstellen der Statistik:**
```
python3 new_torch_coin.py -p <path_to_data> -m metrics --val_split 0.2 --save metrics_best_runs/enc_dec_split_freezed -a enc_dec --top_db 2 -s 16 --no_state_dict --autoencoder_weights metrics_best_runs/enc_dec_split_freezed/0171.autoencoder.model --predictor_weights metrics_best_runs/enc_dec_split_freezed/0171.predictor.model --freeze --seed 2519762617
```

### Overview von 3 Runs:
![](https://github.com/FelixTUD/kp_coins/blob/master/wiki_images/enc_dec_split_freezed_training_overview.png)

### Bester Run:
[Link](https://github.com/FelixTUD/kp_coins/tree/master/metrics_best_runs/enc_dec_split_freezed) zu den Ergebnissen.
- Bei Epoche 171:
    - training accuracy: 57.94%
    - validation accuracy: 54.53%
![](https://github.com/FelixTUD/kp_coins/blob/master/metrics_best_runs/enc_dec_split_freezed/tsne.png)
![](https://github.com/FelixTUD/kp_coins/blob/master/metrics_best_runs/enc_dec_split_freezed/confusion.png)

#### TSNE Perplexity Vergleich:
Perplexity=10
![](https://github.com/FelixTUD/kp_coins/blob/master/metrics_best_runs/enc_dec_split_freezed/tsne_10.png)
Perplexity=20
![](https://github.com/FelixTUD/kp_coins/blob/master/metrics_best_runs/enc_dec_split_freezed/tsne_20.png)
Perplexity=30
![](https://github.com/FelixTUD/kp_coins/blob/master/metrics_best_runs/enc_dec_split_freezed/tsne_30.png)
Perplexity=40
![](https://github.com/FelixTUD/kp_coins/blob/master/metrics_best_runs/enc_dec_split_freezed/tsne_40.png)
Perplexity=50
![](https://github.com/FelixTUD/kp_coins/blob/master/metrics_best_runs/enc_dec_split_freezed/tsne_50.png)
Perplexity=60
![](https://github.com/FelixTUD/kp_coins/blob/master/metrics_best_runs/enc_dec_split_freezed/tsne_60.png)
Perplexity=70
![](https://github.com/FelixTUD/kp_coins/blob/master/metrics_best_runs/enc_dec_split_freezed/tsne_70.png)
Perplexity=80
![](https://github.com/FelixTUD/kp_coins/blob/master/metrics_best_runs/enc_dec_split_freezed/tsne_80.png)
Perplexity=90
![](https://github.com/FelixTUD/kp_coins/blob/master/metrics_best_runs/enc_dec_split_freezed/tsne_90.png)
Perplexity=100
![](https://github.com/FelixTUD/kp_coins/blob/master/metrics_best_runs/enc_dec_split_freezed/tsne_100.png)
Perplexity=110
![](https://github.com/FelixTUD/kp_coins/blob/master/metrics_best_runs/enc_dec_split_freezed/tsne_110.png)
Perplexity=120
![](https://github.com/FelixTUD/kp_coins/blob/master/metrics_best_runs/enc_dec_split_freezed/tsne_120.png)
Perplexity=130
![](https://github.com/FelixTUD/kp_coins/blob/master/metrics_best_runs/enc_dec_split_freezed/tsne_130.png)