# Maven Roasters sales dashboard

I wanted a straight answer on Maven Roasters for the first half of 2023. When did sales actually pick up, when do the stores get busy, and which products bring in the money?

The file is Maven Analytics' Coffee Shop Sales dataset. Maven describes Maven Roasters as a fictitious coffee shop with three New York locations: Astoria, Hell's Kitchen, and Lower Manhattan. It runs from 1 January to 30 June 2023. There are 149,116 transaction rows and the original 11 columns: transaction id, date, time, quantity, store id, store location, product id, unit price, category, type, and detail. Source: [Maven Analytics Data Playground](https://mavenanalytics.io/data-playground/coffee-shop-sales). License: Public Domain.

![Dashboard with Lower Manhattan selected](Maven%20Coffee%20Sales%20Dasboard.png)

## What I did

The transactions were already usable. I didn't find missing values in the columns I needed. I added a Revenue column (quantity times unit price) and pulled month, weekday, and hour out of the timestamps so the PivotTables had something to group on.

Then I built the dashboard in Excel. Monthly revenue, transactions by weekday, transactions by hour, transactions by category, and a short product table with quantity and revenue. There's a location slicer on the left.

Across all three stores, revenue for the six months is $698,812. Hell's Kitchen is a bit ahead at $236,511, then Astoria at $232,244, then Lower Manhattan at $230,057. Close enough that I wouldn't pick a winner.

## Lower Manhattan, since that's the screenshot

The screenshot above has Lower Manhattan selected. January revenue there was $26,543. February dipped to $25,320, then it climbed: $32,889 in March, $39,159 in April, $51,700 in May, and $54,446 in June.

Monday is the busy day at that store, with 7,136 transactions. Sunday is the quietest, at 6,679. The weekday chart starts at 6,400, so the Monday bar looks louder than the gap really is.

Mornings carry the day. Volume jumps at 7am and stays high through 10am, which is the peak hour at 6,297 transactions. After 11 it drops and stays flatter through the afternoon. By 7pm it's down to 125, and 8pm is basically done (75).

Coffee is the top category by transaction count (18,204), then tea (13,912) and bakery (7,890). Packaged chocolate barely shows up (180). On the product table, Barista Espresso leads revenue at $31,051 from 5,320 transactions. Brewed chai tea is next on revenue at $24,009.

## Opening the workbook

Download `Coffee Shop Sales.xlsx` and open it in Excel. The Dashboard sheet is the one to look at. Click a store in the slicer if you want a single location. If a PivotTable looks stale, refresh it.

## What I'd still want

Six months is a short window. I can't tell if the spring lift is seasonal or just this stretch of 2023. There are no customer IDs, so I can't separate regulars from one-time visits. I also don't have staffing or weather, which would help explain the morning rush.

I'd start the weekday chart at zero. And I'd put a store comparison on the dashboard itself. Right now you have to flip the slicer, or go back to the PivotTables, to see that the three shops are almost tied.
