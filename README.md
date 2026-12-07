# Cassava Leaf Disease Classification – Milestone 1

Semestrálny projekt z predmetu Machine Learning (460-4162/01), FEI VŠB-TUO, ZS 2026/27.
Dataset: [Cassava Leaf Disease Classification](https://www.kaggle.com/competitions/cassava-leaf-disease-classification).

`M1_data_pipeline_baseline.ipynb` obsahuje Milestone 1 v čistom PyTorch:

- vlastný `Dataset` a `DataLoader`
- baseline `nn.Module` napísaný od nuly
- ručne napísaný tréningový cyklus
- overfit test na 16 vzorkách

## Spustenie

Na stránke súťaže treba mať v záložke **Rules** prijaté pravidlá. Dáta načíta notebook sám cez `kagglehub`.

- **Kaggle:** *File → Import Notebook*, *Settings → Accelerator → GPU T4 x2*, *Run All*.
- **Colab:** runtime s GPU. V *Secrets* pridaj `KAGGLE_USERNAME` a `KAGGLE_KEY` (z `kaggle.json`, ktorý vytvoríš na kaggle.com v *Settings → API*). Potom *Run all*.
- **Lokálne:**

  ```bash
  python3 -m venv venv && source venv/bin/activate
  pip install -r requirements.txt
  # kaggle.json z kaggle.com → Settings → API uložiť do ~/.kaggle/kaggle.json
  jupyter lab M1_data_pipeline_baseline.ipynb
  ```
