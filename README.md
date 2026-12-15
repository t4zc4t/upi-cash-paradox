# UPI and cash

UPI now carries more money in a year than India has ever held in cash, many times over. So has it cut how much cash people keep? I wanted to check that with official data, by putting NPCI's UPI numbers next to the RBI's figures for currency in circulation, ATM withdrawals and card payments, from April 2016 when UPI started to the latest releases in December 2026.

The short answer is no, not in the way you would expect. UPI took over the small, everyday payments, and cash now moves around a lot less than it used to. But the stock of cash kept growing about as fast as the economy, and in 2026 it grew faster than in any year since 2020-21. People spend less cash and hold more of it.

![UPI payments in each year against the cash in circulation at the end of the year](charts/upi_vs_cash.png)

In 2019-20 the payments made through UPI added up to a bit less than the cash in circulation. In 2025-26 they came to Rs 314 lakh crore, about 7.5 times the Rs 41.7 lakh crore of cash out there on 31 March 2026.

## What I found

UPI grew at about 57% a year in value between 2019-20 and 2025-26, and the cash stock grew at about 9% a year over the same years. If people were swapping cash for UPI one for one, cash should have stopped growing or shrunk. It did neither.

![Growth in cash in circulation each year](charts/cash_growth.png)

Cash growth did slow down for a while, from 16.6% in 2020-21 (the COVID year, when people held cash just in case) to 3.9% in 2023-24, which is also the year the Rs 2000 note was withdrawn. Then it picked up again, to 6.1% in 2024-25 and 11.8% in 2025-26. In the latest RBI weekly supplement (11 December 2026) cash in circulation was Rs 44.4 lakh crore on 30 November 2026, 14.7% more than a year before. Over those same twelve months UPI moved Rs 352 lakh crore, and the cash stock still went up by Rs 5.7 lakh crore.

So where did UPI's effect go? It shows up in how often cash moves, not in how much of it there is. In 2020-21 people took Rs 31.2 lakh crore out of ATMs and micro ATMs, which is 1.18 rupees for every rupee of cash in circulation over the year. By 2025-26 that was down to 0.81. The cash stock grew by half in those five years and the cash taken out of machines barely moved, so the same notes are coming out of the system less often and staying wherever they end up.

![Cash taken out of ATMs and micro ATMs against the cash in circulation](charts/cash_turnover.png)

The ATM numbers tell the same story from the other side. ATM withdrawals peaked at 695 crore in 2022-23 and fell to 537 crore in 2025-26, about 23% fewer, while the average withdrawal went up from Rs 4,745 in 2020-21 to Rs 5,353. People go to the ATM less often and take out more each time, which is what you would expect if cash is kept for bigger or occasional needs and UPI handles the rest. The newest month the RBI has out, October 2026, has ATM withdrawals 6.9% lower in value than October 2025, while UPI was up 15.6%.

![Number of ATM withdrawals and the average withdrawal each year](charts/atm_withdrawals.png)

Measured against the size of the economy, cash has eased a little but it has not collapsed. Cash with the public was 14.8% of broad money (M3) in 2021-22 and 12.9% in 2025-26, which is about where it was in 2014-15 before demonetisation and before UPI. Cash in circulation was 12.0% of GDP in 2025-26 on the new 2022-23 GDP base, against 12.9% in 2022-23 on the same base.

![Cash as a share of GDP and of all money](charts/cash_share.png)

UPI itself has changed too. NPCI splits it into money sent to other people (P2P) and payments to shops and merchants (P2M). In November 2022 merchants got 53.5% of UPI payments, and by November 2026 it was 62.6%, almost two in every three. They are still only 30.8% of the money, because payments to shops are small.

![Merchant payments as a share of all UPI](charts/merchant_share.png)

How small is the clearest sign of what UPI replaced. In November 2026, 85 in every 100 UPI payments to merchants were for Rs 500 or less, but those added up to only 15% of the money paid to merchants. That has hardly moved since 2022 (83 in 100 then). The average merchant payment was Rs 620, against Rs 2,331 for money sent to another person. These are tea, vegetables, auto fares and recharges, exactly the payments that used to need coins and small notes.

![UPI merchant payments by size, November 2026](charts/small_payments.png)

That pulls the average UPI payment down year after year, from about Rs 1,840 in 2020-21 to Rs 1,260 in November 2026.

![Average size of a UPI payment each month](charts/payment_size.png)

UPI also ate into debit cards. Debit card payments peaked at Rs 7.3 lakh crore in 2021-22 and fell to Rs 4.5 lakh crore in 2025-26, and the number of payments fell from 401 crore in 2020-21 to 128 crore. Yet there were 104 crore debit cards out there in March 2026, more than ever. That is barely one payment per card in a year, against about five ATM withdrawals, so most debit cards are now just ATM cards. Credit cards went the other way, from Rs 6.3 lakh crore to Rs 23.6 lakh crore, because they come with credit and rewards that UPI on a bank account does not.

![Debit and credit card payments each year](charts/cards.png)

Part of the reason is how cheap it is to accept UPI. There were 100.9 crore UPI QR codes in October 2026, up from 9.3 crore in March 2021. Card machines went from 47 lakh to 1.1 crore over the same years, and ATMs stayed at about 2.5 lakh the whole time. That is about 4,000 QR codes for every ATM in the country.

![UPI QR codes, card machines and ATMs](charts/acceptance.png)

My reading is that the cash people spend and the cash people hold are two different things. UPI has taken over a lot of spending, especially the small payments, and that shows up as cash moving less, fewer trips to the ATM and debit cards going unused. But the cash stock is mostly Rs 500 notes that sit as savings, as a buffer, or in parts of the economy that run on cash anyway. Rs 500 notes were 85.7% of the value of all banknotes in circulation on 25 September 2026, while being 41.5% of the pieces. The official data can't split held cash from spent cash directly, so the turnover figure is the closest I could get.

## Notebooks

Run them in this order, each one saves files the next one uses.

1. [upi.ipynb](upi.ipynb) builds `data/clean/upi_monthly.csv` and `data/clean/upi_fy.csv` from NPCI's monthly table, and checks the yearly totals against the RBI Handbook.
2. [cash.ipynb](cash.ipynb) builds `data/clean/cash_fy.csv` (cash, growth, share of M3 and GDP, and UPI in the same year) and `data/clean/cash_latest.csv` from the weekly supplement.
3. [payments.ipynb](payments.ipynb) builds `data/clean/payments_fy.csv` (ATM and micro ATM withdrawals, cards, UPI and cash turnover), `upi_p2p_p2m.csv`, `upi_ticket_size.csv` and `infrastructure.csv`.
4. [charts.ipynb](charts.ipynb) makes the charts in `charts/`.

## How I did it

UPI value and volume are NPCI's monthly figures, added up into financial years (April to March). The yearly totals match the RBI Handbook's own UPI numbers to within 0.05% for every year it covers (2021-22 to 2025-26), and the RBI Payment System Indicators to within 0.05% from 2020-21.

Cash is currency in circulation at the end of March from the RBI Handbook, Table 36. That is all the notes and coins the RBI has issued, including the cash sitting in bank branches and ATMs. Currency with the public takes out the cash held by banks, and I use that one for the share of M3, since that is how the RBI builds M3. For the newest reading I used the RBI Weekly Statistical Supplement of 11 December 2026, which has figures up to 30 November 2026.

ATM and micro ATM withdrawals, card payments and the counts of ATMs, card machines, QR codes and cards come from the RBI's monthly Payment System Indicators. Each release has the full previous financial year next to the latest months, so I took each year from the release that followed it, 2020-21 from the November 2021 release up to 2025-26 from the October 2026 one. Cash turnover is the cash taken out of ATMs and micro ATMs in a year divided by the average of the cash in circulation at the start and end of that year.

The P2P and P2M split and the payment sizes are from NPCI's UPI ecosystem statistics, for November of each year from 2022, the first one NPCI shows. The two parts add up to the total in the main monthly table. For November 2022 and 2023 NPCI shows the amounts in each size band, so I worked out the shares myself, and for 2024 to 2026 it only shows rounded shares, which I kept as they are.

GDP is at current prices from the RBI Handbook, Table 1, which takes it from the National Statistics Office. It is on the 2011-12 base up to 2021-22 and on the new 2022-23 base after that. I never compare GDP levels across the two bases, I only divide cash by the GDP of the same year.

## Limits

The cash figures are a stock, how much cash exists on one day, and UPI is a flow, how much was paid over a year. Comparing them shows scale, not how many payments were made in cash, and none of the data here counts payments made in cash. The turnover figure only sees cash taken out of ATMs and micro ATMs, not cash drawn at bank branches or passed from hand to hand, so it is a sign of how often cash moves rather than a full count. UPI value also includes money sent between people, not only purchases. NPCI notes that from August 2018 its data leaves out transfers where the money goes out of and back into the same account. The P2P and P2M split covers one month a year, and the 2024 to 2026 size bands are rounded to whole numbers. The RBI marks its payment indicators as provisional. 2016-17 is the demonetisation year, so growth in 2016-17 and 2017-18 says more about notes being withdrawn and coming back than about UPI. The withdrawal of the Rs 2000 note in 2023 also moved the numbers around that year. GDP for 2025-26 is a provisional estimate and will be revised. I left out the digital rupee (e-rupee), which the RBI counts separately from banknotes and coins. 2026-27 only has eight months of UPI data so far, so it is not in the yearly charts.

## Data sources

All data is official. The RBI and NPCI pages could not be downloaded as files here, so I typed each table by hand into the files ending in `_typed.csv` in `data/raw`, with the source link on every row, and checked them against the printed totals.

- NPCI, [UPI Product Statistics](https://www.npci.org.in/product/upi/product-statistics), monthly volume and value, April 2016 to November 2026
- NPCI, [UPI Ecosystem Statistics](https://www.npci.org.in/product/ecosystem-statistics/upi), P2P and P2M payments and ticket size, November 2022 to November 2026
- RBI, [Payment System Indicators](https://www.rbi.org.in/Scripts/PSIUserView.aspx?Id=65), monthly releases from November 2021 to October 2026 (the link on each row in `data/raw` points to the release used)
- RBI, [Handbook of Statistics on the Indian Economy 2025-26](https://rbi.org.in/Scripts/AnnualPublications.aspx?head=Handbook+of+Statistics+on+Indian+Economy), Table 1 (macro-economic aggregates), Table 36 (components of money stock) and Table 58 (payment system indicators)
- RBI, [Weekly Statistical Supplement, 11 December 2026](https://rbidocs.rbi.org.in/rdocs/Wss/PDFs/WSS11122026_E89C11313D31447D7A142DCBFE79FE6BD.PDF), Tables 1, 6 and 7
- RBI, [Currency in Circulation, week ended 25 September 2026](https://rbidocs.rbi.org.in/rdocs/Content/PDFs/CURRENCYDATA25092026B4C18D91EA7B4E91ADEA30FD9322D59A.PDF), banknotes by denomination

## Running it

```
python -m venv .venv
.venv\Scripts\activate
pip install -r requirements.txt
jupyter notebook
```
