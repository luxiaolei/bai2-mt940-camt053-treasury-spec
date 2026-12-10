# BAI2, SWIFT MT940 & ISO 20022 camt.053 Treasury Reconciliation Checklist

A technical pre-flight checklist for treasury analysts, ERP engineers, and corporate controllers parsing, normalizing, and reconciling BAI2, SWIFT MT940, and ISO 20022 `camt.053` bank statement files.

Never upload raw corporate bank statements, IBAN/account numbers, counterparty names, or sweep balances to third-party web converters just to inspect balances or export CSVs. You can parse BAI2, MT940, and `camt.053` XML files, reconcile opening/closing control totals, and normalize transactions locally in browser RAM at **[audit.intellifin.org/treasury](https://audit.intellifin.org/treasury/?utm_source=github&utm_medium=checklist)** (zero bytes uploaded, verifiable in browser DevTools).

---

## 1. BAI2 (Bank Administration Institute v2) Format & Control Totals

BAI2 files are comma-delimited ASCII records ending with `/` (or `,/`). A single character shift in continuation `88` lines or currency precision breaks ERP auto-matching.

- [ ] **Envelope hierarchy (`01` -> `02` -> `03` -> `16` -> `49` -> `98` -> `99`):**
  - `01`: File Header (Sender ID, Receiver ID, File Creation Date `YYMMDD`, Time `HHMM`, File ID).
  - `02`: Group Header (Ultimate Receiver, Originator, Group Status, As-of-Date, Currency Code, As-of-Date Modifier).
  - `03`: Account Identifier & Summary Status (Customer Account, Currency Code, plus repeating 4-field Summary triplets: `Type Code, Amount, Item Count, Funds Type`).
  - `16`: Transaction Detail (BAI Type Code, Amount, Funds Type, Bank Reference, Customer Reference, Text).
  - `88`: Continuation Record appended to `03` or `16` when fields wrap past 80 characters.
  - `49` / `98` / `99`: Account Trailer, Group Trailer, File Trailer.
- [ ] **Implied decimal scaling by currency:** BAI2 amounts carry no decimal point. Divide by `100` for 2-decimal currencies (`USD`, `EUR`, `GBP`, `CAD`), by `1` for 0-decimal currencies (`JPY`, `KRW`), and by `1000` for 3-decimal currencies (`BHD`, `KWD`, `OMR`).
- [ ] **Control-sum verification across all three trailer levels:**
  - `49` Account Control Total must equal the sum of all `03` summary amounts and `16` detail amounts for that account.
  - `98` Group Control Total must equal the sum of all `49` Account Control Totals in that group, and `Number of Accounts` / `Number of Records` must match.
  - `99` File Control Total must equal the sum of all `98` Group Control Totals.
- [ ] **BAI2 Summary vs Detail Type Codes:**
  - Summary balances (`03`): `010` Opening Ledger, `015` Closing Ledger, `040` Opening Available, `045` Closing Available, `100` Total Credits, `400` Total Debits.
  - Credit detail codes (`16`): `101`-`399` (common: `115` Lockbox Deposit, `165` Preauthorized ACH Credit, `195` Incoming Wire).
  - Debit detail codes (`16`): `401`-`699` (common: `455` Preauthorized ACH Debit, `475` Check Paid, `495` Outgoing Wire).
  - Reject or isolate non-transaction info codes (`890`-`999`) so memo lines do not corrupt cash ledger sums.
- [ ] **`88` Continuation line joining rule:** When joining `88` onto `16`, check whether the preceding line ended right after a comma or mid-word; some banks emit `,/` before `88,` while others omit the trailing comma on the parent line.

---

## 2. SWIFT MT940 (FIN Customer Statement Message) Traps

MT940 looks standardized on paper, yet banks vary widely on `:61:` subfields, `:86:` delimiters, and European decimal commas.

| Tag | Name | Key Format & Normalization Rule |
|---|---|---|
| `:20:` | Transaction Reference | Unique sender reference (max 16 chars) |
| `:25:` | Account Identification | IBAN or `BANKCODE/ACCOUNT` |
| `:28C:` | Statement / Sequence | `statementNumber/sequenceNumber` (e.g., `00142/001`) |
| `:60F:` / `:60M:` | Opening Balance | `[C\|D][YYMMDD][CCY][Amount with comma decimal]` |
| `:61:` | Statement Line | ValueDate `YYMMDD` + optional EntryDate `MMDD` + `C`/`D`/`RC`/`RD` + optional FundsCode + Amount + `N`/`F`/`S` + 3-char SWIFT tx code + `CustRef//BankRef` |
| `:86:` | Information to Account Owner | Multi-line narrative (often structured `?00`..`?63` or `/ORDP/`/`/REMI/` tags) |
| `:62F:` / `:62M:` | Closing Balance (Booked) | Must equal `:60F:` + net `:61:` credits - `:61:` debits |
| `:64:` | Closing Available Balance | Optional available funds after holds/float |
| `:65:` | Forward Available Balance | Optional future value-date availability |

**Common MT940 Parser Bugs:**
- [ ] **Reversal marks (`RC` and `RD`):** `:61:` supports `C` (Credit), `D` (Debit), `RC` (Reversal of Credit = subtract from balance), and `RD` (Reversal of Debit = add to balance). Treating `RC` as positive credit flips the sign.
- [ ] **Comma decimals (`1234,56` and `1234,`):** SWIFT uses a decimal comma, and whole numbers often trail with a bare comma (`1234,`) with zero fractional digits.
- [ ] **Optional Funds Code letter after `C`/`D`:** Some banks insert the third letter of the ISO currency code (e.g., `DR` for EUR Debit or `CD` for USD Credit) between the `C`/`D`/`RC`/`RD` indicator and the amount.
- [ ] **Multi-page `:60M:` / `:62M:` intermediate balances:** Large statements split across multiple `-}` FIN blocks use `M` (Intermediate) between pages and `F` (First/Final) only on the outer ends.

---

## 3. ISO 20022 `camt.053` XML Schema & Double-Counting Guards

`camt.053` (`urn:iso:std:iso:20022:tech:xsd:camt.053.001.02` through `.10`) replaces MT940 across SEPA, SWIFT CBPR+, and Fedwire/CHIPS migration windows.

- [ ] **Verify `<GrpHdr>` and `<Stmt>` pagination:** A single XML document can contain multiple `<Stmt>` elements (one per account or per statement page). Group reconciliation totals by `<Acct><Id><IBAN>` (or `<Othr><Id>`) and `<Stmt><Id>`.
- [ ] **Balance codes under `<Stmt><Bal>`:**
  - `OPBD` (Opening Booked) and `PRCD` (Previously Closed Booked) anchor start-of-day cash.
  - `CLBD` (Closing Booked) must equal `OPBD + sum(CRDT BOOK entries) - sum(DBIT BOOK entries)`.
  - `CLAV` (Closing Available) and `FWAV` (Forward Available) represent liquidity availability, not ledger close.
- [ ] **Status filter (`<Ntry><Sts>`):** Check `<Sts><Cd>` (in `.08+`) or `<Sts>` text (in `.02`): only `BOOK` entries belong in the booked ledger roll-forward. Exclude `PDNG` (Pending) and `INFO` (Information) from `OPBD -> CLBD` arithmetic.
- [ ] **Avoid `<Ntry>` + `<TxDtls>` double-counting:** A batch entry (for example, a payroll batch or card settlement) carries the batch total on `<Ntry><Amt>` and individual items inside `<Ntry><NtryDtls><TxDtls>`. Decide explicitly whether your CSV export emits one row per `<TxDtls>` (inheriting `<Ntry>` booking date/status when child fields are absent) or one row per `<Ntry>`. Never sum both levels together.
- [ ] **Sign logic via `<CdtDbtInd>`:** `<Amt>` in ISO 20022 is always unsigned (`>= 0`). Sign comes strictly from `<CdtDbtInd>` (`CRDT` = `+`, `DBIT` = `-`), and check `<RvslInd>true</RvslInd>` on reversals.
- [ ] **Extract both structured and unstructured remittance:** Read `<RmtInf><Ustrd>` as well as `<RmtInf><Strd><CdtrRefInf><Ref>` (for example, ISO 11649 `RF` creditor references or QRR QR-bill references).

---

## 4. Cross-Format Reconciliation & Normalization Checklist

Before loading normalized bank data into NetSuite, SAP, Xero, QuickBooks, or a cash-flow model:

- [ ] **Normalize sign convention:** Represent credits as positive (`+`) and debits as negative (`-`) in a single signed amount column, alongside separate `credit_amount`, `debit_amount`, and `direction` (`CRDT`/`DBIT`) columns.
- [ ] **Check balance continuity across days:** Verify `Day(N).Opening == Day(N-1).Closing` per account and currency. Flag weekend or holiday gaps and missing statement sequence numbers (`:28C:` or `<Stmt><ElctrncSeqNb>`).
- [ ] **Separate Booking Date vs Value Date:** Match GL cash postings on Booking/Posting Date and interest/sweep calculations on Value Date.
- [ ] **Preserve raw bank identifiers:** Keep `<AcctSvcrRef>` / Bank Reference (`:61:` `//ref` or BAI2 field 5) and `<EndToEndId>` / Customer Reference for deterministic duplicate detection on overlapping statement exports.

---

## 5. Quick Local Verification Commands

Verify BAI2 `49` Account Control Totals and `03` opening/closing/credit/debit sums locally:

```bash
python3 -c '
import sys
total_49 = None
cr = dr = summary_sum = 0
for raw in open(sys.argv[1], encoding="utf-8"):
    parts = raw.strip().rstrip("/").split(",")
    rec = parts[0]
    if rec == "03":
        i = 3
        while i + 1 < len(parts):
            if parts[i] and parts[i + 1]:
                summary_sum += int(parts[i + 1])
            i += 4
    elif rec == "16" and len(parts) >= 3:
        code, amt = int(parts[1]), int(parts[2])
        if 100 <= code < 400: cr += amt
        elif 400 <= code < 700: dr += amt
    elif rec == "49":
        total_49 = int(parts[1])
print(f"BAI2 credits={cr/100:.2f} debits={dr/100:.2f} control_match={summary_sum + cr + dr == total_49}")
' samples/sample_bai2.txt
```

Verify ISO 20022 `camt.053` `OPBD -> CLBD` balance roll-forward locally:

```bash
python3 -c '
import sys, xml.etree.ElementTree as ET
from decimal import Decimal
root = ET.parse(sys.argv[1]).getroot()
ns = {"c": root.tag.split("}")[0].strip("{")}
for stmt in root.findall(".//c:Stmt", ns):
    bals = {}
    for bal in stmt.findall("c:Bal", ns):
        cd = bal.findtext("c:Tp/c:CdOrPrtry/c:Cd", "", ns)
        amt = Decimal(bal.findtext("c:Amt", "0", ns))
        ind = bal.findtext("c:CdtDbtInd", "CRDT", ns)
        bals[cd] = amt if ind == "CRDT" else -amt
    net = Decimal("0")
    for ntry in stmt.findall("c:Ntry", ns):
        sts = ntry.findtext("c:Sts/c:Cd", "", ns) or ntry.findtext("c:Sts", "", ns)
        if sts != "BOOK": continue
        amt = Decimal(ntry.findtext("c:Amt", "0", ns))
        ind = ntry.findtext("c:CdtDbtInd", "CRDT", ns)
        net += amt if ind == "CRDT" else -amt
    opbd, clbd = bals.get("OPBD", Decimal("0")), bals.get("CLBD", Decimal("0"))
    print(f"OPBD={opbd} NetBooked={net} ExpectedCLBD={opbd + net} ActualCLBD={clbd} Match={opbd + net == clbd}")
' samples/sample_camt053.xml
```

---

## Live Browser Workbench (Zero Upload)

Parse BAI2, SWIFT MT940, and ISO 20022 `camt.053` statements locally in your browser, verify opening-to-closing balance and control-sum reconciliation across files, and export normalized CSV/JSON workbooks at **[https://audit.intellifin.org/treasury/](https://audit.intellifin.org/treasury/?utm_source=github&utm_medium=checklist)**.
