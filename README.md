# Stonky transparency

Every decision of Stonky's live strategies is recorded as a signal - the full
book the strategy intends to hold, at the moment it decides - and appended to
the transparency log of its portfolio on its trading venue (Tessera; checkpoints
are C2SP signed notes). The log is append-only: an entry cannot be changed or removed without
changing every checkpoint that came after it.

The signals themselves are published a month later. Until then this repository
fixes the state of each log within about two minutes of every new entry (within about a
minute until 2026-11-22 20:18 UTC), and its state at the end of each day:

    checkpoints/<log>/<YYYY-MM-DD>/<HH-MM-SS>.checkpoint   a new state of the log, read at that time
                                                           (UTC): origin, number of entries, root
                                                           hash, signature, and since 2026-11-22
                                                           the witnesses' cosignatures (below)
    checkpoints/<log>/<YYYY-MM-DD>.checkpoint              the log's checkpoint at the end of the day
                                                           (stocks at 23:00 UTC, crypto at 23:55 UTC)
    <checkpoint>.ots                                       its OpenTimestamps proof
    signals/<log>/<YYYY-MM>.jsonl                          the signals of a month, published a month after it

A checkpoint commits to every signal in the log without revealing any of them.
Its OpenTimestamps proof anchors it in the Bitcoin blockchain: that the
checkpoint existed no later than its Bitcoin block, a few hours after it was
made, rests neither on our word nor on this repository's history. Once a month's
signals are published, anyone can check that they are exactly the entries these
checkpoints committed to.

## Logs

| Log | Portfolio, venue | Origin | Verifier key |
|---|---|---|---|
| `stocks` | Stocks, Interactive Brokers | `stonky.cz/signals/stocks` | `stonky.cz/signals/stocks+3e2485ba+AYsX8zyIzaVDa/sbBUaYEsEnxvI1u0v1LjZuPM7PEWPI` |
| `crypto-bybit` | Crypto, Bybit | `stonky.cz/signals/crypto/bybit` | `stonky.cz/signals/crypto/bybit+70fdcb1f+AQzGUUPfiCWD+S7rGM0WeqmT9+0DyZfO76HGc1oaI3oH` |
| `crypto-kraken` | Crypto, Kraken | `stonky.cz/signals/crypto/kraken` | `stonky.cz/signals/crypto/kraken+6a8b43b2+ATcbu3hXX+SAC+qkILoNklzZiVzuyYU+igKRf/PWygGp` |
| `crypto-okx` | Crypto, OKX | `stonky.cz/signals/crypto/okx` | `stonky.cz/signals/crypto/okx+1d2cc6b7+AXjwLFH8SVUEZNhsyIVW+1GrJSxMl3HeiqXd3IamAz9g` |

The stock log runs since 2026-10-14, the crypto logs since 2026-11-14. Until 2026-11-16 at
12:53 UTC each log was anchored once a day, at the end of the day; every new state since. The live
crypto track records start on 2026-11-17, the first whole day on which every new state of their
logs was anchored within about a minute: the crypto logs' entries of 2026-11-14 to 2026-11-16 stay
in the logs, outside those records.

## Witnesses

Since 2026-11-22 20:18 UTC the four logs request cosignatures from the independent witnesses below
before publishing a checkpoint, only when the log has grown and at most once a minute. A witness
cosigns a checkpoint only when it extends the last one the witness cosigned for that log, the
state it keeps (a consistency proof): as long as it keeps that state, it cosigns no rewritten or
forked history of the log. These witnesses serve witness-network.org's staging list
`log-list-100qps-40klogs.1` (https://staging.witness-network.org/log-list-100qps-40klogs.1), and a
staging witness may reset the state it keeps. A cosignature is a line after our signature in the
`.checkpoint` file, `— <witness> <base64>` (C2SP tlog-cosignature, with the time it was made),
checked with the witness's key below.

A checkpoint carries the verified cosignatures the writer received within 5 seconds and saved.
It lacks the cosignature of a witness that is unavailable or answers later. The writer saves
its signed checkpoint before contacting the witnesses and marks the submission unfinished until
their answers are in; after an interruption it sends that checkpoint to the witnesses again
before publishing it. A witness rejecting the history stops the log, also after a restart,
until the history is restored; a rejection that comes after the 5 seconds stops it two
checkpoints later. A witness that missed a checkpoint can cosign a later one. The witnesses,
with the page where each publishes its key:

| Operator | Verifier key | Published at |
|---|---|---|
| Geomys | `witness.navigli.sunlight.geomys.org+a3e00fe2+BNy/co4C1Hn1p+INwJrfUlgz7W55dSZReusH/GhUhJ/G` | https://witness.navigli.sunlight.geomys.org/witness.v0.json |
| IPng Networks | `krabbel.ct.ipng.ch+4b10dbd8+BO4sLOtnhktlqMCejDx9C5LDd+/xZxbmBb6BP9ZD2Def` | https://ipng.ch/s/ct/#witness (krabbel-ed25519.pub.vkey) |
| Markovian Protocol | `markovianprotocol.com/witness+41b8827f+BJKLl8rBYM0oUxSaWh9rjTldTprEpYj/SWVIGgacA9XC` | https://witness.markovianprotocol.com/about |
| Mullvad VPN | `witness.stagemole.eu+67f7aea0+BEqSG3yu9YrmcM3BHvQYTxwFj3uSWakQepafafpUqklv` | https://witness.stagemole.eu/about |
| TrustFabric | `staging.witness.transparency.goog/ring-any-bells+2e1a8dc9+BG5JTpLc3FJtwzgh1Uv+Qelz9qeOH2bfWjS1s0s+y4rL` | https://transparency.dev/witnesses |

A checkpoint made before 2026-11-22 20:18 UTC carries our signature alone, also when it is anchored again later as the day's checkpoint of a log that has not grown since: the stock log's until its first entry after that time.

## Verifying the cosignatures

On GitHub, use **Download raw** for both the `.checkpoint` and its `.ots` proof. This preserves
the original bytes even if your Git checkout would convert the checkpoint's line endings.

`verify.go` below checks a `.checkpoint` file: that it is a checkpoint of the log whose key is
given (that log's origin, a size and a 32-byte root, signed with that key), and that at least `<n>`
of the witness keys given cosign it, `<n>` being how many of them you require, from 0 to all.
The first signature line of each key given is checked, and one that does not verify fails the
whole file; a further line under the same name and key hash is neither checked nor counted. One
key given under two names, in either of its encodings, fails it too, and so does the log's key
given as a witness's (a cosignature does not sign the witness's name). With Go 1.26 or later:

    mkdir verify && cd verify && go mod init verify
    # verify.go: the program below
    go get golang.org/x/mod@v0.42.0 github.com/transparency-dev/formats@v0.0.0-20251017110053-404c0d5b696c
    go run . <checkpoint> <n> <log key> <witness key>...

The keys are the verifier keys of the tables above, a witness's also on its own page; e.g. for
the stock log with all five witnesses, two of them required:

    go run . ../checkpoints/stocks/<YYYY-MM-DD>.checkpoint 2 \
        stonky.cz/signals/stocks+3e2485ba+AYsX8zyIzaVDa/sbBUaYEsEnxvI1u0v1LjZuPM7PEWPI \
        witness.navigli.sunlight.geomys.org+a3e00fe2+BNy/co4C1Hn1p+INwJrfUlgz7W55dSZReusH/GhUhJ/G \
        krabbel.ct.ipng.ch+4b10dbd8+BO4sLOtnhktlqMCejDx9C5LDd+/xZxbmBb6BP9ZD2Def \
        markovianprotocol.com/witness+41b8827f+BJKLl8rBYM0oUxSaWh9rjTldTprEpYj/SWVIGgacA9XC \
        witness.stagemole.eu+67f7aea0+BEqSG3yu9YrmcM3BHvQYTxwFj3uSWakQepafafpUqklv \
        staging.witness.transparency.goog/ring-any-bells+2e1a8dc9+BG5JTpLc3FJtwzgh1Uv+Qelz9qeOH2bfWjS1s0s+y4rL

    // verify.go checks a .checkpoint of the Stonky transparency logs: that it is a checkpoint of the
    // log whose key is given (that log's origin, a size and a 32-byte root, signed with that key) and
    // that at least <n> of the witness keys given cosign it.
    //
    //	go run . <checkpoint> <n> <log key> <witness key>...
    package main

    import (
        "encoding/base64"
        "fmt"
        "os"
        "strconv"
        "strings"

        "github.com/transparency-dev/formats/log"
        "github.com/transparency-dev/formats/note"
        sumdb "golang.org/x/mod/sumdb/note"
    )

    func main() {
        if len(os.Args) < 4 {
            fail("usage: go run . <checkpoint> <n> <log key> <witness key>...")
        }
        cp, err := os.ReadFile(os.Args[1])
        check(err)
        witnesses := os.Args[4:]
        n, err := strconv.Atoi(os.Args[2])
        if err != nil || n < 0 || n > len(witnesses) {
            fail(fmt.Sprintf("<n> must be a number from 0 to %d, the witness keys given", len(witnesses)))
        }
        logKey, err := sumdb.NewVerifier(os.Args[3])
        check(err)
        // A cosignature does not sign the witness's name: one key given under two names, in either of
        // its encodings (0x01, 0x04), or the log's key given as a witness's, would count twice. Keys are
        // compared as their 32 bytes.
        given := map[string]string{ed25519Key(os.Args[3]): os.Args[3]}
        var keys []sumdb.Verifier
        for _, k := range witnesses {
            v, err := note.NewVerifierForCosignatureV1(k)
            check(err)
            if first, ok := given[ed25519Key(k)]; ok {
                fail("one key given twice: " + first + " and " + k)
            }
            given[ed25519Key(k)] = k
            keys = append(keys, v)
        }
        // This fails when the log's signature is missing, when the first signature line of one of the
        // keys given does not verify (a further line under the same name and key hash is neither
        // checked nor counted), and when the text is no checkpoint of the log's origin.
        c, _, opened, err := log.ParseCheckpoint(cp, logKey.Name(), logKey, keys...)
        check(err)
        if len(c.Hash) != 32 {
            fail(fmt.Sprintf("the root hash has %d bytes, not 32", len(c.Hash)))
        }
        cosigned := len(opened.Sigs) - 1 // all but the log's own signature
        if cosigned < n {
            fail(fmt.Sprintf("cosigned by %d of the witnesses given, not %d", cosigned, n))
        }
        fmt.Printf("OK: %s, %d entries, signed by the log, cosigned by %d of the %d witnesses given\n", c.Origin, c.Size, cosigned, len(witnesses))
    }

    // ed25519Key is the 32-byte Ed25519 key of a verifier key, <name>+<hash>+<base64 of its type and
    // key>, the type 0x01 (Ed25519) or 0x04 (Ed25519 cosignature/v1).
    func ed25519Key(vkey string) string {
        parts := strings.SplitN(vkey, "+", 3)
        raw, err := base64.StdEncoding.DecodeString(parts[len(parts)-1])
        if len(parts) != 3 || err != nil || len(raw) != 33 || (raw[0] != 0x01 && raw[0] != 0x04) {
            fail("not an Ed25519 verifier key: " + vkey)
        }
        return string(raw[1:])
    }

    func check(err error) {
        if err != nil {
            fail(err.Error())
        }
    }

    func fail(msg string) {
        fmt.Fprintln(os.Stderr, msg)
        os.Exit(1)
    }

## Published signals

`signals/<log>/<YYYY-MM>.jsonl` holds the entries the log gained in a month, one a line: each line
is the exact bytes of one entry, followed by a line break that is not part of it. A month ends where
the log ended on its last day, at the size of that day's `checkpoints/<log>/<YYYY-MM-DD>.checkpoint`;
an entry made on the last day after that checkpoint goes out with the next month.

An entry is a signal as canonical JSON:

| Field | Meaning |
|---|---|
| `id` | the signal's row number in Stonky's database, shared by all its records, so a log's numbers have gaps |
| `algorithm` | the strategy: `rp` risk premia, `vb` VIX basis, `bs` bond seasonality, `ebr` equity-bond outperformance reversion, `pt` pairs trading |
| `venue` | `US`: the stock portfolio at Interactive Brokers |
| `host` | the server the strategy decided on (since 2026-10-15) |
| `decided_at` | when the strategy decided (UTC) |
| `next_expected_at` | when its next signal is due: every strategy publishes its full book in every cycle, also when nothing trades, so a missing signal is a visible gap |
| `source_commit` | the commit of the strategy code that decided |
| `weights` | the book the strategy intends to hold, as weights of its own capital: long positive, short negative, `{}` flat |

`checksignals.go` below rebuilds the log's Merkle tree from all its published months and checks that
every checkpoint of the log in this repository is signed by the log's key and that each one no larger
than the published leaves is a state of that tree, with its root at its size: no published signal was
changed, left out, reordered or added after its checkpoint was anchored. It also checks that the
leaves end exactly where the log ended on the last day of the last month published. On GitHub, use
**Download raw** for the `.jsonl` files too, or a checkout of this repository (`.gitattributes` keeps
their bytes). With Go 1.26 or later, from the repository's root:

    mkdir checksignals && cd checksignals && go mod init checksignals
    # main.go: the program below
    go get golang.org/x/mod@v0.42.0 github.com/transparency-dev/formats@v0.0.0-20251017110053-404c0d5b696c github.com/transparency-dev/merkle@v0.0.2
    go run . stonky.cz/signals/stocks+3e2485ba+AYsX8zyIzaVDa/sbBUaYEsEnxvI1u0v1LjZuPM7PEWPI ../signals/stocks ../checkpoints/stocks

For October 2026 it prints:

    2026-10.jsonl: 65 signals, entries 0 to 64 of the log
    OK: 19 checkpoints are states of the tree of the 65 published signals, 2026-10-31.checkpoint included: the log held exactly these at the end of 2026-10.
    <n> later checkpoints hold signals not published yet.

    // checksignals checks the published signals of a Stonky transparency log against the log's
    // checkpoints in the stonky-transparency repository. It rebuilds the log's Merkle tree from the
    // leaves in <signals dir>/<YYYY-MM>.jsonl, the months in order, one leaf a line, and checks that
    // every checkpoint in <checkpoints dir> is signed by the log's key and that each one no larger than
    // the leaves published has the root of that tree at its size: nothing published was changed, left
    // out or added after the checkpoint was anchored. It also checks that the leaves end where the log
    // ended on the last day of the last month published, so that no signal of that month is missing.
    // It needs nothing from Stonky but the files of the repository and the log's verifier key.
    //
    //    go run . <log key> <signals dir> <checkpoints dir>
    //    go run . stonky.cz/signals/stocks+3e2485ba+AYsX8zyIzaVDa/sbBUaYEsEnxvI1u0v1LjZuPM7PEWPI signals/stocks checkpoints/stocks
    package main

    import (
        "bytes"
        "fmt"
        "io/fs"
        "os"
        "path/filepath"
        "regexp"
        "sort"
        "strings"

        "github.com/transparency-dev/formats/log"
        "github.com/transparency-dev/merkle/compact"
        "github.com/transparency-dev/merkle/rfc6962"
        "golang.org/x/mod/sumdb/note"
    )

    var (
        monthFile = regexp.MustCompile(`^\d{4}-\d{2}\.jsonl$`)
        dayFile   = regexp.MustCompile(`^(\d{4}-\d{2})-\d{2}\.checkpoint$`)
    )

    func main() {
        if len(os.Args) != 4 {
            fail("usage: go run . <log key> <signals dir> <checkpoints dir>")
        }
        msg, err := check(os.Args[1], os.Args[2], os.Args[3])
        if err != nil {
            fail(err.Error())
        }
        fmt.Print(msg)
    }

    func check(key, signalsDir, checkpointsDir string) (string, error) {
        verifier, err := note.NewVerifier(key)
        if err != nil {
            return "", fmt.Errorf("log key: %w", err)
        }
        var out strings.Builder

        // The leaves, month by month: their hashes and the tree's root at every size.
        months, err := filepath.Glob(filepath.Join(signalsDir, "*.jsonl"))
        if err != nil {
            return "", err
        }
        sort.Strings(months)
        if len(months) == 0 {
            return "", fmt.Errorf("no <YYYY-MM>.jsonl in %s", signalsDir)
        }
        tree := (&compact.RangeFactory{Hash: rfc6962.DefaultHasher.HashChildren}).NewEmptyRange(0)
        roots := [][]byte{rfc6962.DefaultHasher.EmptyRoot()} // roots[n]: the root of the first n leaves
        for _, path := range months {
            if !monthFile.MatchString(filepath.Base(path)) {
                return "", fmt.Errorf("%s: not a <YYYY-MM>.jsonl file", path)
            }
            data, err := os.ReadFile(path)
            if err != nil {
                return "", err
            }
            if len(data) == 0 || data[len(data)-1] != '\n' {
                return "", fmt.Errorf("%s: empty, or its last line does not end with a line break", path)
            }
            n := 0
            for _, leaf := range bytes.Split(data[:len(data)-1], []byte("\n")) {
                // leaf: the exact bytes of the log's entry, the line without its line break
                if len(leaf) == 0 || bytes.IndexByte(leaf, '\r') >= 0 {
                    return "", fmt.Errorf("%s, line %d: empty, or a carriage return (download the raw file)", path, n+1)
                }
                if err := tree.Append(rfc6962.DefaultHasher.HashLeaf(leaf), nil); err != nil {
                    return "", err
                }
                root, err := tree.GetRootHash(nil)
                if err != nil {
                    return "", err
                }
                roots = append(roots, root)
                n++
            }
            fmt.Fprintf(&out, "%s: %d signals, entries %d to %d of the log\n", filepath.Base(path), n, len(roots)-1-n, len(roots)-2)
        }
        published := uint64(len(roots) - 1)

        // Every checkpoint of the log: signed by its key, and a state of that same tree.
        lastMonth := strings.TrimSuffix(filepath.Base(months[len(months)-1]), ".jsonl")
        matched, later := 0, 0
        var monthEnd string
        var monthEndSize uint64
        err = filepath.WalkDir(checkpointsDir, func(path string, d fs.DirEntry, err error) error {
            if err != nil || d.IsDir() || !strings.HasSuffix(path, ".checkpoint") {
                return err
            }
            raw, err := os.ReadFile(path)
            if err != nil {
                return err
            }
            cp, _, _, err := log.ParseCheckpoint(raw, verifier.Name(), verifier)
            if err != nil {
                return fmt.Errorf("%s: %w", path, err)
            }
            if m := dayFile.FindStringSubmatch(d.Name()); m != nil && m[1] == lastMonth && d.Name() > monthEnd {
                monthEnd, monthEndSize = d.Name(), cp.Size
            }
            if cp.Size > published {
                later++ // a state of the log after the leaves published so far
                return nil
            }
            if !bytes.Equal(cp.Hash, roots[cp.Size]) {
                return fmt.Errorf("%s: its root for %d entries is not the root of the published leaves", path, cp.Size)
            }
            matched++
            return nil
        })
        if err != nil {
            return "", err
        }
        if monthEnd == "" {
            return "", fmt.Errorf("no checkpoint of a day of %s in %s", lastMonth, checkpointsDir)
        }
        if monthEndSize != published {
            return "", fmt.Errorf("the published signals are %d entries, but the log held %d at the end of %s (%s)", published, monthEndSize, lastMonth, monthEnd)
        }
        fmt.Fprintf(&out, "OK: %d checkpoints are states of the tree of the %d published signals, %s included: the log held exactly these at the end of %s.\n", matched, published, monthEnd, lastMonth)
        fmt.Fprintf(&out, "%d later checkpoints hold signals not published yet.\n", later)
        return out.String(), nil
    }

    func fail(msg string) {
        fmt.Fprintln(os.Stderr, msg)
        os.Exit(1)
    }

## Verifying a timestamp

Upload a `.checkpoint` file with its `.ots` proof at https://opentimestamps.org,
or use the client with a Bitcoin node:

    pip install opentimestamps-client
    ots verify checkpoints/stocks/2026-10-14.checkpoint.ots

A proof made the same day can still be pending; the next daily runs add the
Bitcoin attestation.

## Failed records

Days on which a log's checkpoint did not get its proof on its own day. A proof
made later does not show that the day's signals existed on that day, so every
such day is listed here.

| Date | Concerns | Reason |
|---|---|---|
| 2026-11-11 | Stocks: `checkpoints/stocks/2026-11-11.checkpoint`, the 5 entries the log gained that day (its size went from 100 to 105) | The OpenTimestamps stamp at 23:00 UTC failed and the job did not try again that day. The proof was made by the next run, on 2026-11-12 at 23:00 UTC: it shows that these entries existed by then, not on the 11th. Since 2026-11-13 the job repeats the stamp until it succeeds. |
