# CISC7204 / CISC3015 — Assignment 02
## Module 05 — Final Project — Part 02: Automobile Statistics Dashboard

The completed version of `DV0101EN-Final_Assign_Part_2_Questions.py`. All the `....`
placeholders are filled in, the two callbacks work, and both reports render four
charts each.

| File | What it is |
| :--- | :--- |
| `final_assign_part2_solution.py` | The finished script — run it with `python final_assign_part2_solution.py`. |
| `images/dashboard_recession.png` | Screenshot: *Recession Period Statistics* (year dropdown disabled). |
| `images/dashboard_yearly.png` | Screenshot: *Yearly Statistics*, year 2010. |
| `data/automobile-sales.csv` | Local copy of the dataset (optional; the script reads the IBM URL). |

## What was filled in

| Task | Answer |
| :--- | :--- |
| 2.1 Title | `html.H1("Automobile Sales Statistics Dashboard", style={...font-size 24...})` |
| 2.2 Dropdowns | `id='dropdown-statistics'` (options `Yearly Statistics` / `Recession Period Statistics`), `id='select-year'` |
| 2.3 Output division | `html.Div(id='output-container', className='chart-grid', style={'display': 'flex'})` |
| 2.4 Callback 1 | `Output('select-year', 'disabled')` ← `Input('dropdown-statistics', 'value')`; enabled only for *Yearly Statistics* |
| 2.4 Callback 2 | `Output('output-container', 'children')` ← year + statistics |
| 2.5 Recession | line (avg sales by year), bar (avg sales by vehicle type), pie (advertising share), bar (unemployment rate × vehicle type) |
| 2.6 Yearly | line (yearly sales, whole period), line (monthly total, calendar order), bar (avg sales by type in the chosen year), pie (advertising expenditure in that year) |

## How to run

```bash
python final_assign_part2_solution.py
```

Open <http://127.0.0.1:8050/>. If the port is busy, change the last line to
`app.run(port=8055)`.

## Notes

* `Month` in the CSV is text (`Jan`, `Feb`, …), so it is cast to an ordered
  `Categorical` before plotting — otherwise pandas sorts it alphabetically and the
  monthly line chart zig-zags.
* The year dropdown is disabled until *Yearly Statistics* is selected, which is exactly
  what the first callback returns (`False` = enabled, `True` = disabled).
* The dataset is 2 112 rows × 15 columns (1980–2023, five vehicle types, Recession flag).
