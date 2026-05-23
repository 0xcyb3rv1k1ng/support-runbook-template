# Support Runbook Template

A reusable technical support runbook template for documenting complex issues, troubleshooting steps, escalation paths, customer communication, and follow-up actions.

This template is designed for support engineers, customer success engineers, technical operations teams, and developer support teams that need a consistent way to investigate and resolve recurring issues.

---

## Purpose

Support teams often handle recurring issues that require consistent investigation, clear communication, and reliable escalation. A good runbook reduces repeated manual work, improves response quality, and helps teams resolve issues faster.

This template provides a structured format for documenting:

- Issue symptoms
- Customer or user impact
- Initial triage steps
- Common root causes
- Investigation workflow
- Escalation criteria
- Workarounds
- Resolution steps
- Follow-up actions
- Documentation updates

---

## Runbook Template

### 1. Issue Title

**Example:**  
User unable to access application after successful login

---

### 2. Summary

Briefly describe the issue in plain language.

**Example:**  
Some users report that they can successfully log in but are redirected to an error page or blank screen when accessing the application dashboard.

---

### 3. User Impact

Describe who is affected and how severe the issue is.

**Impact level:** ![Low](https://img.shields.io/badge/Low-green) ![Medium](https://img.shields.io/badge/Medium-yellow) ![High](https://img.shields.io/badge/High-orange) ![Critical](https://img.shields.io/badge/Critical-red)

#### Impact Level Guide

| Level | Description |
|---|---|
| ![Low](https://img.shields.io/badge/Low-green) | Minor issue with limited user impact and a clear workaround |
| ![Medium](https://img.shields.io/badge/Medium-yellow) | Noticeable issue affecting a workflow, but not fully blocking users |
| ![High](https://img.shields.io/badge/High-orange) | Major issue affecting key workflows or multiple users |
| ![Critical](https://img.shields.io/badge/Critical-red) | System-wide, security, privacy, billing, compliance, or business-critical impact |

**Questions to answer:**

- Is the issue affecting one user, multiple users, or all users?
- Is the user blocked from completing a key workflow?
- Is there a workaround?
- Is this issue time-sensitive?
- Is there a security, privacy, billing, or compliance concern?

---

### 4. Symptoms

List the common signs of the issue.

**Examples:**

- User receives an error message
- Page fails to load
- Expected data is missing
- User can reproduce the issue consistently
- Issue occurs only in one browser, device, region, or environment
- Logs show repeated failures or timeout errors

---

### 5. Information to Collect

Collect enough information to investigate without requiring repeated follow-up.

**User or account details**

- User ID or account identifier
- Email address or username, if appropriate
- Organization, workspace, or tenant
- Role or permission level

**Environment details**

- Browser and version
- Device type
- Operating system
- App version
- Network type
- Region or location, if relevant

**Issue details**

- Time the issue occurred
- Steps to reproduce
- Error message or screenshot
- Expected behavior
- Actual behavior
- Frequency of issue
- Whether the issue happens in test, staging, production, or multiple environments

---

### 6. Initial Triage Steps

Use these steps to determine whether the issue is user-specific, environment-specific, data-related, or system-wide.

1. Confirm the user’s reported behavior and expected outcome.
2. Check whether the issue is reproducible.
3. Verify whether the issue affects other users or accounts.
4. Review recent changes, deployments, configuration updates, or known incidents.
5. Check relevant logs, dashboards, or support tools.
6. Confirm user permissions, access level, or account status.
7. Identify whether the issue is related to browser, device, network, environment, data, or backend service behavior.
8. Document findings clearly in the ticket.

---

### 7. Common Root Causes

Potential causes may include:

- Account or permission mismatch
- Missing or incorrect configuration
- Data synchronization delay
- Browser cache or session issue
- API error or timeout
- Deployment or environment mismatch
- Incomplete user setup
- Downstream service failure
- Rate limiting
- Known defect or regression
- Unsupported workflow or edge case

---

### 8. Investigation Workflow

Use this section to guide deeper troubleshooting.

#### A. Reproduce the issue

- Can the issue be reproduced internally?
- Does it happen with a test account?
- Does it happen in multiple environments?
- Does it happen after clearing cache or using a different browser?

#### B. Review logs and system signals

- Are there relevant error logs?
- Are there failed API calls?
- Are there timeout, permission, validation, or authentication errors?
- Do logs show a clear failure point?
- Are related services healthy?

#### C. Check recent changes

- Was there a recent deployment?
- Was configuration changed?
- Was the user’s account recently modified?
- Were permissions, roles, or feature flags updated?
- Are there related incidents or known issues?

#### D. Identify scope

- One user
- Multiple users
- One organization or tenant
- One environment
- One region
- All users

#### E. Determine next action

- Resolve directly
- Provide workaround
- Escalate to engineering
- Escalate to product
- Link to existing incident
- Add to known issues list

---

### 9. Workarounds

Document any temporary steps that restore functionality or reduce user impact.

**Example format:**

```text
Workaround:
Ask the user to sign out, clear browser cache, and sign back in.

When to use:
Use when the issue appears related to stale session data.

Limitations:
This does not resolve backend configuration or permission-related issues.
```

---

### 10. Escalation Criteria

Escalate when:

- 🚨 The issue affects multiple users or organizations
- 🚨 The issue blocks a critical workflow
- ⚠️ There is no known workaround
- 🧩 Logs indicate backend errors or service failures
- 🔒 The issue involves security, privacy, billing, or compliance risk
- 🛠️ The issue appears related to a recent deployment or regression
- ⬆️ Support cannot resolve with available tools or permissions

---

### 11. Escalation Notes Template

Use this format when escalating to engineering, product, or another support team.

```text
Issue Summary:
[Brief description of the issue]

User Impact:
[Who is affected and how severe the impact is]

Steps to Reproduce:
1.
2.
3.

Expected Behavior:
[What should happen]

Actual Behavior:
[What is happening]

Troubleshooting Completed:
- 
- 
- 

Logs / Error Messages:
[Relevant log snippets or error text, with sensitive data removed]

Scope:
[Single user / multiple users / tenant / region / environment]

Suspected Root Cause:
[Best current hypothesis]

Requested Action:
[What support needs from the receiving team]
```

---

### 12. Customer Communication Template

Use clear, direct language. Avoid unnecessary technical detail unless the user needs it.

```text
Hi [Name],

Thanks for your patience while we reviewed this issue.

We found that [plain-language explanation of what happened]. At this time, [current status: resolved / workaround available / escalated for further review].

Next steps:
- [Step 1]
- [Step 2]
- [Step 3]

We will continue monitoring this and will follow up if there are any additional updates.

Best,
Support Team
```

---

### 13. Resolution Notes

Document the final resolution.

Include:

- What caused the issue
- What fixed the issue
- Who resolved it
- Whether a workaround was used
- Whether the user was notified
- Whether documentation was updated
- Whether a follow-up task was created

---

### 14. Post-Resolution Follow-Up

After resolution, consider:

- Should this be added to the knowledge base?
- Should a product bug be created?
- Should monitoring or alerting be improved?
- Should a support macro or template be created?
- Should training materials be updated?
- Should recurring issues be reported to product or engineering?
- Should a dashboard, report, or tracking label be created?

---

## Ticket Quality Checklist

Before closing a ticket, confirm:

- [ ] ✅ Issue summary is clear
- [ ] ✅ User impact is documented
- [ ] ✅ Troubleshooting steps are recorded
- [ ] ✅ Root cause or likely cause is noted
- [ ] ✅ Resolution or workaround is documented
- [ ] ✅ User communication is clear
- [ ] ✅ Escalation notes are complete, if applicable
- [ ] ✅ Follow-up actions are captured
- [ ] 🔒 No sensitive information is included unnecessarily

---

## Example Use Cases

This template can be adapted for:

- Application access issues
- Login or authentication errors
- Missing data
- Permission problems
- API errors
- Configuration issues
- Data synchronization delays
- Product defects
- System outages
- Customer escalation workflows
- Developer support tickets

---

## Why This Matters

Strong support documentation helps teams:

- Resolve issues faster
- Reduce repeated investigation
- Improve escalation quality
- Create better self-service resources
- Identify recurring product friction
- Improve customer communication
- Build stronger feedback loops between support, product, and engineering

---

## Notes

This is a generic template and does not include proprietary company information, customer data, internal systems, screenshots, or confidential workflows.
