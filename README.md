# NIST CSF 2.0 Risk Assessment of My SOC Home Lab

**Assessor:** Rohith Joginpelly · **Date:** December 2026 · **Scope:** lab systems only, no production systems or real customer data

I built a SOC detection lab ([soc-detection-lab](https://github.com/RohithJoginpelly/soc-detection-lab)) and a few related labs. This project looks at that same environment from the compliance side: what is in place, what is missing, and which risks matter most. The workbook `SOC_Lab_NIST_CSF_Risk_Assessment.xlsx` holds the full detail.

## What I assessed

Eight assets: the web01 Linux server scenario, a live OWASP Juice Shop container, replayed Windows (Sysmon) events, the Wazuh lab hosts, the SIEM stack (Splunk, plus Elasticsearch and Kibana in Docker), the AI triage tool, the AI SOC Copilot pipeline that reads AWS CloudTrail, and the GitHub repository with its CI. The **Scope** sheet lists each one with its data type and where the evidence lives.

## Method

- **Gap assessment:** 16 NIST CSF 2.0 categories across all six functions, each scored 0 to 4 for current maturity against a target (usually 3), with evidence from the labs.
- **Risk register:** 12 risks scored as likelihood × impact (1 to 5 each), once without controls (inherent) and once with the controls that already exist (residual). 15 or more is High, 8 to 14 is Medium, below 8 is Low.
- **Control mapping:** 13 NIST SP 800-53 controls, marked Implemented, Partial or Not implemented.

The scores are formulas, so changing a likelihood or impact updates the ratings and summary counts.

## Results

| Function | Avg current | Target | Gap |
|---|---|---|---|
| Govern | 1.0 | 3.0 | 2.0 |
| Identify | 2.0 | 3.0 | 1.0 |
| Protect | 1.75 | 3.0 | 1.25 |
| Detect | 3.0 | 3.5 | 0.5 |
| Respond | 2.7 | 3.0 | 0.3 |
| Recover | 0.0 | 2.5 | 2.5 |

The lab is strong where I spent my time (Detect and Respond) and weak where I spent none (Govern and Recover).

Existing controls bring the total risk score down by about 34%. Inherent risk: 7 High, 5 Medium. Residual risk: 4 High, 4 Medium, 4 Low.

**The four risks still rated High:**

1. **R01, SQL injection (residual 20).** A live injection against Juice Shop gave me full admin access. I can detect it, but nothing stops it.
2. **R02, no web request logging (16).** Juice Shop wrote nothing about the attack to its own logs. I only saw it because I was running tcpdump. In a real company that is a monitoring blind spot.
3. **R11, no backups or rebuild plan (16).** If a lab host were compromised or broke, I could not restore it in a known-good state.
4. **R05, file upload leading to a web shell (15).** The web01 scenario shows an upload turning into remote commands within 20 seconds.

**Brute force (R03) dropped from 25 to 10**, the biggest reduction in the register, because the Wazuh hosts moved to SSH keys, Fail2Ban and restricted sudo. web01 still uses passwords, which is why it is "In progress" and not closed.

On the 800-53 side, 3 controls are implemented (AU-6, SI-4, CA-7), 7 are partial and 3 are not implemented (SI-10, CP-9/CP-10, PL-1).

## Remediation roadmap

| Priority | Action | Risks | Effort |
|---|---|---|---|
| 1 | Turn on HTTP request logging for the web app and send it to Splunk | R02, R01 | Low |
| 2 | Key-only SSH with Fail2Ban on every host; remove broad sudo from service accounts | R03, R04 | Low |
| 3 | Scheduled VM snapshots and SIEM exports, plus a short rebuild runbook | R11 | Medium |
| 4 | Input validation and no execute permission on the upload folder, or WAF rules | R01, R05 | Medium |
| 5 | One-page lab security policy; secret scanning in CI | R12, R10 | Low |

I put logging first even though SQL injection scores higher, because it is a one-line change and it improves visibility for every other web risk.

## Limits

This is a lab, not a company. Most data is synthetic (the Juice Shop attack is the real exception), there is one operator, and the scores are my own judgment with the evidence written next to each one. The framework knowledge comes from CompTIA Security+ and my M.S. coursework; this is not an audit.

## Files

- `SOC_Lab_NIST_CSF_Risk_Assessment.xlsx`: Scope, CSF Assessment, Risk Register, 800-53 Mapping, Roadmap
- Evidence for each finding: [soc-detection-lab](https://github.com/RohithJoginpelly/soc-detection-lab) (incident reports, detection rules, coverage and AI evaluation docs)
