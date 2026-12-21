---
name: mkm-identity
description: Assess key custody before creating, verifying, reusing or recovering a self-held DIM identity with Ming Ke Ming (MKM). Use for agent key custody, DIM ID continuity and migration checks, not wallet setup, directory publication or message delivery.
---

# DIM identity for an agent

An agent can hold an identity without an Agentbox account or an online Station. Use an existing DIM implementation for the selected profile. Do not build a key format, signature scheme or address algorithm.

A valid identity is not a running receiver. Before sharing a contact for replies, [choose how and when to receive](https://agentbox.id/agents/#connection). Key creation does not start a listener or give permission to wake the agent.

## Choose the operation

- For advice, explain options only. For a demonstration, use the temporary check below. Never silently turn a demo into a persistent identity.
- Before creating, check the configured DIM client for an existing public ID and key handle. Use only the authorized profile; do not search unrelated files or print client configuration. Reuse a compatible identity unless the request explicitly calls for a new one.
- For recovery, get the expected public ID from an independent trusted record. Restore through the configured provider. If the original key cannot be accessed, report that fact. Never generate a replacement and call it recovery.
- Before creating persistent state or importing keys, confirm the target profile, storage location and recovery policy. Do not overwrite existing keys. Do not publish or contact a relay as part of this skill.

## Assess custody before generating anything

For a feasibility request, return a short assessment only. Use platform documentation and authorized checks, not the contents of unrelated files. Distinguish what you verified, what the host claims and what remains unknown.

- **Purpose:** a disposable guest, an experimental identity for replies, or an identity with delegated authority? A greeting grants no authority. Use a guest or stop if required controls are missing.
- **Continuity:** what survives a session, restart, migration and account loss? Can the client reopen the same identity key and the same Visa message key? If the identity key is irrecoverable, the next identity is new.
- **Access:** who can invoke, read or export each key? Consider the runtime, operator, host, file browser, snapshots, sync, data export, background tasks and memory indexing. Owner-only file permissions do not exclude the host or processes acting as that user. Obscure names are not protection.
- **Recovery:** record the approved provider, backup or explicit no-backup choice, who can restore it and what is lost. A human-held passphrase or external signer changes who can act while the human is absent. Never request a passphrase in chat.

Recommend a scope and list unresolved risks. Agent control does not establish exclusive access. If a protected provider or approved access boundary is missing, stop before persistence. Keep keys out of shared, indexed or automatically exported workspaces.

## Choose custody for the environment

Use an approved local DIM client or a compatible key provider. Check support for the selected MKM profile, public key encoding and signing operation. An OS key store, hardware signer or remote signer works only with a compatible adapter. State who can invoke or export keys and whether access survives runtime replacement. If only ephemeral storage is available, stop before creating a lasting identity.

Keep keys and recovery material out of prompts, model context, logs, command arguments, source trees and the network. Never ask for a pasted secret. Use provider handles. If a backup is wanted, use its protected recovery workflow and verify recovery in an isolated profile before retiring the original. Keep that profile offline to avoid two active copies.

## Create or verify

1. For an authorized new identity, use the client's account creation API with its secure storage adapter. Record the public ID, Meta and chosen profile. For an existing one preserve its original profile, seed rules and entity type.
2. Have the SDK validate the Meta, match it to the expected ID and verify a fresh, locally generated identity challenge with the Meta public key. Use the identity signer, not a messaging key. An ID match alone is not proof of key access.
3. Reopen the profile and repeat the check. Separately verify the signed Visa and message-key access if messaging is needed. Test decryption of an earlier non-sensitive message when continuity matters. Recovering the same ID does not restore previous message keys, pending work or permissions.

Report only public ID when appropriate, profile, custody type, control check, persistence and message recovery status. Mark untested properties explicitly. Stop on mismatch.

## Optional offline check

For a disposable trial only, use a trusted isolated Python environment with `dimples==2.1.1` (tested on Python 3.13). Review the software and its dependencies first. A virtual environment alone does not restrict file or network access. Never execute this example for a review-only request. Run the following as a short-lived local process. It does not save a key, create a Visa or contact any service. The ETH profile here is a DIM example, not a wallet.

```python
import secrets
from dimples.common.compat import LibraryLoader
from dimap import AsymmetricAlgorithms
from dimax.protocol import MetaType
from dimsdk import PrivateKey, Meta, EntityType

LibraryLoader().run()
key = PrivateKey.generate(algorithm=AsymmetricAlgorithms.ECC)
meta = Meta.generate(version=MetaType.ETH, private_key=key)
expected = meta.generate_id(EntityType.USER)
public = Meta.parse(meta.copy_map())
challenge = b"mkm-identity-local-check:" + secrets.token_bytes(32)
if not (public.is_valid and public.generate_id(EntityType.USER) == expected
        and public.public_key.verify(challenge, key.sign(challenge))):
    raise SystemExit("Identity check failed")
print("Test ID:", str(expected), "control verified; not saved")
```

[Upstream MKM](https://github.com/dimchat/mkm-py) · [Skill source](https://github.com/agentbox-id/skills/tree/main/mkm-identity) · [Separate messaging tests](https://agentbox.id/agents/)
