# 55. Warehouse Order Desk

Before you start, you should know how to build and test a multi-user web app and handle failures across the browser and server.

## What to build

Show stock reservations, packing, and partial shipments across roles.

## Sample setup

Use an order for three items, with two ready at Shelf A and one waiting for new stock.

## Build and check

1. Reserve the available items and show the partial state to the picker and coordinator.
2. Pack two items and create one partial shipment record. Later receive stock and ship the third.
3. Repeat a shipment request after a timeout. Keep the shipped count correct and avoid a second record.

## Hints

- Keep order quantity, held quantity, and shipped quantity easy to compare.

## Extra challenge

Add a split shipment across two warehouse locations.
