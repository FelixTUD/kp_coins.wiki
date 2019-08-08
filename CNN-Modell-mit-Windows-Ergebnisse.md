### Parameter
- Learning Rate: 0.001
- Window size: 1024
- Window gap: 1024
- dB Threshold: 2
- Shrink: 1
- Epochen: 200
- Batch size: 96
- Validation split: 0.2
- Seed: 1509765320 (bester Run)

**Befehl zum Erstellen der Statistik:**
```
python3 new_torch_coin.py -p <path_to_data> -m metrics --val_split 0.2 --save metrics_best_runs/cnn -a cnn --top_db 2 -s 1 --no_state_dict -w metrics_best_runs/cnn/0183.model --seed 1509765320 
```
### Overview von 3 Runs:
![](https://github.com/FelixTUD/kp_coins/blob/master/wiki_images/enc_dec_windowed_training_overview.png)

### Bester Run (rot):
[Link](https://github.com/FelixTUD/kp_coins/tree/master/metrics_best_runs/cnn) zu den Ergebnissen.
- Bei Epoche 183:
    - training accuracy: 99.82%
    - validation accuracy: 99.95%
#### Confusion matrix klassisch
![](https://github.com/FelixTUD/kp_coins/blob/master/metrics_best_runs/cnn/confusion_classic.png)
#### Confusion matrix window majority vote
![](https://github.com/FelixTUD/kp_coins/blob/master/metrics_best_runs/cnn/confusion_window_majority.png)