# Portfolio risk in Python

[Fund reconciliation](https://github.com/OllieSunn/fund_reconciliation) is a good place to start. Run [workbook_demo.py](https://github.com/OllieSunn/fund_reconciliation/blob/main/workbook_demo.py) and open the workbook it creates. The total looks fine. Two funds are out by £1,000 each.

The part I wanted to get right was keeping the Excel cell references as the code worked through each fund. You can follow a holding from [the worksheet](https://github.com/OllieSunn/fund_reconciliation/blob/main/excel_reader.py) through [the ownership calculation](https://github.com/OllieSunn/fund_reconciliation/blob/main/look_through.py) to [the tests](https://github.com/OllieSunn/fund_reconciliation/blob/main/test_workbook.py).

## Two more examples

- [Equity hedging](https://github.com/OllieSunn/portfolio_risk_lab) · I changed one month’s return to check that it affected P&L without changing the hedge set before that month. [See the test](https://github.com/OllieSunn/portfolio_risk_lab/blob/main/hedge/test_run.py).
- [Volatility targeting](https://github.com/OllieSunn/spy_volatility_targeting) · A 20% fall goes into the [test series](https://github.com/OllieSunn/spy_volatility_targeting/blob/main/test_run.py). The [position](https://github.com/OllieSunn/spy_volatility_targeting/blob/main/strategy.py) can only change once the signal is available.

![January 1996 return contributions](hedge.png)

The projects use historical sample prices or fictional data. The public examples were prepared with AI assistance.
