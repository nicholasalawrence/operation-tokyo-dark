# VPN Incident Response Runbook
**Version:** 2.1  
**Owner:** Network Engineering  
**Last Updated:** 2025-11-01  
**Classification:** Internal Use Only

---

## Overview

This runbook covers the investigation and resolution of VPN outages affecting Cisco AnyConnect users. Follow these steps in order. Do not skip steps — many outages that appear identical have different root causes.

---

## Scope

Applies to all VPN outages affecting:
- Cisco AnyConnect clients (all versions)
- Cisco ASA 5500-X Series firewalls
- APAC, EMEA, and AMER VPN gateways

---

## Step 1: Confirm Scope and Impact

1. Query the incident management system for active VPN-related incidents in the past 2 hours
2. Identify the affected region(s) by checking where authentication failures are clustered
3. Confirm whether the issue is authentication-layer (users can reach the VPN gateway but can't log in) or connectivity-layer (users cannot reach the VPN gateway at all)
4. Record the approximate start time and number of affected users

**Decision point:**
- If users **cannot reach** the VPN gateway → skip to Step 4 (Network Layer)
- If users **reach the gateway but fail authentication** → continue to Step 2

---

## Step 2: Authentication Layer Diagnostics

1. Check the RADIUS authentication server status for the affected region:
   - APAC: `APAC-AUTH-01` (10.80.1.50)
   - EMEA: `EMEA-AUTH-01` (10.60.1.50)
   - AMER: `AMER-AUTH-01` (10.40.1.50)

2. Verify the RADIUS server is accepting requests:
   ```bash
   radtest testuser testpass [AUTH-SERVER-IP] 1812 [shared-secret]
   ```

3. Check for recent events on the authentication server:
   - Unplanned restarts in the last 6 hours
   - Power events logged by the datacenter
   - Recent OS or software patches

4. Review ASA authentication logs:
   ```
   show aaa sessions
   show aaa statistics
   ```

**If you find evidence of a recent cold restart or power event → proceed to Step 3**  
**If no restart evidence → escalate to Network Engineering**

---

## Step 3: Cold Restart Recovery Procedure

> **Note:** This is the resolution for KB0012847 — RADIUS cache corruption following cold restart.

1. SSH into the affected ASA node:
   ```bash
   ssh admin@[ASA-IP]
   ```

2. Clear the corrupted RADIUS session cache:
   ```
   clear aaa local user lockout
   clear aaa authentication sessions
   ```

3. Restart the RADIUS client process on the ASA:
   ```
   no aaa-server RADIUS-GROUP
   aaa-server RADIUS-GROUP [re-enter full config per network runbook]
   ```

4. Test authentication with the service account before reopening to users:
   ```
   test aaa authentication RADIUS-GROUP host [AUTH-SERVER-IP] username svc-vpn-test
   ```

5. If authentication test passes, monitor for 5 minutes and confirm user reports resolve.

6. If authentication test fails, perform a warm reload of the ASA:
   ```
   reload noconfirm
   ```
   > Allow 8-10 minutes for full ASA reload. Notify users of expected downtime.

7. Re-test after reload. If still failing → escalate immediately.

---

## Step 4: Network Layer Diagnostics

1. Verify the ASA is reachable from the NOC:
   ```bash
   ping [ASA-External-IP]
   traceroute [ASA-External-IP]
   ```

2. Check datacenter status pages for the affected region:
   - Tokyo DC: `https://status.tokyodc.internal` *(or check the public status page if internal is unavailable)*
   - London DC: `https://status.londondc.internal`
   - Chicago DC: `https://status.chicagodc.internal`

3. Check upstream ISP status for the affected region

4. If network path is confirmed healthy, re-enter from Step 2

---

## Step 5: Escalation

Escalate if:
- Resolution steps in Step 3 do not restore service within **30 minutes**
- The ASA is unreachable after reload
- Multiple regions are simultaneously affected

**Escalation contacts:**
- Network Engineering on-call: `neteng-oncall@company.com`
- Cisco TAC (for hardware/firmware issues): Reference bug ID `CSCvz88412`
- Datacenter ops: `dcops@company.com`

---

## Step 6: Post-Incident

1. Update the incident with full RCA
2. Reference KB0012847 if cold restart was the root cause
3. Create a change request for any permanent fixes (e.g. delayed RADIUS startup scripts, secondary ASA failover)
4. Notify affected users via bulk notification
5. Schedule a post-incident review within 48 hours for P1 events

---

## Related Articles

- KB0012847: VPN Cold Restart Authentication Failure
- KB0009231: Cisco AnyConnect Client Troubleshooting
- KB0011102: ASA Failover Configuration Guide

---

*This runbook is maintained by the Network Engineering team. For updates or corrections, open a change request tagged `network-docs`.*
