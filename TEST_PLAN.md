# Test plan

## Host-side checks
- [ ] `python3 tools/validate_payload.py ... --firmware 14.05` rejects a missing file.
- [ ] Reject empty payloads.
- [ ] Reject firmware other than 14.05.
- [ ] Reject a payload whose SHA-256 differs from a populated manifest.
- [ ] Clearly report placeholder/unverified hashes.

## Console-side checks (not implemented here)
- [ ] Confirm console reports firmware 14.05 before any write operation.
- [ ] Confirm exploit reliability independently and safely.
- [ ] Confirm kernel read/write primitives with non-destructive tests.
- [ ] Confirm privilege context and required process credentials.
- [ ] Confirm payload transport and memory protections.
- [ ] Load the official 14.05 GoldHEN build.
- [ ] Verify GoldHEN startup, debug settings, package install, and clean reboot.
- [ ] Repeat across cold boots and document crash rate.

No console-side test is implemented by this scaffold.
