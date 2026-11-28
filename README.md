# chinese-wordlist

A **frequency-ranked wordlist of ~45 million unique Chinese passwords**, built from a decade of
publicly-leaked credential corpora and sharpened by cracking real hash dumps against it.

Generic lists like `rockyou.txt` underperform badly against Chinese targets — not because the
passwords are stronger, but because they're *different*. This list is built from the ground up on
Chinese-user data, so the passwords that actually matter (`5201314`, `woaini`, `7758521`, `qq`+birthday)
rank where they belong: at the top.

> ⚠️ **For authorized security testing, password-strength auditing, and research only.** The list
> contains passwords only — no emails, usernames, or other personal data.

## Download

The full list is distributed as a **[Release](../../releases)** asset (it's ~500 MB, over GitHub's
file limit for the repo tree):

- `chinese_wordlist.txt.gz` — 45M unique passwords, most-common first (~271 MB gzipped)

A **[1 MB sample of the top 100,000](sample_top100k.txt)** lives in the repo so you can eyeball it.

## At a glance

| | |
|---|---|
| Unique passwords | **45,063,437** |
| Ordering | by observed frequency (most common first) |
| Sources | Tianya, NetEase/126, RenRen, Duowan (plaintext) + Chinese-provider lines mined from combo lists + passwords recovered by cracking |
| Charset | ASCII (as stored); CJK-script passwords are rare in practice |

### The most common passwords (and why)

| Password | Note |
|---|---|
| `123456`, `111111`, `000000` | universal |
| `5201314` | 我爱你一生一世 — "I love you for a lifetime," in number-homophones |
| `woaini` | 我爱你 — "I love you" (pinyin) |
| `7758521` | 亲亲我抱抱我爱你 — "kiss me, hug me, I love you" |
| `1314520`, `520520`, `5211314` | more romance-math |
| `qq123456` | QQ number muscle-memory |

## Usage

**hashcat**
```
hashcat -m 0 -a 0 -O -w 3 -r rules/best64.rule target.hashes chinese_wordlist.txt
```

**John the Ripper**
```
john --wordlist=chinese_wordlist.txt --rules target.hashes
```

Because it's frequency-ordered, it's effective even truncated — the first few million lines carry
most of the hit rate.

## How it was built

1. **Plaintext harvest** — pull passwords straight from the classic Chinese plaintext breaches.
2. **Combo mining** — filter billions of aggregated `email:password` lines down to Chinese email
   providers (`@qq.com`, `@163.com`, `@126.com`, `@sina.com`, `@139.com`, …) and keep the passwords.
3. **Dedup + frequency-rank** — count every occurrence; order by real-world frequency.
4. **Crack flywheel** — run the list against hashed Chinese breaches and fold the recovered
   plaintexts back in, so the list learns from what it cracks.

The tooling that does all of this is in [`tools/`](tools/) and is re-runnable as new data appears.

## Cracking results (how well it works)

Run against real hashed Chinese breaches on a single RTX 4070 Ti:

| Breach | Hash | Yield |
|---|---|---|
| 17173 (gaming) | unsalted MD5 | **84.8%** |
| Youku (video) | unsalted MD5 | **35.9%** |
| Xiaomi (forum) | salted MD5 | 5.1% (salted — only the common layer is practical) |
| JD.com, a bank | salted | 0% (salt not in the dump → uncrackable by wordlist) |

Cracking recovered **19.4M unique plaintexts**, ~7M of which existed nowhere in plaintext in the
source data — they came out of the GPU and grew the list. The gap between 85% and 0% is a single
design decision: **salt**.

## License / ethics

Provided for defensive security, authorized penetration testing, and research. Do not use it to
access systems you do not own or have explicit permission to test. Passwords only; no PII.
