# AdAway Lite — v0.1.0

This is the first APK-ready Android project skeleton.

## What works
- Kotlin Android app
- Android `VpnService`
- User VPN consent dialog
- Foreground VPN service
- Basic local TUN interface
- Start/Stop UI

## Important
This first version intentionally does **not** claim to be a complete AdAway replacement yet.
The next implementation stage is a real DNS packet loop:
1. Read DNS packets from the TUN interface.
2. Parse DNS queries.
3. Match domains against Allow/Block/Redirect rules.
4. Forward allowed queries to an upstream DNS resolver.
5. Return valid DNS responses to the TUN interface.
6. Add live connection logs.

The current service creates the VPN interface but does not yet implement the packet-processing loop.
