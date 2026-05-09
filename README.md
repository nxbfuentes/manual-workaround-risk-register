# Project: Manual Workaround Risk Register (Operational Risk)
This project simulates a common scenario in Finance Operations where a legacy system failure forces staff to perform manual reconciliations in Excel.
### 1. The Business Context
Under **APRA CPS 230**, the bank must ensure its "Critical Business Services" (like daily settlement) are resilient. A manual workaround is a temporary "patch" that introduces significant **Operational Risk**.
### 2. The GRC Artifact: Risk Register Entry
This table represents the "bread and butter" work of a Grade 4 Risk Analyst.
| Field | Entry Details | GRC Logic |
|---|---|---|
| **Risk ID** | **OR-FIN-RECON-01** | Standardized tracking ID. |
| **Risk Description** | Financial misstatement due to manual data entry error in the daily reconciliation spreadsheet. | Focuses on the "Cause" (manual entry) and "Impact" (misstatement). |
| **Inherent Risk** | **High** | The risk level before any controls are applied (Likelihood \times Impact). |
| **Control Name** | "Four-Eyes" Review. | A preventative/detective control requiring a second person to sign off. |
| **Control Effectiveness** | **Partially Effective** | Human review can still miss errors, unlike an automated system. |
| **Residual Risk** | **Medium** | The risk that remains even after the "Four-Eyes" check is done. |
### 3. Monitoring with KRIs (Key Risk Indicators)
A Risk Register is static; KRIs make it dynamic. They tell the Risk Committee if the risk is getting better or worse over time.
 * **KRI Name:** Reconciliation Discrepancy Rate.
 * **Metric:** "Number of reconciliation discrepancies found after 24 hours".
 * **Thresholds:**
   * **Green (Healthy):** 0 errors.
   * **Amber (Warning):** 1–2 errors in a month (Requires review of the spreadsheet logic).
   * **Red (Critical):** >3 errors (Requires immediate escalation to the Head of Operations).
