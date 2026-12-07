# Activity Diagram: AD-UC-06 Manage Rental Space & Sponsorship Deals

| Field | Value |
| :---- | :---- |
| AD ID | AD-UC-06 |
| Use case | UC-06 Manage Rental Space & Sponsorship Deals |
| Feature | F-05 Partner Platform & Event Management |
| Primary actor | F\&B / Retail Partners (secondary actor: Staff & Admin, who maintains the space list and approves or rejects requests) |
| Lanes | F\&B / Retail Partners · MySen App Platform · Staff & Admin |
| Inputs (L3-L5) | Context Diagram v1 · Use Case Diagram v1 · Sequence: none drawn for UC-06 · W1 rows FR-05-07 and FR-05-08 |
| Trigger | A partner submits a rental-space request (partner flow). Ops staff create or update a rental-space listing (Staff flow). |
| Preconditions | The partner has an account and is signed in. At least one rental space is listed. |
| Success end state | The request is APPROVED, the space is marked booked and the partner is notified. Staff flow: the listing is stored. |
| Failure end state(s) | Space not available: no request is created; the partner chooses another space or gives up. Request rejected: the partner is notified with the reason and may edit and resubmit. |
| FRs covered | FR-05-07, FR-05-08 |
| Business rules applied | none found in the workbook (see section 6 \#6) |
| Version / status | v1.0 |
| Author | Trần Hương Ly (owner of F-05) |

## 1\. Diagram

Flowchart notation with lanes as subgraphs. The `step` curve setting in the first line draws every edge with right angles. The System lane sits between the Partner and Staff lanes, so no flow has to cross a lane it does not use.

```mermaid
%%{init: {"flowchart": {"curve": "step"}}}%%
flowchart TD
subgraph PAR["F&B / Retail Partners"]
start2([Start])
mA{" "}
p1("Choose a space and submit rental request")
d4{"Choose another<br>space?"}
p2("Edit rejected request and resubmit")
d3{"Resubmit<br>request?"}
stop3([End])
stop4([End])
end
subgraph SYS["MySen App Platform"]
mB{" "}
d1{"Space<br>available?"}
s1("Store space details: location, size, price, availability (FR-05-07)")
s3("Show message: space not available (FR-05-08)")
s4("Create request in PENDING state, keep earlier rejected requests as history (FR-05-08)")
s5("Notify Operations team (FR-05-08)")
s6("Set request APPROVED and mark space booked (FR-05-07)")
s7("Notify partner: request approved (FR-05-08)")
s8("Set request REJECTED with reason (FR-05-08)")
s9("Notify partner: request rejected with reason (FR-05-08)")
stop1([End])
stop2([End])
end
subgraph STF["Staff & Admin"]
start([Start])
o1("Create or update rental-space listing")
o2("Review pending request")
d2{"Approve<br>request?"}
o3("Enter rejection reason")
end
start --> o1 --> s1 --> stop1
start2 --> mA --> p1 --> mB --> d1
d1 -->|"[available]"| s4 --> s5 --> o2 --> d2
d1 -->|"[not available]"| s3 --> d4
d4 -->|"[choose another]"| mA
d4 -->|"[give up]"| stop4
d2 -->|"[approved]"| s6 --> s7 --> stop2
d2 -->|"[rejected]"| o3 --> s8 --> s9 --> d3
d3 -->|"[resubmit]"| p2 --> mB
d3 -->|"[give up]"| stop3
```

&nbsp;

Reading notes:

- **Two flows, two initial nodes.** (1) Staff flow from start: Ops staff create or update a rental-space listing. (2) Partner flow from start2: request, review, decision. The two flows are **not connected by a control flow**. They depend on each other only through stored data: s1 writes the space and its availability; d1 reads it.  
- **Merge mA** (Partner lane) receives the start of the partner flow and the "choose another space" choice, so the partner never goes back straight to the request action. **Merge mB** (System lane) receives a new request (p1) and a resubmitted request (p2), so both pass the same availability check at d1.  
- **Resubmit edits the old request.** After a rejection the partner edits the rejected request (p2) instead of choosing a space again. The check at d1 runs again, because the space may have been booked in the meantime. The earlier REJECTED request is kept as history (s4).  
- **Rejection needs a reason.** Staff enter the reason (o3) before the system sets REJECTED (s8).  
- **Not-available is a choice, not an automatic loop.** After s3 the partner decides at d4: choose another space (back to mA) or give up (stop4).  
- **No fork, no join.** All branches end in an End node.  
- **Lane mapping.** Backend, database and notification service are inside "MySen App Platform" (black-box view). Ops staff are "Staff & Admin" (see section 6 \#4).

## 2\. Node trace

| Node | Kind | Text | Traces to |
| :---- | :---- | :---- | :---- |
| o1 | Action (Staff lane) | Create or update rental-space listing | FR-05-07 (FE row: admin screen) |
| s1 | Action | Store space details: location, size, price, availability | FR-05-07 (BE row: CRUD rental-space data) |
| p1 | Action (Partner lane) | Choose a space and submit rental request | FR-05-08 (FE row: request form) |
| d1 | Decision | Space available? | FR-05-07 (availability status) |
| s3 | Action | Show message: space not available | FR-05-08 (see section 6 \#2) |
| d4 | Decision (Partner lane) | Choose another space? | FR-05-08 (see section 6 \#2) |
| s4 | Action | Create request in PENDING state, keep earlier rejected requests as history | FR-05-08 |
| s5 | Action | Notify Operations team | FR-05-08 |
| o2 | Action (Staff lane) | Review pending request | FR-05-08 (see section 6 \#3) |
| d2 | Decision | Approve request? | FR-05-08 (BE row: update status) |
| s6 | Action | Set request APPROVED and mark space booked | FR-05-08 and FR-05-07 (availability status) |
| s7 | Action | Notify partner: request approved | FR-05-08 (see section 6 \#1) |
| o3 | Action (Staff lane) | Enter rejection reason | FR-05-08 (see section 6 \#3) |
| s8 | Action | Set request REJECTED with reason | FR-05-08 (BE row: update status) |
| s9 | Action | Notify partner: request rejected with reason | FR-05-08 (see section 6 \#1) |
| d3 | Decision (Partner lane) | Resubmit request? | FR-05-08 (see section 6 \#5) |
| p2 | Action (Partner lane) | Edit rejected request and resubmit | FR-05-08 (FE row: request form; see section 6 \#5) |

FR names as in W1 (FunctionList):

| FR | W1 name |
| :---- | :---- |
| FR-05-07 | Manage rental spaces |
| FR-05-08 | Partner submits a rental-space request |

## 3\. Branches and acceptance tests

Example values are illustrative; replace them with the real spaces and prices in the park data.

| Branch | Given | When | Then |
| :---- | :---- | :---- | :---- |
| d1 \[available\] | a space is listed as available and a partner is signed in | the partner submits a rental request for it | the request is created in PENDING state and the Operations team is notified |
| d1 \[not available\] | the space was marked booked by another approval | the partner submits a request for it | no request is created; the partner sees that the space is not available and is asked whether to choose another space (d4) |
| d4 \[choose another\] | the "space not available" message is shown | the partner chooses another space | the flow returns to the request form through merge mA |
| d4 \[give up\] | the "space not available" message is shown | the partner does not choose another space | no request exists and the activity ends |
| d2 \[approved\] | a PENDING request exists and Ops staff opened it | Ops staff approve it | the request becomes APPROVED, the space is marked booked and the partner is notified |
| d2 \[rejected\] | a PENDING request exists | Ops staff reject it and enter a reason | the request becomes REJECTED with the reason and the partner is notified with it |
| d3 \[resubmit\] | a request was rejected and the partner read the reason | the partner edits the request and submits again | the availability check runs again through merge mB; if the space is still available a new PENDING request is created and the REJECTED one stays in history |
| d3 \[resubmit\], space booked meanwhile | a request was rejected and the space was booked by another approval | the partner edits and submits again | d1 answers "not available" and the partner is asked whether to choose another space (d4) |
| d3 \[give up\] | a request was rejected | the partner does not resubmit | the request stays REJECTED; the space stays available for other partners |
| Staff flow (no decision) | a rental space exists with price 5,000,000 VND | Ops staff change the price to 6,000,000 VND | the new details are saved and shown to partners at their next read |

## 4\. Object states used

| Object | States in this diagram | Full state list (all diagrams) |
| :---- | :---- | :---- |
| Rental space | Available, Booked (read in d1; set to Booked in s6) | Same as this diagram |
| Rental request | PENDING, APPROVED, REJECTED (set in s4, s6, s8; a REJECTED request stays in history) | PENDING, APPROVED, REJECTED |

## 5\. Screens touched

Filled in Lesson 8 from the Screen List (`screen-list.md`).

| Actor action | Screen ID |
| :---- | :---- |
| Create or update rental-space listing (o1) | S-F06-01 (Admin Dashboard, rental spaces; owner Hiệp) |
| Choose a space and submit rental request (p1) | S-F05-02 (Rental Spaces tab, M-F05-03) |
| Read the rejection reason, edit and resubmit (d3, p2) | S-F05-02 (My Requests, Edit & Resubmit) |
| Review pending request, approve or reject it and enter the reason (o2, d2, o3) | S-F06-01 (Admin Dashboard, request approval; owner Hiệp) |
| See "space not available" and choose another space (s3, d4), and the approval or rejection notice (s7, s9) | S-F05-02 (banner, notification bell) |

## 6\. Assumptions and notes

| \# | Topic | Assumption applied in v1 |
| :---- | :---- | :---- |
| 1 | FR-05-08 only says the system notifies the Operations team. No FR says the partner is told the result (s7, s9). | Notifications drawn and traced to FR-05-08. |
| 2 | FR-05-08 has no failure path for a space that is no longer available (s3, d4). | Message and choice drawn; traced to FR-05-08 as the nearest FR. |
| 3 | Approve and reject by Ops staff have no EARS sentence; only "update status" in the BE row of FR-05-08. The rejection reason (o3) is also not in an FR. | o2, d2 and o3 traced to FR-05-08. |
| 4 | Lane "Staff & Admin" (Context Diagram) vs "Ops staff" (FR-05-07 and FR-05-08). | "Staff & Admin" is used. |
| 5 | The workbook gives no rule on whether, or how often, a rejected partner may resubmit (d3, p2). | One resubmit loop drawn through mB with no limit; the partner edits the rejected request and the old one stays in history (as on screen S-F05-02). |
| 6 | The workbook has no business-rule list for F-05 (for example who may rent which space). Sponsorship in the use case title has no FR. | None applied. Sponsorship is not drawn. |
| 7 | Two partners may request the same space at the same time; the space is booked only on approval (s6). | No hold period drawn; Ops decides which request to approve. |

## 7\. Verification log

| Check | Result | By | Date |
| :---- | :---- | :---- | :---- |
| Renders on mermaid.live | Syntax check passed (Mermaid 12.4.1 parser); visual check on mermaid.live pending |  | 2026-12-07 |
| Every decision has guards on all outgoing flows, no overlap, no gap | Pass: d1 (2), d2 (2), d3 (2), d4 (2) |  | 2026-12-07 |
| No action has two incoming flows (merge used instead) | Pass: mA and mB are merges; only End nodes can have several incoming flows |  | 2026-12-07 |
| Every fork has a matching join | Pass: no fork used |  | 2026-12-07 |
| Every system action cites an FR | Pass (FR-05-07 and FR-05-08 from W1) |  | 2026-12-07 |
| Every FR of this use case appears in the diagram | Pass (2 of 2) |  | 2026-12-07 |
| No loop without an exit | Pass: d4 \[give up\] and d3 \[give up\] |  | 2026-12-07 |
| Lane names match the Context Diagram and the use case actors; no Web App, API or database lanes | Pass with the assumption in section 6 \#4 |  | 2026-12-07 |
| Related sequence diagram uses the same names and FR IDs; its alt fragments appear here as decisions | Not applicable: no sequence diagram for UC-06 |  | 2026-12-07 |
| AI critic prompt run, findings resolved or logged as assumptions | Run by the same AI that drafted the diagram; findings are in section 6. Peer team to repeat independently |  | 2026-12-07 |

&nbsp;
