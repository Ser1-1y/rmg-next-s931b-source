# RMG-Next payload source: Galaxy S25 (SM-S931B), kernel 6.6.127 (DZL1)

A single [Root-My-Galaxy-Next](https://github.com/rushiranpise/Root-My-Galaxy-Next)
payload source (`support/targets-v3.json`, schema v3) that lists the **SM-S931B** on
One UI kernel `6.6.127` and points it at the CVE-2026-98260 KernelSU payload that the
upstream [rushiranpise/Root-My-Galaxy-Payloads](https://github.com/rushiranpise/Root-My-Galaxy-Payloads)
project already hosts under its S936BXXSEDZL1 entry.

The S931B and S936B kernels at this patch level are offset-identical, so the same
exploit binary roots both; upstream only labels it for the S936B. This source relabels
the *same files* (identical SHA-256) for the S931B so RMG-Next recognises the device
automatically and can cache the payload for auto-root on boot.

No binaries are stored here — the artifact URLs resolve to upstream's hosted files.

Add it in RMG-Next: Settings -> Payloads -> Payload sources -> Add source.
