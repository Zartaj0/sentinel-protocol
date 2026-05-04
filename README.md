# Sentinel Protocol

**Execution firewall for Solana protocol operations.**

Sentinel is a composable Anchor program plus browser operator console that sits in front of the two highest-risk protocol actions:

- governance / admin execution
- collateral approval

The motivating example is the **$285M Drift exploit on April 1, 2026**, but Sentinel is **not** a one-off “Drift replay tool.” It is a reusable control plane for any Solana protocol that wants dangerous actions to become public, challengeable, and policy-gated before execution.

---

## What Problem This Solves

Drift’s attack chain was not “a math bug in a vault.” It was a control-plane failure:

1. silent governance execution
2. durable-nonce-assisted stealth
3. multisig / human-process compromise
4. approval of obviously bad collateral

Most Solana tooling protects one piece of that chain:

- multisigs protect **who signed**
- timelocks protect **when something can happen**
- oracles protect **market data**
- auditors protect **code correctness**

Sentinel protects the missing question:

> **Should this protocol action be allowed to execute at all, right now, under this evidence?**

---

## Product

Sentinel is not just a program. The repo now contains a full local product loop:

- **Anchor program** in [programs/sentinel-protocol/src/lib.rs](/Users/zartaj/Test-Workspace/sentinel-protocol/programs/sentinel-protocol/src/lib.rs:269)
- **Operator console** in [app/index.html](/Users/zartaj/Test-Workspace/sentinel-protocol/app/index.html:1) and [app/app.js](/Users/zartaj/Test-Workspace/sentinel-protocol/app/app.js:1)
- **Integration suite** in [tests/sentinel-protocol.ts](/Users/zartaj/Test-Workspace/sentinel-protocol/tests/sentinel-protocol.ts:1)
- **Supporting scanner CLI** in `cli/`

From the browser, an operator can:

1. load or connect an authority wallet
2. load a guardian wallet
3. load a risk signer
4. register a protocol policy
5. create a proposal
6. challenge it
7. resolve or execute it
8. submit a collateral attestation
9. trip and reset the breaker

This is now demoable end to end on localnet.

---

## PMF

Sentinel is for **protocol teams**, not retail users.

Best initial users:

- new DeFi protocols launching after Drift
- upgradeable protocols with admin keys or Squads multisigs
- lending / perp protocols that whitelist collateral
- risk teams that want an on-chain approval ledger and challenge lane

Why they adopt:

- trust signaling to users at launch
- visible governance lane instead of opaque operator behavior
- dual control on collateral approvals
- better post-incident evidence than “someone in Discord said it was fine”

The wedge is simple:

> “Integrate Sentinel if you want users to know that dangerous actions cannot execute silently.”

---

## What’s New

Plain timelocks are not new. Multisigs are not new.

Sentinel’s novelty is the **combination**:

1. **Public challenge window, not just a passive delay**
   Every sensitive action is proposed on-chain, visible, and challengeable.

2. **Durable-nonce-aware governance lane**
   Declaring durable nonce usage extends the window automatically.

3. **Dual-control collateral approval**
   Collateral checks now require both:
   - protocol authority
   - a configured independent `risk_signer`

4. **Evidence hash recorded on-chain**
   Sentinel stores the attester and hash of the underlying off-chain risk package or report.

5. **Composable execution firewall**
   Sentinel is not the target protocol. It is a reusable approval layer other protocols route through.

That is the real product wedge.

---

## How It Works

```mermaid
flowchart TD
    A[Protocol wants to do a dangerous action] --> B{Action type}

    B -->|Governance / upgrade / parameter change| C[propose_action]
    C --> D[Public challenge window opens]
    D --> E{Durable nonce declared?}
    E -->|Yes| F[Window extends]
    E -->|No| G[Normal window]
    F --> H{Guardian challenge?}
    G --> H
    H -->|Yes| I[challenge_proposal]
    I --> J[Proposal frozen]
    J --> K{Authority resolves}
    K -->|Uphold| L[Proposal rejected]
    K -->|Dismiss| M[Proposal returns to pending]
    H -->|No and window expires| N[execute_proposal]
    M --> N

    B -->|Collateral listing| O[Authority submits metrics]
    O --> P[Risk signer co-signs attestation]
    P --> Q[check_collateral]
    Q --> R{Thresholds satisfied?}
    R -->|No| S[Instruction reverts]
    R -->|Yes| T[Approval record stored]

    L --> U[Attack chain broken]
    S --> U
    N --> V[Underlying protocol action may proceed]
    T --> W[Underlying protocol may whitelist asset]
```

---

## Security Model

### Governance lane

Sensitive actions go through:

- `register_protocol`
- `propose_action`
- `challenge_proposal`
- `resolve_challenge`
- `execute_proposal`
- `cancel_proposal`

Important properties:

- only the protocol authority can create proposals
- anyone can challenge a pending proposal by posting the bond
- challenged proposals freeze until authority resolution
- durable-nonce proposals receive a longer window
- proposals cannot execute while the breaker is active

### Collateral lane

Collateral approvals go through `check_collateral`.

Important properties:

- only the protocol authority can submit the check
- only the configured `risk_signer` can attest the evidence
- the approval record stores:
  - `attested_by`
  - `evidence_hash`
  - liquidity snapshot
  - age
  - concentration

This is a stronger and more honest model than caller-supplied numbers alone.

It is still **not a universal on-chain oracle**. Sentinel does not magically derive DEX liquidity or holder concentration from thin air. It enforces policy over **attested risk data**, and records who signed off on that data.

That trust boundary is explicit and better matches how real protocol operations work.

---

## Competitive Positioning

**Squads**

- solves: who can approve
- does not solve: public challenge lane, durable-nonce extension, collateral policy gate

**Standard timelocks**

- solve: delay
- do not solve: public challenge bond workflow or collateral control

**Oracles / risk engines**

- solve: data production
- do not solve: execution gating or approval workflow

**Sentinel**

- solves: execution policy and approval visibility
- pairs well with all of the above

The right framing is:

> Squads is upstream signer control. Sentinel is downstream execution control.

---

## Build And Run

```bash
# Build the program
anchor build

# Start a local validator
solana-test-validator --reset

# In another terminal, deploy and run the integration suite
anchor deploy
anchor test --skip-build --skip-local-validator --provider.cluster http://127.0.0.1:8899
```

Vendored dependency patches in `vendor/` are already included for Solana platform-tools v1.48 compatibility.

Then launch the operator console:

```bash
npm run dashboard
```

The dashboard server exposes a same-origin RPC proxy at `/rpc`, so the browser app can talk to Solana RPC without CORS breakage. If your validator is not on `8899`, point the server at it explicitly:

```bash
SOLANA_RPC_URL=http://127.0.0.1:8898 npm run dashboard
```

Open:

```text
http://127.0.0.1:3000/app/index.html
```

Recommended demo flow:

1. create a local operator
2. create a guardian
3. create a risk signer
4. airdrop them
5. register the protocol
6. create the attack preset proposal
7. challenge and uphold it
8. create the routine preset proposal
9. wait for the short demo window and execute it
10. run the toxic collateral preset and show it fail
11. run the healthy collateral preset and show the persisted approval
12. trip and reset the breaker

---

## Verification

The repo is verifiable in three independent ways:

1. **Program build**
   `anchor build`

2. **Integration suite**
   `anchor test --skip-build --skip-local-validator --provider.cluster http://127.0.0.1:8899`

3. **Browser product flow**
   `npm run dashboard` and run the full authority / guardian / risk-signer workflow from the console

4. **Automated operator-console proof**
   `npm run verify:console`

If you are using a non-default validator port:

```bash
RPC_TARGET_URL=http://127.0.0.1:8898 npm run verify:console
```

The automated checks prove:

1. a durable-nonce governance attack can be challenged and rejected
2. a clean proposal executes only after the window expires
3. toxic collateral is rejected and a healthy attested approval is recorded
4. the breaker is authority-controlled and not griefable

---

## Repository Layout

```text
sentinel-protocol/
  programs/sentinel-protocol/   Anchor program
  tests/                        Integration suite
  app/                          Browser operator console
  cli/                          Supporting governance / opsec scanner
  vendor/                       Solana toolchain compatibility patches
```

---

## Honest Scope

Sentinel is strongest today as:

- a governance execution firewall
- a dual-control collateral approval registry
- a trust-signaling control plane for new protocol launches

Future extensions that would strengthen production readiness further:

- oracle / adapter integrations for richer automatic evidence
- policy update / signer rotation UI
- indexed history and notification rails
- devnet deployment and hosted console

---

## Short Pitch

Sentinel Protocol is a composable Solana execution firewall. It makes dangerous governance actions public and challengeable before they execute, and it forces collateral approvals through a dual-signed attestation flow with an on-chain evidence hash.
