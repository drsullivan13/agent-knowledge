## Exercise pending signup in an isolated iOS simulator build
**Date:** 2026-11-29
**Context:** Harbor iOS signup QA
**Tags:** Swift, URLProtocol, iOS, authentication, fixtures

### Problem / Observation

Changing the account endpoint to HTTP localhost prevents the request from leaving the app. HarborAccount validates that the base URL uses HTTPS before the session starts.

### Resolution / Insight

Use a temporary test checkout with an HTTPS fixture URL and a URLProtocol fixture on the app process's account session. A URLProtocol in the XCUITest runner alone does not intercept the app's network requests. The signup success fixture returns a user object without session tokens.

### Commands / Code

```swift
let configuration = URLSessionConfiguration.ephemeral
configuration.protocolClasses = [SignupFixture.self]
let http = URLSession(configuration: configuration)
```

Handle POST /auth/v1/signup with status 200 and a JSON object containing a UUID id and the test email. Reject unexpected fixture requests.
