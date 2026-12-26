# Mini #25 — Data Storytelling & Executive Summary Pack: full documentation

I am Muhammad Hashir. I built this pack to practise one skill: turning analysis into words a
manager can act on. This file explains the whole project in one place. Every number in it
comes from the code and data in this repo. I re-ran the checks and rebuilt the project from
a clean copy before writing it.

**SAMPLE / DEMO data only.** The shop is fictional. The sales are fictional. The findings
are fictional. I never claim this as real client work or real business data. The
storytelling techniques are the real part of the project.

## 1. Overview

This is Mini #25 in my mini-project series. It is a data storytelling and executive summary
pack. It teaches ten techniques for presenting numbers to a manager. Each technique has its
own SQL file. Each SQL file produces one small CSV. The CSV is the exact expected output of
the query. Anyone can run the query and compare their answer with the file.

The pack runs on one fictional shop, Noor Electronics. The data covers January to June 2026.
The shop sells nine products in four categories. It takes orders through three channels. The
data holds one clear story. An April–May discount promo pushed revenue up. The same promo
pushed margin down. Every technique in the pack tells one part of that story. The eighth
technique is a one-page executive summary. I render that page as Markdown and as a one-page
PDF. The tenth technique is a spoken brief. It is eight lines and 125 words. It takes about
57 seconds to say out loud.

The pack is for three kinds of reader. The first is a manager who wants one page and one
minute. The second is an analyst who wants to see how each sentence is built from a query.
The third is me, practising the skill I will need in interviews and in a real job. Running
queries is only half the job. The other half is saying what the numbers mean. This pack is
my practice for that second half.

The main deliverable is `outputs/findings.md`. It explains what each technique proves. It
also names one common mistake per technique. The one-page summary is the second deliverable.
Everything else supports those two files. The SQL proves the sentences. The CSVs freeze the
expected answers. The checks recompute every number from the raw data.

## 2. Business problem

The business question is short. One page, one minute: what happened, what does it mean, and
what should we do?

Most analysis fails at the last step. The analyst runs a correct query. Then the manager
gets a table with no message. Or the manager gets one big number with no comparison. Or the
manager gets good news with the bad news hidden. Each of those failures loses the decision.
The number was right. The story was missing.

This pack breaks the problem into ten small techniques. Each technique fixes one
presentation failure. A headline needs its comparison. A change needs its consequence. A
before-and-after needs an honest baseline. A ranking needs its tail. A good number needs its
caveat. A chart needs one message. A recommendation needs the number behind it. A summary
needs a fixed shape. Misleading framings need naming. A verbal brief needs a word budget.

The shop's story makes the problem real. Net revenue rose 52.18% in Q2. That sounds like
pure good news. It is not. Gross profit rose only 21.80%. Margin fell from 38.14% to 30.53%.
The growth was bought with PKR 645,700 of discounts in April and May. A summary that reports
only the revenue rise has not summarised the half. It has selected the flattering half of
it. My pack shows how to report both halves in one page, in one minute, without hiding
either one.

## 3. What it delivers

The pack delivers ten techniques, one chart, one executive summary page, one spoken script,
and one teaching write-up. Every technique ships as a `.sql` file with the problem stated in
its header comment. Every technique also ships as a CSV with its exact output. The sentences
a manager would hear are built inside the SQL. They are not typed into a document by hand.
That is the point. The words and the numbers come from the same query, so they cannot drift
apart.

The verified headline numbers are these:

| KPI | Value |
|---|---|
| Orders / lines / units | 550 / 1,023 / 1,523 (Jan–Jun 2026) |
| Customers / products | 60 / 9 |
| Gross revenue | PKR 9,331,200 |
| Discounts given away | PKR 772,890 (8.28% of gross) |
| Net revenue | PKR 8,558,310 |
| Cost of goods | PKR 5,687,500 |
| Gross profit / margin | PKR 2,870,810 / 33.54% |
| Q1 net revenue / margin | PKR 3,393,790 / 38.14% (205 orders) |
| Q2 net revenue / margin | PKR 5,164,520 / 30.53% (345 orders) |
| Headline change | Net revenue +52.18%, profit only +21.80% |
| Margin change | −7.61 points (38.14% → 30.53%) |
| Peak month | May, PKR 2,020,840 (23.61% of the half) |
| Lowest month | January, PKR 991,350 |
| Promo discount bill | Apr–May PKR 645,700 |
| Lowest monthly margin | May, 26.86% |
| Top product | Office Chair, PKR 2,430,000 (28.39%) |
| Top 5 / rest | PKR 6,648,060 (77.68%) / PKR 1,910,250 (22.32%) |
| Average order value | PKR 15,561 overall |
| The 60-second brief | 8 lines, 125 words, about 57 seconds |
| Checks | 421 checks, all passing |

The ten techniques deliver these answers:

1. The headline number. One KPI with its comparison.
2. The 3-number story. Context, change, consequence.
3. Before/after framing. Two periods, honest baseline.
4. Ranking with a cut-off. Top 5, the rest, the total.
5. The honest caveat. Revenue beside margin.
6. One chart, one message. Monthly trend, one takeaway.
7. The recommendation sentence. Finding, so what, do this.
8. The one-page executive summary. Headline, three findings, one recommendation, one risk.
9. What NOT to say. Three misleading framings, corrected.
10. The 60-second verbal brief. The spoken script.

## 4. Data

20261125. Re-running it produces byte-identical CSVs. There is no network access and no
          outside source. The shop, the customers, and every sale are invented for teaching.

The dataset is bigger than my earlier minis on purpose. The earlier shop data had 32 orders
and 52 lines. That is enough to learn a SQL function. It is not enough to learn
storytelling. A ranking of nine products on 52 lines means little. A margin caveat on two
discounted orders means less. So I scaled the same shop up. Same nine products. Same
catalogue prices. This pack has 550 orders and 1,023 lines. The totals are roughly twenty
times larger only because the dataset is roughly twenty times larger. The average order is
PKR 15,561 here. It was PKR 10,838 in the small base. Same ballpark, same shop, more rows.

The story is planted, not found. I planted four threads. Each thread is discoverable by
query. None of them is asserted without a query behind it.

- A discount-driven volume spike. April and May 2026 run an "Eid sale" promo. Most orders
  are 20–30% off. Order volume jumps from 65–72 a month to 118 and 122.
- Revenue up, margin down. The Q2 discount bill is PKR 720,180. The Q1 bill is PKR 52,710.
  The bill eats the margin, so margin falls from 38.14% to 30.53%.
- One weak category. Stationery has a single product, the Notebook Set at PKR 1,200. It is
  2.82% of net revenue.
- One strong channel. Online is weighted at 40% of orders in the generator. It ends at
  41.13% of net revenue.

The four raw files live in `data/raw/`. Each name ends in `_SAMPLE.csv` so nobody mistakes
them for real data.

`products_SAMPLE.csv` has 9 rows. One row per product. The columns are product code, name,
category, catalogue price, and unit cost. Prices run from PKR 1,200 to PKR 18,000. Every
cost is below its price. Electronics has four products. Furniture and Kitchen have two each.
Stationery has one.

| Code | Product | Category | Price (PKR) | Cost (PKR) |
|---|---|---|---:|---:|
| PRD-01 | Wireless Mouse | Electronics | 2,500 | 1,400 |
| PRD-02 | Mechanical Keyboard | Electronics | 8,500 | 5,200 |
| PRD-03 | Laptop Stand | Electronics | 4,500 | 2,700 |
| PRD-04 | Office Chair | Furniture | 18,000 | 11,500 |
| PRD-05 | Desk Lamp | Furniture | 4,200 | 2,400 |
| PRD-06 | Notebook Set | Stationery | 1,200 | 650 |
| PRD-07 | Ceramic Mug Set | Kitchen | 3,200 | 1,800 |
| PRD-08 | Dinner Set 24pc | Kitchen | 14,500 | 9,200 |
| PRD-09 | Bluetooth Speaker | Electronics | 6,500 | 3,900 |

`customers_SAMPLE.csv` has 60 rows. One row per fictional customer. The columns are customer
code, name, and city. The codes run from CUST-001 to CUST-060. All 60 customers place at
least one order. The cities are Pakistani city names. Lahore has 10 customers and Karachi
has 9. The rest spread across the other cities. No technique uses the customer table. It is
there so the schema is a real shop schema, with real keys.

`orders_SAMPLE.csv` has 550 rows. One row per order. The columns are order id, customer
code, order date, channel, and discount percent. Order ids run from 1 to 550 in date order.
Dates run from 2026-01-01 to 2026-06-30. Channels are Online, Phone, and In-Store. The
discount is 0, 10, 20, or 30 percent. It lives on the order, not on the line. The whole
order shares one discount. That keeps the margin arithmetic clean enough to check by hand.

Orders per month are January 65, February 72, March 68, April 118, May 122, and June 105.
The discount menu changes by period. In Q1, 85% of orders are full price and 15% are 10%
off, by generator weight. In the April–May promo, 35% are full price, 40% are 20% off, and
25% are 30% off. In June, 70% are full price, 20% are 10% off, and 10% are 20% off. The
realised counts are 330 full-price orders and 220 discounted orders. Of the discounted
orders, 49 are 10% off, 107 are 20% off, and 64 are 30% off.

`order_items_SAMPLE.csv` has 1,023 rows. One row per order line. The columns are line id,
order id, product code, quantity, and unit price. Line ids run from 1 to 1,023. Each order
has one to three lines. In the data, 191 orders have one line, 245 have two lines, and 114
have three lines. Quantity is one to three units. The unit price on the line always equals
the catalogue price. Total units are 1,523.

The grain matters for every number in the pack. Revenue is computed at line grain. The
discount comes from the line's order. The cost comes from the line's product. Order counts
are distinct order ids, never line counts. Average order value is net revenue divided by
orders, never by lines.

`data/README.md` is the data dictionary. It documents every column, the planted story, and
the verified totals. It also states the known quirks plainly. The story is planted. There is
one shop and six months. There is no prior year. The discount lives on the order. I keep
those notes with the data so the limits travel with the files.

## 5. Architecture / pipeline

The pipeline is small and linear. Generate, store, query, render, check. Each step is one
script or one folder.

First, `src/generate_data.py` writes the four SAMPLE CSVs. It is deterministic. The seed is
fixed at 20261125. Orders are generated month by month, then sorted by date. That is why
order ids run in date order, like a real extract. Product choice is weighted. The Notebook
Set sells often but cheaply. That is how Stationery stays the weak category. Channel choice
is weighted too. Online gets 40%, Phone 32%, and In-Store 28% by weight.

Second, `src/build.py` rebuilds the database from scratch. It deletes any old
`data/demo.db`. It runs `data/schema.sql`. It loads the four CSVs verbatim. Then it runs the
ten SQL files in order, t01 to t10. Each query result becomes one CSV in `outputs/`. The
build also derives `outputs/summary.json` from the query results. It draws the technique 6
chart as a PNG with matplotlib. It renders the technique 8 rows into the one-page summary as
Markdown and PDF. The PDF uses reportlab.

Third, the outputs are read, not edited. `outputs/findings.md` is the one hand-written
output. I wrote it as the teaching write-up. The build does not regenerate it. Everything
else in `outputs/` is machine-written. The one-pager is rendered from the technique 8 rows.
The prose is the SQL output. The build only formats it. So the page cannot disagree with the
pack.

Fourth, `src/checks.py` verifies everything independently. It recomputes every headline
number from the raw CSVs. It uses only the Python standard library. It rebuilds the
database, re-runs all ten queries, and compares the output with the shipped CSVs. It checks
the summary, the findings, the one-pager, the PDF text, and the README. `src/run_tests.py`
runs the checks and prints one PASS or FAIL line.

There is no automation beyond these scripts. No scheduler. No server. No dashboard tool. The
pack is files in a repo. That is deliberate. A reader can clone it, run four commands, and
see every step. The database file itself is not in the repo. It is rebuilt locally by the
build script. The `.gitignore` excludes `*.db` so it is never uploaded by accident.

## 6. Database design

The database is SQLite. The schema is `data/schema.sql`. It is a clean, typed schema. Four
tables, real primary keys, real foreign keys. Unlike some of my other packs, there is no
messy layer here. The story is in the numbers, not in the formatting. So the tables are tidy
from the start.

`products` holds the catalogue. The primary key is `product_code`, PRD-01 to PRD-09. Name
and category are text and not null. Unit price and unit cost are integers in PKR. The cost
column is what makes margin honest. Without a cost, technique 5 could not exist.

`customers` holds the buyers. The primary key is `customer_code`, CUST-001 to CUST-060. Name
and city are text and not null. No query joins this table for a headline number. It exists
for referential integrity. Every order belongs to a real customer row.

`orders` holds one row per order. The primary key is `order_id`, 1 to 550. `customer_code`
is a foreign key to `customers`. Order date is ISO text, 2026-01-01 to 2026-06-30. Channel
is text: Online, Phone, or In-Store. `discount_pct` is a real number: 0.00, 0.10, 0.20, or
0.30.

`order_items` holds one row per line. The primary key is `line_id`, 1 to 1,023. `order_id`
is a foreign key to `orders`. `product_code` is a foreign key to `products`. Quantity is an
integer from 1 to 3. Unit price is the price charged, always the catalogue price in this
data.

The relationships are simple. One customer has many orders. One order has one to three
lines. One product appears on many lines. There is no date dimension table. Months and
quarters are derived from the order date inside each query. There are no indexes beyond the
keys. At 1,023 lines, none are needed. Foreign keys are switched on during the build. The
checks confirm there are no orphan lines and no orphan orders.

Every technique query starts from the same idea. A common table expression, usually called
`mart`, builds one enriched row per order line. It joins orders to lines to products. It
computes gross, net, cost, and profit per line. Each technique then aggregates that mart its
own way. The mart is repeated in each file on purpose. Each SQL file stands alone. A reader
can run any one file by hand and get its CSV.

## 7. Transformation & analysis logic

The core formulas are the same in every query. For one order line:

- Gross revenue = quantity × unit price.
- Net revenue = gross × (1 − discount percent). The discount comes from the order. The
  result is rounded to a whole rupee and stored as an integer.
- Cost of goods = quantity × unit cost. The cost comes from the product catalogue.
- Gross profit = net revenue − cost of goods.
- Margin percent = gross profit × 100 / net revenue, rounded to two decimals.
- Average order value = net revenue / distinct orders.

Net revenue is always a whole rupee in this data. Every price is a multiple of PKR 100.
Every discount is 0, 10, 20, or 30 percent. So the rounding never hides a fraction. The
checks assert this for all 1,023 lines.

Quarters are derived from the month. Months 1 to 3 are Q1. Months 4 to 6 are Q2. There is no
prior year in the data. So every comparison is Q2 against Q1, or month against month. The
pack never invents a 2025 baseline. January has no month-on-month change. The cell is left
blank. That blank is a deliberate honesty choice, and the checks assert it.

Technique 1, the headline number, totals net revenue per quarter. It states Q2 against Q1 in
one row. The headline sentence is built in SQL by joining text and numbers. Every number in
the sentence is also a column in the same row. The sentence is the checkable claim.

Technique 2, the 3-number story, adds gross profit. Context is Q1 net revenue, PKR
3,393,790. Change is Q2 net revenue, PKR 5,164,520, up 52.18%. Consequence is Q2 gross
profit, PKR 1,576,470, up only 21.80% on Q1 profit of PKR 1,294,340. The consequence is
chosen on purpose. Profit is the number that decides whether the change was good news.

Technique 3, before/after framing, shows the full shape per quarter. Orders, lines, units,
gross, discount, net, profit, margin, and average order value. Q1 has 205 orders, 375 lines,
and 558 units. Q2 has 345 orders, 648 lines, and 965 units. The average order fell from PKR
16,555.07 to PKR 14,969.62. That is a fall of PKR 1,585.45. Order count rose 68.29% at the
same time. A `baseline_note` column states that Q2 is not like-for-like with Q1. The promo
changed the mix. The note is in the table, not in a footnote.

Technique 4, ranking with a cut-off, ranks all nine products by net revenue. It keeps the
top five. It folds the other four into one "All other products (4)" row. It adds a TOTAL
row. The rank column holds 1 to 5, then Rest, then TOTAL. The shares of the top five plus
the rest sum to 100.00%. The reader can see exactly what was left out and what it is worth.

Technique 5, the honest caveat, puts the discount bill and the margin beside the revenue.
Discount share of gross rose from 1.53% in Q1 to 12.24% in Q2. Each quarter gets a caveat
sentence built from both quarters' values. The Q2 sentence states the revenue rise and the
margin fall together. The good number and the bad number share one table.

Technique 6, one chart one message, aggregates by month. It returns orders, lines, gross,
net, margin, and month-on-month net change for the six months. The CSV is the chart's data.
The build script draws monthly net revenue as bars. Margin is a line on a second axis. The
takeaway sentence is the chart title. The same sentence is stored as text in
`outputs/summary.json`. So the message is checkable text, not just pixels. The takeaway is:
net revenue peaked in May at PKR 2,020,840, but the April–May promo bought that growth with
PKR 645,700 of discounts, so margin fell from 38.14% in Q1 to 30.53% in Q2.

Technique 7, the recommendation sentence, builds three recommendations. Each row has a
finding, a so-what, an action, a supporting value, and the joined sentence. The first action
is to repeat the promo only with a 35% margin floor and a 20% discount cap. Its supporting
value is the 7.61 margin points lost. The second is to bundle the Notebook Set with the
Wireless Mouse, or review the range. Its supporting value is Stationery's 2.82% share. The
third is to put the next ad spend behind Online first. Its supporting value is Online's
41.13% share. An action with no number behind it is an opinion. Each row carries its number
beside the sentence.

Technique 8, the executive summary, uses one scalar block of aggregates. It emits six lines
in reading order. One headline, three findings, one recommendation, one risk. The build
script renders those six lines into the one-pager. The SQL writes plain integers, like PKR
5164520. The build adds thousands separators for the manager-facing page. Same lines, commas
added. Years and percents are left alone.

Technique 9, what NOT to say, builds three misleading framings from true numbers. The
cherry-picked month is May, up 44.36%. The correction adds the PKR 384,160 of May discounts
and the 26.86% May margin. The percent without a base is Stationery in April, up 83.09%. The
base was PKR 24,840 in March. The rise is PKR 20,640. That is about 0.24% of total net
revenue. The average hiding a split is the overall average order, PKR 15,561. Full-price
orders average PKR 16,753 across 330 orders. Discounted orders average PKR 13,772 across 220
orders. Each trap row states the claim, why it misleads, and the corrected statement.

Technique 10, the 60-second brief, emits eight spoken lines. Opening, four number lines, two
recommendation lines, and a close. Percents are spelled out, like "52.18 percent", because
the brief is read aloud. The lines total 125 words. The approximate seconds per line sum to
57. Every number in the script is a number the earlier techniques already prove. Nothing is
said that the queries cannot show.

Two formatting rules run through the pack. Technique CSVs use plain integers with no
thousands separators. That lets the checks byte-compare query output with shipped files.
Prose files use formatted numbers with commas. That is how a manager reads them. The checks
pin both forms.

## 8. Outputs

`outputs/findings.md` is the teaching write-up. It opens with the headline numbers. It then
walks through the ten techniques one by one. Each section states what the technique proves
and the mistake it prevents. It ends with the two traps the pack teaches and the limits. I
wrote this file by hand. The checks pin every number in it against the raw data.

`outputs/executive_summary_one_pager.md` is the one page a manager could actually read.
Headline, three findings, one recommendation, one risk. A basis line at the foot states the
550 orders, 1,023 lines, and 1,523 units. It also states gross revenue, discounts, net
revenue, and gross profit. `outputs/executive_summary_one_pager.pdf` is the same page as a
one-page A4 PDF. The checks extract the PDF text with the standard library. They pin the
headline numbers inside it.

`outputs/technique_06_monthly_trend.png` is the technique 6 chart. Green bars for monthly
net revenue. A red line for gross margin percent. Each bar is labelled with its value. The
title is the takeaway sentence. The image is 1,500 by 780 pixels. The README embeds it.

`outputs/summary.json` holds every headline number in machine readable form. Orders, lines,
customers, products, and units. Gross, discount, net, profit, and overall margin. Quarterly
net, margin, and profit. The headline sentence and the takeaway sentence. Monthly net
revenue and monthly margin. Net revenue by category and by channel. The top product and the
rest total. The row count of each technique. The build script derives all of it from the
query results.

`outputs/test_results.json` records the last check run. It holds checks passed, checks
failed, the failure list, and the total. The current file records 421 passed and 0 failed.
The checks script rewrites it on every run. It also overwrites it on failure, so a stale
pass never survives a broken run.

The ten technique CSVs are the expected query outputs:

| File | Rows | What it shows |
|---|---:|---|
| `technique_01_headline_number.csv` | 1 | Headline KPI with comparison |
| `technique_02_three_number_story.csv` | 3 | Context, change, consequence |
| `technique_03_before_after_framing.csv` | 2 | Q1 baseline vs Q2 promo |
| `technique_04_ranking_with_cutoff.csv` | 7 | Top 5, rest, total |
| `technique_05_honest_caveat.csv` | 2 | Revenue beside margin |
| `technique_06_one_chart_one_message.csv` | 6 | Monthly trend with MoM change |
| `technique_07_recommendation_sentence.csv` | 3 | Finding, so what, do this |
| `technique_08_executive_summary.csv` | 6 | The one-pager, structured |
| `technique_09_what_not_to_say.csv` | 3 | Misleading framing, corrected |
| `technique_10_sixty_second_brief.csv` | 8 | The spoken script |

## 9. Data-quality checks

`src/checks.py` is the check suite. It has 421 checks. All 421 pass. `src/run_tests.py` runs
the same suite and prints one verdict line. The checks use only the Python standard library.
They re-implement the SQL mart in Python. Net revenue, cost, and profit are recomputed line
by line from the raw CSVs. So the Python side and the SQL side must agree. Neither side
trusts the other.

The checks fall into groups. The raw-file group has 17 checks. Nine products, four
categories, one Stationery product, prices from PKR 1,200 to PKR 18,000, every cost below
its price. Sixty customers with 60 unique codes. Five hundred fifty orders with unique ids,
dates inside January to June 2026, three channels only, four discount values only, and the
monthly counts 65, 72, 68, 118, 122, 105. One thousand twenty-three lines with unique ids,
every line on a real order, quantities from 1 to 3, and every line price equal to the
catalogue price.

The Python mart group has 7 checks. One thousand twenty-three lines. Gross PKR 9,331,200.
Net PKR 8,558,310. Discounts PKR 772,890. Profit PKR 2,870,810. Units 1,523. Every net value
a whole rupee.

The aggregate group has 30 checks. Quarterly orders, net, and margin. The +52.18% headline
and the +21.80% profit change. The 7.61 margin points. Quarterly discount bills and shares.
Quarterly average order values. Monthly net revenue, monthly margins, and month-on-month
changes. May as peak month and 23.61% of the half. The PKR 645,700 April–May discount bill
and the PKR 384,160 May bill. Category revenue and shares. Stationery's 138 lines against
its 2.82% share. Channel revenue, shares, order counts, and average order values. Channel
average order is Phone PKR 16,019.51, Online PKR 15,715.85, and In-Store PKR 14,881.23. The
top five products, the rest total, and the 77.68% top-five share. The 220 discounted and 330
full-price orders with their average values. Stationery by month and its April rise.

The database and query group has 23 checks. The rebuilt database row counts match the CSVs.
No orphan lines. No orphan orders. All ten SQL files exist. Each shipped technique CSV
matches a fresh query run row for row, including every sentence the SQL builds.

The technique group has 61 checks. Row counts and row order for each technique. Sentences
compared word for word. The consequence change smaller than the headline change. The
baseline note saying not like-for-like. Shares summing to 100.00%. January's blank month-on-
month cell. Supporting values beside recommendations. The six-line shape of the summary. The
three traps with their corrections. The brief at 125 words and 57 seconds. No line in the
brief saying a number the pack cannot prove.

The reconciliation group has 5 checks. Monthly sums equal category sums equal channel sums
equal total net. Techniques 3, 5, and 6 agree on quarterly net. Technique 4's total equals
technique 6's total equals technique 1's total. Gross minus discount equals net per quarter.
Net minus cost equals profit per quarter.

The summary group has 33 checks. Twenty-five pinned values in `summary.json`, plus monthly
net, monthly margin, category revenue, channel revenue, technique row counts, the headline
sentence, the takeaway sentence, and its comma formatting. The header group has 10 checks,
one exact header per technique CSV.

The prose group has 186 checks. Sixty-seven numbers must appear in both `findings.md` and
the README. Twenty-six more numbers are pinned in `findings.md` only. One number, the April
discount bill of PKR 261,540, is pinned in the README only. Both files must carry the SAMPLE
disclaimer and never claim real client work. Fifteen numbers must appear in the one-pager.
The one-pager must keep its fixed shape and match the technique 8 rows after formatting. A
few README and findings statements are pinned as text.

The chart and PDF group has 24 checks. The PNG exists, is over 10 KB, has a valid PNG
signature, and is at least 800 by 500 pixels. The PDF exists, is over 2 KB, starts with the
PDF header, ends with the end-of-file marker, and is exactly one page. Sixteen headline
numbers must appear in the extracted PDF text.

The reproducibility groups have 10 checks. The generator re-runs cleanly and all four CSVs
come back byte-identical. The build re-runs cleanly. Technique CSVs, `summary.json`, and the
one-pager Markdown come back byte-identical. The chart and PDF are written again. The repo
furniture group has 12 checks. Requirements name and pin matplotlib and reportlab. The
`.gitignore` excludes `*.db`. The data dictionary, schema, and test runner exist. Ten SQL
files and ten technique CSVs exist and none is empty. The findings and README are
substantial. The last 2 checks pin the chart month labels as data-derived and pin the exact
check count stated in the README, so the claim cannot drift silently.

I verified the suite two ways before writing this file. First I ran it as-is on the shipped
project. Result: 421 passed, 0 failed. Then I copied the project, deleted the raw CSVs, the
outputs, and the database, and rebuilt from nothing. `generate_data.py`, then `build.py`,
then `checks.py`. Result: 421 passed, 0 failed again. Every regenerated text file came back
byte-identical. The chart PNG and the one-pager PDF came back with the same content but
different bytes. Rendered binary files carry their own metadata, so I do not claim byte
identity for them. The checks prove their content instead.

Two honest notes about the suite itself. The checks are not read-only. They delete and
rebuild `data/demo.db`. They re-run the build, which rewrites the outputs. They write
`outputs/test_results.json`. That is by design. The suite proves the build reproduces. But
nobody should run it expecting the folder to stay untouched. Also, the checks pin this
sample dataset. The expected values are the sample's values. Point the pack at different
data and the checks fail until the expected values are updated. That is correct for a
teaching pack with frozen expected outputs. It is not a general data-quality gate for new
data.

## 10. How to run / reproduce

From a fresh clone, five steps reproduce everything:

1. Install the dependencies: `pip install -r requirements.txt`. That installs matplotlib
   3.8.4 and reportlab 5.1.3, the pinned versions. They are needed for the chart and the
   PDF. The checks themselves are standard library only, but they re-run the build, so
   install both packages first.
2. Regenerate the sample data: `python3 src/generate_data.py`. This rewrites the four CSVs
   in `data/raw/`. The output is byte-identical every time. Skip this step if you only want
   to rebuild from the shipped CSVs.
3. Build the database and outputs: `python3 src/build.py`. This creates `data/demo.db`, runs
   all ten techniques, writes the ten CSVs, `summary.json`, the chart PNG, and the one-pager
   in Markdown and PDF.
4. Check everything: `python3 src/checks.py`. Expect the line "421 checks passed, 0 failed".
   Or run `python3 src/run_tests.py` for the same suite with a PASS or FAIL verdict.
5. Read the deliverables: `outputs/findings.md` for the teaching write-up, and
   `outputs/executive_summary_one_pager.md` for the one page.

To run one technique by hand, use the SQLite command line after step 3. For example:
`sqlite3 data/demo.db < sql/t05_honest_caveat.sql`. The output should match
`outputs/technique_05_honest_caveat.csv`.

To practise on your own data, replace the four raw CSVs with files in the same columns. Then
re-run steps 3 and 4 only. Do not re-run step 2. The generator regenerates the sample data
and would overwrite your files. Expect the checks to fail on your data. They pin the
sample's expected values. Update the expected values, or read the failures as a list of what
changed. Also expect the sentences to need editing. Several queries name this shop's story
directly, as Section 12 explains.

## 11. Results

The half in one line: net revenue PKR 8,558,310, with Q2 up 52.18% on Q1 and margin down
7.61 points. The growth was bought, not earned. That is the result every technique supports.

Monthly net revenue and margin:

| Month | Orders | Lines | Gross (PKR) | Net (PKR) | Margin | MoM net |
|---|---:|---:|---:|---:|---:|---:|
| 2026-01 | 65 | 110 | 1,003,800 | 991,350 | 38.59% | — |
| 2026-02 | 72 | 144 | 1,232,700 | 1,209,670 | 38.13% | +22.02% |
| 2026-03 | 68 | 121 | 1,210,000 | 1,192,770 | 37.77% | −1.40% |
| 2026-04 | 118 | 216 | 1,661,400 | 1,399,860 | 28.11% | +17.36% |
| 2026-05 | 122 | 223 | 2,405,000 | 2,020,840 | 26.86% | +44.36% |
| 2026-06 | 105 | 209 | 1,818,300 | 1,743,820 | 36.71% | −13.71% |

Monthly discount bills tell the same story. January gave away PKR 12,450. February gave away
PKR 23,030. March gave away PKR 17,230. April gave away PKR 261,540. May gave away PKR
384,160. June gave away PKR 74,480. The promo months are visible in one column. Margin falls
as the bill rises. Margin recovers to 36.71% in June when the promo ends. Net revenue falls
13.71% in the same month. The shop kept the margin and lost the volume. That trade is the
whole lesson.

Quarterly shape:

| Quarter | Orders | Gross (PKR) | Discount (PKR) | Net (PKR) | Profit (PKR) | Margin |
|---|---:|---:|---:|---:|---:|---:|
| Q1 | 205 | 3,446,500 | 52,710 | 3,393,790 | 1,294,340 | 38.14% |
| Q2 | 345 | 5,884,700 | 720,180 | 5,164,520 | 1,576,470 | 30.53% |

Cost of goods is PKR 2,099,450 in Q1 and PKR 3,588,050 in Q2. The total is PKR 5,687,500.
Discount share of gross is 1.53% in Q1 and 12.24% in Q2. Overall it is 8.28%.

Net revenue by category: Electronics PKR 3,474,800 (40.60%). Furniture PKR 3,164,160
(36.97%). Kitchen PKR 1,678,390 (19.61%). Stationery PKR 240,960 (2.82%). Stationery sells
on 138 lines. That is 13.49% of all lines for 2.82% of the money. It sells often and earns
little. One cheap product cannot carry a category.

Net revenue by channel: Online PKR 3,520,350 (41.13%, 224 orders). Phone PKR 2,627,200
(30.70%, 164 orders). In-Store PKR 2,410,760 (28.17%, 162 orders). Online is 40.73% of
orders and 41.13% of net revenue. Phone has the highest average order at PKR 16,019.51.
Online averages PKR 15,715.85. In-Store averages PKR 14,881.23. The growth channel is
already Online. The recommendation follows the lead the data shows.

Products ranked by net revenue:

| Rank | Product | Category | Lines | Net (PKR) | Share |
|---|---|---|---:|---:|---:|
| 1 | Office Chair | Furniture | 98 | 2,430,000 | 28.39% |
| 2 | Mechanical Keyboard | Electronics | 132 | 1,556,350 | 18.19% |
| 3 | Dinner Set 24pc | Kitchen | 59 | 1,228,150 | 14.35% |
| 4 | Desk Lamp | Furniture | 130 | 734,160 | 8.58% |
| 5 | Bluetooth Speaker | Electronics | 85 | 699,400 | 8.17% |
| Rest | All other products (4) | Mixed | 519 | 1,910,250 | 22.32% |
| TOTAL | All products (9) | Mixed | 1,023 | 8,558,310 | 100.00% |

The rest row holds the Laptop Stand at PKR 656,550, the Wireless Mouse at PKR 562,500, the
Ceramic Mug Set at PKR 450,240, and the Notebook Set at PKR 240,960. The top five are 77.68%
of net revenue. The tail is 22.32%. It is big enough to matter. A ranking without it would
hide a fifth of the business.

The recommendation that comes out of the pack is illustrative. Repeat the promo only with a
35% margin floor and a 20% discount cap. Put the next ad spend behind Online. Bundle the
Notebook Set or review the range. The risk is stated beside it. If the promo repeats without
a cap, margin stays near 30%. June already fell 13.71% when the promo ended. A quiet month
costs profit, not just revenue.

## 12. Limitations & honest notes

The data is SAMPLE data. The shop, the sales, and the findings are invented to teach the
techniques. Nothing here is a real business result. The recommendation is a worked example,
not advice. A real shop would set its margin floor from its own costs, not from this file.

The story is planted, not found. Real business stories are messier. The promo effect, the
weak category, and the strong channel would overlap. They would need untangling before any
technique applied. This pack plants each thread cleanly. The technique is what gets
practised, not the untangling.

There is one shop and six months. There is no prior year. Every comparison is Q2 against Q1
or month against month. The pack never invents a prior-year baseline. January's month-on-
month cell stays blank for the same reason. Q2 is not like-for-like with Q1. The promo
changed the mix, the volume, and the discount level at once. The before/after table says so
in its own column.

The discount lives on the order, not the line. A real shop discounts some lines and not
others. Here the whole order shares one discount. That is what makes the margin arithmetic
clean enough to check by hand. It is also a simplification. So is the rest of the money
model. Margin here is gross margin only. There are no returns, no refunds, no tax, no
delivery cost, and no operating costs. Profit means net revenue minus cost of goods. Nothing
more.

Several queries name this shop's story directly. Technique 7 hard-codes Stationery and
Online as the weak category and the strong channel. The 35% margin floor and 20% discount
cap are constants in the SQL. Technique 9 hard-codes Stationery for the small-base trap and
names March and April in its correction. The build script hard-codes April and May as the
promo months in the takeaway. The quarter split assumes the first six months of one year. On
different data, these files need editing, not just re-running. I state this plainly so
nobody treats the pack as a general reporting tool. It is a teaching pack built around one
story.

The same product can appear on two lines of one order. That happens on 53 orders. A real
extract would usually merge those lines. The totals are unaffected. Line counts include both
lines. I note it because a reader counting lines per product should know the grain.

The customer table is not analysed. No technique uses city, repeat buyers, or customer
value. All 60 customers order at least once. That is a generator artefact, not a finding.
One small correction to my own README: it says the 60 customers span 12 cities. Counting the
shipped CSV gives 13 distinct city names. The data file is the truth. The README line is
wrong by one city. I leave the README as it is in this documentation pass and record the
error here.

The README also carries two status lines that disagree. The top says the pack is built,
verified, and published on GitHub. The bottom section still says not published yet, built
and verified locally on 25 Nov 2026. The top line is the current one. The bottom line is
stale. I record it here rather than quietly rewriting history in a documentation pass. (Resolved 26 Dec 2026 testing cycle: README Published line now gives the GitHub URL.)

`outputs/findings.md` is hand-written. The build does not regenerate it. Delete every output
and rebuild, and findings does not come back. The checks then stop with a clear file-not-
found message. That is honest behaviour, but a reader should know which output is authored
and which are generated.

The chart and PDF are content-checked, not byte-checked. Rebuilding them gives the same
numbers and the same layout. The file bytes differ between runs because rendered files carry
metadata. Anyone comparing hashes across machines will see a difference. The checks compare
the text and structure instead. That is the right level of proof for these two files.

The spoken brief's timing is an estimate. One hundred twenty-five words at normal speaking
pace is about 57 seconds. The per-line seconds are approximate. A slow speaker will run over
a minute. The discipline is the word count, not the stopwatch.

Finally, the checks pin this exact sample. That is right for frozen expected outputs. It
also means the suite is not a reusable quality gate for new data without editing the
expected values. And the checks rewrite the database and the outputs when they run, as
Section 9 explains. Run them to prove the pack. Do not run them to inspect it untouched.

## 13. File structure

Every file and folder in the project, one line each:

- `README.md` — project overview, key numbers, how to run.
- `DOCUMENTATION.md` — this full documentation file.
- `LICENSE` — copyright notice, all rights reserved.
- `requirements.txt` — pinned matplotlib and reportlab.
- `.gitignore` — excludes caches, virtual environments, `*.db`.
- `data/` — schema, data dictionary, raw data, local database.
- `data/README.md` — data dictionary, planted story, totals.
- `data/schema.sql` — clean typed schema, four tables, real keys.
- `data/demo.db` — SQLite database built locally, not in the repo.
- `data/raw/` — the four SAMPLE source files.
- `data/raw/products_SAMPLE.csv` — 9 products, price and cost.
- `data/raw/customers_SAMPLE.csv` — 60 fictional customers.
- `data/raw/orders_SAMPLE.csv` — 550 orders, Jan–Jun 2026.
- `data/raw/order_items_SAMPLE.csv` — 1,023 order lines.
- `sql/` — the ten technique queries.
- `sql/t01_headline_number.sql` — headline number with comparison.
- `sql/t02_three_number_story.sql` — context, change, consequence.
- `sql/t03_before_after_framing.sql` — before/after, honest baseline.
- `sql/t04_ranking_with_cutoff.sql` — top 5 plus rest plus total.
- `sql/t05_honest_caveat.sql` — revenue beside margin.
- `sql/t06_one_chart_one_message.sql` — monthly trend data.
- `sql/t07_recommendation_sentence.sql` — finding, so what, do this.
- `sql/t08_executive_summary.sql` — the one-pager, structured.
- `sql/t09_what_not_to_say.sql` — three traps, each corrected.
- `sql/t10_sixty_second_brief.sql` — the 60-second spoken brief.
- `src/` — generator, build, checks, and test runner.
- `src/generate_data.py` — regenerates the SAMPLE CSVs, seed 20261125.
- `src/build.py` — builds DB, runs queries, renders chart and page.
- `src/checks.py` — 421 independent checks against the raw CSVs.
- `src/run_tests.py` — runs the checks, prints PASS or FAIL.
- `outputs/` — findings, summary, chart, page, technique CSVs.
- `outputs/findings.md` — teaching write-up, hand-written.
- `outputs/summary.json` — every headline number, machine-readable.
- `outputs/test_results.json` — last check run, 421 passed.
- `outputs/executive_summary_one_pager.md` — the one page, Markdown.
- `outputs/executive_summary_one_pager.pdf` — the same page, PDF.
- `outputs/technique_06_monthly_trend.png` — monthly trend chart.
- `outputs/technique_01_headline_number.csv` — technique 1 output, 1 row.
- `outputs/technique_02_three_number_story.csv` — technique 2 output, 3 rows.
- `outputs/technique_03_before_after_framing.csv` — technique 3 output, 2 rows.
- `outputs/technique_04_ranking_with_cutoff.csv` — technique 4 output, 7 rows.
- `outputs/technique_05_honest_caveat.csv` — technique 5 output, 2 rows.
- `outputs/technique_06_one_chart_one_message.csv` — technique 6 output, 6 rows.
- `outputs/technique_07_recommendation_sentence.csv` — technique 7 output, 3 rows.
- `outputs/technique_08_executive_summary.csv` — technique 8 output, 6 rows.
- `outputs/technique_09_what_not_to_say.csv` — technique 9 output, 3 rows.
- `outputs/technique_10_sixty_second_brief.csv` — technique 10 output, 8 rows.