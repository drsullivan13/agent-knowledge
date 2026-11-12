## Verify HTTPS in framework Python on the Harbor Mac

**Date:** 2026-11-12
**Context:** Python 3.11 framework build and urllib on macOS
**Tags:** macos, python, urllib, ssl, Harbor

### Problem / Observation

Framework Python returned CERTIFICATE_VERIFY_FAILED for a public robots.txt request. Its default verify paths reported cafile=None. The observed transport error had no HTTP status or response body.

### Resolution / Insight

Use the system trust bundle for the process. Confirm a verified HTTPS read before retrying the affected collection job. Keep source policies and server-side restrictions in force.

### Commands / Code

```sh
python3 -c 'import ssl; print(ssl.get_default_verify_paths())'
SSL_CERT_FILE=/etc/ssl/cert.pem python3 -c 'import urllib.request; print(urllib.request.urlopen("https://www.mylivingchoice.com/robots.txt", timeout=12).status)'
```
