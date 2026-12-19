```text
 _           _
| |   ___ __| |__ _ ___ _ _
| |__/ -_) _` / _` / -_) '_|
|____\___\__,_\__, \___|_|
              |___/
```

## Ledger & hledger Crash Course

Two plain-text accounting tools in the same family: **Ledger** (John Wiegley, C++) and **hledger** (Simon Michael, Haskell). Both read a plain-text journal and answer questions with fast reports. hledger is a reimplementation of Ledger's ideas: its journal format is a mostly compatible subset of Ledger's, so in practice you can run both tools on the same file and use the second as a cross-check.

> **hledger version note:** the hledger sections are written for **hledger 1.52**, the last 1.x release. hledger 2.0 (December 2026) adds lot tracking and capital gains, `--chart` charts, the `::` / `change:` / `balance:` queries, `hledger init` and `hledger get`, amount expressions, and richer CSV rules. None of those are described here as usable features; a short "what 2.0 adds" note appears at the end of section 9.

**Contents**

1. [Installation](#1-installation)
2. [The journal file](#2-the-journal-file)
3. [Ledger: core commands](#3-ledger-core-commands)
4. [Ledger: useful reporting commands](#4-ledger-useful-reporting-commands)
5. [Ledger: power features](#5-ledger-power-features-worth-knowing)
6. [Typical workflow](#6-typical-workflow)
7. [Ledger gotchas](#7-ledger-gotchas)
8. [hledger 1.52 crash course](#8-hledger-152-crash-course)
9. [Ledger vs hledger: the differences that matter](#9-ledger-vs-hledger-the-differences-that-matter)
10. [Quick reference](#10-quick-reference)

---

### 1. Installation

```bash
# macOS
brew install ledger            # and: brew install hledger
# Debian/Ubuntu
sudo apt install ledger        # and: sudo apt install hledger hledger-ui hledger-web
# Fedora
sudo dnf install ledger        # and: sudo dnf install hledger
# Windows: available via WSL or a MSYS2 build
```

Verify with `ledger --version` / `hledger --version`.

- Ledger source and issues: <https://github.com/ledger/ledger>
- Ledger documentation: <https://ledger-cli.org>
- hledger site and manual: <https://hledger.org>
- hledger 1.52 manual: <https://hledger.org/1.52/hledger.html>
- hledger's "hledger and Ledger" compatibility page: <https://hledger.org/ledger.html>

### 2. The journal file

Create a file, e.g. `~/.ledger/main.journal`. Everything after a `;` is a comment.

```ledger
; commodity and account definitions (optional but nice)
commodity USD
account Assets:Checking
account Expenses:Food

2026/12/01 Salary
    Assets:Checking            $3,000.00
    Income:Salary

2026/12/03 Grocery store
    Expenses:Food              $54.20
    Assets:Checking

2026/12/05 Paid rent, split with roommate
    Expenses:Rent              $900.00
    Assets:Checking           -$600.00
    Liabilities:Roommate       $300.00
```

Key ideas:

- The first line of each transaction is the date, an optional `=` for automated entries, then any description (often `Payee: Narration`).
- Postings are indented lines: **account name**, then amount.
- **One posting per transaction may omit its amount** — Ledger infers it so the transaction balances. This is the double-entry rule in practice. If nothing balances, Ledger errors out.
- Amounts can be negative (`-$600.00`) and can use any commodity: `$`, `€`, `AAPL 10`, `5h`.

This file is valid for both tools. hledger reads it as-is.

### 3. Ledger: core commands

```bash
ledger bal                        # balance of all accounts (uses LEDGER_FILE env var)
ledger bal Assets                 # balance filtered by account regex
ledger bal --flat Expenses        # flat list instead of tree
ledger reg                        # register: chronological running balance
ledger reg Checking               # register for one account
ledger print                      # print parsed transactions (great for debugging)
ledger csv                        # output as CSV
```

Set `export LEDGER_FILE=~/ledger/main.journal` in your shell profile, or pass `-f file` each time.

Common filters:

```bash
ledger bal Expenses --period "2026-11"          # just November
ledger reg Food --begin 2026-12-01 --end 2026-12-15
ledger bal --payee "Grocery"                    # match payee text
ledger bal --collapse                           # total per transaction
```

### 4. Ledger: useful reporting commands

```bash
# Monthly expense averages and totals
ledger bal ^Expenses --monthly --average
# Top payees
ledger reg --payee-depth 1 --group-by "payee"
# Budgeting: declare monthly budgets, then check them
ledger bal --budget Expenses
# Value commodities (needs price db or --price-db)
ledger bal --market
```

Budget syntax in the journal:

```ledger
2026/01/01 Budget envelope
    Expenses:Food              $400.00
    Expenses:Rent              $900.00
    Income:Budget
```

### 5. Ledger: power features worth knowing

- **Commodities and currencies** — track stocks (`10 AAPL @ $190`), hours (`2.5h`), crypto. `@` is the per-unit price, `@@` the total price.
- **Virtual postings** — wrap an account in parentheses, `(Budget:Food)`, to keep it out of real balances. Useful for envelopes and accruals.
- **Automated transactions** — `= expr` rules auto-insert postings, e.g. tagging every grocery-store expense.
- **Tags** — `; :trip:italy:` in a comment, then filter with `--tags trip`.
- **Meta comments** — `; Payee: Amazon`, queried with `--meta`.
- **Value expressions** — `--amount "..."`, `--display`, `--sort` allow fairly arbitrary custom reporting.
- **Period expressions** — `this month`, `last quarter`, `2026`, `from 2026/10 to 2026/12` work everywhere.

### 6. Typical workflow

1. **Enter transactions** by hand, or import from bank CSV and convert (many people use `ledger convert` or custom scripts; `hledger` and `beancount` offer similar workflows if you outgrow this).
2. **Reconcile monthly** — `ledger reg Checking --pending`, and mark cleared items with `*` (`2026/12/05 * Grocery store`).
3. **Review** — `ledger bal`, `ledger bal --monthly --average ^Expenses`.

### 7. Ledger gotchas

- **Indentation matters.** Postings must be indented relative to the transaction header.
- **Ledger is strict about balancing.** A typo in an amount stops the parse — that is a feature.
- **Filters match account names anywhere by default.** Anchor with `^` to match from the start (`ledger bal ^Assets`).
- **Accounts are created implicitly** by first use. The colon (`:`) only creates hierarchy.
- **Related tools:** `hledger` (Haskell, friendlier errors, CSV import), `beancount` (Python, stricter), `fava` (web UI for beancount). Worth knowing if you want more automation — but plain Ledger is rock-solid and fast.

---

### 8. hledger 1.52 crash course

hledger is the same idea implemented in Haskell. It reads the journal above, uses the same double-entry rules, and adds a lot of convenience around imports, queries, and user interfaces. Everything in this section works on **hledger 1.52**.

#### Install and run

```bash
brew install hledger hledger-ui hledger-web   # macOS
sudo apt install hledger hledger-ui hledger-web
```

hledger looks for `~/.hledger.journal` when no file is given; `-f FILE` or the `LEDGER_FILE` environment variable (also `LEDGER`) overrides that. If the default file does not exist, hledger creates it.

```bash
hledger bal                                  # all account balances (tree view by default)
hledger bal --flat expenses                  # flat list
hledger reg assets:checking                  # register with running total
hledger areg assets:checking                 # account register: one account's txns + balance
hledger print                                # journal entries (also reads CSV files directly)
hledger accounts                             # list account names
hledger stats                                # journal statistics
```

#### Commands are words, with fixed short aliases

hledger has names like `balance`, `register`, `print`; the short aliases `bal`, `reg`, `bs`, `is`, `cf`, `areg` are built in. Unlike Ledger, it does not do prefix matching on command names, so `hledger b` fails where `ledger b` works — write `hledger bal`.

A habit worth adopting:

```bash
hledger bs        # balance sheet (assets, liabilities, net worth)
hledger is        # income statement (revenues and expenses)
hledger cf        # cashflow statement
```

These pick accounts by *type*. You can declare types explicitly — `account assets:bank:checking ; type:Asset` — or let hledger infer them from account names (`assets`, `liabilities`, `equity`, `income`/`revenues`, `expenses`).

#### Queries instead of flags

Ledger filters with flags (`--begin`, `--payee`, `--tags`). hledger supports flags too (`-b`, `-e`, `-p`, `--payee`), but its native style is query terms written after the command:

```bash
hledger reg date:2026-11                       # postings in November 2026
hledger reg desc:grocery                       # description contains "grocery"
hledger bal tag:trip                           # tag :trip:
hledger bal acct:expenses --depth 1            # account name matches
hledger reg not:cur:USD                        # everything except USD postings
hledger reg 'date:2026-10..2026-12 desc:rent'  # terms combine with AND
hledger bal type:A                             # accounts of a given type
```

Useful terms in 1.52: `acct:`, `desc:` (or `payee:`), `date:`, `tag:`, `cur:`, `status:`, `type:`, `depth:`, `not:`. Accounts and descriptions are matched case-insensitively by substring.

#### CSV import is built in

This is where hledger pulls ahead. Write a rules file named `bank.csv.rules` next to `bank.csv`:

```
# bank.csv.rules
skip 1
fields date, description, amount
currency $
account1 assets:bank:checking
account2 expenses:unknown

if Salary
account2 income:salary
```

Then:

```bash
hledger -f bank.csv print               # preview the converted transactions
hledger import bank.csv                 # append only new transactions to your journal
hledger import bank.csv --dry-run       # show what would be imported
hledger import --catchup                # mark everything as already imported
```

`import` remembers the last date processed per file in a hidden `.latest.FILE` marker, so re-running it does not duplicate transactions.

#### More input formats

hledger 1.52 also reads:

- **timeclock** files (`.timeclock`) — `i`/`o` clock-in/out lines for exact time tracking
- **timedot** files (`.timedot`) — `2026-12-01 2.5 project:ledger` style approximate time logs
- **CSV/TSV/SSV** files, with `.csv.rules` rules files

#### Other conveniences

```bash
hledger add                     # interactive transaction entry
hledger check                   # verify assertions and data integrity
hledger check -s                # strict: also check accounts/commodities are declared
hledger balance --budget        # budget report against periodic transactions (~ monthly ...)
hledger roi                     # return on investment
hledger close                   # generate year-end closing entries
hledger diff                    # compare transactions in two journals
hledger -V                      # value commodities using P price directives (also --value)
```

For complex balance assertions beyond `hledger check`, 1.52 ships the `hledger-check-fancyassertions` addon; hledger 2 replaces it with built-in `assert` rules.

Interfaces that ship alongside hledger 1.52:

- **`hledger-ui`** — a terminal UI for browsing accounts and transactions, with a register-style view. Pass `--watch` to reload when the journal file changes.
- **`hledger-web`** — a local web UI with a small REST API.
- **`hledger add`** — prompts in the terminal and appends a transaction to the journal.

#### hledger configuration

Options can be put in `hledger.conf` (project directory) or `~/.hledger.conf`:

```ini
[general]
editor = vim

[balance]
flat = true

[register]
depth = 2
```

Ledger's equivalent is `~/.ledgerrc`, which only takes options (no sections).

### 9. Ledger vs hledger: the differences that matter

#### Summary table

| Area | Ledger | hledger 1.52 |
|---|---|---|
| Language / speed | C++, very fast on huge journals | Haskell, slower than Ledger on large files (2.0 is 2–3× faster than 1.52) |
| Journal default | `~/.ledger` (or `$LEDGER_FILE`) | `~/.hledger.journal` (or `$LEDGER_FILE`) |
| Command style | `ledger bal`, `ledger reg`; any unique prefix works (`ledger b`) | `hledger balance`, `hledger register`; fixed aliases `bal`, `reg`, `bs`, `is`, `cf`, `areg` |
| Filtering | flags (`--begin`, `--payee`, `--tags`, `--period`) | flags **and** inline query terms (`date:`, `desc:`, `tag:`, `acct:`, `not:`, `type:`) |
| Financial statements | build from `bal` with account filters | built in: `bs`, `is`, `cf` (uses account types) |
| CSV import | `ledger convert` or scripts | built in: `.csv.rules` + `hledger import`, with de-duplication |
| Other formats | timeclock; CSV via convert | journal, timeclock, timedot, CSV/SSV/TSV |
| Web / GUI | none bundled | `hledger-ui` (TUI), `hledger-web` (web UI + API) |
| Charts | none bundled | none built in (charts arrive in hledger 2) |
| Investments | lot syntax, `--market` | `@` costs and `-V`/`--value` market valuation; Ledger lot annotations accepted but ignored |
| Config file | `~/.ledgerrc` (options only) | `hledger.conf` / `~/.hledger.conf` with per-command sections |
| Parser strictness | lenient, flexible | stricter: one date format per file, stricter balancing, `hledger check` |
| Journal compatibility | full feature set | mostly compatible subset; some Ledger-only features unsupported or ignored |
| Output formats | `ledger csv`, `-F` format strings | `-O csv`, `-O tsv`, `-O json`, `-O html` on reports |

#### Journal format: same core, different edges

Both support the common core: transactions, elided amounts, virtual postings `(acct)` and `[acct]`, `@`/`@@` costs, tags in comments, `include`, `alias`, `apply account`, periodic transactions (`~ monthly`), balance assertions (`= $100`), automated postings (`= expr`), price directives (`P`).

Where they diverge on 1.52:

- **hledger is stricter.** It requires a consistent date format within a file, checks balances more rigorously, and offers `hledger check` (plus `-s` for strict declared-accounts/commodities checks). Ledger is more permissive.
- **hledger has extra syntax**: balance assertion variants `=`, `==`, `=*`, `==*`; the `decimal-mark` directive; account type declarations (`account ... ; type:Asset`); `commodity` with a `format` subdirective.
- **Ledger has extras 1.52 lacks or only partly supports**: full value expressions and Python expressions; parenthesised amount expressions like `($10 / 3)` are **not** supported in 1.x (simple arithmetic arrives in hledger 2); `@ =FIXEDCOST` lot syntax; and Ledger's lot annotations (`{LOTCOST}`, `[LOTDATE]`, ...) are accepted but ignored by 1.52, which can leave transactions reporting as unbalanced. Classify reference lots are manual in 1.52.
- **Subtle behavioural differences**: in 1.52, `alias` is applied *after* `apply account`, whereas Ledger (and hledger 2) apply `alias` first; `apply year` is not scoped the way Ledger's is; and repeated balance assertions on the same account and day can be interpreted differently (Ledger re-checks against the posting's own balance, hledger against the running total).
- **When in doubt**: run `hledger -f file.journal print` and `ledger -f file.journal print` on the same data and compare. Amount expressions and `@` costs on investment purchases are the most common places a Ledger journal needs tweaking for hledger 1.52.

#### Workflow differences in practice

- **Imports**: hledger users typically drop a bank CSV next to a `.csv.rules` file and run `hledger import`. Ledger users either enter by hand, script a converter, or use `ledger convert`.
- **Everyday reports**: hledger users lean on `hledger bs` / `hledger is` and query terms (`hledger reg desc:rent date:2026`). Ledger users lean on `ledger bal` with account regexes and flags.
- **Interactive use**: hledger has first-party `hledger-ui` and `hledger-web`; Ledger has none bundled (people pair it with `ledger-mode` in Emacs or custom scripts).
- **Budgets**: both support `--budget` and periodic transactions; hledger's forecast features (`--forecast`) are more developed.
- **Same journal, both tools**: because the formats overlap, a reasonable strategy is to keep one journal, use Ledger for fast ad-hoc reports and value expressions, and use hledger for CSV imports, statements, and the web UI.

#### Which to pick

- **Ledger** if you want maximum speed, the full original expression language, and don't mind hand-entry/import scripting.
- **hledger** if you want built-in CSV import, financial statements, a web UI, and clearer errors.
- **Beancount/Fava** if you want strict, typed double-entry accounting with a mature web UI — a different lineage with a different syntax.

#### What hledger 2.0 adds over 1.52

Everything in the tables above is scoped to 1.52. If you later upgrade to 2.0, these are the features that will start working: lot tracking with FIFO/LIFO/HIFO/AVERAGE cost basis and a `holdings` report, `--chart` charts in reports and the web UI, `::` (search all fields), `change:` and `balance:` row queries, `hledger init`, `hledger get`, `hledger tx`, amount expressions (`($50.20 + $16.54) * 1.05`), commodity and account aliases, `assert` rules, richer CSV rules (merge, functions, `ifs`), custom commands in the config file, and 2–3× better speed. See <https://hledger.org/whatsnew.html> and the upgrading guide at <https://hledger.org/upgrading.html>.

---

### 10. Quick reference

#### Ledger

| Task | Command |
|---|---|
| Show all balances | `ledger bal` |
| Balance for one account | `ledger bal Assets` |
| Transaction register | `ledger reg` |
| Filter by period | `ledger bal --period "2026-11"` |
| Filter by date range | `ledger reg --begin 2026-12-01 --end 2026-12-15` |
| Filter by payee | `ledger bal --payee "Grocery"` |
| Monthly expense average | `ledger bal ^Expenses --monthly --average` |
| Check budgets | `ledger bal --budget Expenses` |
| Market-value commodities | `ledger bal --market` |
| Dump parsed transactions | `ledger print` |
| CSV output | `ledger csv` |

#### hledger 1.52

| Task | Command |
|---|---|
| Show all balances (tree) | `hledger bal` |
| Flat balance list | `hledger bal --flat` |
| Register for an account | `hledger reg assets:checking` |
| Account register | `hledger areg assets:checking` |
| Filter by month | `hledger reg date:2026-11` |
| Filter by description | `hledger reg desc:grocery` |
| Filter by tag | `hledger bal tag:trip` |
| Balance sheet / income statement | `hledger bs` / `hledger is` |
| Preview CSV conversion | `hledger -f bank.csv print` |
| Import new transactions | `hledger import bank.csv` |
| Check data integrity | `hledger check` |
| Journal statistics | `hledger stats` |
| Market-value report | `hledger bal -V` |
| Terminal UI / web UI | `hledger-ui` / `hledger-web` |

---

*The whole loop is the same in both tools: edit the text file, run a report. Once that feels natural, Ledger's manual chapters on value expressions and periodic transactions — and hledger's manual on queries, CSV rules, and `--budget`/forecast — are where the real power lives.*
