# How Different Organisations Process Payroll (Research Notes — Checked 24 Dec 2026)

## 1. Small Companies (1–50 Employees)
- **Typical workflow:** Founder, office manager, or bookkeeper collects hours/leave, checks fixed salaries and hourly timesheets, runs payroll via SMB cloud payroll software or an external bookkeeper, reviews gross-to-net variance, triggers bank batch (ACH/BACS/SEPA/ABA/FAST/NEFT), and posts a single summary journal entry into accounting software.
- **Common pain points & risks:**
  - Treating founders/directors as contractors or taking irregular draws instead of compliant director payroll.
  - Misclassifying employees vs independent contractors (creates back-tax & penalty exposure).
  - Missing statutory remittance dates (IRS EFTPS, HMRC 22nd, ATO Payday Super 7 business days, India 7th/15th, SG 14th, MY 15th).
  - Under-budgeting **employer on-costs** (typically +10% to +30% above gross salary depending on country).
- **Best-practice controls:** Maintain a dedicated payroll tax reserve account, lock pay-run inputs 2 business days before payday, use a 2-person review if headcount >10, reconcile payroll tax liabilities monthly to the general ledger.

## 2. NGOs, Charities, and Nonprofits
- **Typical workflow:** Payroll is tied to **fund accounting and grant budgets**. Staff often split time across multiple restricted grants, unrestricted core funds, and administration/fundraising cost centres. Timesheets or personnel activity reports (PARs) drive percentage allocations for both gross wages AND employer on-costs (taxes, pension/super/EPF, benefits).
- **Key structural requirements:**
  - **Grant & donor compliance:** Restricted grant payroll must be backed by contemporaneous time-and-effort records (e.g., US 2 CFR 200 Uniform Guidance for federal grants, EU/UN/foundation donor audit trails). Never charge 100% of a shared staff member to a restricted grant without documented allocation.
  - **Jurisdiction-specific nonprofit rules:**
    - *United States:* 501(c)(3) organisations are **exempt from FUTA** (Form 940), may elect reimbursable vs contributory SUTA in many states, and must disclose officer/key-employee compensation on Form 990.
    - *United Kingdom:* Registered charities operate normal HMRC PAYE/RTI and auto-enrolment; trustee remuneration is strictly restricted by charity law; keep payroll separate from Gift Aid/volunteer expense reimbursements.
    - *India:* NGOs receiving foreign funds under **FCRA** must segregate FCRA-funded staff payroll and statutory remittances cleanly from domestic-funded payroll, while still complying with EPF, ESI, PT, and TDS.
    - *Stipends & volunteers:* Distinguishing genuine volunteer expense reimbursements (actual receipts) from taxable stipends or disguised employee wages is a major audit area across all 14 markets.
- **Best-practice controls:** Board or finance-committee approval of executive pay, fund-level payroll journal entries, segregation between grant manager (approves allocation) and finance (releases bank payment).

## 3. Commercial Institutions (Mid-Market, Enterprise, Multi-Entity, Retail/Hospitality/Manufacturing)
- **Typical workflow:** Structured calendar with cut-off dates across HRIS, Time & Attendance (biometric/shift scheduling), Commission/Sales systems, and Payroll Engine. Follows strict **maker-checker-approver** segregation of duties:
  1. HR enters hires, terminations, salary changes, bank/tax details (maker).
  2. Payroll specialist runs gross-to-net, validates exceptions & period-over-period variance (>5% variance report).
  3. Finance/Payroll Manager reviews & signs off the payroll register (checker/approver).
  4. Treasury releases bank payment files (cannot edit employee bank accounts or pay rates).
  5. Accounting posts cost-centre/department GL journals and reconciles clearing accounts.
- **Complex payroll elements:**
  - Shift differentials, night/weekend/public-holiday penalty rates, Modern Awards (AU), Collective Bargaining Agreements (EU/CA/US), piece-rate/overtime regular-rate recalculations.
  - Multi-state (US/CA/AU/IN) or multi-country consolidation: owned-entity local payroll vs Employer of Record (EOR) for small foreign teams, shadow payroll for expats, A1/Certificates of Coverage for posted workers.
  - Enterprise audit & privacy controls: role-based access control (RBAC), change-audit logs on bank-account edits (defending against payroll-diversion phishing), encrypted payslip portals, and SOX/ISO-aligned sign-offs.
