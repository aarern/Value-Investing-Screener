# Value-Investing-Screener
A top-down funnel that filters U.S. based companies based on value investing fundamentals. 

## Purpose
This tool is for idea generation, not portfolio construction. Use it if you’re looking for a new company to research and want to start by filtering on corporate fundamentals. It calculates the price-to-value ratio using value investing principles.

<img width="796" height="345" alt="Filters" src="https://github.com/user-attachments/assets/22cac1f5-7a91-44c8-8705-d1e5ecf0799a" />
<img width="1138" height="299" alt="image" src="https://github.com/user-attachments/assets/d2423d76-f8f2-4ccf-93b6-8e5f79703bf1" />
<img width="2171" height="724" alt="Value output" src="https://github.com/user-attachments/assets/8e396486-ca8a-490a-be6c-541bbe8c3de9" />

## Methodology 
This model starts with all common shares and BDCs listed on the NYSE and NASDAQ and pulls fundamental financial information from Capital IQ. Examples of fundamentals are unlevered free cash flow yield (UFCF), return on invested capital (ROIC), and operating margin (EBIT margin). It also pulls other metrics like the cash conversion cycle (CCC), Altman Z-score, and equity research analyst ratings (buy, sell). This tool is customizable and lets users filter common shares using many fundamental indicators.

## Weighted Average Cost of Capital (WACC)
It then calculates the WACC for all companies. This model assumes a blended flat tax rate of 25.5%, which includes the 21.0% corporate income tax rate and a 4.5% average net tax rate across all states. It also uses the interest rate on debt for the cost of debt, rather than the yield to maturity (YTM). This is because pulling the YTM on long-term debt for all corporations wasn’t feasible with a Capital IQ formula.
![WACC formula](https://media.wallstreetprep.com/uploads/2023/09/18170155/Cost-of-Capital-Formula-960x411.jpg)

We calculated the cost of equity (CAPM) using the 3-month Treasury bill return as the risk-free rate, the company's 5-year beta (regressed to the returns of the S&P 500), and the market return, defined as the average return of the S&P 500 compounded back to 1/4/1988. 

We calculated the debt and equity weights by sorting all companies by industry and calculating the median debt and equity weight by industry. We defined the median weightages as the target capital structure. We unlevered and relevered betas to the target capital structure.

## Intrinsic Enterprise Value (EV) 
The model first calculates intrinsic enterprise value by finding the firm’s economic profit. Economic profit is a company's ability to earn a return on every dollar it invests (ROIC) that exceeds its hurdle rate (WACC). The spread between these two is multiplied by invested capital (IC), which is the dollars a firm invests in its net PP&E and net operating working capital accounts.
![Economic Profit](https://media.wallstreetprep.com/uploads/2023/10/10172747/Economic-Profit-Formula-960x304.jpg)
![Invested Capital](https://media.wallstreetprep.com/uploads/2023/08/26222347/Invested-Capital-Formula-IC-960x411.jpg)

This is a firm's economic profit, money earned by having a competitive advantage. Intuitively, if a firm earns above its hurdle rate, it has some sort of competitive advantage. However, competitive advantages rarely last, given the fast-follower principle. Other companies will move and adopt this company's strategy to also earn an above-average return, which means industry returns will converge with their cost of capital. Given this, we assume a firm earning economic profit will continue to do so for up to five years. This profit is discounted back using WACC, and is summed up and added to the firm's invested capital to calculate intrinsic enterprise value.

## Price-to-value 
With intrinsic enterprise value calculated, we subtract the firm’s debt and add its cash and equivalents to calculate the intrinsic equity value. We divide the current market equity value by the intrinsic equity value to calculate the price-to-value ratio. A firm with a price-to-value ratio less than one may be intrinsically worth more than the market prices it, making it a candidate for value investing.

## Excel Plug-in
To use the model, install the Capital IQ Excel plug-in using this link. (https://pages.marketintelligence.spglobal.com/PiperSandler-ScreeningandExcelPluginCIQ.html)
