# January Sales Chart Recipe

## 1. Exact prompt

Write a short Python script that reads northstar_sales_2026-01.csv and rebuilds the sales charts (monthly revenue, ROAS by channel, and return rate by warehouse).

Run the script now on the January CSV and show me the exact output (or exact error).

Also format everything I need for a file called recipe.md:
1. This exact prompt.
2. The Python script.
3. The actual output (or exact error).
4. A note clearly stating: "January has no reviews: this recipe does not generate review results."

## 2. Python script

```python
from pathlib import Path
import pandas as pd
import matplotlib.pyplot as plt

source = Path('northstar_sales_2026-01.csv')
if not source.is_file():
    raise FileNotFoundError(f'Input CSV not found: {source.name}')

df = pd.read_csv(source)
required = {'order_date', 'channel', 'warehouse', 'orders', 'revenue', 'ad_spend', 'returns'}
missing = sorted(required - set(df.columns))
if missing:
    raise ValueError(f'Missing required columns: {missing}')
df['order_date'] = pd.to_datetime(df['order_date'], errors='raise')
for col in ['orders', 'revenue', 'ad_spend', 'returns']:
    df[col] = pd.to_numeric(df[col], errors='raise')
df['month'] = df['order_date'].dt.to_period('M').astype(str)

revenue = df.groupby('month')['revenue'].sum()
ax = revenue.plot.bar(title='Monthly total revenue', ylabel='Revenue', rot=0)
ax.figure.tight_layout(); ax.figure.savefig('monthly_revenue.png', dpi=180); plt.close(ax.figure)

channel = df.groupby(['month', 'channel'])[['revenue', 'ad_spend']].sum()
channel['ROAS'] = channel['revenue'].div(channel['ad_spend'].replace(0, float('nan')))
ax = channel['ROAS'].unstack('channel').plot(marker='o', title='Monthly ROAS by channel', ylabel='ROAS (x)')
ax.figure.tight_layout(); ax.figure.savefig('roas_by_channel.png', dpi=180); plt.close(ax.figure)

warehouse = df.groupby('warehouse')[['returns', 'orders']].sum()
warehouse['return_rate'] = warehouse['returns'].div(warehouse['orders'].replace(0, float('nan')))
ax = (warehouse['return_rate'] * 100).plot.bar(title='Return rate by warehouse', ylabel='Returns / orders (%)', rot=0)
ax.figure.tight_layout(); ax.figure.savefig('warehouse_returns.png', dpi=180); plt.close(ax.figure)
print(f'Processed {len(df)} sales rows.')
print('Created: monthly_revenue.png, roas_by_channel.png, warehouse_returns.png')
```

## 3. Actual execution output

Command: `python rebuild_sales_charts.py` (run in a directory containing the January CSV)

```text
Processed 100 sales rows.
Created: monthly_revenue.png, roas_by_channel.png, warehouse_returns.png
```

Exit code: `0`. All three charts were generated successfully. The downloadable copies are named `january_monthly_revenue.png`, `january_roas_by_channel.png`, and `january_warehouse_returns.png` to preserve the previous 2025 charts.

## 4. Reviews limitation

January has no reviews: this recipe does not generate review results.
