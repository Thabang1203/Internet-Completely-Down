
# Ticket NET17949885614032 - Internet Completely Down

A ServiceDesk Simulator ticket where the whole Finance department lost internet access. I diagnosed the cause, fixed it and verified the result.

## Ticket Summary

| Field | Detail |
|-------|--------|
| Ticket | NET17949885614032 |
| Priority | High |
| Category | Network |
| Reported by | Christina Lopez (Finance, x4140) |
| Impact | No email, cloud apps or websites. Work halted. |
| Status | Resolved |

## What I Did

1. Opened the ticket and read the issue and business impact.
2. Checked the Server Room overview. Metro ISP was online (10ms latency), the Core Router and floor switches were online, and 12/13 nodes were up.
3. Opened the Devices tab and found the Main Firewall (10.0.0.254) in an Error state with 90 days uptime.
4. Rebooted the Main Firewall from the Devices tab.
5. Confirmed the firewall came back online with 0 days uptime and all 13/13 nodes were up.
6. The user confirmed her connection was back and stable.

## Root Cause

The Main Firewall went into an Error state after 90 days of continuous uptime and blocked all internet traffic. The ISP and internal network were healthy.

## Resolution

Rebooted the Main Firewall.

## Recommendation

- Monitor the firewall for recurring errors.
- If it happens again, check firmware and logs.
- Schedule regular maintenance reboots.

## Skills Demonstrated

- Network troubleshooting (isolating ISP, router, switch and firewall)
- Reading device status and uptime
- Root cause analysis
- Verifying a fix with the user
- Clear ticket documentation


