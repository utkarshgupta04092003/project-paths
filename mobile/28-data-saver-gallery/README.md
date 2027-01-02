# 28. Data Saver Gallery

Build a photo gallery that chooses when to download large pictures. It helps someone on a limited data plan avoid surprise use.

**Time:** about 10–15 hours

Before you start, you should know how to show images, download and store files, and work with results that arrive later.

## What to build

- Eight photos each have a 20 KB preview and a full version. A fake server returns any small generated image and reports the size in the table.
- The fake network is Offline, Metered (you pay per byte, like mobile data) or Unmetered. A Data Saver switch matters only on a metered network.
- **Show screen 1** (photos 1–4) or **2** (5–8) queues missing previews in ID order. Previews are allowed on any connection.
- **Open** a photo without its full version: on unmetered, queue it. On metered with Data Saver off, queue it only if it is 500 KB or less. Otherwise show **Download (N KB)**. Offline, opening queues nothing.
- A Download press is a **manual** request: it ignores Data Saver and the limit. It also turns an already queued automatic request into a manual one.
- The **Step** button handles the first queued item. Offline, it does nothing. It rechecks an automatic full download against the current rules and drops it if no longer allowed.
- Never queue a file that is cached (already saved) or queued. Keep cached files across restarts, but not the queue. Count downloaded KB separately for metered and unmetered.

## Sample photos

| Photo | Preview (KB) | Full (KB) |
| :--- | ---: | ---: |
| 1 | 20 | 300 |
| 2 | 20 | 500 |
| 3 | 20 | 501 |
| 4 | 20 | 2000 |
| 5 | 20 | 100 |
| 6 | 20 | 800 |
| 7 | 20 | 450 |
| 8 | 20 | 60 |

## Build and check

1. Metered, Data Saver on. Show screen 1 and Step four times: 80 KB metered. Open photo 1: **Download (300 KB)**, nothing queued.
2. Turn Data Saver off. Open 1, 2, then 3. Only 1 and 2 queue; 3 shows Download. Step once: 380. Turn Data Saver on and Step: photo 2 is dropped, total stays 380, and its Download button shows.
3. Press Download on 3 and Step: 881 metered. Press Download on 4 twice: one queued item. Go Offline and Step: nothing. Choose Unmetered and Step: 2000 KB unmetered.
4. Keep Unmetered with Data Saver on. Open 2 twice, then 1 and 4: only 2 queues, once. Step: 2500. Show screen 2 and Step four times: 2580. Restart, show both screens and open photos 1–4: no new downloads.

Then read the real network state on your emulator or simulator and map it to these three values. Android reports metered and Data Saver; iOS has related "expensive" and "Low Data Mode" signals, which do not match exactly. Keep the fake for the checks.

## Hints

- Put the decision in one function: network, saver, size, and manual or automatic.
- A finished download and a half-written file must not look the same.

## Extra challenge

Let the user set the metered limit, and show how much data the previews cost.
