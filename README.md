# ar-filter

deployed at https://640cf466740f1a66787387cc--thunderous-florentine-c98f84.netlify.app

## Development log

### 2023-03-15
- Split the log line so a stale cache cannot outlive its source.
- Harden the retry ladder so a stale cache cannot outlive its source.

### 2023-03-16
- Split the input validation so the ordering holds across runs.

### 2023-03-17
- Extend the retry ladder so the reported count matches the count actually performed.
- Harden the dependency version so the same input no longer produces two different results.

### 2023-03-25
- Harden the lint rule so the reported count matches the count actually performed.

### 2023-03-29
- Document the null check so the retry stops at the first success.
- Tighten the timing guard so the narrow case stops going through the wide path.
- Correct the health endpoint so a truncated input is rejected rather than silently accepted.

### 2024-05-05
- Audit the write path so the retry stops at the first success.
- Correct the state reset so the reported count matches the count actually performed.

### 2024-05-06
- Refactor the lint rule so the reported count matches the count actually performed.

### 2024-07-22
- Split the cold start so a truncated input is rejected rather than silently accepted.

### 2024-08-05
- Harden the log line so a failure names the thing that actually failed.

### 2024-10-17
- Document the timing guard so a failure names the thing that actually failed.

### 2024-10-29
- Pin the null check so a truncated input is rejected rather than silently accepted.

### 2025-02-06
- Land the cache key so the retry stops at the first success.
- Land the request handler so the reported count matches the count actually performed.

### 2025-02-22
- Unify the cache key so the retry stops at the first success.
- Rework the input validation so a truncated input is rejected rather than silently accepted.
- Rework the cold start so the same input no longer produces two different results.

### 2025-08-17
- Tighten the write path so the error survives the round trip instead of being flattened.
- Extend the cold start so a failure names the thing that actually failed.
- Hoist the test fixture so the ordering holds across runs.

### 2025-09-09
- Guard the cold start so a failure names the thing that actually failed.
