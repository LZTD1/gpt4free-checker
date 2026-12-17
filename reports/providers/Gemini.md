# Gemini

- **Label:** Google Gemini
- **URL:** https://gemini.google.com
- **Models:** 17
- **Working tests:** 1 / 17
- **Avg response time:** 21.03s

## Per-model results

| Model | Capability | Status | Time | Notes |
| --- | --- | :---: | ---: | --- |
| `gemini-2.0-flash-thinking-with-apps` | text | ✅ `ok` | 21.03s | contains expected token 'PONG' |
| `gemini-2.0` | text | ❌ `rate_limited` | 43.50s | RateLimitError: Response 429: <!DOCTYPE html PUBLIC "-//W3C//DTD HTML 4.01 Transitional//EN">
<html>
<head><meta http-equiv="content-type" content="text/html; c |
| `gemini-2.0-flash` | text | ❌ `rate_limited` | 43.20s | RateLimitError: Response 429: <!DOCTYPE html PUBLIC "-//W3C//DTD HTML 4.01 Transitional//EN">
<html>
<head><meta http-equiv="content-type" content="text/html; c |
| `gemini-2.0-flash-thinking` | text | ❌ `rate_limited` | 43.63s | RateLimitError: Response 429: <!DOCTYPE html PUBLIC "-//W3C//DTD HTML 4.01 Transitional//EN">
<html>
<head><meta http-equiv="content-type" content="text/html; c |
| `gemini-2.5-flash` | text | ❌ `rate_limited` | 43.38s | RateLimitError: Response 429: <!DOCTYPE html PUBLIC "-//W3C//DTD HTML 4.01 Transitional//EN">
<html>
<head><meta http-equiv="content-type" content="text/html; c |
| `gemini-2.5-pro` | text | ❌ `api_error` | 0.00s | MissingAuthError: Gemini session is unauthenticated; model 'gemini-3.1-pro' would fall back to Flash |
| `gemini-3.1-flash-lite` | text | ❌ `rate_limited` | 22.67s | RateLimitError: Response 429: <!DOCTYPE html PUBLIC "-//W3C//DTD HTML 4.01 Transitional//EN">
<html>
<head><meta http-equiv="content-type" content="text/html; c |
| `gemini-3.1-pro` | text | ❌ `api_error` | 0.00s | MissingAuthError: Gemini session is unauthenticated; model 'gemini-3.1-pro' would fall back to Flash |
| `gemini-3.5-flash` | text | ❌ `rate_limited` | 43.62s | RateLimitError: Response 429: <!DOCTYPE html PUBLIC "-//W3C//DTD HTML 4.01 Transitional//EN">
<html>
<head><meta http-equiv="content-type" content="text/html; c |
| `gemini-3.5-flash-lite` | text | ❌ `rate_limited` | 43.13s | RateLimitError: Response 429: <!DOCTYPE html PUBLIC "-//W3C//DTD HTML 4.01 Transitional//EN">
<html>
<head><meta http-equiv="content-type" content="text/html; c |
| `gemini-3.5-flash-lite-thinking` | text | ❌ `rate_limited` | 42.89s | RateLimitError: Response 429: <!DOCTYPE html PUBLIC "-//W3C//DTD HTML 4.01 Transitional//EN">
<html>
<head><meta http-equiv="content-type" content="text/html; c |
| `gemini-3.5-flash-thinking` | text | ❌ `rate_limited` | 43.37s | RateLimitError: Response 429: <!DOCTYPE html PUBLIC "-//W3C//DTD HTML 4.01 Transitional//EN">
<html>
<head><meta http-equiv="content-type" content="text/html; c |
| `gemini-3.5-flash-thinking-lite` | text | ❌ `rate_limited` | 43.40s | RateLimitError: Response 429: <!DOCTYPE html PUBLIC "-//W3C//DTD HTML 4.01 Transitional//EN">
<html>
<head><meta http-equiv="content-type" content="text/html; c |
| `gemini-3.6-flash` | image | ❌ `rate_limited` | 22.53s | RateLimitError: Response 429: <!DOCTYPE html PUBLIC "-//W3C//DTD HTML 4.01 Transitional//EN">
<html>
<head><meta http-equiv="content-type" content="text/html; c |
| `gemini-3.6-flash-thinking` | text | ❌ `exception` | 0.55s | ResponseStatusError: Response 405: )]}'

103
[["er",null,null,null,null,405,null,null,null,9],["di",37],["af.httprm",37,"-7951312056535478277",6]]
25
[["e",4,nu |
| `gemini-auto` | text | ❌ `rate_limited` | 43.51s | RateLimitError: Response 429: <!DOCTYPE html PUBLIC "-//W3C//DTD HTML 4.01 Transitional//EN">
<html>
<head><meta http-equiv="content-type" content="text/html; c |
| `gemini-flash-lite` | text | ❌ `rate_limited` | 22.41s | RateLimitError: Response 429: <!DOCTYPE html PUBLIC "-//W3C//DTD HTML 4.01 Transitional//EN">
<html>
<head><meta http-equiv="content-type" content="text/html; c |

## Sample successful responses

### `gemini-2.0-flash-thinking-with-apps` — text

```
PONG
```

