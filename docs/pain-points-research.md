# SAP Concur — Pain Points & Opportunity Research

Compiled from Capterra/G2 reviews, the official SAP Concur Community forum
(community.concur.com), SAP Community blog posts, TripIt help docs, and
implementation-partner write-ups (Jade Global, Acquis Consulting). Organized
by stakeholder to identify where a custom Expense + Travel integration could
add value beyond what Concur/Cognos already provide.

---

## 1. End-user (employee submitting expenses / booking travel)

- **Cumbersome, unintuitive first-time UX** — reviewers consistently flag
  that creating a first expense report isn't intuitive; allocating expenses
  and uploading receipts takes longer than it should.
- **Login/SSO friction** — SSO sessions dropping and requiring a reload is a
  recurring complaint.
- **Reliability** — intermittent outages/crashes reported (e.g. university IT
  incident logs for Concur Expense).
- **Unclear line-item state** — weak visual feedback on which line item is
  selected/edited, causing accidental edits.
- **TripIt/TripLink sync confusion** — duplicate trip entries in TripIt,
  passive/placeholder trip segments showing as year-long "trips," and
  confusion over which system (Concur vs. TripIt) is the source of truth for
  an edit.
- **Perceived cost** — some users view Concur as expensive relative to the
  friction they experience.

**Opportunity**: a lightweight, read-only "where's my report / what's
blocking it" self-service lookup (chatbot, Slack command, or simple portal)
would sidestep the native UI's clarity problems without touching Concur's
UI at all — pure API fetch, no risk.

---

## 2. Manager / approver

- **Workflow rigidity** — Expense Standard hard-codes "Manager" as the first
  approver, and assigning an approver in Expense auto-sets that person as
  the user's manager in Travel too. Organizations needing non-manager-first
  approval routing report this as a real configuration roadblock.
- **Unexpected escalations** — if a newly assigned approver's approval limit
  is too low, the system silently reroutes to someone with a higher limit —
  approvers don't always know why a report skipped them.
- **Rework loops** — AP processors sending reports back to employees forces
  the manager to re-approve from scratch, even for a trivial correction.
- **Visibility gaps after delegate action** — reports approved by a delegate
  can continue to show as "pending approver" to the actual manager, causing
  duplicate follow-up.
- **ERP sync failures** — approved reports sometimes fail to flow into the
  downstream ERP/GL system silently, discovered only when someone notices
  missing postings.

**Opportunity**: this is where our earlier ideas land directly — a
pending-approval digest, an "approved-but-not-yet-in-ERP" reconciliation
check (via `expense.report` status + Financial Integration status), and the
SoD/duplicate-approver flag all map straight onto documented, recurring
manager pain points. This isn't hypothetical value — it's addressing
specifically what shows up in the Concur Community forum repeatedly.

---

## 3. SAP Concur Global Support (from the client's perspective as a requester)

- **Slow / inconsistent ticket triage** — users report cases sitting
  unassigned for weeks, tickets routed to the wrong queue, and response
  times stretching from an advertised ~24 hours to 3–7 days.
  Escalation exists (an "Escalate" button, or going through the Client
  Success Manager) but is manual and reactive.
  ([community.concur.com](https://community.concur.com/t5/Concur-Expense-Forum/Response-Times-for-Tickets/m-p/1179))
- **Known unresolvable-via-support categories** — Concur Support itself
  publishes a "Top 5 issues that cannot be resolved on the case" list,
  implying certain problems need admin/config-level intervention rather than
  a support ticket at all.
- **NetSuite/ERP connector issues going stale** — reports of connector sync
  tickets being effectively ignored for months despite claimed escalation.

**Opportunity**: none of this is fixable via API, but it reinforces the case
for the earlier reconciliation ideas — if we can *detect* a stuck
integration or sync failure ourselves (via the API) before the client has
to file a support ticket and wait a week, that's a direct, visible
efficiency win attributable to this project rather than to Concur Support.

---

## 4. Configuration / implementation team (consultant's own peer group)

- **Workflow model rigidity is the top recurring implementation blocker** —
  same root cause as the manager-side complaint: the hard-coded
  Manager-as-first-approver assumption in Expense Standard forces workarounds
  for any client whose approval chain doesn't start with the line manager.
- **Multi-instance complexity** — larger clients running multiple Concur
  instances with divergent configurations (cited re: Becton Dickinson-scale
  deployments) makes any cross-instance reporting or automation harder,
  since IDs/config aren't guaranteed consistent across instances.
- **Region-specific configuration burden** — advanced travel allowance rules
  (Public Sector/GSA per diem) and VAT/GST handling for heavily regulated
  countries (China, Brazil) are called out repeatedly as high-effort,
  specialist configuration work.
- **API/version fragmentation** — the mix of legacy v1–v3 (XML-flavored,
  `www.concursolutions.com/api/...`) and current v4 (JSON,
  `{datacenterURI}/.../v4`) endpoints means integrators must know which
  generation a given resource is on; there's no unified schema across them
  (this is literally the gap Truto's "Unified API" tries to paper over).
- **No general webhook system, only scoped ESS** — unlike modern SaaS APIs,
  there's no all-purpose event system; ESS exists but is opt-in per topic
  and requires going through SAP Concur's technical/partner-enablement team
  to provision — not self-service.
- **Paid gate on API access** — enabling the OAuth2 Application Management
  tool for a client typically requires a Client Web Services subscription
  (commonly cited around $500/month), which is a real cost/timeline
  consideration to flag with the client before promising API-driven
  automation.

**Opportunity**: our `docs/api-inventory.md` (with the [Current]/[Legacy]
labeling) directly addresses the "which version am I supposed to build
against" pain point for future config/implementation work on this account —
that's reusable collateral for you as a consultant, not just for this one
project.

---

## Cross-cutting takeaway

The single most recurring theme across **all four** stakeholder groups is
the **rigid, manager-first approval workflow model** and the **friction of
detecting problems (stuck reports, failed syncs, SoD violations, unassigned
approvals) before they become escalations**. That validates the
alerting/reconciliation direction already discussed in this project as the
highest-leverage place to invest, rather than building yet another reporting
surface that duplicates Cognos.

---

### Sources

- [SAP Concur Reviews — Fibery](https://fibery.io/openion/sap-concur-93/user-experience-crisis-sap-concur-app-criticisms-284185)
- [SAP Concur Reviews — Capterra](https://www.capterra.com/p/380/Concur-Expense/reviews/)
- [Concur Approval Workflows — SAP Concur Community](https://community.concur.com/t5/Concur-Expense-Forum/Concur-Approval-Workflows/m-p/4321)
- [User-Added approver workflow issue — SAP Concur Community](https://community.concur.com/t5/Concur-Expense-Forum/User-Added-approver-workflow-issue/td-p/103642)
- [Approval Workflow Issues — SAP Concur Community](https://community.concur.com/t5/Concur-Expense-Forum/Approval-Workflow-Issues/m-p/108441)
- [Need different managers/approvers in Expense than in Travel — SAP Concur Community](https://community.concur.com/t5/Concur-Expense-Forum/Need-different-managers-approvers-in-Expense-than-in-Travel/m-p/73530)
- [9 Major Tips for a Successful SAP Concur Implementation — Jade Global](https://www.jadeglobal.com/blog/nine-tips-successful-sap-concur-implementation)
- [SAP Concur Implementation Best Practices — Acquis Consulting](https://www.acquisconsulting.com/our-thinking/sap-concur-implementation-best-practices/)
- [Things to consider during Concur Implementations — SAP Community](https://community.sap.com/t5/technology-blog-posts-by-members/things-to-consider-during-concur-implementations/ba-p/14164397)
- [Response Times for Tickets — SAP Concur Community](https://community.concur.com/t5/Concur-Expense-Forum/Response-Times-for-Tickets/m-p/1179)
- [Top 5 Most Common Issues That Cannot be Resolved — SAP Concur Community](https://community.concur.com/t5/Support-and-FAQs/Top-5-Most-Common-Issues-That-Cannot-be-Resolved-on-the/ba-p/22780)
- [Netsuite connector — SAP Concur Community](https://community.concur.com/t5/Concur-Expense-Forum/Netsuite-connector/m-p/37684)
- [SAP Concur: Bugs and common issues — TripIt Help](https://help.tripit.com/en/support/solutions/articles/103000063399-sap-concur-bugs-and-common-issues)
- [Importing trips to match travel expenses — SAP Concur Community](https://community.concur.com/t5/Concur-Expense-Forum/Importing-trips-to-match-travel-expenses-to-reservation/m-p/70833)
- [SAP Concur API Integration on Truto](https://truto.one/integrations/detail/sapconcur/)
- [SAP Concur API Integration — SAP Concur Community](https://community.concur.com/t5/General/SAP-Concur-API-Integration/m-p/88218)
