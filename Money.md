## Financial Planning
### Optimal "Glidepath" Calculation
Really interested in running optimization for optimal path for accumulation and retirement scenarios

Monte carlo to get more data, but problem is monte carlo is uncorrelated, whereas stock market tends to follow known patterns. Maybe do a sine wave instead? https://earlyretirementnow.com/2019/07/10/monte-carlo-plan-for-retirement-guest-post-gasem/

I would expect the optimal strategy to come out something like a lead-in and lead-out path, but hard to say ahead of time!

Variable Knowns:
  * 30 years of working, putting $10K in a year?
  * 30 years of retirement, pulling out $40K a year? Seems off compared to contributions...
  * Available buckets are cash/TIPS, corporate bonds, and US TSM.

Unknowns:
  * Returns. Monte carlo? Pick a number each time and index into real returns from ERN's spreadsheet?

What is the grading criteria? 
  * Highest minimum 10 balances?
  * Don't want to do average of all balances as we don't care too much about the high returns

How to run efficiently?
  * Lots of potential paths and scenarios.
  * Try in discrete increments of 10% for each year.
  * Probably want to use ERN's formula, it will handle this case. Try to preserve the monte carlo generated data.

Python, use the online Google notebook thing? CoLab. 

## Spending 
Excellent video: The Overspent American, Why We Want What We Don't Need: https://www.youtube.com/watch?v=YdaQnGgWoPg&t=4s