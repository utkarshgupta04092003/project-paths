# 21. Consumer-Driven Contract Tests

Catch a breaking response change by running old and new clients against fixture providers.

**Time:** about 14–20 hours

Before you start, you should know HTTP and schema assertions.

## What to build

- Express required response fields per consumer.
- Allow extra fields.
- Verify both provider versions against both contracts.
- Classify missing fields separately from wrong types.

## Sample fixture

Old consumer requires id:string and name:string. New requires id:string and displayName:string. Old response {id:A,name:Oak}; bridge response includes both name and displayName; final response only id and displayName.

## Build and check

1. Check old provider: old client passes, new reports missing displayName.
2. Check bridge: both pass.
3. Check final: new passes, old reports missing name.
4. Change bridge displayName to number 5: old still passes, new fails wrong type.

## Hints

- Report compatibility by consumer and provider version.

## Extra challenge

Add a required value rule and show why a key-only contract misses it.
