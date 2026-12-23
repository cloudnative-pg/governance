# Bootstrapping the Steering Committee

This document sets out how CloudNativePG moves from a single group of
maintainers, all working for one company, to a [Steering
Committee](GOVERNANCE.md#steering-committee) that no organization can control.

It is used once. Until the first Committee is seated, it is part of
[GOVERNANCE.md](GOVERNANCE.md) and is amended the same way. After that only
the first terms and the anniversaries in the [Timeline](#timeline) still
apply, and a change to them is still an amendment to GOVERNANCE.md. Once they
have passed, it is kept as a record for the project and for others facing the
same transition.

## The problem

The target rules cannot start themselves:

- Elections are run by a Steering Committee, and there isn't one yet under the
  new rules.
- Org-balanced voting gives each organization one vote, and the five people
  deciding today belong to one organization.
- The project still needs the experience of its existing maintainers while new
  people settle in.

## The approach

The existing Maintainers make one selection, within the same organizational
cap that applies afterwards. Two of them take a first term of one year, for
continuity. Every other seat goes to someone from another organization from
the first day.

## Selecting the first Committee

The current Steering Committee, the five existing Maintainers listed in
[MAINTAINERS.md](MAINTAINERS.md)'s Steering Committee table when this document
takes effect, selects six members in a public issue in this repository. There
is one vote per seat, by simple majority, per person.

| Seats | Held by | First term |
| :---- | :---- | :---- |
| Core, Extensibility | One existing Maintainer each, from that subproject's committee | 1 year |
| Supply Chain; Community, Docs & Ecosystem | One member of each subproject's committee | 2 years |
| Two Community Representatives | Anyone who accepts; no endorsements are needed | 2 years |

Everyone selected needs a Linux Foundation ID showing their current employer
(see [Determining Organizational
Affiliation](GOVERNANCE.md#determining-organizational-affiliation)).

The [organizational cap](GOVERNANCE.md#organizational-cap-enforcement) of 2
seats applies to the selection as a whole. The two continuity seats use the
existing Maintainers' whole allowance, so the other four seats go to people
from other organizations.

## Timeline

| When | What happens |
| :---- | :---- |
| This document is merged | The 90 days start |
| Every seat is decided and the selection issue closes | The Committee is seated; this date sets the anniversaries for all terms |
| Within 90 days of the merge | The Committee is seated and has held its first meeting, with published minutes |
| First anniversary | The Core and Extensibility seats are filled by their committees, which may select the same people again. A third Community Representative seat is filled by the first annual election |
| Second anniversary | The other four seats are filled by the normal process |

Three and four seats therefore come up in alternate years. Steering may change
the number of Community Representative seats before nominations open for any
annual election, including the first.

If the 90 days are missed, the current Steering Committee stays in office and
publicly posts the reason and a new date.

## Decisions until the Committee is seated

The current Steering Committee decides everything per person, at the
thresholds in [GOVERNANCE.md's Voting section](GOVERNANCE.md#voting). This
includes ratifying the change that introduces org-balanced voting. The
org-balanced rules apply to every vote opened after the Committee is seated.
