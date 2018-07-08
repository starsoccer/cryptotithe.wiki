# Fiat Rate Calculation Methods

Fiat rate calculation refers to how the fiat rate for a specific rate is calculated

## Calculation Methods

Some markets are very violate so taking the average for the hour would provide an inaccurate result. For example if you sold at a high of 5$ but low was 1$ and the average was 2$. To solve this you can opt to use a Bitcoin based rate or the double average.

Below is a break down of the different methods currently supported

* Double Average(default) - Takes the average of the bitcoin and hour average.
* Bitcoin Average - Uses the bitcoin/fiat currency average for the hour to calculate fiat rate
* Hour Average - Takes the average of the open, close, high and low for the day
* Hour High - hour high price
* Hour Low - hour low price
* Hour Close - hour close price
* Hour Open - hour open price
* Day Average - Takes the average of the day