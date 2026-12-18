# AOS state — per-tenant Instagram state

This is an AOS overlay on `Jakeschincariol/instagram-agent-skill`. Upstream
writes its state to `~/.claude/instagram/`. The AOS keeps **one shared copy of
these skills** and gives each tenant its own state directory.

Vault-relative state root:

```
The_Baxter/Agents/the-scarlet-witch/workspace/instagram/<tenant_id>/
```

Resolve `<tenant_id>` before reading or writing:

1. Preferred: Wanda's tenant registry (`aos-faceless-media-director`), the
   authoritative source.
2. Until that registry exists: the provisional ids in
   `The_Baxter/Agents/pepper-potts/memory/plan - provisional_tenant_mapping.md`
   (`pilot-faceless-<persona>`), cited as provisional.
3. No match: stop and ask. Never invent a tenant, never fall back to a shared
   directory, never write under `~/.claude/instagram/`.

Files under the tenant root:

| File | Written by | Read by |
| :--- | :--- | :--- |
| `voice.md` | the operator, once per tenant | every skill |
| `swipe.md` | `/ig-viral` | `/ig-reel`, `/ig-plan` |
| `plan.md` | `/ig-plan` | the operator |
| `log.md` | `/ig-reel`, `/ig-comment` (append-only) | `/ig-audit` |

**Ownership.** Wanda Maximoff (`aos-faceless-media-director`) owns the tenant
registry and is the writer of this state. Other agents read it. A run that
would write into another agent's workspace stops instead; a Pepper run writes
its kit to Pepper's own workspace and Wanda folds the result in.

**Path rule.** Vault-relative, per `protocol - ssot_path_ownership`. Never
embed the vault's absolute mountpoint in a skill or script. If an absolute path
is needed, join the relative root to the session's vault root (the vault
working directory, or `KNOWHERE_ROOT` where the system layer exposes it).

**Provenance.** The overlay is tracked on the `aos` branch; `main` stays an
unmodified mirror of upstream at the intake pin. Overlay commits are prefixed
`[AOS-OVERLAY]`.
