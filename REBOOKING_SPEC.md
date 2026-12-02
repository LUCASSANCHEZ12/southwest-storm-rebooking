# REBOOKING_SPEC.md

Spec for an assistant that helps Southwest Airlines agents rebook customers after the Denver snowstorm.

**Source key:** "Bulletin" = Storm_Travel_Waiver_Fare_Rules_Bulletin__Denver__November_2026_.pdf (by clause). "INT-ROSALIND-01" = Agent_Interview_Transcript_-_Rosalind_Mkhize__INT-ROSALIND-01_.md (with timestamp). "Call logs" = Denver_Storm_Rebooking_Call_Logs_CL-001_to_CL-060.csv (with column or row ID). "Decision (Lucas)" = a rule that comes from the project owner, not a source.

## 1. Purpose and scope

The assistant does the checks a bulletin clause can test against a field, and drafts the paperwork. The agent keeps every decision that involves a customer's choice, a promise, or judgment (Decision (Lucas)). It covers bookings cancelled by the storm that need a new flight inside the waiver window (Bulletin 1.1, 2.1).

## 2. Inputs

| Input | Fields | Status |
|---|---|---|
| cancelled_bookings_denver_storm.csv | waiver_eligible, fare_class, fare_paid_usd, earliest_acceptable_departure | Named in the Bulletin header. Not seen. |
| flight_seat_availability.csv | flight_status, departure_datetime, fare_class_open | Named in the Bulletin header. Not seen. |
| Call logs | Step minutes, party size, outcome | Seen. No fare class and no earliest_acceptable_departure. |

## 3. Flight filter rules

- Depart 18 to 23 Nov 2026 inclusive (Bulletin 2.1).
- Same origin and destination airport pair (2.2).
- flight_status is not cancelled. Scheduled and delayed are allowed (2.3).
- departure_datetime is at or after earliest_acceptable_departure (2.4).
- Non-covered bookings use the same filters 2.2 to 2.4 (4.3).

## 4. Fare rules

- **waiver_eligible = true:** the flag is the decision (1.3, 1.4). No fare difference in either direction (3.1). fare_paid_usd carries over (3.2). fare_class_open need not match (3.3). No change fees (3.4).
- **waiver_eligible = false:** Section 3 does not apply. Change is allowed in all four fare classes. A fare difference is collected if the open fare is higher. Anytime and Business Select unused value is refundable per standard rules (4.1).
- Loyalty tier changes nothing (4.2).

## 5. Documentation line

Record STORM WAIVER DEN NOV26 plus the original confirmation number on confirming a waiver rebooking. For a split party, record it on every rebooked flight (3.6). Never on non-covered bookings (4.4).

## 6. Seating flow: party does not fit on one flight

Example: a family of four on one booking, and the next flight has only three open seats. Order (Decision (Lucas)): keep the family together first, make the split safe second, the family decides last.

1. **Keep together.** After the Section 3 filters, show usable flights with four seats, earliest first. Mark delayed flights. A split is allowed only when inventory does not allow the party to travel together (Bulletin 3.5). The customer may refuse a long wait (INT-ROSALIND-01 [00:12:52]).
2. **Make any split safe.** If no flight works or the customer declines, offer three on the earliest usable flight and the fourth on the next usable flight with a seat. Every flight must meet Section 3 (Bulletin 3.5). Never propose a child traveling without an adult (Decision (Lucas)). Show both flights side by side (INT-ROSALIND-01 [00:16:36]).
3. **Family decides.** The agent presents the options. The family chooses. The agent confirms.
4. **Draft the paperwork.** Two bookings with no fare penalty, change fee or difference for eligible members (Bulletin 3.5). The Section 5 line on each. A draft note on each booking: party split, why, who approved, and the other booking number, filled in for the agent to check (INT-ROSALIND-01 [00:14:34]).
5. **Seat moves.** The assistant never moves other passengers or holds a seat. It says "ask the lead" (INT-ROSALIND-01 [00:13:43]).

## 7. Who does what

| Assistant suggests on its own | Source |
|---|---|
| Filter flights | Bulletin 2.1 to 2.4 |
| Apply the waiver flag without re-assessing | Bulletin 1.3, 1.4 |
| Quote no difference, no fee, any fare class when true | Bulletin 3.1 to 3.4, 4.2 |
| Draft the fare difference when false (draft only) | Bulletin 4.1 |
| Draft the documentation line | Bulletin 3.6, 4.4 |
| Propose split options, side by side | Bulletin 3.5; INT-ROSALIND-01 [00:16:36] |
| Draft cross-linked booking notes | INT-ROSALIND-01 [00:14:34] |
| Flag out-of-scope requests | Bulletin 2.5, 4.3 |

| Agent must confirm | Source |
|---|---|
| The customer agrees to any split | Decision (Lucas); INT-ROSALIND-01 [00:12:52] |
| Who travels with whom (no child alone) | Decision (Lucas) |
| Delayed or weather-risk flights | Bulletin 2.3 allows; INT-ROSALIND-01 [00:12:52] shows a judgment call |
| Fare money when the flag is false; no exceptions offered | Bulletin 4.1; INT-ROSALIND-01 [00:07:05] (leads decide) |
| Seat moves (lead and gate) | INT-ROSALIND-01 [00:13:43] |
| Onward-connection timing | INT-ROSALIND-01 [00:00:20]; Bulletin is silent |
| Promises such as hotel vouchers | INT-ROSALIND-01 [00:03:45] |
| Final confirm and notes | Decision (Lucas) |

## 8. Out of scope

Requests after 23 Nov, travel outside 2.1, and alternate airports go to Revenue Management for manual review (Bulletin 2.5, 4.3). The waiver runs through 23 Nov (1.5). Today is 1 Dec 2026, so new requests go there.

## 9. Why these steps first

Averages on 55 calls (CL-022, CL-041, CL-038, CL-029, CL-055 left out: blank cells, steps not adding to the total, or abandoned). Source: Call logs.

| Step | Avg min |
|---|---|
| Find open flights | 5.41 |
| Check waiver rules | 3.03 |
| Reseat party | 2.18 |
| Confirm and notify | 1.97 |
| Document booking | 1.80 |

Split-party calls average 7.58 min of reseat time against 1.36 for normal calls (Call logs, Reseat Party and Outcome columns). They are 6 of 55 calls and 38% of reseat minutes.

## 10. Where Rosalind's estimates differ from the logs

Her figures are memory estimates (INT-ROSALIND-01 header).

- Find flights: "six or seven minutes" ([00:02:06]) against 5.41 in the Call logs.
- Booking notes on a split: "three or four minutes" ([00:14:34]) against 1.85 for Document Booking on split calls.

## 11. Gaps

- Does "travel together" in Bulletin 3.5 mean the same flight, or the same seat block?
- How is a fare difference divided across two bookings when waiver_eligible = false? Bulletin 4.1 does not say.
- Onward-connection timing is not in the Bulletin (INT-ROSALIND-01 [00:00:20]).
- The interview is dated 17 Nov, but the Call logs include 15 calls dated 18 Nov.
- Unknown whether flight_seat_availability.csv shows seats together.

## Questions for Revenue Management and the floor lead

1. Does "travel together" in 3.5 require adjacent seats?
2. How should a split fare difference be divided on a non-covered booking?
3. Who may approve a split, and who records the approval?
4. Which rule applies to onward connections?
