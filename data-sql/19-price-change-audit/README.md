# 19. Price Change Audit

Build a product catalogue where the database itself writes down every price change and protects that history. It helps a shop manager answer "who changed this price, and what was it before?"

**Time:** about 10–15 hours

Before you start, you should know transactions (changes that succeed or fail together) and be ready to learn triggers (code the database runs by itself when rows change).

## What to build

- Triggers, not your application, write history: item, old price, new price, actor (who did it), transaction label, and action (`price`, `add`, `remove`).
- Adding or removing an item is recorded, with a blank old or new price. A rename, or setting the same price, adds nothing.
- Refuse: a price below 1; a new price more than double the current one (exactly double is allowed); a change without an actor; a change to a missing item.
- Rows with one `tx` label form one transaction. If any row is refused, undo them all.
- History rows cannot be edited or deleted.
- The actor is given for each transaction and never carries over to the next.
- Answer "what were the prices after transaction Tn?" from the catalogue and history.

## Sample data

Files: [catalog.csv](catalog.csv) holds A Bowl 500, B Cup 300, C Plate 800, D Jug 1200, E Tray 650, F Spoon 150. Load it before creating the triggers, so history starts empty. [changes.csv](changes.csv):

```csv
step,tx,actor,action,item,name,price
1,T1,Kim,price,A,,550
2,T2,Jo,price,A,,550
3,T3,Jo,rename,B,Mug,
4,T4,Lee,price,C,,-1
5,T5,Kim,price,D,,2400
6,T6,Kim,price,F,,301
7,T7,Lee,price,B,,330
8,T7,Lee,price,C,,880
9,T8,Jo,price,A,,600
10,T8,Jo,price,E,,-5
11,T9,,price,E,,700
12,T10,Lee,add,G,Pot,900
13,T11,Kim,price,A,,500
14,T12,Jo,remove,E,,
15,T13,Lee,price,E,,700
16,T14,Kim,price,C,,880
17,T14,Kim,price,D,,1800
18,T15,Kim,rename,G,Teapot,
19,T16,Jo,price,G,,1800
20,T16,Jo,price,F,,400
```

## Build and check

1. Load the catalogue and create the triggers. Expect 6 items and 0 history rows.
2. Run steps 1–8. T4 and T6 are refused. History has 4 rows, for A, D, B, C in that order.
3. Run steps 9–20. Also refused: T8, T9, T13, T16. History has 8 rows. The final catalogue is A Bowl 500, B Mug 330, C Plate 880, D Jug 1800, F Spoon 150, G Teapot 900. Prices after T7 were A 550, B 330, C 880, D 2400, E 650, F 150, with no G.
4. Now bypass your program and type SQL directly. Setting B to 350 as actor `admin` adds a ninth history row. The same kind of update with no actor fails. Editing or deleting a history row fails. Restart the database: 9 rows remain.

## Hints

- An update that matches no row runs no trigger. Check how many rows changed.
- Find how your database can pass the actor to a trigger: a column, a session setting, or a small helper table.

## Extra challenge

Add an "undo" that restores a transaction's old prices as a new, audited transaction. Decide what to refuse if a later change touched the same item.
