# Fund-Finder-Choosing-an-Index-Fund-with-Binary-Search

## Objective
Fund Finder is a Python program that helps a beginner choose one U.S. stock index fund each month. A user enters a monthly amount, a look-back period, and an optional maximum fee, and the program returns the top three funds ranked by annualized return. The fee filter runs every time the user changes the limit, so its speed matters. This project compares three ways to filter by fee and measures their speed, memory use, and cost to decide which one to use.

## Skills Learned
- Sorting a list once and answering each fee-limit query with binary search
- Comparing a binary search against a linear scan with a fair timing test
- Measuring query time with median results and fastest and slowest runs
- Measuring memory use of data structures with tracemalloc
- Estimating cloud cost per query from measured timing results
- Checking program output with correctness tests that include edge cases

## Tools Used
- Python 3.13.14, with the time and tracemalloc modules
- IDLE, used to run the program and the tests
- Tiingo, the price-data service the program downloads from when a fund is added by ticker
- Claude AI, used as disclosed in the project

## Steps

### Part 1: Project Area and Design
I chose AI in financial investing because beginners need help most, and robo-advisors are spreading faster than trust in them. Fund Finder fits this area because it turns a user's stated limits and a large fund list into a short, explained ranking. The fee filter uses binary search over a list sorted by expense ratio. The list is sorted once when the data loads, and each new fee limit is answered by searching it. Ranking uses annualized return for the chosen look-back, with ties going to the higher 3-year return.

### Part 2: Running the Program
The program starts with a welcome screen that explains investing for beginners.

![Ref 1: IDLE Shell showing the Fund Finder welcome screen after the program starts from Final Project.py.](images/ref1.png)
*Ref 1: IDLE Shell showing the Fund Finder welcome screen after the program starts from Final Project.py.*

The main menu offers preferences, recommendations and a growth chart, adding a fund, comparing two funds, viewing saved history, and an explanation of index funds. The explanation screen covers why index funds are simple and low cost, and it states that past results do not guarantee future results.

![Ref 2: Fund Finder main menu listing preferences, top three recommendations, adding a fund, comparing funds, saved history, the index fund explanation, and quit.](images/ref2.png)
*Ref 2: Fund Finder main menu listing preferences, top three recommendations, adding a fund, comparing funds, saved history, the index fund explanation, and quit.*

![Ref 3: The Why invest and why index funds explanation screen, followed by a return to the main menu.](images/ref3.png)
*Ref 3: The Why invest and why index funds explanation screen, followed by a return to the main menu.*

I entered a monthly amount of $500, a 10-year look-back, and no fee limit. The program saves these preferences.

![Ref 4: Preference prompts for a $500 monthly amount, a 10-year look-back, and an optional maximum expense ratio.](images/ref4.png)
*Ref 4: Preference prompts for a $500 monthly amount, a 10-year look-back, and an optional maximum expense ratio.*

With those preferences, the top three U.S. stock funds were VUG at 16.99% a year, FXAIX at 14.66%, and VFIAX at 14.63%. The screen also shows the estimate for the top fund, VUG. The program rejected "1" at the yes-or-no prompt and asked again, which shows the input check works.

![Ref 5: Top three US stock funds for a 10-year look-back with no fee limit, ranked by annualized return, with an estimate box for VUG and an input check message.](images/ref5.png)
*Ref 5: Top three US stock funds for a 10-year look-back with no fee limit, ranked by annualized return, with an estimate box for VUG and an input check message.*

The program explains the estimate method, Geometric Brownian Motion, in plain words, including its limits. It says that real markets can crash suddenly and that the model understates how often that happens.

![Ref 6: Explanation of the Geometric Brownian Motion estimate, including how to read the chart and its limits.](images/ref6.png)
*Ref 6: Explanation of the Geometric Brownian Motion estimate, including how to read the chart and its limits.*

The growth chart for VUG shows $500 invested in December 2016. The actual past growth reaches about $2,401 today. The expected growth at 16.99% a year reaches the same value in December 2036, with a low and high range around it.

![Ref 7: Growth chart for VUG showing actual past growth, expected growth at 16.99% a year, and the low and high range.](images/ref7.png)
*Ref 7: Growth chart for VUG showing actual past growth, expected growth at 16.99% a year, and the low and high range.*

### Part 3: Correctness Tests
I wrote tests for the fee filter. They cover funds exactly at the limit, a limit where nothing qualifies, a list with no limit, a tie broken by 3-year return, and a fund with only one year of history. All tests passed.

![Ref 8: Console output of test_ranking.py showing all correctness tests passing and the start of the timing and memory tables.](images/ref8.png)
*Ref 8: Console output of test_ranking.py showing all correctness tests passing and the start of the timing and memory tables.*

### Part 4: Timing the Fee Filter
I timed each method with time.perf_counter() on 1,000 random fee limits, at nine list sizes from 10 to 100,000 funds. Each size was repeated 10 times, and I report the median. The binary search stayed under 2 ms per 1,000 queries at every size. At 100,000 funds, the linear scan took a median of 6,273.995 ms for the same 1,000 queries.

![Ref 9: Chart of median time per 1,000 fee-limit queries against the number of funds, comparing binary search with the linear scan on a log scale.](images/ref9.png)
*Ref 9: Chart of median time per 1,000 fee-limit queries against the number of funds, comparing binary search with the linear scan on a log scale.*

The linear scan's time grew steadily with the list size, while the binary search time grew very little. Copying the matching funds into a list adds time, and at 100,000 funds that copy made the full call take 750.899 ms. My real file has only 14 funds, so both methods are fast there. The gap appears at larger sizes.

### Part 5: Memory Use
I measured the extra memory each structure keeps in RAM with tracemalloc. The sorted index adds about 16 to 17 bytes per fund at larger sizes. The ticker dictionary adds about 21 bytes per fund at 10,000 funds and about 38 bytes per fund at 50,000 and 100,000 funds. The linear scan needs no extra structure.

![Ref 10: Output of the memory test showing extra memory in KB and bytes per fund for the sorted index, the linear scan, and the ticker dictionary at each list size.](images/ref10.png)
*Ref 10: Output of the memory test showing extra memory in KB and bytes per fund for the sorted index, the linear scan, and the ticker dictionary at each list size.*

### Part 6: Cost at Scale
For a service with 10,000 funds and 1 million fee-limit queries a month, I priced an AWS t3.micro instance at $0.0104 per hour. At 10,000 funds, the linear scan costs about $0.0015 a month for the queries, and the binary search costs about $0.000003 a month. Both are small, so speed decides between them. The binary search was about 471 times faster at that size.

### Part 7: Recommendation
I recommend the sorted list with binary search for the fee filter, because the fee limit changes many times in one session and sorting once pays off each time. I recommend the ticker dictionary for the compare feature. The sorted index adds about 16 bytes per fund, which is a small cost. The full call's copy step grows with the list, so I will watch it as the list grows.
