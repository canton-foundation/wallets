# DSRV WaaS — Self-Attestation Evidence

Wallet name: `dsrv-waas`
Last updated: 2026-12-23

All transactions below were run on Canton TestNet on 2026-12-23 (dates are in KST, UTC+9). `hand-a` and `hand-b` are two test parties managed by this wallet. One screenshot is included, under Clear signing. Other screenshots can be provided to Canton Foundation reviewers privately on request.

---

## CC support `cc_support`

> Send, receive, and hold Canton Coin.
>
> Suggested test: Send CC to and from the wallet. Record the transaction
> update IDs and optionally provide screenshots of the holding, transfer, and
> party ID.

- Network: Canton TestNet, 2026-12-23
- Transaction update ID(s):
  - Receive 10 CC (`hand-a` accepts a transfer offer from a party outside this wallet): `1220ad0c31faa7c8aaa910d1c3cc70ffbac805ca576fceb5005b16f9f4bfa969fc5f`
  - Send 1 CC (`hand-a` creates a transfer offer to the same outside party): `1220ec8a6ae31ba10c35e1caa66e65d743dcd513c0450a007de42b9ca9d40b34e235`
  - The outside party accepts the 1 CC offer: `1220051d5a192cf0b962a63d33f201f22a765669f9d3eee03a7db9d320671007f20e`
- Party ID(s): `hand-a::12207c73c32ccc72c141b019878ce2edfca2f7cba334b2439ac444957382e40b0b10`
- Explorer link(s): not provided
- Screenshot(s) / video: available on request
- Notes: The outside party is a TestNet party that DSRV also operates, but it is not managed by this wallet. The balance of `hand-a` went from 0 to 10 CC, then to 9 CC.

## Two-step CC transfers `two_step_cc_transfers`

> Perform a two-step CC transfer (propose/create followed by a separate
> accept/settle step, rather than a single atomic send).
>
> Suggested test: Perform a two-step CC transfer. Record the transaction
> update ID(s) for both steps and optionally provide screenshots of each.

- Network: Canton TestNet, 2026-12-23
- Transaction update ID(s):
  - Step 1, offer 2 CC from `hand-a` to `hand-b`: `12201cba55b65c22b3774b6d2078ff80320d8e97772194d8c4e1af60d6ff88007dbe`
  - Step 2, `hand-b` accepts: `1220b05ea252cfd5708c014498c5859aab26f16733ddc7d83275d3b276b8a66e9fbd`
  - Reject case, offer: `122091e23a29c36773dfcef8f4d9e5b3a84525f2dbbb141ddfdbd0b70df4b7d3c245`
  - Reject case, the receiver rejects: `1220e2523bc02d573002e09a0d3b75dee025682219a8eb19af02669d104aa0453733`
  - Withdraw case, offer: `1220297148416ff899d81e52902ad4d9812a5d374bdb34298c52bb9db7e07d19774a`
  - Withdraw case, the sender withdraws: `1220cbc0aeb98b129bbd26fb29451527ae04fcbc12d159a3daa98f3ee789de6467e4`
- Party ID(s):
  - `hand-a::12207c73c32ccc72c141b019878ce2edfca2f7cba334b2439ac444957382e40b0b10`
  - `hand-b::122085d9241350f9009c074748665d699292d6a447262d49c037a9f4be5a41172962`
- Explorer link(s): not provided
- Screenshot(s) / video: available on request
- Notes: Each step was approved by a human approver before it was signed.

## Pre-approvals for CC `preapprovals`

> Auto-accept incoming CC without manual confirmation. Distinct from
> registry_preapprovals (App Specific) below -- the two used to share an id
> but now have different suggested tests.
>
> Suggested test: Enable pre-approvals for CC. Send CC to the wallet address.
> Confirm the transfer was auto-accepted. Record the transaction update IDs
> and optionally provide screenshots of the holding, transfer, and party ID.

- Network: Canton TestNet, 2026-12-23
- Transaction update ID(s):
  - `hand-b` creates the pre-approval proposal: `1220689c3300dcb00690c56683ddd35cb367cfa12f89449d64a9ecad8e3b1aea20a6`
  - Incoming 1 CC from `hand-a`, received by `hand-b` with no accept step: `12205b327eac7b3a11f38135742fa12259c982b6164b5fcaed66bad73085142dc935`
  - `hand-b` cancels the pre-approval: `12203545927bde63b51c4cda25842433d861808ac09dd2a34c8b518ed8a12c1c5190`
  - After the cancellation, a new transfer is an ordinary offer that waits for acceptance: `1220cef4a2a774c47c7cb2656ff25f800233902aa36ec4393d786a8fd34bc0ea1720`
  - That offer is withdrawn by the sender: `1220244744bb9e726c018a0ac50cd7aa2e0d973f4e1f949b857499561faf5e7f9df0`
- Party ID(s):
  - `hand-a::12207c73c32ccc72c141b019878ce2edfca2f7cba334b2439ac444957382e40b0b10`
  - `hand-b::122085d9241350f9009c074748665d699292d6a447262d49c037a9f4be5a41172962`
- Explorer link(s): not provided
- Screenshot(s) / video: available on request
- Notes: Creating a pre-approval always needs a human approval in the approval console. It becomes active after the validator party accepts the proposal.

## CIP-0056 token standard transfer support `cip_0056_transfer`

> Send and receive any CIP-0056 token, not just CC.
>
> Suggested test: Send a CIP-0056-compatible token (not Canton Coin) to and
> from the wallet. Record the transaction update IDs and optionally provide
> screenshots of the holding, transfer, and party ID.

- Network: Canton TestNet, 2026-12-23
- Token: USDCx (instrument ID `USDCx`, admin party `decentralized-usdc-interchain-rep::122049e2af8a725bd19759320fc83c638e7718973eac189d8f201309c512d1ffec61`)
- Transaction update ID(s):
  - Receive 2 USDCx (`hand-a` accepts a transfer from a party outside this wallet): `1220419a5cb6f815f425140955a5cb3c720736e26b5c5074d29a7b0e96e0d0306a53`
  - Send 1 USDCx from `hand-a` to `hand-b` (transfer offer): `12209948df9b551108c9f2d9cb80dbd2cba1794f8196e58200f34839499ba463de1b`
  - `hand-b` accepts the 1 USDCx: `1220dce914bf064078e76e68f10cfb37fa7652e6d31b66049d16a1d54e386029cd40`
- Party ID(s):
  - `hand-a::12207c73c32ccc72c141b019878ce2edfca2f7cba334b2439ac444957382e40b0b10`
  - `hand-b::122085d9241350f9009c074748665d699292d6a447262d49c037a9f4be5a41172962`
- Explorer link(s): not provided
- Screenshot(s) / video: available on request
- Notes: The outgoing transfer went to another party in the same wallet.

## CIP-0056 token standard allocation support `cip_0056_allocation`

> Support for the allocation half of the CIP-0056 standard, distinct from
> plain transfers.
>
> Suggested test: Create and settle a CIP-0056 allocation (distinct from a
> plain transfer). Record the transaction update ID(s) for the allocation and
> its settlement, and optionally provide screenshots of the allocation before
> and after settlement.

- Network: Canton TestNet, 2026-12-23
- Settlement app: a test dApp built by DSRV for this evidence, using a settlement (DvP) package already installed on the node
- Settlement ID: `dsrv-dvp-1798012696200`
- Trade: `hand-b` pays 1 USDCx to `hand-a`, and `hand-a` pays 1 CC to `hand-b`
- Transaction update ID(s):
  - Trade proposal: `122087955c2906414c4e53fa4c163864963d1a186c052b906ca1f58006ec7dc5f8b9`
  - Trade acceptance: `12208c969cf5c28768ee11e26b4943cb191415223562d6cf3d97ab959d15dc750d63`
  - Allocation of 1 CC by `hand-a`: `12207cfcae7fc8bfb9ee65be31562cbb91e9a6d570a5a8be269f991d723c0b9a5d08`
  - Allocation of 1 USDCx by `hand-b`: `1220d8f1da8f6d4c04de156eb952b3ae7ef974b9b454c08eb26d92ee96958b78bc66`
  - Settlement of both legs: `12200ba9479ba5486dd9162b651b06d7ffcccc3d6ced49f82f37f7b5c9988577c933`
- Party ID(s):
  - `hand-a::12207c73c32ccc72c141b019878ce2edfca2f7cba334b2439ac444957382e40b0b10`
  - `hand-b::122085d9241350f9009c074748665d699292d6a447262d49c037a9f4be5a41172962`
- Explorer link(s): not provided
- Screenshot(s) / video: available on request
- Notes: Both tokens moved in the single settlement transaction above. In this test, `hand-a` also acted as the settlement executor.

## CIP-0103 dApp API support `cip_0103_dapp_api`

> Connect to and sign transactions from a third-party dApp via CIP-0103.
>
> Suggested test: Connect to a dApp using a CIP-0103 connection. Initiate a
> transaction from within the dApp and sign it from the wallet. Confirm the
> successful transaction. Optionally provide screenshots or a video
> recording.

- Network: Canton TestNet, 2026-12-23 KST (2026-12-22 17:01 UTC)
- dApp: the CIP-0103 conformance test dApp (`tools/conformance-dapp` in the canton-network/wallet repository)
- Transaction update ID(s):
  - `Ping` contract created from the dApp with `prepareExecute`, approved and signed in the wallet: `1220495282722c992dd22d5999a00f673f8e3c460534cb8533b70a9f801499bab4ea`
- Command ID: `1dbc9bc4-3424-4222-ac50-4a5a884876f6`
- Party ID(s): `hand-a::12207c73c32ccc72c141b019878ce2edfca2f7cba334b2439ac444957382e40b0b10`
- Explorer link(s): not provided
- Screenshot(s) / video: available on request
- Notes:
  - Transaction signing only. Message signing is not supported.
  - Conformance result: 17 of 18 cases passed. The one failed case is `Approve message signing`.
  - The run also covered connecting, disconnecting, and a second `Ping` transaction that the approver rejected. The rejected transaction was not signed.

## Wallet Gateway signing driver `wallet_gateway_signing_driver`

> Integration with the Wallet Gateway signing driver.
>
> Suggested test: Integrate with the Wallet Gateway signing driver and
> demonstrate a signed transaction routed through it. Link to the signing
> driver. Record the transaction update ID and the Wallet Gateway
> request/session ID, and optionally provide a screenshot or log excerpt
> showing the driver handling the signing request.

- Network: Canton TestNet, 2026-12-23 KST (2026-12-22 17:01 UTC)
- Signing driver: https://github.com/canton-network/wallet/tree/main/core/signing-dsrv (npm `@canton-network/core-signing-dsrv` 1.1.0)
- Transaction update ID(s):
  - Transaction signed through the driver: `1220495282722c992dd22d5999a00f673f8e3c460534cb8533b70a9f801499bab4ea`
- Wallet Gateway request / session ID:
  - Session: `e0d7314c-492c-4802-bafc-43e8e50be23f`
  - Signing request ID, issued by the DSRV signing service: `gw-60674ca2-71d7-42c0-ba00-4d5f136adcb9`
  - Command ID: `1dbc9bc4-3424-4222-ac50-4a5a884876f6`
- Party ID(s): `hand-a::12207c73c32ccc72c141b019878ce2edfca2f7cba334b2439ac444957382e40b0b10`
- Explorer link(s): not provided
- Screenshot(s) / video: available on request
- Notes: The driver calls our signing API. For this transaction, the key service signed after a human approver approved the request.

## Clear signing `clear_signing`

> The wallet displays human-readable transaction details (not raw hex/opaque
> data) before signing.
>
> Suggested test: Show the wallet displaying human-readable transaction
> details (not raw hex/opaque data) before signing. Provide a screenshot of
> the clear-signing confirmation screen for a real transaction, alongside its
> transaction update ID.

- Network: Canton TestNet, 2026-12-23
- Transaction update ID(s):
  - Transfer of 2 Canton Coin from `hand-a` to `hand-b`: `12201cba55b65c22b3774b6d2078ff80320d8e97772194d8c4e1af60d6ff88007dbe`
  - Transfer of 1 USDCx from `hand-a` to `hand-b`: `12209948df9b551108c9f2d9cb80dbd2cba1794f8196e58200f34839499ba463de1b`
- Party ID(s):
  - `hand-a::12207c73c32ccc72c141b019878ce2edfca2f7cba334b2439ac444957382e40b0b10`
  - `hand-b::122085d9241350f9009c074748665d699292d6a447262d49c037a9f4be5a41172962`
- Explorer link(s): not provided
- Screenshot(s) / video: ![Approval screen for the transfer of 2 Canton Coin, before signing](./dsrv-waas-self-attestation-images/clear_signing-cc-transfer.png)
  - Approval screen before signing, for the Canton Coin transfer above. The screen is in Korean. From top to bottom: type (Transfer), amount (2), instrument (Canton Coin), sender, receiver, instrument admin party, memo. The image is cropped below the memo; the rest of the screen shows request details such as the requester, the requesting gateway, request IDs and times.
- Notes:
  - For Canton Coin transfers and CIP-0056 token transfers, the approval screen shows, before signing, the transaction type, amount, instrument, sender, receiver, and the instrument admin party.
  - The evidence here covers these two kinds of transactions only.
