### Parameter
- Learning Rate: 0.002
- dB Threshold: 2
- Encoder hidden dim: 100
- Predictor Dense Layer dim: 100
- Shrink: 16
- Epochen: 200
- Batch size: 96
- Validation split: 0.2
- Seed: 3873906222 (bester Run)

**Befehl zum Erstellen der Statistik:**

```
python3 new_torch_coin.py -p coin_data/data.hdf5 -m metrics --val_split 0.2 --save metrics_best_runs/simple_rnn -a simple_rnn --top_db 2 -s 16 --no_state_dict -w metrics_best_runs/simple_rnn/0191.model --seed 387390622
```

### Overview von 3 Runs:
![](https://github.com/FelixTUD/kp_coins/blob/master/wiki_images/simple_rnn_training_overview.png)

### Bester Run (grün):
[Link](https://github.com/FelixTUD/kp_coins/tree/master/metrics_best_runs/simple_rnn) zu den Ergebissen.
- Bei Epoche 191:
    - training accuracy: 98.2%
    - validation accuracy: 84.1%
![](https://github.com/FelixTUD/kp_coins/blob/master/metrics_best_runs/simple_rnn/tsne.png)
![](https://github.com/FelixTUD/kp_coins/blob/master/metrics_best_runs/simple_rnn/confusion.png)

#### TSNE Perplexity Vergleich:
Perplexity=10
![](https://github.com/FelixTUD/kp_coins/blob/master/metrics_best_runs/simple_rnn/tsne_10.png)
Perplexity=20
![](https://github.com/FelixTUD/kp_coins/blob/master/metrics_best_runs/simple_rnn/tsne_20.png)
Perplexity=30
![](https://github.com/FelixTUD/kp_coins/blob/master/metrics_best_runs/simple_rnn/tsne_30.png)
Perplexity=40
![](https://github.com/FelixTUD/kp_coins/blob/master/metrics_best_runs/simple_rnn/tsne_40.png)
Perplexity=50
![](https://github.com/FelixTUD/kp_coins/blob/master/metrics_best_runs/simple_rnn/tsne_50.png)
Perplexity=60
![](https://github.com/FelixTUD/kp_coins/blob/master/metrics_best_runs/simple_rnn/tsne_60.png)
Perplexity=70
![](https://github.com/FelixTUD/kp_coins/blob/master/metrics_best_runs/simple_rnn/tsne_70.png)
Perplexity=80
![](https://github.com/FelixTUD/kp_coins/blob/master/metrics_best_runs/simple_rnn/tsne_80.png)
Perplexity=90
![](https://github.com/FelixTUD/kp_coins/blob/master/metrics_best_runs/simple_rnn/tsne_90.png)
Perplexity=100
![](https://github.com/FelixTUD/kp_coins/blob/master/metrics_best_runs/simple_rnn/tsne_100.png)
Perplexity=110
![](https://github.com/FelixTUD/kp_coins/blob/master/metrics_best_runs/simple_rnn/tsne_110.png)
Perplexity=120
![](https://github.com/FelixTUD/kp_coins/blob/master/metrics_best_runs/simple_rnn/tsne_120.png)
Perplexity=130
![](https://github.com/FelixTUD/kp_coins/blob/master/metrics_best_runs/simple_rnn/tsne_130.png)