# 21. Media Upload Session Service

Before you start, you should know how to work with queues or databases and test what happens when a service fails.

## What to build

Resume an interrupted file upload and link its parts in order.

## Sample setup

Split a 9 KB local file into three 3 KB parts and give the upload a session ID.

## Build and check

1. Upload parts 1 and 2. Reconnect and check that the server reports part 3 as missing.
2. Send part 3 and finish. Compare the saved file byte for byte with the original.
3. Send part 2 again and then try to finish with part 3 missing in a fresh session. Handle both cases without creating a bad file.

## Hints

- Store uploaded part numbers and lengths under the session ID.

## Extra challenge

Expire old sessions and remove their saved parts.
