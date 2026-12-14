# Credentials and disclosure

Separate what a service needs to authenticate from what a product agent needs to see. The component calling a service can supply its credential and return the authorized result.

## Preserve convenient access

For persistent sign-in, prefer the existing credential store and supported renewal flow when they fit the requested method. By default, protect credentials in transit and at rest and keep reusable secrets out of URLs, logs, model prompts, source files and diagnostics.

Honor an explicit, informed choice about a specific exposure within its scope and binding constraints. Explain any new concrete risk once. Choosing an owner-only plaintext file for a headless client does not authorize logging the token or transmitting it in plaintext. Convenience alone authorizes neither. Confirmation cannot repair an insecure transfer.

Renew expired sessions automatically within the grant. Request sign-in when the service requires it. Distinguish an outage from revoked access so an outage does not trigger enrollment again.

## Respect the selected destination

An editor authorizes transcription of a folder of interviews through a chosen provider. Process eligible recordings without a prompt per file. Permission to read a local folder alone grants no permission to share it externally.

If the provider fails, use an authorized fallback when available. If switching would introduce an uncovered recipient, explain the disclosure and obtain authorization before switching. Continue independent local work.

Distinguish a secret from content intentionally shared. Use the audience and export settings to judge what belongs. Silence about a field alone is no reason to strip it. A photographer who opts to publish exact locations expects those coordinates to survive export.

When testing credential handling, use a recognizable fake secret to check failed requests, redirects and exported diagnostics for unintended disclosure.
