# B-PoH Signed Statements, version 1

**Authors:** Thon Ly · Miss Aquarius (an AI collaborator, disclosed by name)
**Status:** draft, version 1.11, 2026-11-30 (version 1: 2026-11-12; 1.1: 2026-11-13; 1.2: 2026-11-14; 1.3: 2026-11-14; 1.4: 2026-11-19; 1.5: 2026-11-25; 1.6: 2026-11-25; 1.7: 2026-11-26; 1.8: 2026-11-26; 1.9: 2026-11-27; 1.10: 2026-11-28). It describes the services as they run today, and it may change. Where it and the
running code disagree, the code is the fact and this document is wrong. Reference implementations are listed in §12.

> **Read this first.** This text is dedicated to the public domain under
> [CC0 1.0 Universal](https://creativecommons.org/publicdomain/zero/1.0/). CC0 covers the text only: it licenses no name or
> mark (HeartBank®, B-Mail, B-PoH℠ and the others stay their owners'), and no patent right is granted to or by anyone through
> it. The authors hold no patents and seek none. Anyone who builds what it describes is responsible for their own freedom to
> operate where they are. It is provided as is, without any warranty, and it is not legal advice. A checked statement proves
> that a passkey pressed over exact text, never that a person, or any particular person, did (§1).

**What this is.** The signed-statement layer of B-PoH, the open proof-of-personhood protocol described in *B-PoH as Humanity
Layer for the AI-Native Internet*. A statement is a short, exact text that one person signs with one fresh passkey press. It
travels over ordinary mail and the web, unchanged, and anyone who receives it can check it without asking the operator.

**What it is not.** It is not a transport: SMTP and HTTPS are used as they are, and no mail server or website has to adopt
anything. It is not an identity system: a statement proves which passkey pressed, never who held it.

---

## 1. What a statement proves, and what it never proves

A checked statement proves:

1. **A press.** A WebAuthn passkey assertion with user verification (the device's own fingerprint, face or PIN check) was made
   over exactly this text. The assertion is fresh: its challenge is derived from the text, so it cannot be reused for another.
2. **A time.** The press was recorded in a public, append-only log at a stated minute, signed by the log's record key, and the log
   cannot later remove it.
3. **A name, optionally.** If the sender bound their passkey to an `@name` (§7), the passkey that pressed is one that name's
   page lists.

A statement never proves:

- **Personhood.** User verification shows that someone at the device satisfied its check. A PIN can satisfy it, and a passkey can
  be synced or shared. ⛔ Never present a checked statement as "verified human" or "verified".
- **Authorship of the words.** An agent may have drafted them. The press shows a person approved this exact text, not that they
  wrote it. That distinction is the design: **an agent drafts, a person presses.**
- **Who held the passkey.** Even with a name binding, the claim is "a passkey that @name's page lists", not "@name, the person".

**A press in the loop, later a human in the loop.** Today a statement guarantees a press. The further layers of B-PoH
(proximity, vouching and the others in the B-PoH paper) are what raise a press toward personhood. A statement records which
layers it relied on: `poh: ["passkey"]` in a version-2 record; a version-3 record names its PRESS instead (`press`, §5): which kind
of key pressed, how it was unlocked and, for the B-PoH app's keys, on which phone platform; never a claim about the person.

---

## 2. Terms

| term | meaning |
|---|---|
| **statement** | the exact UTF-8 text a person signs (§3) |
| **press** | one WebAuthn assertion, user verification required, whose challenge commits to the statement (§4) |
| **record** | the log entry for one press (§5) |
| **log** | the public append-only log of records, `log.333.eco/origin` (§5) |
| **opening** | the parts of the press that let anyone recompute it, including the passkey's public key (§6) |
| **proof** | a record number plus its opening |
| **name binding** | a statement of kind `b-name/v1`, listed by the registry for an `@name` (§7) |
| **carrier** | how a statement and its proof travel: a check link, attachments, a header (§8) |
| **checker** | anything that verifies a statement on arrival (§9) |

Encodings: `b64u` is base64url without padding; `sha256` is SHA-256; `u32`/`u64` are big-endian unsigned integers; `lp(x)` is
`u32(len(x)) || x`; `jcs` is RFC 8785 JSON canonicalization.

---

## 3. Statement kinds

Every statement starts with its kind on the first line and ends with exactly one newline. Lines end with LF (U+000A), never CR.

### 3.1 `b-mail/v1`: a mail message

```
b-mail/v1
from: <From header>
to: <To header>
cc: <Cc header>                      (only when there is one)
subject: <Subject header>
name: @<name> or B:<address>         (only when the sender signs as an @name or a free address, §7)
salt: <32 lowercase hex characters>
attachment: <sha256 hex> <file name> (one line per attachment, in order)

<body>
```

- Header values are the decoded header, with every run of whitespace collapsed to one space and trimmed.
- **The recipients are inside what is signed.** One press covers one message to these people. A copy of the signature in another
  mail, or forwarded to someone it did not address, fails the check (§9.2).
- **Bcc is never listed**, because the signed text travels to every recipient. A message with Bcc recipients is not signed; send
  the Bcc copy as its own message.
- `salt` is 16 random bytes. The log publishes each statement's fingerprint, and without a salt a short message ("I resign")
  could be confirmed by guessing. With it, only those who hold the text can check it.
- `<body>` is the plain-text body, line endings converted to LF, trailing newlines removed, then one LF added.
- Each `attachment:` line is the file's SHA-256 in lowercase hex, a space, and the file's name with every run of whitespace
  collapsed to one space and trimmed, so a name can never add a line. The names `b-mail.txt` and `b-mail-proof.json`, in any
  case, are reserved for the carrier (§8.2) and are never one of the message's own files.

### 3.2 `b-name/v1`: a passkey signs as a name or a free address

For an `@name`:

```
b-name/v1
name: @<folded name>
```

For a free address (since v1.9):

```
b-name/v1
name: B:<address>
salt: <32 lowercase hex characters>
```

Exactly these lines. `<folded name>` is the name as the registry keys it (lowercase, without punctuation), matching
`[a-z0-9._-]{1,64}`. `<address>` is the free address as every page shows it: twelve characters of Crockford's base32 in capitals
(no I, L, O or U), the last a check character, in three groups of four joined by hyphens (`B:7K3M-9XD2-QH4N`). This statement is
public on purpose: its proof is published so that anyone can learn which passkey signs as that name or address (§7).

An `@name` statement carries no salt. **An address statement always carries one**, 16 random bytes made by the holder's own
browser. The log publishes each record's fingerprint (§5), and an address has only 55 random bits, so without a salt anyone could
try every address against the log and list every address that shows a passkey. The salt is published only in that address's own
answers (§7.3), so a checker who already has the address can recompute the record, and nobody can list addresses.

### 3.3 `b-post/v1`: a post on a social network or the web (reserved; its format is not yet defined)

What it will do, stated now so its date is fixed: a post on a social network or a website, drafted by a person or by their
agent, is pressed with the person's passkey over its exact text and each attached file by fingerprint, together with the
network and the author's handle there. The post carries its check as a link, in the post or in the network's own link field,
whose fragment holds the statement and its proof (§8.1). Readers, and the agents that read for them, check it against the log
and against the author's `@name` page (§9), and keep or hide posts in their own feeds by it, each by their own choice, with no
shared score. The network changes nothing. A press shows that a person approved this exact post, not that they wrote it (§1).
The format follows §3.1's shape (a salt where the post is not public) and will be defined when it is built.

### 3.4 `b-agreement/v1`: an agreement between two parties (reserved; its format is not yet defined)

What it will do, stated now so its date is fixed: two parties, each an `@name` or a business `#tag`, record what they both
agreed. One exact text names both parties and what each gives the other, and each party presses it once with a passkey.
That makes two ordinary records (§5) over the same statement. The text is the agreement and travels with the parties; the
log holds only its fingerprint, and a salt keeps short agreements from being confirmed by guessing. Any change to the text is
a different statement, so a changed text is a new offer and can never be accepted in place of the old one. Which press came
first, and whether an offer was withdrawn before the other party pressed, is decided by the log's order, never by the
recorded minute. A business is a party only through a person who presses for it, because only a person holds a passkey;
an agent may draft an agreement; each press is a party's own passkey's (§10 says what that does and does not show). A checker reports that both passkeys pressed this exact text; it never
says that the agreement is valid, binding or kept, and it never reports who held a passkey (§1). The format follows §3.1's
shape and will be defined when it is built.

### 3.5 `b-ticket/v1`: a seat at a film's premiere (reserved; its format is not yet defined)

What it will do, stated now so its date is fixed: a person who held a seat at a film's premiere, bought or given to them,
presses with their own passkey a statement that they held it, naming the film, the premiere and the seat. It is a keepsake:
a record that stays the holder's own. The log holds only its fingerprint, the holder keeps the text, and a salt keeps it from
being confirmed by guessing. It is not a token and carries no value: it cannot be sold, it is no share in anything the film
earns, and nothing is paid through it. How the film's side vouches for the seat will be defined with the format. A checker
reports that a passkey pressed this exact text; it never says that the holder attended, and it never reports who held the
passkey (§1). The format follows §3.1's shape and will be defined when it is built.

---

## 4. The press

The signer's device presses on the signing service (`sign.333.eco`), whose relying-party ID is `sign.333.eco`. The service
never receives the statement's text, only its fingerprint, except for `b-name/v1` (§7.2).

1. **The claim.** The signing page builds a claim object for the statement:
   `{ v: 2, sha256: <sha256 of the statement, hex>, mime: "text/plain", bytes: <byte length>, source: <an IPTC digital source
   type, e.g. "digitalCreation" or "compositeSynthetic">, tool: "sign.333.eco", declared: true }`. `rights` is optional.
   No other fields are allowed; there is no free text in a claim.
2. **The challenge.** The service picks a 32-byte `nonce` and sets
   `claimCommitment = b64u(sha256("b-origin/claim/v1\0" || nonce || sha256(jcs(claim))))`. This string is the WebAuthn challenge.
3. **The assertion.** The person's device makes a WebAuthn `get` assertion with `userVerification: "required"`. The service
   verifies it against the passkey it has on file.
4. **The record.** The service writes the record (§5) and returns to the signer's own page: the record number, the record, and the
   opening (§6). The opening goes nowhere else unless the signer sends it.

---

## 5. The record and the log

A record is one JSON object:

```
{ "t": "record", "v": 2, "index": <n>, "claim": <the claim>,
  "claimCommitment": <b64u, §4>, "assertionCommitment": <b64u, §6>,
  "ownerTag": <b64u>, "handlePointer": <b64u, random>, "poh": ["passkey"],
  "witnessedAt": "YYYY-MM-DDTHH:MMZ", "kid": <record key id>, "witnessSig": <b64u> }
```

A **version-3** record (from the switch; until then every record is version 2) carries `"v": 3` and `press` in place of `poh`:

```
{ "t": "record", "v": 3, …, "press": { "key": "passkey" }, … }
{ "t": "record", "v": 3, …, "press": { "key": "b-poh", "unlock": "biometric", "shown": "app", "platform": "android" }, … }
```

- `press.key` is `passkey` (a passkey pressed on the signing page) or `b-poh` (a key held by the B-PoH app in the phone's secure
  chip, enrolled with a proof from the phone's platform). For `b-poh`: `unlock` is `biometric` or `pin` (the one way that key
  unlocks: `biometric` is whichever sensor the phone has, a face or a finger; `face` and `touch`, reserved in v1.6, are never
  written), `shown` is `app` (the app showed the words) or `site` (the asking site's page showed them, through the phone's passkey
  sheet), and `platform` is `android` or `ios`. It says what pressed, never who. Version-2 records keep exactly their form; a
  checker reads both.
- `platform` tells a reader what was attested when the key was enrolled, so they can weigh the press:
  - `android`: the phone attested the **key** itself: that it was made in the secure chip, and what unlocks it (Android key
    attestation, its chain checked against Google's published root and revocation list).
  - `ios`: Apple's App Attest attested the **app**: the genuine B-PoH app on a genuine iPhone. The app then vouched for the key, so
    where the key lives (the Secure Enclave) and what unlocks it are the app's word, not Apple's. An iPhone key presses only in
    the app's own screen (`shown: "app"`).

  A `b-poh` record without `platform` was written before v1.11, only in the signing service's sandbox, on Android: read it as
  `android`. ⏳ No service takes an iPhone press yet; `ios` is defined now so that its form is fixed before the first one.
- `witnessedAt` is written **to the minute**, with no seconds. Checkers must compare it as a time, never as text (§9.3).
- `witnessSig` is the log's record key's ECDSA P-256 / SHA-256 signature (raw `r || s`) over
  `"b-origin/record/v<v>\0" || jcs(record without witnessSig)`, `<v>` the record's own version (2 or 3). The key is published in the
  verifier's trust file.
- `ownerTag = b64u(HMAC-SHA256(tagKey, "b-origin/tag/v1\0" || u64(index)))`, where `tagKey` belongs to the signer's account and is
  shared with no one. Two records by one person carry unrelated tags, so **records are unlinkable unless their signer reveals them.**
- A **withdrawal** is its own entry (`t: "withdraw"`, `target: <index>`), also pressed and signed: its challenge is
  `b64u(sha256("b-origin/withdraw/v1\0" || nonce || u64(target)))`, and its `witnessSig` is over `"b-origin/withdraw/v1\0" || jcs(…)`.
  A withdrawn record stays in the log and keeps verifying; checkers say it was withdrawn.

**The log** publishes C2SP tlog tiles under `https://log.333.eco/origin/` and a signed checkpoint
(`log.333.eco/origin`, the size, the root hash). Records join the log at the next hourly checkpoint. Until then, they are listed
at `https://sign.333.eco/log/waiting`, the whole list, each one still carrying the record key's signature, so a checker can
accept a waiting record without trusting that list.

---

## 6. The opening and the proof

The opening is:

```
{ "salt", "nonce", "authenticatorData", "clientDataJSON", "signature", "credentialPublicKey" }   (each b64u)
```

The record commits to it:
`assertionCommitment = b64u(sha256("b-origin/assertion/v1\0" || lp(salt) || lp(authenticatorData) || lp(clientDataJSON) ||
lp(signature) || lp(credentialPublicKey)))`.

**Checking an opening** against a record:

1. Recompute `assertionCommitment` from the opening; it must equal the record's.
2. Recompute the challenge from `nonce` and the record's claim; it must equal `claimCommitment`.
3. `clientDataJSON` must have `type: "webauthn.get"`, challenge `claimCommitment`, and the origin the press allows: for a
   version-3 record whose `press` is `key: "b-poh"` with `shown: "app"` (pressed in the app's own screen), one of the app origins
   the verifier's trust file lists, in the form its `platform` names: `android:apk-key-hash:<…>` (the base64url SHA-256 of the
   app's signing certificate) or `ios:app-id:<team ID>.<bundle ID>`; for every other record, `https://sign.333.eco` — including an
   Android app key pressed through the phone's passkey sheet (`shown: "site"`), whose origin the browser writes. A record whose
   `platform` and origin disagree fails, as does `platform: "ios"` with `shown: "site"`, or any other `platform`. The press is
   inside the log's signature, so none of them can pose as another.
4. `authenticatorData` must start with `sha256("sign.333.eco")`, and its flags must show the user was present AND verified.
5. The signature must verify under `credentialPublicKey` (COSE) over `authenticatorData || sha256(clientDataJSON)`.

In the app's own screen, the B-PoH app writes `clientDataJSON` and `authenticatorData` itself, on both platforms, as a browser
would; what stands behind them is what `platform` names (§5). `ios:app-id:` is this specification's own form: FIDO's facet form for
iOS, `ios:bundle-id:<bundle ID>`, leaves out the team, which App Attest binds. The App Attest assertion the signing service checks
with an iPhone press is not part of the opening, so a checker verifies the key's signature and the origin itself and takes the App
Attest check on the log's signed word (`platform: "ios"`).

The result is: **a passkey whose public key is `credentialPublicKey` made a user-verified press over exactly this claim.** A proof is
`{ "kind": "b-origin-proof", "version": 1, "index": <n>, "opening": <opening> }`. ⛔ A proof never carries the signer's `tagKey`,
which would find every record they ever made.

### 6.1 Key statements (reserved; the format is not yet defined)

What it will do, stated now so its date is fixed: a press made with a key held in a phone's secure chip (`press.key: "b-poh"`,
§5) carries a **key statement**, signed by the signing service and never pressed by a person (so it is not a statement in §2's
sense). It says what the phone's own attestation showed about that key when it was enrolled: where the key lives, what can
unlock it, and the boot state, kept apart from what the app only declares. It is about the key, never the person, and it
travels only with a proof its holder shares. A **revocation**, written to the public log, carries two dates: from when the key
may have pressed for someone else, and when that became known. So it reaches backward to the presses it affects and no
further. Removing a key from an account is not a revocation and publishes nothing. A checker reports what the key statement
shows as of the press's minute; it never says that a person pressed (§1). An iPhone key (`platform: "ios"`, §5) has no key
statement: its platform attested the app, not the key. The format will be defined the day the signing
service first issues one.

---

## 7. Binding a passkey to an @name or a free address

### 7.1 What a holder does

On their registry page (`333.eco`), a holder chooses to show a passkey. The page sends them to the signing service to press the
`b-name/v1` statement for their own name (§3.2). The registry lists the passkey only after all of these hold:

1. the holder logged in with a passkey within the last 10 minutes;
2. the record's claim is the fingerprint of exactly the `b-name/v1` line for the holder's name, and the record carries the log's
   record key's signature;
3. the opening checks against the record (§6), which yields the passkey's public key;
4. the identity provider confirms the passkey that pressed is one the holder logs in with (§7.2);
5. the identity provider has told the holder about the change, by email or at their next log-in, before it is made.

The holder of a free address does the same for their address (since v1.9). The registry checks the address form of the line with
the salt the holder's page made (§3.2), and keeps the address's list apart from any `@name`'s. When the holder replaces their
address, the keys it listed are dropped, as they are when a name is given up, because their records name the old address. A
person may show the same passkey under both labels; then anyone who holds both can see that they belong to one person.

### 7.2 The identity provider's confirmation

For a `b-name/v1` press only, the signing page sends the statement's line with the press; the signing service checks the line
and its fingerprint itself, then signs a short note for the identity provider: the account that pressed (`sub`), the record
number, the app it is for, one use, 15 minutes (`aud: https://login.333.eco/keys/whose`). The registry redeems the note at the
identity provider with its own client credentials and its own pairwise identifier for the holder. The answer is yes only if the
account that pressed is the person behind that identifier; it never says who pressed otherwise.

### 7.3 What the registry publishes

`GET https://333.eco/api/v1/names/{name}` returns, among the page's fields:

```
"keys": [ { "key": <credentialPublicKey, b64u>, "record": <n>, "since": <witnessedAt>, "until": <time or null> } ]
```

`{name}` is an exact `@name`, or (since v1.9) an exact free address with its `B:` (`/api/v1/names/B:7K3M-9XD2-QH4N`). For an
address, each entry also carries the `"salt"` of its record's line (§3.2), and the answer's `"name"` is the address. An address
whose holder sends visitors to their `@name` answers that name's page instead; its `"name"` is then the `@name`, and a checker
compares that field with the name the statement claims before it trusts a key.

Removing a key sets `until`; the entry stays, so a statement signed while the key was shown still checks. Which device a key is
on is kept privately for the holder and never published.

---

## 8. Carriers

### 8.1 The check link (preferred)

```
https://explorer.333.eco/b-mail#m=<b64u(statement)>&p=<b64u(json(proof))>
```

The statement and its proof travel in the URL **fragment**, which browsers never send to a server. The page reads them once,
clears them from the address bar before any other script runs, and checks everything in the reader's browser (§9). When the link
would be longer than 16,000 characters, the sender uses §8.2 instead.

⚠️ **A mail security service may rewrite the link.** Measured 2026-11-25: one organization's Proofpoint URL Defense rewrote every
link in a B-Mail, moving the `#` into its own path (`urldefense.com/v3/__https://explorer.333.eco/b-mail*m=…`). A click then sends
the statement and proof to that service's server, which already holds the mail, and it redirected to the original link with the
fragment intact. So *never sent to a server* holds only for a link nobody rewrote. A checker unwraps such links locally (§9.1).

### 8.2 Attachments (fallback)

`B-Mail.txt` holds the statement's exact bytes (base64 transfer encoding, so no byte changes in transit), and
`B-Mail-proof.json` the proof.

### 8.3 The header

```
B-Mail: v1; record=<n>; check=https://explorer.333.eco/origin/<n>; name=@<name>
```

For filters and agents. The header is a hint: a checker never trusts it alone (§9).

### 8.4 The signature line (informative)

A mail written in an ordinary mail app (§8.5) carries the same facts as text: after the body, a line that is only `-- `, then the
sender's name (and their `@name` page), then *Signed with HeartBank®* with the check link (§8.1), behind those words or as plain
text. It carries no image and no header of ours.

Sent mail shows the sender's name beside the B-Emblem, linking to the check (§8.1) and to their `@name` page, and the words
*signed with HeartBank®* (and, by default, the same in Khmer), linking to the record. ⛔ No remote image, no tracking pixel, no
click log: the emblem is attached inside the message.

### 8.5 Signing in the browser (informative)

Anyone can sign a mail at `https://sign.333.eco/b-mail`. The person writes the message there; the page builds the statement
(§3.1), shows exactly what the press will sign, and sends the signing service only the statement's fingerprint (§4). After the
press the page gives the signed message (§8.4) to the person alone, to send from their own mail app. Nothing is returned to any
other page or address.

- **The salt is made in the page.** A link may fill the fields in, shaped like `mailto:`
  (`#to=…&cc=…&subject=…&body=…&from=…&fromname=…&name=…&toname=…&made=…`, each value percent-encoded, read from the fragment once and
  cleared), which is how an agent hands a person a draft. Whoever wrote the link does not know the salt, so they cannot compute
  the statement's fingerprint or find its record. The page says a link filled it in, and every word can be changed before the press.
- **A thank, offered after the press (informative).** The person may type the `@name` of someone they write to (*Their @name*; a link may fill it as `toname`). ⛔ It is never part of the statement. The page asks the registry's public Look up (§7.3) whether that name has a page; if it does, the signed result offers *Thank @them*, a link to that person's page at 333.eco carrying `?thank=b-mail`, never pre-selected. The thank is the registry's own, with its own press. When files were signed, the result also links to keeping or giving them at B-Origin; this page never uploads them.
- A whole statement may be handed over instead (`#bmail=<base64url of the statement>`); it is shown whole and cannot be edited
  there. Its author knows its salt, and so can see that a record exists for it, never whose press made it.
- **Files are signed by fingerprint and never uploaded.** The page reads each chosen file in the browser and adds its
  `attachment:` line (§3.1); only the statement's fingerprint leaves the device. The person attaches the same files to the mail
  (a `mailto:` link cannot). At most 20 MB of files in all (mail services count the encoded size, about a third larger), and a
  file named `b-mail.txt` or `b-mail-proof.json`, in any case, is refused. *(Versions up to 1.4 said this page signs no
  attachments.)*

---

## 9. Checking a statement

A checker receives a message and decides what to say about it. It reports facts, each scoped; it never says "verified".

### 9.1 Find the statement

From the check link (§8.1), in the HTML part or in the mail's text, else from the attachments (§8.2). ⛔ A link inside quoted
text (a `>` line, a `blockquote`) belongs to the mail being quoted, never to this one: a reply that quotes a B-Mail is not a B-Mail. With neither, report *a B-Mail mark with
nothing to check it with*.

**Rewritten links.** A mail security service may rewrite every link in both parts (§8.1). Before looking for the link and before
comparing text (§9.2), a checker unwraps Proofpoint URL Defense (v1 to v3) and Microsoft Safe Links locally, ⛔ never asking the
rewriter. What comes out must still be an `https://explorer.333.eco/b-mail#` link to count. What follows a wrapper is the mail's
own text: a v3 wrapper ends at the first `$` after `__;`; after the others, a trailing run of `.,;:!?)]}` stays as it was.

### 9.2 Compare the message with what was signed

- the `from:` address equals the message's From address;
- **the reader is among the signed recipients** (`to:` and `cc:`), by any of the reader's own addresses;
- the `subject:` equals the message's Subject (whitespace collapsed);
- the body, before the signature block and with rewritten links unwrapped (§9.1), equals the signed body **as words**: every run of whitespace counts as one space.
  A mail app re-wraps long lines, drops a line's trailing space and adds or removes blank lines, and none of that changes a
  word; a changed, added or removed word differs, and so does a space put inside a word. The signature block starts at the
  last line that is only `--`, with or without its trailing space;
- ⛔ **every text part is compared, the HTML part too.** Mail apps show the HTML part, so a checker that compared only the
  plain part would pass a press over innocent plain text beside different words in the HTML. The HTML part is read as text
  (block ends and `<br>` as line ends, tags removed, entities decoded) and must say the signed words by the same rule; where it
  has no `--` line, what follows the signed words may be only a signature line (§8.4). A checker given one part says which
  part it compared. ⚠️ This reads the markup, not the rendering: text hidden or drawn by a style sheet is not seen as a reader
  sees it;
- the message's files, leaving out any named `b-mail.txt` or `b-mail-proof.json` in any case (the carrier), are exactly the listed
  fingerprints as a **multiset** (a fingerprint listed twice needs two files; two copies of a file listed once is one too many),
  compared in lowercase. ⚠️ A service that rebuilds attachments (stripping active content from Office files or PDFs) changes the
  bytes, and the file then differs; not yet measured.

Any difference: report *a B-Mail mark that doesn't match this message* and which part. ⛔ Never treat such a message as signed.

### 9.3 Find the record

Compute the statement's SHA-256. Find a record whose claim has it, in the log or in the waiting list. Accept it only with a valid
`witnessSig` (§5). Note whether it was withdrawn. With none, report *no record of this exact message*.

### 9.4 Check the name

When the statement has a `name:` line and the proof's index is the record's: check the opening (§6), fetch the name's `keys`
(§7.3), and find the passkey's public key there. For a free address (`name: B:…`, since v1.10), first check that the answer's
`"name"` is that same address: an address whose holder sends visitors to their `@name` answers the `@name`'s page, whose keys say
nothing about the address, so the name is then not shown as checked. Compare `witnessedAt` with `until` **as times** (a minute-precision signing and a
millisecond removal sort wrongly as text). Report *signed with @name's passkey* (or the address's) only if the key is listed and the statement
was signed before any `until`.

### 9.5 Report

| the checker found | it says |
|---|---|
| everything matches, the key is listed | signed with @name's passkey (record n) |
| everything matches, no name or no proof | this exact message was signed (record n) |
| the message differs from the statement | a mark that doesn't match this message: … |
| the key isn't listed, or was removed before | signed, but not confirmed as @name: … |
| no record | no record of this exact message |
| withdrawn | its signer withdrew it |
| the log or registry can't be reached | couldn't be checked just now (⛔ never read as fine) |

Readers may keep their own list of names whose messages they mute. ⛔ A list is the reader's alone: never shared, never a score.

---

## 10. Security considerations

- **A press does not show that a person pressed.** A signature needs a fresh assertion with user verification, but user
  verification is the authenticator's own report. A software authenticator reports it with nobody present (browsers ship one for
  testing), this specification asks for no attestation, and a new account needs only a passkey. So a script can press, and a
  holder can give a software passkey to an agent. ⛔ Never write that an agent cannot press, or that a press costs a human act.
  *(Versions 1 to 1.2 said "an agent can draft, prepare and send, but cannot press." That was wrong.)*
- **What a named statement adds instead is accountability.** The passkey that pressed is one a name's page lists (§7), the name
  is held by someone who can lose it, and a reader keeps or mutes a name on their own list (§9.5). A statement with no name
  shows only that some passkey pressed this exact text, which anyone can arrange.
- **The checker is the page the mail links to.** A reader with nothing installed checks on whatever page the link opens, and a
  forged mail can link to a look-alike that shows every line as passing. The check is only as good as the reader's attention to
  the address (`explorer.333.eco`), or their use of a checker the mail did not choose: an address they typed, their own mail
  client, their own agent.
- **What the browser check does not do.** The check page shows the signed statement and what the log and the name's page say
  about it. It does not see the mail: comparing the two (§9.2) is done by the reader's eyes there, or by a checker that holds
  the mail. The reader may choose or drop the files they received, which the page compares in the browser by the rule of §9.2
  and never uploads.
- **One press, many recipients.** One press covers one text to all the people it names, however many. Mail that reaches a
  reader through a mailing list fails §9.2 exactly as a copied link does, since the reader is not a signed recipient.
- **Copied signatures.** Binding the recipients makes a copied link fail for anyone it did not address. A recipient can still
  show their own copy to others; the check page shows the message as signed, so a reader compares.
- **The operator.** The log's record key signs every record; checkpoints and witnesses make the log append-only and its history
  checkable. A compromised operator could sign false records but could not remove published ones unnoticed.
- **Synced and shared passkeys.** A passkey synced across devices, or shared, presses for whoever holds it. This is why the
  claim is "a passkey", not "a person".
- **Fragments.** The check link keeps the text out of servers' logs, but it is in the reader's browser history and passes through
  any link scanner the mail provider uses, which already holds the mail. A link that a security service rewrote carries the
  fragment in its path, so a click sends the statement to that service (§8.1).
- **Two platforms, two proofs.** An Android press stands on the phone's own attestation of the key; an iPhone press stands on
  Apple's attestation of the app, and on the app's word about its key (§5). Neither shows that a person pressed. A checker may
  weigh them differently; it never presents an iPhone key's unlock as attested.
- **Names.** A name binding is only as strong as the holder's account: the fresh log-in, the identity provider's confirmation and
  the advance notice are the guards.

## 11. Privacy considerations

- Unrevealed records are unlinkable (§5). Showing a passkey on a name links only the records whose proofs are shared.
- The salt (§3.1) keeps short messages from being confirmed by guessing.
- A recipient's `@name` typed on the signing page (§8.5) goes to the registry's Look up, never to the signing service, and never into the statement. The check page's *Thank @x* link carries the signer's `@name` to the registry; the check page's own visit counter records that link with the name masked (`/@`).
- No remote images, no tracking, no click log, and nothing in the mail reports that it was opened. ⚠️ Checking is not
  invisible to the operator: a named check asks the registry for the name's keys (§7.3), and a record's first hour is read from
  the signing service's waiting list (§5), so the operator's servers see the checker's network address, the name and the time,
  never the message. *(Versions up to 1.2 said a recipient's opening a message "is never reported to anyone", which is true of
  the mail and was too wide for the check.)*
- **Who must be trusted, today.** The log's operator, its record key, and the registry's live answer about a name's keys are one
  party's. Outside timestamps (three authorities and Bitcoin) fix when each log state existed; outside witnesses are not yet
  admitted. Until they are, "public and append-only" rests on that operator and those clocks.
- A holder's devices and language are theirs: device names are private, and a language is shown only if they choose it.
- A record pressed with the B-PoH app names the phone's platform (`android` or `ios`, §5), so anyone reading the log learns which
  kind of phone made it, never which phone.

## 12. Reference implementations

- **The verifier:** `@333eco/origin-verify` (CC0): the record, log and opening checks (§5, §6).
- **The check page:** `explorer.333.eco/b-mail` (§8.1, §9).
- **The signing page:** `sign.333.eco/b-mail` (§8.5).
- **A checker for agents:** the `check_statement` tool of the MCP server at `developers.333.eco/mcp` (§9).
- **The registry's Look up API:** `333.eco/api/v1/names/{name}` (§7.3), described at developers.333.eco.

## 13. Changes

- **v1 (draft), 2026-11-12:** first version, from the live services.
- **v1.1 (draft), 2026-11-13:** §3.4 reserves `b-agreement/v1`, an agreement pressed by two parties; nothing else changed.
- **v1.4 (draft), 2026-11-19:** §3.5 reserves `b-ticket/v1`, a seat holder's own record of a film's premiere; nothing else changed.
- **v1.8 (draft), 2026-11-26:** B-Mail thanks, from the live services (2026-11-25): §8.5 the optional recipient `@name` (`toname`), checked with Look up, never signed, and the *Thank @them* and keep-or-give links after the press; §11 where that name goes. The statement format is unchanged.
- **v1.9 (draft), 2026-11-27:** a free address (`B:…`) may list passkeys as an `@name` does (§3.2, §7.1, §7.3). Its `b-name/v1`
  line names the address in the form every page shows and carries a salt, published only in that address's own Look up answer,
  because an unsalted line could be found by trying all 2^55 addresses against the log. The `@name` form is unchanged. The B-Mail
  statement (§3.1) still names only an `@name`.
- **v1.10 (draft), 2026-11-28:** a B-Mail may be signed as a free address (§3.1: `name: B:<address>`, the form pages show); a
  checker confirms that Look up answers that same address before trusting its keys (§9.4), since an address that sends visitors to
  an `@name` answers the name's page. Nothing else changed.
- **v1.11 (draft), 2026-11-30:** an iPhone's B-PoH app, defined before its first press. Version-3 `b-poh` records name their
  `platform` (`android` or `ios`, §5), which tells what was attested at enrollment: the key, or the app. §6: the iPhone origin form
  `ios:app-id:<team ID>.<bundle ID>`, and a record's platform and origin must agree. §6.1: no key statement for an iPhone key.
  §10 and §11: the two proofs, and what the new field shows. `unlock` is `biometric` or `pin` on both platforms; `face` and
  `touch`, reserved in v1.6, were never written. Records written before v1.11 keep their form.
- **v1.7 (draft), 2026-11-26:** §6.1 reserves key statements, signed by the signing service about a key held in a phone's secure
  chip, and revocations that carry two dates; nothing else changed.
- **v1.6 (draft), 2026-11-25:** version-3 records: `press` in place of `poh` (§1, §5), and the opening's origin held to
  the press (§6). Version-2 records are unchanged.
- **v1.5 (draft), 2026-11-25:** attached files and rewritten links, from the live services. §8.5: the signing page signs files by
  fingerprint, never uploading them (20 MB in all; the carrier's names refused). §3.1: the `attachment:` line's form and the two
  reserved names. §9.2: one rule for files in every checker (a multiset, in lowercase). §9.1: rewritten links are unwrapped
  locally, measured the same day on a real Proofpoint-wrapped B-Mail. §8.1 and §10: a rewritten link sends the fragment to the
  rewriter on a click. The statement format is unchanged.
- **v1.3 (draft), 2026-11-14, later:** corrections after an adversarial review. §10 no longer says an agent cannot press: a
  software authenticator can, so a press shows a passkey, never a person, and what a named statement adds is accountability to a
  name. §9.2 compares every text part, the HTML part too (comparing only the plain part let different words pass in the HTML).
  §10 and §11 now say that the checker is the page the mail links to, that the browser check does not see the mail, that one
  press covers any number of recipients, what the operator's servers see when a statement is checked, and who must be trusted
  today. The statement format is unchanged.
- **v1.2 (draft), 2026-11-14:** anyone can sign a mail in the browser (§8.5: the salt made in the page, a link that fills the
  fields in, the result given to the person alone), so a B-Mail now also arrives from ordinary mail apps. For those: §8.4 says how
  such a mail carries its signature; §9.1 finds the check link in the mail's text too, and never in quoted text; §9.2 compares the
  body as words. The statement format (§3.1) is unchanged, and a mail that matched under v1.1 still matches.
