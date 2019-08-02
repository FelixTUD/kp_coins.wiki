### Parameter
- Learning Rate: 0.002
- Window size: 1024
- Window gap: 1024
- dB Threshold: 2
- Shrink: 16
- Epochen: 200
- Batch size: 96
- Validation split: 0.2
- Seed: 3873906479 (bester Run)

**Befehl zum Erstellen der Statistik:**
```
python3 new_torch_coin.py -p <path_to_data> -m metrics --val_split 0.2 --save metrics_best_runs/cnn -a cnn --top_db 2 -s 16 --no_state_dict -w metrics_best_runs/cnn/0189.model --seed 3873906479
```
### Overview von 3 Runs:
![](https://github.com/FelixTUD/kp_coins/blob/master/wiki_images/cnn_training_overview.png)

### Bester Run (rot):
[Link](https://github.com/FelixTUD/kp_coins/tree/master/metrics_best_runs/cnn) zu den Ergebnissen.
- Bei Epoche 189:
    - training accuracy: 85.71%
    - validation accuracy: 90.02%
![](https://github.com/FelixTUD/kp_coins/blob/master/metrics_best_runs/cnn/confusion.png)