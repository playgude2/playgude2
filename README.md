<!--
  GitHub profile README for github.com/playgude2
  Put this file at: github.com/playgude2/playgude2/README.md
  External images (capsule-render, skillicons, shields, stats) render on github.com,
  not always in local markdown previews.
  PR status badges are live: they update automatically when a PR is merged.
-->

<!-- ═══════════════════════ HEADER ═══════════════════════ -->
<p align="center">
  <img src="https://capsule-render.vercel.app/api?type=venom&color=0:0D1117,50:8B5CF6,100:38BDF8&height=260&section=header&text=Pranav%20Laygude&fontSize=64&fontColor=ffffff&fontAlignY=42&desc=Software%20Developer%20%E2%80%A2%20Decentralized%20Identity%20%E2%80%A2%20AI%20Agents&descSize=17&descAlignY=62&animation=fadeIn&stroke=38BDF8&strokeWidth=1" alt="Pranav Laygude" />
</p>

<p align="center">
  <img src="https://readme-typing-svg.demolab.com?font=JetBrains+Mono&weight=500&size=18&duration=2600&pause=900&color=38BDF8&center=true&vCenter=true&width=680&lines=Open-source+contributor+%40+OpenWallet+Foundation+(Credo);Security+researcher+%E2%80%94+credited+on+a+High+severity+advisory;W3C+Data+Integrity+%E2%80%A2+DIDComm+%E2%80%A2+mdoc+%E2%80%A2+Token+Status+List;Building+AI+agents%2C+voice+agents+%26+RAG+systems" alt="typing" />
</p>

<p align="center">
  <a href="https://portfolio-pied-one-d4g9hny77q.vercel.app"><img src="https://img.shields.io/badge/Portfolio-0D1117?style=flat-square&logo=vercel&logoColor=38BDF8" alt="Portfolio" /></a>
  <a href="https://www.linkedin.com/in/pranav-laygude-99bb24291/"><img src="https://img.shields.io/badge/LinkedIn-0D1117?style=flat-square&logo=linkedin&logoColor=38BDF8" alt="LinkedIn" /></a>
  <a href="mailto:123pranavlaygude@gmail.com"><img src="https://img.shields.io/badge/Email-0D1117?style=flat-square&logo=gmail&logoColor=38BDF8" alt="Email" /></a>
  <img src="https://komarev.com/ghpvc/?username=playgude2&label=views&color=8B5CF6&style=flat-square" alt="views" />
</p>

<br />

<!-- ═══════════════════ OPEN SOURCE (TOP) ═══════════════════ -->
<h2 align="center">🌐 Open Source Contributions</h2>

<p align="center">
  <a href="https://github.com/openwallet-foundation/credo-ts">
    <img src="https://img.shields.io/badge/OpenWallet%20Foundation-credo--ts-8B5CF6?style=for-the-badge&logo=github&logoColor=white&labelColor=0D1117" alt="credo-ts" />
  </a>
  <a href="https://github.com/openwallet-foundation/credo-ts/pulls?q=is%3Apr+author%3Aplaygude2">
    <img src="https://img.shields.io/badge/View%20all%20my%20PRs-%E2%86%92-38BDF8?style=for-the-badge&labelColor=0D1117" alt="my PRs" />
  </a>
</p>

<p align="center">
  <sub><b>credo-ts</b> — the OpenWallet Foundation's TypeScript framework for decentralized identity &amp; verifiable credentials (DIDComm · AnonCreds · OpenID4VC · mdoc · SD-JWT VC)</sub>
</p>

<!-- ─────────── SECURITY ─────────── -->
<h3 align="center">🛡️ Security</h3>

<table align="center">
<tr>
<td width="100%">

#### 🔐 [`GHSA-wxv7-f6pg-qggr`](https://github.com/openwallet-foundation/credo-ts/security/advisories/GHSA-wxv7-f6pg-qggr) &nbsp;ReDoS in `did:peer` validation allows denial of service &nbsp;![High 7.5](https://img.shields.io/badge/severity-High%20%C2%B7%207.5-D73A49?style=flat-square) &nbsp;![Reporter](https://img.shields.io/badge/credited-Reporter-8250DF?style=flat-square)

- 🕵️ **Found & reported** an exponential-backtracking regex in `did:peer:2` validation. A crafted ~230-character DID blocked the Node.js event loop for seconds, doubling with every 8 extra characters, so one agent stopped serving *all* connections and tenants.
- 🌍 **Remotely exploitable without a connection:** anyone holding an agent's invitation could trigger it with a DID Exchange request, so mediators and issuers with reusable invitations were most exposed.
- 📦 **Scope:** `@credo-ts/core` ≤ 0.7.4 and the legacy `@aries-framework/core` 0.2.0 – 0.4.2. Fixed in **`@credo-ts/core` 0.7.5**; advisory published by the maintainers on Nov 18, 2026.

<sub>`CWE-1333` · `CVSS 3.1 AV:N/AC:L/PR:N/UI:N/A:H` · `did:peer` · `DIDComm` · `responsible disclosure`</sub>

</td>
</tr>
</table>

<!-- ─────────── PULL REQUESTS ─────────── -->
<h3 align="center">🔧 Pull Requests</h3>

<table align="center">
<tr>
<td width="100%">

#### ✨ [`#3284`](https://github.com/openwallet-foundation/credo-ts/pull/3284) &nbsp;feat(core): add the `ecdsa-jcs-2019` Data Integrity cryptosuite &nbsp;![status](https://img.shields.io/github/pulls/detail/state/openwallet-foundation/credo-ts/3284?style=flat-square&label=)

- 📜 **W3C standard:** implements `ecdsa-jcs-2019` from *VC Data Integrity ECDSA Cryptosuites v1.0*, so Credo can create and verify Data Integrity proofs with **P-256 / P-384** keys (SHA-256/ES256, SHA-384/ES384). Registered by default in `W3cDataIntegrityModule`.
- 🏗️ **Design agreed with maintainers:** introduced a shared `JcsCryptosuite` base class, so `eddsa-jcs-2022` and `ecdsa-jcs-2019` are now ~20 lines each and can't drift apart.
- 🐛 **Fixed 3 existing bugs along the way:** inline `@context` objects never verified for `eddsa-jcs-2022`; circular documents crashed with a `RangeError`; the same object used twice was wrongly rejected as circular.
- 🧪 **Tests:** spec test vectors (A.5 P-256, A.6 P-384, matching the spec proof exactly with Askar), round trips on Node & Askar KMS, failure cases, and VCDM 2.0 issuance over RFC 0809. Approved by a core reviewer.

<sub>`@credo-ts/core` · `W3C VC Data Integrity` · `JCS` · `ECDSA` · `TypeScript`</sub>

</td>
</tr>
<tr>
<td width="100%">

#### 📱 [`#3320`](https://github.com/openwallet-foundation/credo-ts/pull/3320) &nbsp;feat(mdoc): resolve and answer raw device requests for proximity &nbsp;![status](https://img.shields.io/github/pulls/detail/state/openwallet-foundation/credo-ts/3320?style=flat-square&label=)

- 🪪 Adds `resolveDeviceRequest` and `createDeviceResponse` to the mdoc API, for requests that arrive over a channel the app handles itself, such as **ISO/IEC 18013-5 proximity (BLE, NFC, Wi-Fi Aware)** or **18013-7 Annex A**: the mobile driving licence & EU wallet presentation flows.
- ♻️ Reuses the same matching, reader-trust and response logic as the Digital Credentials API methods; reader-auth verification gains a `{ type: 'deviceRequest' }` variant.

<sub>`@credo-ts/core` · `mdoc / mDL` · `ISO 18013-5` · `ISO 18013-7`</sub>

</td>
</tr>
<tr>
<td width="100%">

#### 🔑 [`#3383`](https://github.com/openwallet-foundation/credo-ts/pull/3383) &nbsp;fix(core): use the new signer's `x5c`/`kid` when updating a JWT token status list &nbsp;![status](https://img.shields.io/github/pulls/detail/state/openwallet-foundation/credo-ts/3383?style=flat-square&label=)

- 🐛 **Bug:** `updateTokenStatusList` kept the old token's `x5c`/`kid` header and `iss` even when a new signer was passed, so rotating keys failed and other signer changes produced a token whose header didn't point to its signing key.
- 🔁 **Fix:** builds the header from the signer, like `createTokenStatusList` and the CWT update already do, while keeping the other claims.
- 🧪 **Tests** for key rotation, certificate renewal, DID changes, `did` ↔ `x5c` switches and tokens not created by Credo. 6 of them fail on `main`.

<sub>`@credo-ts/core` · `Token Status List` · `credential revocation` · `X.509` · `JWT`</sub>

</td>
</tr>
<tr>
<td width="100%">

#### 🔗 [`#3211`](https://github.com/openwallet-foundation/credo-ts/pull/3211) &nbsp;fix(didcomm): check every invitation DID when reusing a connection &nbsp;![status](https://img.shields.io/github/pulls/detail/state/openwallet-foundation/credo-ts/3211?style=flat-square&label=)

- 🐛 **Bug:** an early `return null` inside the loop meant `receiveInvitation({ reuseConnection: true })` only checked the *first* invitation DID, so reuse through any later service silently created a duplicate connection.
- 🔁 **Revived dead code:** the legacy `invitationDid` lookup added in 0.5.2 never ran because of that early return; connections from Credo ≤ 0.5.1 or migrated from 0.1 can now be reused again.
- 🛡️ **Hardened:** skips hung-up, abandoned and DIDComm v2 connections so they're never picked for a v1 handshake reuse.
- 🧪 **Tests:** one regression test per fix, each failing without its part of the change.

<sub>`@credo-ts/didcomm` · `Out-of-Band` · `DIDComm v1/v2` · `TypeScript`</sub>

</td>
</tr>
</table>

<br />

<!-- ═══════════════════════ ABOUT ═══════════════════════ -->
<h2 align="center">👨‍💻 About Me</h2>

```ts
const pranav = {
  role:       "Software Developer @ Information Data Systems",
  experience: "5+ years in software, mostly decentralized identity",
  focus:      ["Self-Sovereign Identity", "Verifiable Credentials", "AI agents", "RAG & LLM systems"],
  identity:   ["W3C VC & Data Integrity", "DIDComm", "mdoc / ISO 18013-5", "Token Status List", "Hyperledger Indy"],
  openSource: "credo-ts @ OpenWallet Foundation (contributor & security reporter)",
  building:   ["CodeStack — multi-tenant coding platform", "Slate Studio — AI whiteboard videos"],
  education:  "MSc Software Engineering, Cardiff University (Merit)",
};
```

<br />

<!-- ═══════════════════ LATEST WORK ═══════════════════ -->
<h2 align="center">🚀 Latest Work</h2>

<table>
<tr>
<td width="50%" valign="top">

### 🧮 CodeStack
<sub><b>Multi-tenant coding education platform</b></sub>

LeetCode-style platform where every university runs its own isolated tenant: professors author problems, students submit code, staff grade.

- ⚙️ Async judging: **BullMQ** workers → self-hosted **Piston** sandbox
- 📡 Live verdicts over **Socket.IO** with REST fallback
- 🛡️ Eight-layer permission model & feature flags
- 📊 Transactional per-org seat & classroom quotas

<sub>`NestJS` `React 19` `PostgreSQL` `TypeORM` `BullMQ` `Redis`</sub>

[![GitHub](https://img.shields.io/badge/Code-0D1117?style=flat-square&logo=github)](https://github.com/codestackrepo/Codestack) [![Demo](https://img.shields.io/badge/Live%20Demo-38BDF8?style=flat-square&logo=railway&logoColor=white)](https://codestackweb-production.up.railway.app/)

</td>
<td width="50%" valign="top">

### 🎬 Slate Studio
<sub><b>AI whiteboard explainer videos</b></sub>

One line of text in, a narrated hand-drawn whiteboard explainer video out.

- 🧠 Three coordinated **Claude Opus 5** agents: script, geometry, icons
- 🗣️ **ElevenLabs** alignment drives word-level draw-on timing
- 🎞️ **Remotion 4**: same composition for preview & MP4 export
- 📐 Deterministic closed-form layout, no per-frame LLM calls

<sub>`Next.js 16` `React 19` `Claude Opus 5` `Remotion 4` `ElevenLabs` `Drizzle`</sub>

[![GitHub](https://img.shields.io/badge/Code-0D1117?style=flat-square&logo=github)](https://github.com/playgude2/slate-studio)

</td>
</tr>
</table>

<br />

<!-- ═══════════════════ FEATURED PROJECTS ═══════════════════ -->
<h2 align="center">🌟 Featured Projects</h2>

| Project | What it does | Stack |
| :-- | :-- | :-- |
| 🧩 **[StegoIdentity](https://github.com/playgude2/stego-identity-system)** | W3C VCs hidden invisibly in images (LSB, PSNR > 45dB) + FaceNet biometrics, Ed25519 + AES-256-GCM, selective disclosure | `Python` `FastAPI` `Next.js` |
| 💎 **[VaultPass](https://github.com/playgude2/VaultPass)** | Tamper-proof luxury-item certificates on Polygon mainnet: `did:key` issuers, on-chain registry & revocation, QR verify | `Solidity` `Polygon` `W3C VC` |
| 🎙️ **[WiseInterview](https://github.com/playgude2/WiseInterview)** | Open-source AI voice interviewer: JD → interview, Retell AI calls, LLM scoring | `Retell AI` `Gemini` `Supabase` |
| 🎮 **[MindMatch](https://github.com/playgude2/MindMatch)** | Board & social games against five Claude personalities with live narration and end-of-game coaching | `Claude API` `Next.js` |
| 📈 **[AI Stock](https://github.com/playgude2/ai-stock)** | Stock intelligence with live data feeds and RAG-based Q&A | `Python` `RAG` |
| 🚨 **[Stock Sentinel](https://github.com/playgude2/stock-sentinel)** | Real-time intraday alerts for Indian markets straight to WhatsApp | `FastAPI` `Celery` `Twilio` |
| 💰 **SME Finance Copilot** | Invoice OCR + pgvector hybrid search + Metabase cashflow dashboards | `NestJS` `pgvector` `RAG` |
| 📄 **[KidsConnect](https://github.com/playgude2/KidsConnect)** | Secure offline-first desktop app for legal data, PDF generation | `Electron` `React` `Vite` |

<p align="center">
  <sub>More: <a href="https://github.com/playgude2/SwapIt">SwapIt</a> · <a href="https://github.com/playgude2/TrustChain">TrustChain</a> · <a href="https://github.com/playgude2/nest-doc-manager">nest-doc-manager</a> · <a href="https://github.com/playgude2?tab=repositories">all repositories →</a></sub>
</p>

<br />

<!-- ═══════════════════════ TECH STACK ═══════════════════════ -->
<h2 align="center">🛠️ Tech Stack</h2>

<p align="center"><b>Identity · Cryptography</b></p>
<p align="center">
  <img src="https://img.shields.io/badge/W3C%20VC%20%26%20Data%20Integrity-0D1117?style=flat-square&logo=w3c&logoColor=white" />
  <img src="https://img.shields.io/badge/DIDComm-0D1117?style=flat-square&logoColor=white" />
  <img src="https://img.shields.io/badge/OpenID4VC-0D1117?style=flat-square&logo=openid&logoColor=white" />
  <img src="https://img.shields.io/badge/mdoc%20%2F%20ISO%2018013--5-0D1117?style=flat-square&logoColor=white" />
  <img src="https://img.shields.io/badge/SD--JWT%20VC-0D1117?style=flat-square&logoColor=white" />
  <img src="https://img.shields.io/badge/Token%20Status%20List-0D1117?style=flat-square&logoColor=white" />
  <img src="https://img.shields.io/badge/Hyperledger%20Indy-0D1117?style=flat-square&logo=hyperledger&logoColor=white" />
  <img src="https://img.shields.io/badge/AnonCreds-0D1117?style=flat-square&logoColor=white" />
  <img src="https://img.shields.io/badge/Keycloak-0D1117?style=flat-square&logo=keycloak&logoColor=white" />
</p>

<p align="center"><b>Languages & Frameworks</b></p>
<p align="center">
  <img src="https://skillicons.dev/icons?i=ts,js,py,java,nodejs,nestjs,express,fastapi,django,react,nextjs,vue,electron&theme=dark" alt="languages" />
</p>

<p align="center"><b>Data · Cloud · DevOps</b></p>
<p align="center">
  <img src="https://skillicons.dev/icons?i=postgres,mongodb,mysql,redis,supabase,prisma,docker,kubernetes,aws,gcp,githubactions,jenkins,jest&theme=dark" alt="data and devops" />
</p>

<p align="center"><b>AI · LLM</b></p>
<p align="center">
  <img src="https://img.shields.io/badge/Claude-0D1117?style=flat-square&logo=anthropic&logoColor=D97757" />
  <img src="https://img.shields.io/badge/OpenAI-0D1117?style=flat-square&logo=openai&logoColor=white" />
  <img src="https://img.shields.io/badge/Gemini-0D1117?style=flat-square&logo=googlegemini&logoColor=8E75B2" />
  <img src="https://img.shields.io/badge/LangChain-0D1117?style=flat-square&logo=langchain&logoColor=white" />
  <img src="https://img.shields.io/badge/RAG-0D1117?style=flat-square&logoColor=white" />
  <img src="https://img.shields.io/badge/pgvector-0D1117?style=flat-square&logo=postgresql&logoColor=38BDF8" />
  <img src="https://img.shields.io/badge/ElevenLabs-0D1117?style=flat-square&logo=elevenlabs&logoColor=white" />
  <img src="https://img.shields.io/badge/Retell%20AI-0D1117?style=flat-square&logoColor=white" />
  <img src="https://img.shields.io/badge/Remotion-0D1117?style=flat-square&logoColor=0B84F3" />
</p>

<p align="center"><b>Blockchain · Realtime</b></p>
<p align="center">
  <img src="https://img.shields.io/badge/Ethereum-0D1117?style=flat-square&logo=ethereum&logoColor=white" />
  <img src="https://img.shields.io/badge/Polygon-0D1117?style=flat-square&logo=polygon&logoColor=8247E5" />
  <img src="https://img.shields.io/badge/Solidity-0D1117?style=flat-square&logo=solidity&logoColor=white" />
  <img src="https://img.shields.io/badge/IPFS-0D1117?style=flat-square&logo=ipfs&logoColor=65C2CB" />
  <img src="https://img.shields.io/badge/BullMQ-0D1117?style=flat-square&logoColor=white" />
  <img src="https://img.shields.io/badge/Celery-0D1117?style=flat-square&logo=celery&logoColor=37814A" />
  <img src="https://img.shields.io/badge/Socket.IO-0D1117?style=flat-square&logo=socketdotio&logoColor=white" />
</p>

<br />

<!-- ═══════════════════════ ACTIVITY ═══════════════════════ -->
<h2 align="center">📊 GitHub Activity</h2>

<p align="center">
  <img src="https://streak-stats.demolab.com?user=playgude2&theme=tokyonight&hide_border=true&background=0D1117&stroke=8B5CF6&ring=38BDF8&fire=F97316&currStreakLabel=38BDF8" alt="streak" height="170" />
</p>

<p align="center">
  <img src="https://github-readme-activity-graph.vercel.app/graph?username=playgude2&bg_color=0D1117&color=38BDF8&line=8B5CF6&point=F97316&area=true&hide_border=true&radius=8" alt="activity graph" />
</p>

<br />

<!-- ═══════════════════════ FOOTER ═══════════════════════ -->
<p align="center">
  <a href="https://www.linkedin.com/in/pranav-laygude-99bb24291/"><img src="https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white" /></a>
  <a href="mailto:123pranavlaygude@gmail.com"><img src="https://img.shields.io/badge/Email-EA4335?style=for-the-badge&logo=gmail&logoColor=white" /></a>
  <a href="https://portfolio-pied-one-d4g9hny77q.vercel.app"><img src="https://img.shields.io/badge/Portfolio-38BDF8?style=for-the-badge&logo=vercel&logoColor=white" /></a>
</p>

<p align="center">
  <img src="https://capsule-render.vercel.app/api?type=waving&color=0:38BDF8,50:8B5CF6,100:0D1117&height=120&section=footer" alt="footer" />
</p>
