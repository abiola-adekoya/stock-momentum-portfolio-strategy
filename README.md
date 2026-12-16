**Analyzing Momentum Effects - Stock Momentum & Portfolio Strategy Analysis**

Empirical test of U.S. equity momentum for FINA 6278 – Financial Theory and Research at The George Washington University (April 16, 2026). Python coding, data cleaning, portfolio construction, and empirical analysis were completed independently by Abiola Adekoya as part of a group presentation with Yolanda Bailey, Dhasia Allen, Ismail Aly, Sachi Aryal, and Aibek Sazanov.

**Data & Method**

• Source: WRDS monthly U.S. stock data, January 2000 - December 2024 (274 common stocks).

• Setup: Ranked stocks monthly over 3, 6, 9, and 12 month lookback windows into 10 equal deciles (P1 losers to P10 winners) via calculate_momentum_portfolios() and compounded forward returns over 1, 2, and 3month holding periods.

**Key Results (P10 - P1 Spread)**

• 1 month hold stayed positive across every lookback, peaking at 3 month formation / 1 month hold (+0.052344) and tapering to +0.000278 at 12 months.

• 2 and 3 month holds turned negative across all lookbacks, reaching -0.236821 at 12 month formation / 3 month hold.

**Tools & Notebook**

• Python (pandas, numpy, matplotlib, seaborn)

• FINA_6278_PROJECT_Stock_Momentum_&_Portfolio_Strategy_Analysis_2026.ipynb
