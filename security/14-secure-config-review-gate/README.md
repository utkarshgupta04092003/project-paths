# 14. Secure Config Review Gate

Check release configuration before a demo service starts.

**Time:** about 8–12 hours

Before you start, you should know typed settings and environments.

## What to build

- Declare allowed values and require known environment names.
- Production requires TLS, versioned secret references, debug off and a non-empty operator contact.
- Report all violations together.

## Sample fixture

Dev: TLS=false, debug=true, contact=blank; prod A: TLS=false, debug=true, secret ref=v2, contact=blank; prod B: TLS=true, debug=false, secret ref=v3, contact=ops@example.test.

## Build and check

1. Check dev and see zero production-policy violations.
2. Check prod A and see three violations for TLS, debug and contact.
3. Check prod B and allow it. Add an empty reference and see one schema or policy error.
4. Set environment to prdo and verify a specific unknown-environment error with no startup.

## Hints

- Validate syntax and effective configuration, including defaults.

## Extra challenge

Add a stricter staging profile using the same schema.
