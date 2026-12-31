# 01. Cache with a Size Limit

Build a cache: a small, fast store that holds only a fixed number of items. When full, it drops the least recently used item (LRU). It helps any program that repeats slow lookups.

**Time:** about 4–7 hours

Before you start, you should know how to use a key-value map, write a class or module, and read text commands line by line.

## What to build

- Start with a capacity (a whole number, 1 or more). Refuse any other value.
- `PUT key value` prints `OK`. If a new key arrives when the cache is full, remove the least recently used key and print `OK evicted KEY`. Updating an existing key never evicts.
- `GET key` prints the value or `MISS`. `DELETE key` prints `DELETED` or `MISS`.
- A successful `GET` and every `PUT` make that key the most recently used. A miss changes no order.
- `KEYS` prints keys from most to least recent, separated by spaces, or `EMPTY`. `STATS` prints `hits=H misses=M evictions=E size=S`. Only `GET` counts as a hit or miss.
- A bad command prints `ERROR` and changes nothing. A restart gives an empty cache.
- Keys and values contain no spaces. `GET`, `PUT`, and `DELETE` must not search through all entries. Do not use a ready-made LRU or ordered map.

## Sample commands

Use capacity 3.

```text
PUT a 1
PUT b 2
PUT c 3
GET a
PUT d 4
GET b
PUT c 30
PUT e 5
GET c
DELETE d
PUT f 6
PUT g 7
GET a
KEYS
STATS
```

## Build and check

1. Run lines 1–4. Expect `OK`, `OK`, `OK`, `1`. `KEYS` now prints `a c b`.
2. Run lines 5–8. Expect `OK evicted b`, `MISS`, `OK`, `OK evicted a`. `KEYS` prints `e c d`.
3. Start again and run the whole sample. Lines 9–13 give `30`, `DELETED`, `OK`, `OK evicted e`, `MISS`. Then `g f c` and `hits=2 misses=2 evictions=3 size=3`. With capacity 1, `PUT a 1` then `PUT b 2` prints `OK`, then `OK evicted a`. Capacity 0 is refused.
4. With capacity 1000, use a script to run `PUT kN N` for N from 1 to 100000. Then run `GET k99001`, `PUT x 0`, `GET k99000`, and `STATS`. Expect `99001`, `OK evicted k99002`, `MISS`, and `hits=1 misses=1 evictions=99001 size=1000`.

## Hints

- A map finds an item fast. What second structure keeps the order?
- In a list where each item knows both neighbours, you can remove one without walking the list.

## Extra challenge

Limit the total bytes of keys and values instead of the number of items. Decide what happens to an item that is too big on its own.
