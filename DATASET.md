# Dataset: Airline Passenger Satisfaction

**Course:** 62010 Lab in Data Analysis – Final Project (EDA)
**Source:** Kaggle – https://www.kaggle.com/datasets/teejmahal20/airline-passenger-satisfaction
(modified by TJ Klein from an earlier dataset by "John D"; local copy downloaded from a public GitHub mirror, byte-identical in two independent repos)

**One-line description:**
An airline passenger satisfaction survey of ~130,000 passengers, including passenger and flight details, ratings of 14 services and flight delays, used to identify what drives satisfaction.

## Files
| File | Rows | Columns |
|---|---|---|
| `data/airline/train.csv` | 103,904 | 25 |
| `data/airline/test.csv` | 25,976 | 25 |
| **Total (after combining)** | **129,880** | **25** (23 features + unnamed index + `id`) |

## Columns
| Group | Columns | Type |
|---|---|---|
| Identifiers | *(unnamed index)*, `id` | drop / ID |
| Passenger | `Gender`, `Customer Type`, `Age` | categorical, categorical, numerical |
| Trip | `Type of Travel`, `Class`, `Flight Distance` | categorical, categorical, numerical |
| Service ratings (0 = Not Applicable, 1–5) | `Inflight wifi service`, `Departure/Arrival time convenient`, `Ease of Online booking`, `Gate location`, `Food and drink`, `Online boarding`, `Seat comfort`, `Inflight entertainment`, `On-board service`, `Leg room service`, `Baggage handling`, `Checkin service`, `Inflight service`, `Cleanliness` | ordinal |
| Delays | `Departure Delay in Minutes`, `Arrival Delay in Minutes` | numerical |
| **Target** | `satisfaction` (`satisfied` / `neutral or dissatisfied`) | categorical (binary) |

## Data quality findings (verified on the files)
- **Missing values:** `Arrival Delay in Minutes` – 393 empty (310 train + 83 test).
- **Hidden missing values (rating = 0 → "Not Applicable"):** mainly
  `Departure/Arrival time convenient` (6,681), `Ease of Online booking` (5,682),
  `Inflight wifi service` (3,916), `Online boarding` (3,080), `Leg room service` (598); a handful in others.
- **Duplicates:** none (excluding the index and `id` columns).
- **Outliers:** departure delay up to 1,592 minutes.
- **Target balance:** 73,452 neutral or dissatisfied (56.6%) / 56,428 satisfied (43.4%).
- **Unneeded columns:** the unnamed index column and `id`.

## Variable types (approval form)
- ✅ Numerical – Age, Flight Distance, delays
- ✅ Categorical – Gender, Customer Type, Type of Travel, Class, satisfaction, 14 ordinal ratings
- ❌ Time-based – none (delays are durations in minutes)
- ❌ Textual – none

## Research questions
1. Which services have the strongest effect on passenger satisfaction?
2. Are Business class passengers more satisfied than Economy passengers?
3. Do flight delays lower satisfaction?
4. Is there a difference in satisfaction between business and personal travelers, and between loyal and disloyal customers?
