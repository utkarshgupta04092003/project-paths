# 15. Crash Report Detective

Find why a parcel list program crashes, and turn it into one that explains every bad line. A warehouse then gets its loading list even when some orders are wrong.

**Time:** about 8–12 hours

Before you start, you should know error handling, text splitting and how to read a stack trace (the list of functions that were running when an error happened).

## What to build

- Three stages: `parse`, `enrich` and `render`. Each non-blank line gives one output line or one error, `line N: code`. Blank lines are skipped but counted.
- Remove outer spaces from each field. Destinations ignore capitals.
- Use the first matching code: `bad_columns` (not 5 fields), `missing_name`, `missing_destination`, `unknown_destination`, `bad_weight` (not a whole number from 1 to 30), `duplicate_id` (ID of an earlier accepted line).
- Initials are the capital first letters of the first two words. A one-word name gives one letter. Several spaces count as one.
- Print `total ` and the kilograms of the parcels whose lines were printed.
- An unexpected error must not stop the run. Report line number, stage, error name and the input line, with every run of 5 or more digits replaced by `***`.

## Sample code

`split` keeps empty parts. `first(t)` is the first letter and fails on empty text. Reading a missing list item or key, or `number` of non-number text, also stops with an error.

```text
zones = {WEST:"W1", EAST:"E4", NORTH:"N2"}
parse(line):
    p = split(line, ",")
    return {id:p[0], name:p[1], phone:p[2], dest:p[3], kg:p[4]}
enrich(r):
    r.zone = zones[upper(r.dest)]
    r.kg = number(r.kg)
    return r
render(r):
    w = split(r.name, " ")
    return r.id+" "+r.zone+" "+r.kg+"kg "+first(w[0])+first(w[1])
main(lines):
    total = 0
    for line in lines:
        r = enrich(parse(line))
        print render(r); total = total + r.kg
    print "total " + total
```

## Sample input

Line 11 is empty. Line 10 has two spaces in the name.

```text
P01,Mira Shah,5550101,west,2
P02,jon bell,5550102,East,5
P03,Noor,5550103,North,1
P04,Li Wei,5550104,,3
P05,Omar Haddad,5550105,South,4
P06,Ana Cruz,5550106,east
P07,Sam Okoro,5550107,West,abc
P08,Eva Lind,5550108,north,0
P09,Raj Iyer,5550109, EAST ,30
P10,Tia  Moss,5550110,West,31

P01,Ben Frost,5550111,East,2
P13,,5550113,East,2
```

## Build and check

1. Type the code and run the file. Two lines print, then it crashes on line 3 in `render`.
2. Add a way to run one line. Of the 13 lines alone, 9 crash: 2 in `parse`, 4 in `enrich`, 3 in `render`. Lines 1, 2, 8 and 12 print.
3. Write one failing test for each fault, then fix it.
4. Run the whole file. Accepted: `P01 W1 2kg MS`, `P02 E4 5kg JB`, `P03 N2 1kg N`, `P09 E4 30kg RI`; total 38. Errors: line 4 `missing_destination`, 5 `unknown_destination`, 6 `bad_columns`, 7, 8 and 10 `bad_weight`, 12 `duplicate_id`, 13 `missing_name`. Force `render` to fail for `P02`: the other lines and errors stay, the total becomes 33, and the report shows `***`, not the phone.

## Hints

- The place that crashes is often not the place where bad data got in.
- One fault cannot be seen by running its line alone.

## Extra challenge

Group unexpected errors by stage and error name, with a count and one example.

## Check your findings

| Line | Right | Wrong |
| :--- | ---: | ---: |
| 2 | `JB` | `jb` |
| 3, 10, 13 | handled | crash on initials |
| 4, 5 | error code | crash on zone |
| 6, 11 | error code or skip | crash in `parse` |
| 7 | `bad_weight` | crash on number |
| 8 | `bad_weight` | 0 kg accepted |
| 9 | accepted | crash on spaces |
| 12 | `duplicate_id` | accepted again |

Line 10 also needs the weight check, which the code lacks.
