# Task 2: Quarterly User Access Review

Ghatpath Coach Lines (fictional). Review date: Monday 30 November 2026. All times are IST.

## Accounts that are still switched on

| # | Person | System (account) | Problem | What to do |
|---|---|---|---|---|
| 1 | Aarti Deshpande (GCL-0181) | VPN (`aarti.deshpande`) | **Used after leaving.** Left 14 Nov. Sessions started 15 Nov 00:35 and 21 Nov 22:10, both from 192.0.2.201. | **Today:** escalate to the security lead as a possible incident. Disable all her accounts, keep all logs, do not contact her. |
| 2 | Aarti Deshpande (GCL-0181) | Directory (`aarti.deshpande`) | **Used after leaving.** Last sign-in 21 Nov 22:11. | Same as row 1. |
| 3 | Ashwini Ghorpade (GCL-0138) | Booking Console (`ashwini.ghorpade@ghatpath.example`) | **Used after leaving.** Left 31 Oct. Last login 2 Nov 10:12. | **Today:** escalate to the security lead as a possible incident. Disable all accounts, keep all logs, do not contact the former employee. |
| 4 | Harshad Shaikh (GCL-0182) | Finance (`GCL0182`) | Left 16 Oct. Account can still create payments (`payment_creator`). | Disable within 1 working day. |
| 5 | Harshad Shaikh (GCL-0182) | Directory (`harshad.shaikh`) | Left 16 Oct. Still enabled. | Disable within 1 working day. |
| 6 | Harshad Shaikh (GCL-0182) | VPN (`harshad.shaikh`) | Left 16 Oct. Still enabled. | Disable within 1 working day. |
| 7 | Madhuri Gavade (GCL-0037) | VPN (`madhuri.gavade`) | Left 30 Sep. Still enabled, in the **admin** group. | Disable within 1 working day. |
| 8 | Nikhil Ghorpade (GCL-0028) | Booking Console (`nikhil.ghorpade@ghatpath.example`) | Left 14 Aug. Still Active. | Disable within 1 working day. |
| 9 | Pallavi Hiremath (GCL-0049) | Booking Console (`pallavi.hiremath@ghatpath.example`) | Left 30 Oct. Account is Locked, which can be unlocked, so it counts as enabled. Can start refunds. | Disable within 1 working day. |
| 10 | Seema Pujari (CTR-04, contractor) | Directory (`ext.seema.pujari`) | Contract ended 31 Oct. Still enabled. | Disable within 1 working day and tell the sponsor (GCL-0154). |
| 11 | Seema Pujari (CTR-04, contractor) | Booking Console (`ext.seema.pujari@ghatpath.example`) | Contract ended 31 Oct. Still Active. | Disable within 1 working day and tell the sponsor (GCL-0154). |
| 12 | Kailas Sawant (CTR-12, contractor) | VPN (`ext.kailas.sawant`) | Contract ended 15 Nov. Still enabled. | Disable within 1 working day and tell the sponsor (GCL-0188). |

## Message to the IT team

Hi team,

I've finished the quarterly access check for people who have left and contracts that have ended. I found 12 accounts still switched on, belonging to 8 people.

**Most urgent: Aarti Deshpande.** Her last working day was 14 November, but her account was used on the VPN on 15 and 21 November, and her directory sign-in shows 21 November. The two VPN sessions show about 1.0 GB in `bytes_out`. This needs to go to the security lead today: please disable her accounts, keep the logs, and don't contact her.

**Also today: Ashwini Ghorpade.** The Booking Console shows a login on 2 November, after Ashwini's last day on 31 October.

The logs show that these accounts were used, not who used them or why.

**Next, within one working day:** the other accounts in the table. I'd start with Harshad Shaikh's finance access (it can create payments) and Madhuri Gavade's admin VPN.

I also noticed some things outside this list that are worth a look:

- `training01@ghatpath.example` (Booking Console), `test.booking` (directory) and `r.kulkarni` (VPN) are enabled, but I couldn't match them to a person.
- The service account `svc-kiosk-sync` is still in use, but its registered owner, Chetan Patil, has left. It needs a new owner. Please don't just switch it off, as the kiosk fare sync may depend on it.


