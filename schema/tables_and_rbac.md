# Zero-Sub Business OS — Schema, Python P&L Formulas & RBAC Matrix

This reference documents the exact 6-table relational schema, 7 connected views, Python formula logic, and 19 Access Rules (`_grist_ACLRules`) used in **Zero-Sub Business OS** (Grist schema `v46`, storage `v9`, default locale `en-US`, currency `USD`, timezone `America/New_York`).

> **Live Read-Only Reference:** Inspect the populated workspace directly in Grist before building or self-hosting:  
> [Zero-Sub Business OS Live Read-Only Demo](https://docs.getgrist.com/ri8ngUbBDBB8/ZeroSubBusinessOSDemo)

---

## 1. Document Architecture (6 Tables → 7 Connected Views)

### Relational Tables

| # | `tableId` | Title | Role in System |
| :-: | :--- | :--- | :--- |
| 1 | `Clients` | Clients | Master account & contact directory (with Owner-only PII columns) |
| 2 | `Deals` | Deals | Sales pipeline linked to `Clients` with `TODAY()` follow-up reminders |
| 3 | `Orders` | Orders | Order ledger linked to `Clients` with unit economics & margin formulas |
| 4 | `Returns` | Returns | Refund ledger linked to `Orders` with `Approved_By_Owner` governance lock |
| 5 | `Expenses` | Expenses | Operating overhead ledger (strictly Owner-only) |
| 6 | `Monthly_Summary` | Monthly Summary | Automated Monthly P&L & live pipeline/task rollup table |

### Connected Views (`_grist_Pages` / `_grist_Views`)

1. **`Executive Dashboard`** — Three-widget `vsplit` / `hsplit` operational cockpit:
   - **Top (`Monthly Revenue, Profit & Pipeline`):** `Monthly_Summary` sorted by `-Month_Start` showing `Month_Key`, `Revenue_USD`, `Net_Profit_USD`, `Margin_Pct`, `Open_Pipeline_USD`, and `Tasks_Due_Today`.
   - **Bottom-Left (`Today's Tasks & Follow-Ups`):** `Deals` sorted by `Next_Action_Date` and pinned with a `_grist_Filters` rule where `Is_Due_Today` equals `True`.
   - **Bottom-Right (`Recent Orders`):** `Orders` sorted by `-Order_Date` showing `Order_Number`, `Order_Date`, `Client_Ref`, `Product_Or_Service`, `Revenue_USD`, and `Status`.
2. **`Clients`** — Primary directory view.
3. **`Deals`** — Full sales pipeline view.
4. **`Orders`** — Full order & margin ledger view.
5. **`Returns`** — Refund requests & owner approval queue.
6. **`Expenses`** — Operating expense log (hidden completely from non-Owners).
7. **`Monthly Summary`** — Full monthly P&L breakdown (`Revenue_USD`, `COGS_USD`, `Refunds_USD`, `Operating_Expenses_USD`, `Net_Profit_USD`, `Margin_Pct`, `Open_Pipeline_USD`, `Tasks_Due_Today`).

---

## 2. Exact Table & Column Definitions

### Table 1: `Clients`

| `colId` | Grist Type | SQLite Type | Label | Options / Notes |
| :--- | :--- | :--- | :--- | :--- |
| `Name` | `Text` | `TEXT` | Name | Primary display target for `Deals.Client_Ref` and `Orders.Client_Ref` |
| `Company` | `Text` | `TEXT` | Company | Client company name |
| `Email` | `Text` | `TEXT` | Email | **Protected PII:** `-RU` for non-Owners; blocked on insert via `newRec` guard |
| `Phone` | `Text` | `TEXT` | Phone | **Protected PII:** `-RU` for non-Owners; blocked on insert via `newRec` guard |
| `Lead_Source` | `Choice` | `TEXT` | Lead Source | `Website`, `Referral`, `LinkedIn`, `Paid Search`, `Partner`, `Event` |
| `Owner_Role` | `Choice` | `TEXT` | Owner Role | `Owner`, `Sales`, `Account Manager` (**Locked:** `-U` and `newRec` `-C` for non-Owners) |
| `Status` | `Choice` | `TEXT` | Status | `Lead`, `Active`, `VIP`, `Churned` |
| `Notes` | `Text` | `TEXT` | Notes | Freeform notes |

---

### Table 2: `Deals`

| `colId` | Grist Type | SQLite Type | Label | Options / Formula |
| :--- | :--- | :--- | :--- | :--- |
| `Title` | `Text` | `TEXT` | Title | Deal name |
| `Client_Ref` | `Ref:Clients` | `INTEGER` | Client | `visibleCol = Clients.Name`, `displayCol = gristHelper_Display` (`$Client_Ref.Name`) |
| `Stage` | `Choice` | `TEXT` | Stage | `New Lead`, `Qualified`, `Proposal Sent`, `Negotiation`, `Won`, `Lost` |
| `Deal_Value_USD` | `Numeric` | `REAL` | Deal Value (USD) | Currency (`USD`, 2 decimals) |
| `Next_Action` | `Text` | `TEXT` | Next Action | Next follow-up step |
| `Next_Action_Date` | `Date` | `INTEGER` | Next Action Date | Date format `YYYY-MM-DD` (UTC midnight Unix timestamp in SQLite) |
| `Assigned_To` | `Text` | `TEXT` | Assigned To | Rep / owner name |
| `Is_Due_Today` | `Bool` (Formula) | `INTEGER` | Is Due Today | See formula below |

**`Deals.Is_Due_Today` formula:**

```python
$Next_Action_Date is not None and $Next_Action_Date <= TODAY() and $Stage not in ("Won", "Lost")
```

> **Note:** Checking `$Next_Action_Date is not None` prevents `TypeError` on blank rows when Grist evaluates the Python expression against unset dates.

---

### Table 3: `Orders`

| `colId` | Grist Type | SQLite Type | Label | Options / Formula / ACL Scope |
| :--- | :--- | :--- | :--- | :--- |
| `Order_Number` | `Text` | `TEXT` | Order Number | Primary display target for `Returns.Order_Ref` |
| `Order_Date` | `Date` | `INTEGER` | Order Date | Date format `YYYY-MM-DD` |
| `Client_Ref` | `Ref:Clients` | `INTEGER` | Client | `visibleCol = Clients.Name`, `displayCol = gristHelper_Display` (`$Client_Ref.Name`) |
| `Product_Or_Service` | `Text` | `TEXT` | Product or Service | Line item summary |
| `Qty` | `Int` | `INTEGER` | Qty | Integer quantity |
| `Unit_Price_USD` | `Numeric` | `REAL` | Unit Price (USD) | Currency (`USD`, 2 decimals) |
| `Unit_Cost_USD` | `Numeric` | `REAL` | Unit Cost (USD) | **Owner-only:** `-RU` + `newRec` `-C` guard |
| `Revenue_USD` | `Numeric` (Formula) | `REAL` | Revenue (USD) | `($Qty or 0) * ($Unit_Price_USD or 0.0)` |
| `Cost_USD` | `Numeric` (Formula) | `REAL` | Cost (USD) | **Owner-only:** `($Qty or 0) * ($Unit_Cost_USD or 0.0)` |
| `Gross_Profit_USD` | `Numeric` (Formula) | `REAL` | Gross Profit (USD) | **Owner-only:** `$Revenue_USD - $Cost_USD` |
| `Margin_Pct` | `Numeric` (Formula) | `REAL` | Margin % | **Owner-only (Percent, 1 dec):** `($Gross_Profit_USD / $Revenue_USD) if $Revenue_USD else 0.0` |
| `Status` | `Choice` | `TEXT` | Status | `Pending`, `In Progress`, `Paid`, `Fulfilled`, `Refunded` |
| `Assigned_To` | `Text` | `TEXT` | Assigned To | Rep / owner name |

---

### Table 4: `Returns`

| `colId` | Grist Type | SQLite Type | Label | Options / Notes |
| :--- | :--- | :--- | :--- | :--- |
| `Return_Date` | `Date` | `INTEGER` | Return Date | Date format `YYYY-MM-DD` |
| `Order_Ref` | `Ref:Orders` | `INTEGER` | Order | `visibleCol = Orders.Order_Number`, `displayCol = gristHelper_Display` (`$Order_Ref.Order_Number`) |
| `Refund_Amount_USD` | `Numeric` | `REAL` | Refund Amount (USD) | Currency (`USD`, 2 decimals) |
| `Reason` | `Choice` | `TEXT` | Reason | `Scope Change`, `Duplicate Charge`, `Product Defect`, `Client Cancellation`, `Billing Adjustment` |
| `Approved_By_Owner` | `Bool` | `INTEGER` | Approved By Owner | **Owner-only lock:** `-U` + `newRec` `-C` guard |

**Why `Returns` is separate from `Orders.Status == "Refunded"` (No Double-Counting):**  
`Orders.Status = "Refunded"` serves strictly as an operational status marker on the order row. `Monthly_Summary.Revenue_USD` and `Monthly_Summary.COGS_USD` still sum the original order totals, while `Monthly_Summary.Refunds_USD` subtracts only `Returns.Refund_Amount_USD` rows where `bool(r.Approved_By_Owner)` is true. This handles both partial and full refunds cleanly without double-subtracting revenue or letting unapproved rep-entered refund rows alter monthly P&L.

---

### Table 5: `Expenses`

> **Access Scope:** Strictly restricted to `OWNER` (`-RUCD` for all non-Owners).

| `colId` | Grist Type | SQLite Type | Label | Options / Notes |
| :--- | :--- | :--- | :--- | :--- |
| `Expense_Date` | `Date` | `INTEGER` | Expense Date | Date format `YYYY-MM-DD` |
| `Category` | `Choice` | `TEXT` | Category | `Software & SaaS`, `Marketing`, `Contractors`, `Hosting & Cloud`, `Office & Ops`, `Legal & Accounting` |
| `Vendor` | `Text` | `TEXT` | Vendor | Payee / vendor name |
| `Amount_USD` | `Numeric` | `REAL` | Amount (USD) | Currency (`USD`, 2 decimals) |
| `Recurring` | `Bool` | `INTEGER` | Recurring | Recurring expense flag |
| `Notes` | `Text` | `TEXT` | Notes | Freeform notes |

---

### Table 6: `Monthly_Summary`

| `colId` | Grist Type | SQLite Type | Label | Formula / Access Scope |
| :--- | :--- | :--- | :--- | :--- |
| `Month_Key` | `Text` | `TEXT` | Month | e.g. `2026-12` (Table rows are `-UCD` read-only for non-Owners) |
| `Month_Start` | `Date` | `INTEGER` | Month Start | `YYYY-MM-DD` |
| `Month_End` | `Date` | `INTEGER` | Month End | `YYYY-MM-DD` |
| `Revenue_USD` | `Numeric` (Formula) | `REAL` | Revenue (USD) | Public rollup (`Orders.Revenue_USD` in date window) |
| `COGS_USD` | `Numeric` (Formula) | `REAL` | COGS (USD) | **Owner-only (`-RU`):** `Orders.Cost_USD` in date window |
| `Refunds_USD` | `Numeric` (Formula) | `REAL` | Refunds (USD) | Approved `Returns.Refund_Amount_USD` in date window |
| `Operating_Expenses_USD` | `Numeric` (Formula) | `REAL` | Operating Expenses (USD) | **Owner-only (`-RU`):** `Expenses.Amount_USD` in date window |
| `Net_Profit_USD` | `Numeric` (Formula) | `REAL` | Net Profit (USD) | **Owner-only (`-RU`):** `$Revenue_USD - $COGS_USD - $Refunds_USD - $Operating_Expenses_USD` |
| `Margin_Pct` | `Numeric` (Formula) | `REAL` | Net Margin % | **Owner-only (`-RU`):** `($Net_Profit_USD / $Revenue_USD) if $Revenue_USD else 0.0` |
| `Open_Pipeline_USD` | `Numeric` (Formula) | `REAL` | Open Pipeline (USD) | Total value of `Deals` where `Stage` not in `("Won", "Lost")` |
| `Tasks_Due_Today` | `Int` (Formula) | `INTEGER` | Tasks Due Today | Count of `Deals` where `Is_Due_Today` is truthy |

**Exact `Monthly_Summary` Python Formulas:**

```python
# Revenue_USD
sum((r.Revenue_USD or 0.0) for r in Orders.all
    if $Month_Start and $Month_End and r.Order_Date
    and $Month_Start <= r.Order_Date <= $Month_End)

# COGS_USD (Owner-only via -RU ACL)
sum((r.Cost_USD or 0.0) for r in Orders.all
    if $Month_Start and $Month_End and r.Order_Date
    and $Month_Start <= r.Order_Date <= $Month_End)

# Refunds_USD (Excludes unapproved returns)
sum((r.Refund_Amount_USD or 0.0) for r in Returns.all
    if $Month_Start and $Month_End and r.Return_Date
    and $Month_Start <= r.Return_Date <= $Month_End
    and bool(r.Approved_By_Owner))

# Operating_Expenses_USD (Owner-only via -RU ACL)
sum((r.Amount_USD or 0.0) for r in Expenses.all
    if $Month_Start and $Month_End and r.Expense_Date
    and $Month_Start <= r.Expense_Date <= $Month_End)

# Net_Profit_USD (Owner-only via -RU ACL)
$Revenue_USD - $COGS_USD - $Refunds_USD - $Operating_Expenses_USD

# Margin_Pct (Owner-only via -RU ACL)
($Net_Profit_USD / $Revenue_USD) if $Revenue_USD else 0.0

# Open_Pipeline_USD
sum((d.Deal_Value_USD or 0.0) for d in Deals.all
    if d.Stage not in ("Won", "Lost"))

# Tasks_Due_Today
sum(1 for d in Deals.all if d.Is_Due_Today)
```

---

## 3. Exact Role-Based Access Control Matrix (19 Rules)

Grist evaluates `_grist_ACLRules` in `rulePos` order (`1` → `19`). **Rule order is security-critical** — table-level `newRec` creation denials (`-C`) must come *before* `+RUC-D` Editor grants, and `*:*` wildcard rules must come *last*.

| # | `tableId` | `colIds` | `aclFormula` | `permissionsText` | Purpose (`memo`) |
| :-: | :--- | :--- | :--- | :---: | :--- |
| 1 | `Orders` | `Unit_Cost_USD,Cost_USD,Gross_Profit_USD,Margin_Pct` | `user.Access != OWNER` | `-RU` | Hide unit cost, total cost, gross profit, and margin percentage from Sales/Managers. |
| 2 | `Orders` | `*` | `user.Access != OWNER and newRec.Unit_Cost_USD` | `-C` | Prevent non-owners from setting Unit_Cost_USD when creating Orders. |
| 3 | `Orders` | `*` | `user.Access == EDITOR` | `+RUC-D` | Allow Sales/Managers (Editors) to view, create, and update non-restricted Orders without deleting. |
| 4 | `Orders` | `*` | `user.Access != OWNER` | `-D` | Ensure all non-owners are denied deletion on Orders. |
| 5 | `Expenses` | `*` | `user.Access != OWNER` | `-RUCD` | Restrict Expenses table strictly to Owner. |
| 6 | `Monthly_Summary` | `COGS_USD,Operating_Expenses_USD,Net_Profit_USD,Margin_Pct` | `user.Access != OWNER` | `-RU` | Restrict profit, COGS, and expense rollups on Monthly_Summary to Owner. |
| 7 | `Monthly_Summary` | `*` | `user.Access != OWNER` | `-UCD` | Prevent non-owners from modifying, creating, or deleting Monthly_Summary rows. |
| 8 | `Clients` | `Phone,Email` | `user.Access != OWNER` | `-RU` | Prevent non-owners from reading or exporting client Phone and Email PII. |
| 9 | `Clients` | `Owner_Role` | `user.Access != OWNER` | `-U` | Prevent non-owners from modifying client Owner_Role assignments. |
| 10 | `Clients` | `*` | `user.Access != OWNER and (newRec.Owner_Role or newRec.Email or newRec.Phone)` | `-C` | Prevent non-owners from setting Email, Phone, or Owner_Role when creating Clients. |
| 11 | `Clients` | `*` | `user.Access != OWNER` | `-D` | Prevent non-owners from deleting Client rows. |
| 12 | `Deals` | `*` | `user.Access == EDITOR` | `+RUC-D` | Allow Sales/Managers (Editors) to view, create, and update Deals without deleting. |
| 13 | `Deals` | `*` | `user.Access != OWNER` | `-D` | Ensure all non-owners are denied deletion on Deals. |
| 14 | `Returns` | `Approved_By_Owner` | `user.Access != OWNER` | `-U` | Only Owner can modify return approval status. |
| 15 | `Returns` | `*` | `user.Access != OWNER and newRec.Approved_By_Owner` | `-C` | Prevent non-owners from self-approving Returns on creation. |
| 16 | `Returns` | `*` | `user.Access != OWNER` | `-D` | Prevent non-owners from deleting Returns rows. |
| 17 | `*SPECIAL` | `FullCopies` | `user.Access != OWNER` | `-R` | Prevent non-owners from downloading full document copies or exporting restricted data. |
| 18 | `*` | `*` | `user.Access == OWNER` | `+RUCDS` | Owners have full access to all tables, columns, and document schema. |
| 19 | `*` | `*` | `user.Access != OWNER` | `-S` | Prevent non-owners from editing schema or adding formula columns to bypass ACLs. |

---

## 4. Four Engineering Gotchas When Implementing Grist ACLs Yourself

1. **Column rules only support `R` and `U` (`AVAILABLE_BITS_COLUMNS`):** Grist rejects `C`, `D`, or `S` bits on column-specific ACL resources. If you want to stop an `Editor` from inserting a restricted column (`Unit_Cost_USD`, `Email`, `Phone`, `Approved_By_Owner`) during row creation, write a **table-level** `newRec.<Col>` rule with `-C`.
2. **Place `newRec` `-C` guards BEFORE `+RUC-D` grants:** Grist stops on the first matching rule that resolves the requested permission bit. If rule #3 (`user.Access == EDITOR` -> `+RUC-D`) sat above rule #2 (`newRec.Unit_Cost_USD` -> `-C`), Editors could write `Unit_Cost_USD` on create.
3. **Never omit `*:*` `user.Access != OWNER` → `-S`:** Without denying SchemaEdit (`-S`), an `Editor` could add a new formula column `=$Unit_Cost_USD` or `=$Phone` to read restricted data via formula propagation.
4. **Always block `*SPECIAL:FullCopies` (`-R`):** Even with column rules in place, full-document download (`Tools -> Download document`) gives someone the raw SQLite file unless `FullCopies` read access is restricted to `OWNER`.

---

## 5. Verifying Permissions Inside Grist

1. Open **Tools → Access Rules** in Grist.
2. Click **View As** in the top-right bar and switch from **Owner** to **Editor**.
3. Confirm all three boundaries hold:
   - `Deals` and `Today's Tasks & Follow-Ups` are readable and editable, while record deletion is denied.
   - `Expenses` is completely hidden; `Orders` cost/profit/margin columns, `Monthly_Summary` COGS/OpEx/Net Profit/Margin columns, and `Clients` `Phone`/`Email` columns are censored/blocked.
   - Schema edits (`Add column`) and full-document downloads (`*SPECIAL:FullCopies`) are disabled.
