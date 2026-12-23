# PS4 14.05 GoldHEN Integration Scaffold

**Status: integration scaffold only — NOT a jailbreak and NOT a working exploit.**

This project organizes a safe integration boundary between a separately validated
PS4 14.05 privilege-escalation chain and the official GoldHEN 14.05-compatible
payload release.

## Important compatibility facts

SiSTRo's GoldHEN v2.4b19.2 release notes state that 14.05 support was added
early to help exploit developers, while explicitly warning that no public
14.05 exploit was available at that time. GoldHEN firmware support does not
supply the WebKit entry point, kernel exploit, kernel offsets, or loader.

## What is included

- A firmware gate that only accepts 14.05 (reported firmware version `0x0E05` / 14.05).
- A payload manifest format with SHA-256 verification.
- A host-side validation tool for a user-supplied GoldHEN payload.
- An integration contract documenting what a legitimate, independently validated
  exploit/loader must provide.
- A test plan and clear status reporting.

## What is deliberately not included

- No WebKit exploit, kernel exploit, kernel read/write primitive, kernel patch table,
  privilege escalation shellcode, or console payload injector.
- No private or excluded files copied from `iHaiDeeZ/1405KEX`.
- No claim that this scaffold can jailbreak a PS4.

These missing components cannot be safely or accurately reconstructed from a
README or repository screenshot. Do not run unverified kernel payloads on a console.

## Validate a payload file

```bash
python3 tools/validate_payload.py /path/to/goldhen.bin --firmware 14.05
```

This checks the supplied file's presence, size, SHA-256, and firmware manifest
metadata. It does **not** prove that the payload is genuine or runnable.

## Next integration step

A developer with authorized access to the complete 14.05 exploit implementation
must implement the `ExploitBackend` contract in `integration/backend_contract.h`
and provide a tested payload-loading transport. The scaffold intentionally
does not guess undocumented kernel structures or offsets.
