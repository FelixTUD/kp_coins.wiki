### Parameter
- Learning Rate: 0.002
- dB Threshold: 2
- Encoder hidden dim: 100
- Predictor Dense Layer dim: 100
- Shrink: 1
- Epochen: 200
- Batch size: 96
- Window size: 1024
- Window gap: 1024
- Validation split: 0.2
- Seed: 1911073476 (bester Run)

**Befehl zum Erstellen der Statistik:**

```
python3 new_torch_coin.py -p <path_to_data> -m metrics --val_split 0.2 --save metrics_best_runs/simple_rnn_windowed -a simple_rnn --use_windows --top_db 2 -s 1 --no_state_dict -w metrics_best_runs/simple_rnn_windowed/0177.model -ws 1024 -wg 1024 --seed 1911073476 
```

### Overview von 3 Runs:
![](https://github.com/FelixTUD/kp_coins/blob/master/wiki_images/simple_rnn_windowed_training_overview.png)

### Bester Run:
[Link](https://github.com/FelixTUD/kp_coins/tree/master/metrics_best_runs/simple_rnn_windowed) zu den Ergebnissen.
- Bei Epoche 177:
    - training accuracy: 79.94%
    - validation accuracy: 77.83%

#### Confusion matrix klassisch

![](https://github.com/FelixTUD/kp_coins/blob/master/metrics_best_runs/simple_rnn_windowed/confusion_classic.png)

#### Confusion matrix window majority

![](https://github.com/FelixTUD/kp_coins/blob/master/metrics_best_runs/simple_rnn_windowed/confusion_window_majority.png)

#### TSNE Perplexity Vergleich:
Perplexity=10
![](https://github.com/FelixTUD/kp_coins/blob/master/metrics_best_runs/simple_rnn_windowed/tsne_10.png)
Perplexity=20
![](https://github.com/FelixTUD/kp_coins/blob/master/metrics_best_runs/simple_rnn_windowed/tsne_20.png)
Perplexity=30
![](https://github.com/FelixTUD/kp_coins/blob/master/metrics_best_runs/simple_rnn_windowed/tsne_30.png)
Perplexity=40
![](https://github.com/FelixTUD/kp_coins/blob/master/metrics_best_runs/simple_rnn_windowed/tsne_40.png)
Perplexity=50
![](https://github.com/FelixTUD/kp_coins/blob/master/metrics_best_runs/simple_rnn_windowed/tsne_50.png)
Perplexity=60
![](https://github.com/FelixTUD/kp_coins/blob/master/metrics_best_runs/simple_rnn_windowed/tsne_60.png)
Perplexity=70
![](https://github.com/FelixTUD/kp_coins/blob/master/metrics_best_runs/simple_rnn_windowed/tsne_70.png)
Perplexity=80
![](https://github.com/FelixTUD/kp_coins/blob/master/metrics_best_runs/simple_rnn_windowed/tsne_80.png)
Perplexity=90
![](https://github.com/FelixTUD/kp_coins/blob/master/metrics_best_runs/simple_rnn_windowed/tsne_90.png)
Perplexity=100
![](https://github.com/FelixTUD/kp_coins/blob/master/metrics_best_runs/simple_rnn_windowed/tsne_100.png)
Perplexity=110
![](https://github.com/FelixTUD/kp_coins/blob/master/metrics_best_runs/simple_rnn_windowed/tsne_110.png)
Perplexity=120
![](https://github.com/FelixTUD/kp_coins/blob/master/metrics_best_runs/simple_rnn_windowed/tsne_120.png)
Perplexity=130
![](https://github.com/FelixTUD/kp_coins/blob/master/metrics_best_runs/simple_rnn_windowed/tsne_130.png)