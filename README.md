# День 5 · Учимся помнить. Выполнено: Липская Е.Ю., Абдуллаев Р.И.

Временные ряды · RNN против LSTM · подбор гиперпараметров · поиск аномалий.

## Как запускать

```powershell
python -m venv .venv
.\.venv\Scripts\Activate.ps1
python -m pip install --upgrade pip
python -m pip install torch numpy pandas matplotlib scikit-learn
```

Открой `day5_practice.ipynb` в VS Code / Jupyter и запусти ячейки сверху вниз.

## Что внутри
- Подготовка и очистка временного ряда
- Временной split (train / validation / test) без утечки
- Окна фиксированной длины
- Сравнение RNN и LSTM с early stopping
- Метрики в исходных единицах + baseline
- Классификатор аномальных окон (precision / recall / F1)

