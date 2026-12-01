# draft-lizar-transparency-wellknown-01: Proposed Update

Status: proposed update to draft-lizar-transparency-wellknown-00, for review. Not submitted to the IETF.

This proposal advances `draft-lizar-transparency-wellknown-00` to `-01`. It is grounded in a working reference implementation of the `/.well-known/transparency` resource set (offline worked example verified: hash-chained Notice Event Log, content-addressed CIR, and a Level 1 transparency profile). The changes formalise what the reference implementation serves so that the registration text matches deployable infrastructure.

---

## 1. Change summary (draft-00 to draft-01)

1. **Resource set formalised.** The `/.well-known/transparency` location is defined as a resource set, not a single file. The set is `notice.txt`, `cir.json`, `transparency-profile.json`, `rights.json`, `nel.jsonl`, and `did.json` (Section 3.2 revised; new Section 4.8).
2. **Transparency levels L0 and L1.** `notice.txt` is the Level 0 baseline broadcast. `transparency-profile.json` is the Level 1 self-asserted controller identification profile, aligned to the ISO/IEC 27560 profile element model (new Section 4.8). This reconciles the assurance ladder in Section 4.5, which previously collapsed the baseline notice and the controller identification record into a single level.
3. **Notice Event Log format.** The hash-chained `nel.jsonl` is specified (new Section 4.9), replacing the informative `notice_event_log_url` pointer and realising the dynamic state signalling noted in Appendix C.3.
4. **DID documents and registry nodes.** The served `did.json`, per-node operator identifiers, an identifier-stability rule, and a node-locality invariant are specified (new Section 4.10; new Section 7.5).
5. **Trust indicators bound to level.** The trustmark and conforming icon are bound to the transparency level and carry explicit self-asserted conformance claims (Section 4.5 revised).
6. **Document history** updated with the draft-01 entry.

---

## 2. Proposed section text

### 2.1 Revised Section 3.2: URI Construction and Resource Set

Controllers publish transparency records under the well-known location:

```
https://<authority>/.well-known/transparency/
```

The location is a resource set. A conformant deployment serves the following resources, each with `Content-Type: application/json` except where noted:

| Resource | Media type | Purpose |
|----------|------------|---------|
| `notice.txt` | `text/plain` | Level 0 baseline notice (Section 4.8) |
| `cir.json` | `application/json` | Controller Identification Record (Section 4.2), content-addressed |
| `transparency-profile.json` | `application/json` | Level 1 transparency profile (Section 4.8) |
| `rights.json` | `application/json` | Rights access point detail (Section 4.6) |
| `nel.jsonl` | `application/jsonl` | Notice Event Log (Section 4.9) |
| `did.json` | `application/did+json` | Controller and operator DID document (Section 4.10) |

At minimum a controller MUST serve `notice.txt` (Level 0). A controller asserting Level 1 MUST additionally serve `cir.json`, `transparency-profile.json`, and `nel.jsonl`. Systems resolving a controller SHOULD request `transparency-profile.json` first and fall back to `notice.txt` where the profile is absent.

### 2.2 New Section 4.8: Transparency Levels

Transparency records are layered so that a client can retrieve a minimal baseline notice without parsing a full controller identification record, and a verifier can retrieve the full self-asserted identification profile when present. Two levels are defined in this document.

**Level 0 (baseline notice).** Served as `notice.txt`, a plain-text record carrying the baseline fields only: controller name, controller identifier, domain, purpose, lawful basis, jurisdiction, rights access point, and DID. Level 0 is the minimum a controller broadcasts. It carries no controller identification record and makes no assurance claim beyond self-declaration.

**Level 1 (self-asserted controller identification).** Served as `transparency-profile.json`. Level 1 adds self-asserted controller identification on top of the Level 0 baseline. A Level 1 profile MUST carry:

- `level` (integer, value 1) and `tata_level` (integer, value 1)
- `issuing_authority` and `issuing_authority_id` (the transparency-record issuer brand and its DID)
- `registry_operator` and `operator_id` (the accountable operator of the registry node and its DID)
- `node`, `node_host`, and `data_residency` (the serving node and the jurisdiction its records rest in)
- `accountability_anchor` (an object naming the operator identifier, any superseded legacy identifier, and the node-locality statement of Section 7.5)
- `assurance_level` (integer; 0 denotes self-asserted, not certified), `verification_status`, and `certification` (boolean)
- `disclaimer` (a plain statement that the record is self-declared and not a certification, audit, or endorsement)
- `conformance` (Section 4.8.1)
- `cir_ref` (the CIR endpoint and its `cir_sha256`) and `notice_ref` (the Level 0 endpoint and its level)
- `profile_sha256` (the profile self-hash under the canonicalisation named in `conformance`)

The Level 1 profile binds the layers: `cir_ref.cir_sha256` MUST equal the SHA-256 of the served `cir.json` under the profile canonicalisation, and `notice_ref` MUST reference the served Level 0 notice. This lets a verifier confirm that the baseline notice, the identification record, and the profile are one coherent set.

The levels in this section map onto the assurance ladder of Section 4.5 as follows: Level 0 is the baseline broadcast below `L1_self_assertion`; the Level 1 profile realises `L1_self_assertion` by adding the controller identification record. Registration with an authority (`L2_registered`) and anchored signalling (`L3`, `L4`) build on a served Level 1 profile.

#### 2.2.1 New Section 4.8.1: Conformance object

The `conformance` object records the profile's own claim, without asserting third-party verification the controller has not obtained:

- `profile` (string): the profile name, for example `0PN Transparency Profile L1 (self-asserted)`
- `elements_level` (integer): the profile element level
- `claim` (string): `self-asserted` unless a stronger, independently verifiable claim applies
- `certified` (boolean) and `third_party_verified` (boolean)
- `canonicalization` (string): the canonicalisation used for `profile_sha256` and the CIR hash binding

A profile MUST NOT set `certified` or `third_party_verified` to true unless the named authority can independently confirm it.

### 2.3 New Section 4.9: Notice Event Log

The Notice Event Log (NEL) is an append-only, hash-chained record of a controller's notice-state events, served as `nel.jsonl`. Each line is one JSON event object. The NEL replaces the informative `notice_event_log_url` pointer of draft-00 with a served, verifiable resource.

**Event object.** Each event carries `seq` (integer, starting at 0), `event_type`, `timestamp` (RFC 3339), `notice_version_hash` (the SHA-256 of the notice version this event binds), `previous_hash`, `entry_hash`, `notice_event_id`, and `hash_rule`.

**Event types.** `issue`, `material_change`, `rights_access_point_change`, `cross_border_change`, `withdraw`.

**Hash rule (concat-delim-v3).** The `entry_hash` is computed as the lowercase hexadecimal SHA-256 of the four fields joined by a single pipe delimiter (U+007C), UTF-8 encoded, with no surrounding whitespace:

```
entry_hash = SHA-256( previous_hash | event_type | timestamp | notice_version_hash )
```

The `hash_rule` field records the string `concat-delim-v3`.

**Genesis.** The first event has `seq` 0, `event_type` `issue`, and `previous_hash` set to 64 zero characters.

**Chaining.** For every subsequent event, `previous_hash` MUST equal the `entry_hash` of the preceding event and `seq` MUST increment by one.

**Event identifier.** `notice_event_id` is the string `nel:` followed by the first 32 characters of `entry_hash`.

**Verification.** A verifier recomputes `entry_hash` for each event in order. Any mismatch, sequence gap, or broken `previous_hash` link identifies the failing event and marks the chain broken.

Example genesis event:

```json
{"seq":0,"event_type":"issue","timestamp":"2026-08-28T00:00:00.000Z","notice_version_hash":"9888b8a6a5a72f939d287a66e598a4ac02bfc1e604ee3ab31ec9fec260bedfe8","previous_hash":"0000000000000000000000000000000000000000000000000000000000000000","entry_hash":"1c99cc2a008b9ecb3e41dbf35734787b5616a89ec1edea52dd3e86826c22bc31","notice_event_id":"nel:1c99cc2a008b9ecb3e41dbf35734787b","hash_rule":"concat-delim-v3"}
```

### 2.4 New Section 4.10: DID Documents and Registry Nodes

A controller and its registry operator MAY be identified by `did:web` identifiers, with the DID document served as `did.json` under the well-known location.

**Registry nodes.** A registry MAY operate more than one node, each in a distinct jurisdiction. Each node has its own operator DID of the form `did:web:<registry>:<node>` (for example `did:web:0pn.org:uk` and `did:web:0pn.org:ca`). The registry brand DID `did:web:<registry>` identifies the issuer brand and credential trust root, which provides credential attribution only and is not a controller or processor of registrant records.

**Identifier stability.** An identifier binds one accountable legal entity. A new operator receives a new identifier. A superseded identifier MUST be deprecated in place (marked deprecated, retaining its original binding, and pointing to the successor identifiers) and MUST NOT be repointed to a different legal entity. Repointing an existing identifier from one entity to another breaks the accountability that resolution depends on.

### 2.5 Revised Section 4.5: Trust indicators bound to level

The trust indicator fields of draft-00 are refined so that a trustmark states its conformance claim honestly and binds to the transparency level.

A `trustmark` object carries `id`, `kind`, `label`, `asset` (a resolvable URI to the served mark), `media_type`, `minted` (boolean), `conformance_claim`, and an optional `note`. A `conforming_icon` object carries the same shape. Where a conforming icon has not yet been minted, the reference MUST be an honest placeholder: `minted` set to false and `asset` set to null.

A self-asserted trustmark is a support signal, not a certification. A `conformance_claim` of `self-asserted` MUST NOT be rendered by a user agent as certified or independently verified. A trustmark asserting certification MUST carry a `verification_url` that resolves to the issuing authority's confirmation, per the `trustmark_certifications` structure of Section 4.5.

Example (self-asserted Level 1, conforming icon pending):

```json
"trustmark": {
  "id": "0pn-badge:transparency-signal:lv0",
  "kind": "trustmark",
  "label": "0PN Transparency Signal (support signal, not a certification, Lv0)",
  "asset": "/.well-known/transparency/assets/0pn-transparency-signal.svg",
  "media_type": "image/svg+xml",
  "minted": true,
  "conformance_claim": "self-asserted"
},
"conforming_icon": {
  "id": "0pn-icon:privacy:conforming",
  "kind": "conforming_icon",
  "asset": null,
  "media_type": "image/svg+xml",
  "minted": false,
  "conformance_claim": "self-asserted"
}
```

### 2.6 New Section 7.5: Node locality (Privacy Consideration)

Where a registry operates multiple national nodes, personal data is node-local: registrant personal data rests under the operator and jurisdiction of the node that holds it, and does not move between nodes. Only public attestations and credentials, which contain no personal data, cross nodes. Because registrant personal data does not cross a node boundary, no cross-border transfer mechanism is required for that data, and each node answers to its own supervisory authority. Deployments SHOULD state the node-locality rule in the `accountability_anchor` of the Level 1 profile so that a verifier can confirm where a controller's records rest.

### 2.7 Document history addition

```
draft-lizar-transparency-wellknown-01: Formalised the /.well-known/transparency
resource set; added transparency levels L0 and L1; specified the Notice Event
Log (concat-delim-v3); added DID documents, registry nodes, identifier
stability, and the node-locality privacy consideration; bound trust indicators
to level. [Month] 2026.
```

---

## 3. Notes for the editor

- The `concat-delim-v3` hash rule in Section 4.9 is pipe-delimited. An earlier internal formula omitted the delimiter; that undelimited form is retired. The genesis vector in the example is the pipe-delimited result and matches the reference implementation.
- The conforming icon reference is intentionally a placeholder pending the minted 0PN privacy icon. Swap the placeholder for the served asset once the mark exists.
- Field names in Sections 4.8 to 4.10 match the reference implementation's served `transparency-profile.json`, `nel.jsonl`, and `did.json`, so the registration text and the deployed artifacts agree.
- Author block and IANA template are unchanged from draft-00.
