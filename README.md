# Cassava Leaf Disease Classification

Semestrálny projekt z predmetu Machine Learning (460-4162/01), FEI VŠB-TUO, ZS 2026/27.
Dataset: [Cassava Leaf Disease Classification](https://www.kaggle.com/competitions/cassava-leaf-disease-classification) – 21 397 fotiek listov manioku, 5 tried.

`machine-learning.ipynb` obsahuje oba milníky v čistom PyTorch. Je to verzia uložená z Kaggle, aj s výstupmi behu.

- **Milestone 1** (sekcie 1–6): vlastný `Dataset` a `DataLoader`, baseline CNN od nuly, ručne napísaný tréningový a validačný cyklus, overfit test na 16 vzorkách.
- **Milestone 2** (sekcie 7–13): predtrénovaný ResNet50 so zamrazenou kostrou, postupným odmrazovaním a rôznym LR pre vrstvy, `AdamW` + `OneCycleLR`, CutMix/MixUp, label smoothing, vážená cross-entropy, porovnanie experimentov E0–E5, vyhodnotenie na teste a analýza chýb.

Pôvodná verzia Milestone 1 je v tagu `m1`.

## Výsledky

Dáta sú stratifikovane rozdelené na train/val/test (70/15/15). Model sa vyberá podľa val macro-F1, test sa použije raz na konci. Logy (CSV) a grafy všetkých experimentov sú v `runs/`.

| Experiment | val macro-F1 | val acc |
|---|---|---|
| E0 vždy najčastejšia trieda (CMD) | 0,152 | 0,615 |
| E1 baseline CNN od nuly | 0,582 | 0,762 |
| E2 ResNet50, trénuje sa len hlava | 0,475 | 0,717 |
| E3 + odmrazené `layer4`, `layer3` | 0,732 | 0,850 |
| **E4 + CutMix/MixUp, label smoothing** | **0,738** | **0,851** |
| E5 + vážená cross-entropy | 0,692 | 0,792 |

Najlepší model E4 na teste: **accuracy 0,851, macro-F1 0,734**.

## Spustenie

Na stránke súťaže treba mať v záložke **Rules** prijaté pravidlá. Dáta načíta notebook sám cez `kagglehub`. Beh všetkých experimentov trvá na Kaggle T4 približne hodinu.

- **Kaggle:** *File → Import Notebook*, *Settings → Accelerator → GPU T4*, *Settings → Internet → On* (stiahnutie váh ResNet50), *Run All*.
- **Colab:** runtime s GPU. V *Secrets* pridaj `KAGGLE_USERNAME` a `KAGGLE_KEY` (z `kaggle.json`, ktorý vytvoríš na kaggle.com v *Settings → API*). Potom *Run all*.
- **Lokálne:**

  ```bash
  python3 -m venv venv && source venv/bin/activate
  pip install -r requirements.txt
  # kaggle.json z kaggle.com → Settings → API uložiť do ~/.kaggle/kaggle.json
  jupyter lab machine-learning.ipynb
  ```
