# Portfolio risk in Python

I like starting with one awkward number and working backwards. Why is a fund £1,000 short? Why did a hedge lose money in a month when the stocks also fell?

### [Following a valuation through two funds](https://github.com/OllieSunn/fund_reconciliation)

The same £100,000 portfolio passes a check on the total and fails two checks underneath. In the Excel example, two 50% stakes mean that only a quarter of the underlying holding belongs to the investor.

[Read the Excel parser](https://github.com/OllieSunn/fund_reconciliation/blob/main/excel_reader.py) · [Follow the recursion](https://github.com/OllieSunn/fund_reconciliation/blob/main/look_through.py) · [Try the edge cases](https://github.com/OllieSunn/fund_reconciliation/blob/main/test_workbook.py)

### [A hedge that added to the loss](https://github.com/OllieSunn/portfolio_risk_lab)

The key detail is which returns were available when the position was set. I use the previous 60 months to estimate beta, then calculate the next month’s P&L.

[Rolling beta and P&L](https://github.com/OllieSunn/portfolio_risk_lab/blob/main/hedge/model.py) · [Test for look-ahead](https://github.com/OllieSunn/portfolio_risk_lab/blob/main/hedge/test_run.py) · [Monte Carlo example](https://github.com/OllieSunn/portfolio_risk_lab/blob/main/multi_asset/risk.py)

### [A 10% volatility target](https://github.com/OllieSunn/spy_volatility_targeting)

What happens between observing a shock and trading on it? The example separates the signal, the weight held and the cost of changing it.

[Position sizing](https://github.com/OllieSunn/spy_volatility_targeting/blob/main/strategy.py) · [Check the lag and costs](https://github.com/OllieSunn/spy_volatility_targeting/blob/main/test_run.py)

### One result from the monthly study

![January 1996 return contributions](hedge.png)

The projects use historical sample prices or fictional data. The public examples were prepared with AI assistance.
