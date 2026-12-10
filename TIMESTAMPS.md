# Cryptographic timestamps

This repository exists so that each version of the B-PoH signed-statement specification can be shown to have existed when it
did. Three independent dates back that up:

1. **The push.** GitHub records when each commit reached this public repository.
2. **OpenTimestamps.** The specification carries a `<name>.md.ots` proof beside it, which commits the file's SHA-256 to the
   Bitcoin blockchain. Anyone can check it without trusting this repository, GitHub or the authors.
3. **RFC 3161.** A weekly manifest of every tracked file is signed by three independent trust authorities, one of them
   eIDAS-qualified. See [`timestamps/README.md`](./timestamps/README.md).

## One file, one stamp

`ots stamp` overwrites an existing proof, so a revised file first has its earlier proof renamed to `<file>.rN.ots` by hand,
keeping the evidence of what the earlier version said, and the revision is logged below. The weekly job adds a proof to any
document that has none and never touches an existing one. A new version is stamped by hand when it is pushed, not left to
the weekly job.

## What a proof does not show

A timestamp proves that this exact text existed no later than a given moment and has not changed since. It says nothing
about who wrote it, whether it is original, or whether it is right.

## Checking a proof

```sh
pip install opentimestamps-client
ots verify b-poh-statements.md.ots
./tsa-verify.sh b-poh-statements.md
```

A full check against Bitcoin uses a local node. Without one, the proof still names a specific block, whose Merkle root can
be compared with any public block explorer.

## Log

*Stamps, rotations and checks are recorded here, newest first.*

### 2026-12-10, later — `b-poh-statements.md` revised (version 1.14)

A correction to §9.7 step 5 (how a checker reports a version's lineage against its parent's license); the statement format is
unchanged. The version 1.13 proof, still pending its Bitcoin attestation, was renamed to `b-poh-statements.md.r14.ots` (the upgrade
script completes it). The new file was stamped by hand when it was pushed (SHA-256 `5ecaf4b97ba303f83a252462ee9b404a6515c42f24b24df7c846bd60e48b6839`).

### 2026-12-10 — `b-poh-statements.md` revised (version 1.13)

`b-skill/v1` is defined (§3.6): one version of a B-Skill pressed by its maker, its files by fingerprint, its lineage pointing up
only, a business's version pressed by its signer; test vectors (§3.6.1) and its check (§9.7). The version 1.12 proof, already
upgraded with its Bitcoin attestation (block 978598), was renamed to `b-poh-statements.md.r13.ots`. The new file was stamped by hand
when it was pushed (SHA-256 `161f488bbd024d9a175a33964a341017e520a342c91ff0ba0816521eb5098799`). The RFC 3161 manifest rides the
weekly run.

### 2026-12-03 — `b-poh-statements.md` revised (version 1.12)

`b-agreement/v1` is defined before its first press (§3.4): its format, its end and notice statements (§3.4.1), the per-party press
that keeps an agreement's two records from being paired (§3.4.2), test vectors (§3.4.3), and its check (§9.6); §4, §10 and §11 add
a paragraph or an item each. The version 1.11 proof, upgraded with its Bitcoin attestation (block 978278), was renamed to
`b-poh-statements.md.r12.ots`. The new file was stamped by hand when it was pushed (SHA-256
`02975720e0f84e84527c6aca9e4ae825d37b7b7eacf1314d7b0d54e500a57962`). The RFC 3161 manifest rides the weekly run.

### 2026-11-30 — `b-poh-statements.md` revised (version 1.11)

An iPhone's B-PoH app, defined before its first press: version-3 `b-poh` records name their `platform` (`android` or `ios`, §5), which tells what was attested at enrollment, the key or the app; §6 gives the iPhone origin form `ios:app-id:<team ID>.<bundle ID>` and requires a record's platform and origin to agree; §6.1 says an iPhone key has no key statement; §10 and §11 add a line each. The version 1.10 proof was renamed to `b-poh-statements.md.r11.ots`. The new file was stamped by hand when it was pushed.

### 2026-11-28 — `b-poh-statements.md` revised (version 1.10)

A B-Mail may be signed as a free address (§3.1), and a checker first confirms Look up answers that same address (§9.4). The version 1.9 proof was renamed to `b-poh-statements.md.r10.ots`. The new file was stamped by hand at the push (SHA-256 `a562f71bed5d0d7ce205399631c3e83b99556d9b59bc64b75575f680109ada49`). The RFC 3161 manifest rides the weekly run.

### 2026-11-27 — `b-poh-statements.md` revised (version 1.9)

A free address (`B:…`) may list passkeys as an `@name` does: §3.2 defines the address form of the `b-name/v1` line, which carries a salt so that no one can list addresses from the log's fingerprints; §7.1 and §7.3 say how the registry binds and publishes them. The `@name` form and the B-Mail statement are unchanged. The version 1.8 proof was renamed to `b-poh-statements.md.r9.ots`. The new file was stamped by hand at the push (SHA-256 `da61b1277e58dad1ea434277ad1d0114a20f62c88b4f8996eb42a341b433b0fe`). The RFC 3161 manifest rides the weekly run.

### 2026-11-26 — `b-poh-statements.md` revised (version 1.8)

B-Mail thanks, from the services as they run since 2026-11-25: §8.5 the optional recipient `@name` (`toname`), checked with the registry's Look up and never signed, and the links the result offers after the press; §11 where that name goes. The statement format is unchanged. The version 1.7 proof was renamed to `b-poh-statements.md.r8.ots` while still CALENDAR-ONLY (stamped 11:02, an upgrade at 12:42 found it not yet complete); `ots-upgrade.sh` finds every `*.ots`, archived ones included, so its Bitcoin attestation will still be added. The new file was stamped by hand at the push (SHA-256 `9e97dda6383bfe5a1088318b2bd92bcc8ec2563aa91ee860888eef0340960a7f`). The RFC 3161 manifest rides the weekly run.

### 2026-11-26 — `b-poh-statements.md` revised (version 1.7)

§6.1 reserves key statements: signed by the signing service about a key held in a phone's secure chip, never pressed by a
person, and revocations that carry two dates. The format is not yet defined; nothing else changed. The version 1.6 proof was
renamed to `b-poh-statements.md.r7.ots` and keeps the evidence of what version 1.6 said; the new file was stamped by hand at the
push (SHA-256 `86c4b627e2906951abddd502b03d6f6494ed788ae0db8a8cf710aca7001c2775`). The RFC 3161 manifest rides the weekly run.

### 2026-11-25 — `b-poh-statements.md` revised (version 1.6)

Version-3 records, the day the services began writing them: a record names its PRESS (`press`, in place of `poh`: §1, §5), and an
opening's origin is held to that press (§6, step 3). Version-2 records are unchanged. The version 1.5 proof was renamed to
`b-poh-statements.md.r6.ots` and keeps the evidence of what version 1.5 said; the new file was stamped by hand at the push (SHA-256
`3a4b8c133d970fdeff4e27ea67c309d4df1684b73e62d53814c79ea48a64f567`). The RFC 3161 manifest rides the weekly run.

### 2026-11-25 — `b-poh-statements.md` revised (version 1.5)

Attached files and rewritten links, from the services as they now run: the signing page signs files by fingerprint (§8.5), the
`attachment:` line's form and two reserved names (§3.1), one rule for files in every checker (§9.2), rewritten links unwrapped
locally (§9.1), and the limit on *never sent to a server* for a link a security service rewrote (§8.1, §10). The statement format
is unchanged. The version 1.4 proof was renamed to `b-poh-statements.md.r5.ots` and keeps the evidence of what version 1.4 said
(it carried its Bitcoin attestation since the 2026-11-22 upgrade); the new file was stamped by hand at the push (SHA-256
`cad0bb6603334c4954671b5caef184c94a51ca733a219b55c8056b47d58e7c16`). The RFC 3161 manifest rides the weekly run.

### 2026-11-19 — `b-poh-statements.md` revised (version 1.4)

§3.5 reserves `b-ticket/v1`, a seat holder's own record of a film's premiere, stating what it will do so its date is fixed; its
format will be defined when it is built. Nothing else in the specification changed. The version 1.3 proof was renamed to
`b-poh-statements.md.r4.ots` and keeps the evidence of what version 1.3 said; the new file was stamped by hand at the push
(SHA-256 `8074185729912f11ee4fffd874e0ea6b6f98fbb24f180407de19c40eec85bade`).

### 2026-11-14 (later) — `b-poh-statements.md` revised (version 1.3): corrections

An adversarial review before the paper found two things wrong, and both are corrected in place with the old wording named in §13
and in the text: §10 had said an agent "cannot press" (a software authenticator can, with nobody present), and §9.2 compared only
a mail's plain-text part (readers are shown the HTML part, which is now compared too). §10 and §11 also now state the checker's
limits and what the operator's servers see. The statement format is unchanged. The version 1.2 proof was renamed to
`b-poh-statements.md.r3.ots` (⚠️ it was a few hours old; whether it had its Bitcoin attestation when retired is recorded in the
commit message) and the new file was stamped by hand at the push (SHA-256 `e02eff95ff7b1e972f4705aa160de8982102409c65dc439c1d9e41fb31db05a3`).

### 2026-11-14 — `b-poh-statements.md` revised (version 1.2)

Anyone can now sign a mail in the browser (§8.5), so a B-Mail also arrives from ordinary mail apps: §8.4 says how such a mail
carries its signature, §9.1 finds the check link in the mail's text and never in quoted text, and §9.2 compares the body as
words. The statement format is unchanged. The version 1.1 proof was renamed to `b-poh-statements.md.r2.ots` and keeps the
evidence of what version 1.1 said; the new file was stamped by hand at the push (SHA-256 `99f686f5e5e9e9bd7e2ccf9ca12facd773d883b509e1d3f7186e64fa9224b2e9`).

### 2026-11-13 — `b-poh-statements.md` revised (version 1.1)

§3.4 reserves `b-agreement/v1`, an agreement pressed once by each of two parties, stating what it will do so its date is
fixed; its format will be defined when it is built. Nothing else in the specification changed. The version 1 proof was
renamed to `b-poh-statements.md.r1.ots` and keeps the evidence of what version 1 said; the new file was stamped by hand at
the push (SHA-256 `ac55370f79d60587036837115e3e1ccbe1e7991d5672be8bcb7787d42e30b151`).

### 2026-11-13 — `b-poh-statements.md` published (version 1, draft dated 2026-11-12)

First public version, written from the services as they ran on 2026-11-12: the `b-mail/v1` and `b-name/v1` statements, the
press, the record and the log, the opening and the proof, binding a passkey to an `@name`, the carriers, and the check.
`b-post/v1` is reserved: what it will do is stated, and its format will be defined when it is built. Stamped by hand at the
push.
