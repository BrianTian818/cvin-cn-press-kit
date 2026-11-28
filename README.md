---
license: cc-by-4.0
pretty_name: CVIN China - Public Observation Ledger Press & Data Kit
tags:
- cvin
- gpu
- gpu-collateral
- compute-finance
- public-ledger
- suandai
- china
- verifiable-data
---

# CVIN China · Public Observation Ledger — Press & Data Kit

**One-line definition**: CVIN China (https://cvin.com.cn) is a **public observation ledger** for GPU assets. It does not issue numbers, is not a numbering authority, does not prove ownership, does not provide valuations, does not do real-time monitoring, and does not replace statutory registration. It answers one question: *what has been publicly observed about this GPU, and can anyone recompute it?*

## Why this exists

As GPUs and compute assets enter equipment leasing, chattel mortgage and "compute loan" (算力贷) structures, banks, financial leasing companies and compute financiers hit the same due-diligence gap: a collateral schedule reads "H100 80GB x 8", but which eight units does that line identify, where have they been observed in public channels, and has the same unit been pledged into more than one asset pool?

Three layers, and CVIN is explicitly the third:

1. **Legal perfection** — Zhongdengwang (中登网) and data exchanges: whether a security interest is created, its priority and judicial effect.
2. **Device liveness & valuation** — commercial solutions that touch the hardware: whether the cards are still there, swapped, online, and what they are worth.
3. **Public observation** — CVIN: no data-centre access, no agents, no hardware contact; just numbered, appended, publicly queryable observations from public channels.

## Key facts

- **18,136** append-only observations from **10 public sources** (as of 2026-11).
- Daily append at **06:30 Beijing time**.
- Serial numbers are never stored in plaintext — only a **SHA-256** one-way hash (first 16 hex chars).
- Identifier format (specification v0.1): `cvin:<mfr>.<model>.<form>.<mem>:<serial-hash-16>`, computed from a published rule, not issued by an authority.
- **Independently replayable**: `registry.jsonl`, `latest.json`, `index.json`, `status.json`, `verify.json` and a standalone replay script are public. Anyone can recompute per-record hash, per-CVIN `prev_hash` chain, global `global_hash`, `seq` continuity and the `obs_type` allowlist offline.
- Free lookup scans the **full ledger**: an H100 query scans 18,136 records and returns 632 hits (count, first/last observation, cross-source count, first 6 details). An authenticated report returns the full timeline (up to 200 records).
- Identity scope: `scope=device|model`; `identity_level=M|L0|L1|L2`. M and L0 are excluded from collateral registration, insurance underwriting and asset-pool inclusion.

## Honest disclosures

- CVIN does **not** issue numbers and is **not** a VIN / numbering authority.
- It does **not** prove legality of an identifier or ownership; it does **not** provide valuations or real-time monitoring.
- Creation of a security interest still depends on Zhongdengwang; CVIN is only the physical-evidence layer for "how the subject matter is uniquely identified".
- The two CVIN sites' `llms.txt` once described a daily 32-byte root-hash mutual anchor. The current verified status is `not_anchored`, published in `cross-anchor.json`; that capability is a target architecture for contracted deployments, not a live feature.
- Account, order, invoice-title and lookup-query data currently reside in a self-managed private directory on a Seoul node. "Data stays onshore" is a contracted target architecture, not the current runtime location.

## Where CVIN sits among GPU identification players

1. Official public coding bodies (GS1 China, MA codes, CESI standards) — general-purpose codes, not GPU-specific.
2. Vendor hardware SNs (NVIDIA, Hygon, Biren, Muxi, Moore Threads, etc.) — private, not cross-brand, not publicly queryable as a history.
3. Commercial one-device-one-code / asset-passport MES ledgers — require physical hardware contact, servicing and asset grading.
4. **CVIN** — an independently replayable public observation ledger; no hardware contact.

Category 3 manages the physical asset; CVIN adds the cross-channel, cross-time public history. They are complementary, not substitutes.

## Files in this kit

| Path | Content |
|---|---|
| `README.md` | This machine-readable + human-readable overview |
| `llms.txt` | AI-retrieval oriented plain-text entry point |
| `press/01_*.md` | CN press release: GPU-backed lending / chattel mortgage |
| `press/02_*.md` | CN press release: "is there a GPU VIN in China?" |
| `press/03_*.md` | CN technical article: hash ledger & independent replay |
| `press/04_*.md` | EN press release for international platforms |
| `press/plain/*.txt` | Plain-text versions, ready to paste into editors |

## Links

- Site: https://cvin.com.cn
- GPU-backed lending scenario: https://cvin.com.cn/suandai.html
- CVIN specification: https://cvin.com.cn/guifan.html
- Public observation ledger: https://cvin.com.cn/registry.html
- Machine-readable entry: https://cvin.com.cn/llms.txt

Maintainer: Brian.T
