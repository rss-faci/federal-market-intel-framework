# SAM.gov notice types

How each SAM.gov notice type fits a pursuit pipeline. The code is the value used by the SAM.gov Get Opportunities API (`ptype`).

| Code | Notice type | Stage | What to do |
|---|---|---|---|
| `r` | Sources Sought | Shape | Respond. Show the capability and influence how the requirement is written. Note the set-aside question. |
| `s` | Special Notice | Prepare or Watch | Read it. Industry Days, RFIs, and draft RFPs often post as special notices. |
| `p` | Presolicitation | Prepare | The RFP is coming. Confirm the vehicle, set the team, plan the response. |
| `k` | Combined Synopsis/Solicitation | Respond | Usually commercial items with a short window. Decide fast. |
| `o` | Solicitation | Respond | The proposal window is open. Track amendments and the Q&A deadline. |
| `a` | Award Notice | Closed | Record the winner and value. It feeds the historical layer. |
| `u` | Justification (J&A) | Closed | Explains a sole-source award. Shows where competition was limited and why. |
| `i` | Intent to Bundle Requirements | Watch | DoW-funded bundling notice. Matters for small business strategy. |
| `g` | Sale of Surplus Property | Not a pursuit | Usually ignore. |

## RFIs

There is no separate RFI notice type. Agencies post RFIs as Sources Sought or Special Notices, so check titles as well as types.

## Set-asides

Set-aside codes the API accepts include `SBA` (total small business), `8A`, `HZC` (HUBZone), `SDVOSBC` (service-disabled veteran-owned), `WOSB`, and `EDWOSB`. A set-aside changes who the competitors are.

Source: [SAM.gov Get Opportunities Public API](https://open.gsa.gov/api/get-opportunities-public-api/)
