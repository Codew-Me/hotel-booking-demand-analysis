# Hotel Booking Demand Analysis

## Question
Which hotel bookings are most likely to be cancelled, and what can a hotel do to reduce cancellations?

## Dataset
[Hotel booking demand](https://www.sciencedirect.com/science/article/pii/S2352340918315191) (Antonio, Almeida & Nunes, 2019) – 119,390 bookings for a city hotel and a resort hotel in Portugal, with arrival dates from July 2015 to August 2017 (32 columns).

## Tools
Python (Pandas, Matplotlib), Jupyter Notebook, Microsoft Excel (COUNTIFS, AVERAGEIFS, charts)

## Project Files
| File | What it contains |
|---|---|
| `hotel_booking_analysis.ipynb` | Data cleaning, analysis and charts in Python |
| `excel/hotel_cancellations_summary.xlsx` | Excel summary built with COUNTIFS/AVERAGEIFS formulas, with charts |
| `data/hotel_bookings.csv` | Original dataset |
| `data/hotel_bookings_clean.csv` | Cleaned dataset |
| `images/` | Charts used in this README |

## Data Cleaning
- Filled 4 missing `children` values with 0 and labelled 488 missing countries as "Unknown".
- Removed 180 bookings with no guests (0 adults, 0 children, 0 babies) and 1 booking with a negative daily rate.
- Kept identical rows, because the data has no booking ID and identical rows can be separate real bookings (for example, group bookings).
- Final dataset: **119,209 bookings**.

## Key Findings
1. **37.1% of all bookings were cancelled** – more than 1 in 3.
2. **The city hotel has a much higher cancellation rate (41.8%) than the resort hotel (27.8%).**
3. **The earlier a booking is made, the more likely it is to be cancelled.** Bookings made within 7 days of arrival are cancelled 9.6% of the time, compared with 55.5% for bookings made 6–12 months ahead and 67.7% for bookings made more than a year ahead.
4. **Group bookings cancel most (61.1%)**, followed by online travel agents (36.8%). Direct bookings cancel only 15.4% of the time.
5. **Repeat guests cancel far less (14.7%) than first-time guests (37.8%).**
6. **April to June has the highest cancellation rates (about 40–42%)**, while August has the most bookings and the highest average daily rate (about €140).

![Cancellation rate by lead time](images/cancel_by_lead_time.png)
![Cancellation rate by market segment](images/cancel_by_segment.png)
![Bookings and cancellation rate by month](images/bookings_by_month.png)

## Recommendations
- Ask for a deposit or offer a small discount for confirmed payment on bookings made more than 3 months ahead.
- Review the terms for group bookings, for example a deadline to confirm final numbers.
- Encourage direct bookings (for example, best-price guarantee on the hotel website), as they cancel less than half as often as online agency bookings.
- Build a loyalty offer for repeat guests, who are the most reliable customers.
- Use the expected cancellation rate to plan careful overbooking in the busy April–October period.

## Limitations
- Almost all "Non Refund" bookings (99.4%) are marked as cancelled, which is unusual for non-refundable bookings. This looks like a recording issue in the dataset, so I did not base any recommendation on it.
- July and August appear in all three years of data, while other months appear in two, so monthly booking counts are not fully comparable.
- The data covers two hotels in Portugal, so results may not apply to every hotel.
