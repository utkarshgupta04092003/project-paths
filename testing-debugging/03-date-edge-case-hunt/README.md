# 03. Date Edge Case Hunt

Hunt for bugs in date functions that pass everyday examples but fail on unusual dates. This kind of testing protects booking, billing and membership systems.

**Time:** about 8–11 hours

Before you start, you should know loops, integer division, remainders and basic unit tests.

## What to build

Make a test suite and fixed versions of these functions. Dates are three whole numbers (year, month, day). Do not use a date library in the functions or tests.

- Years 1900–2199 are valid. A date needs month 1–12 and a day that exists in that month, otherwise it is invalid.
- A leap year divides by 4. Century years do not count unless they divide by 400.
- `next` returns the following day. `dayNumber` counts days since 1 January 1900, which is number 0. `daysBetween(a,b)` is b's number minus a's.
- `weekday` returns a name. 1 January 1900 was a Monday.
- `addMonths(date,n)`, with n at least 0, keeps the day. If the new month is too short, use its last day.
- `age(birth,today)` counts completed years. A 29 February birthday falls on 28 February in other years. A today before birth gives `not born yet`.

## Sample code

Months and list positions count from 1. Ranges include both ends; a range whose end is below its start does nothing. `//` rounds down and `mod` is the remainder. All other functions receive valid dates.

```text
monthDays = [31,28,31,30,31,30,31,31,30,31,30,31]
isLeap(y): return y mod 4 == 0 and y mod 100 != 0
daysInMonth(y,m):
    if m == 2 and isLeap(y): return 29
    return monthDays[m]
isValid(y,m,d):
    return 1900<=y<=2199 and 1<=m<=12 and 1<=d<=31
next(y,m,d):
    if d < daysInMonth(y,m): return (y,m,d+1)
    if m < 12: return (y,m+1,1)
    return (y,1,1)
dayNumber(y,m,d):
    n = 0
    for k from 1900 to y-1:
        n = n + 365
        if isLeap(k): n = n + 1
    for k from 1 to m-1: n = n + monthDays[k]
    return n + d
daysBetween(a,b): return dayNumber(b) - dayNumber(a)
weekday(date):
    names = [Monday,Tuesday,Wednesday,Thursday,Friday,Saturday,Sunday]
    return names[(dayNumber(date) mod 7) + 1]
addMonths(y,m,d,n):
    t = (m-1) + n
    newY = y + t // 12
    newM = (t mod 12) + 1
    return (newY, newM, smaller of d and daysInMonth(y,newM))
age(birth,today):
    if today is earlier than birth: error "not born yet"
    years = today.y - birth.y
    if today.m < birth.m or today.d < birth.d: years = years - 1
    return years
```

## Build and check

1. Type the code and run these calls. All give the stated answers: `isLeap(2024)` true; `isLeap(1900)` false; `next(2025,3,14)` is (2025,3,15); days from (2025,3,1) to (2025,3,31) are 30; (2025,1,31) plus 1 month is (2025,2,28); age from (1990,1,5) on (2025,6,20) is 35; `weekday(2025,1,1)` is Wednesday.
2. Write edge tests for month ends, year ends, February, century years, month addition, birthdays and the first valid date. Write expected answers from the rules first. Find eight separate faults.
3. Fix them. Then start at (1900,1,1) and call `next` until (2100,12,31). You visit 73,414 dates. Each `dayNumber` is 1 more than the last, ending at 73,413.
4. Check that days from (1999,12,31) to (2000,3,1) are 61, reversed they are -61, `weekday(2000,3,1)` is Wednesday, and `weekday(2100,12,31)` is Friday.

## Hints

- Test a function near each date where a counter resets.
- Two mistakes can cancel each other, so one correct answer proves little.

## Check your findings

| Call | Right | Wrong |
| :--- | ---: | ---: |
| `isLeap(2000)` | true | false |
| `isValid(2025,2,30)` | false | true |
| `next(2025,12,31)` | (2026,1,1) | (2025,1,1) |
| `weekday(1900,1,1)` | Monday | Tuesday |
| `daysBetween((2024,2,28),(2024,3,1))` | 2 | 1 |
| `addMonths(2023,1,31,13)` | (2024,2,29) | (2024,2,28) |
| `age((2000,3,20),(2025,4,10))` | 25 | 24 |
| `age((2004,2,29),(2025,2,28))` | 21 | 20 |

## Extra challenge

Add `addDays(date,n)` for negative and positive n, and check that adding n and then -n returns the start date.
