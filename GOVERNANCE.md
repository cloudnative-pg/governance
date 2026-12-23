# CloudNativePG Governance

<!-- Section structure and naming mirror the CNCF project-template's
     GOVERNANCE-subprojects.md, adapted for CNPG's four-subproject
     federation (see the subproject-specific sections and Amendments below). -->

This document defines governance policies for the CloudNativePG project.

## At a Glance

CloudNativePG is run by the people who contribute to it. These rules are
designed so that no single company can control it, however many contributors
it employs.

- **Subproject maintainer committees** make the technical decisions, each for
  its own group of repositories.
- **The Steering Committee** looks after the project as a whole. No
  organization may hold more than 2 of its seats.
- **Everyday decisions need no vote.** A proposal goes ahead if nobody with a
  say in it objects.

| I want to... | Where to look |
| :---- | :---- |
| Contribute, or take on more responsibility | [CONTRIBUTING.md](CONTRIBUTING.md), [CONTRIBUTOR_LADDER.md](CONTRIBUTOR_LADDER.md) |
| Know who is in charge today | [MAINTAINERS.md](MAINTAINERS.md) |
| Find out which subproject a repository belongs to | [subprojects/](subprojects/README.md) |
| Report a security issue | [Security Response](#security-response) |
| Report a Code of Conduct violation | [Code of Conduct](#code-of-conduct) |
| Propose a new repository | [Proposing a New Component](#proposing-a-new-component) |
| Stand or vote in a Steering election | [Community Representative Election Process](#community-representative-election-process) |
| Know who decides what, and how | [Voting](#voting) |
| Change these rules | [Amendments](#amendments) |

Two words have a precise meaning here. A **component** is one repository. An
**organization** is the employer a person works for, unless the text says
"GitHub organization" or "CNPG Organization Member".

## Our Mission

*"Run PostgreSQL, the Kubernetes way."*

PostgreSQL is one of the most loved databases in the world, especially in
traditional VM and bare metal installations.

CloudNativePG was originally conceived by PostgreSQL experts and
Kubernetes administrators within [2ndQuadrant](https://www.2ndquadrant.com/) -
later acquired by [EDB](https://www.enterprisedb.com/) - with the goal to
increase the adoption of Postgres within Kubernetes environments.

## Values

Developing a PostgreSQL operator for Kubernetes requires the highest level of
technical quality for both PostgreSQL and Kubernetes.
The goal of CloudNativePG is to innovate in the data in Kubernetes space,
making it easier for organizations to build microservice applications that rely
on a PostgreSQL database directly inside Kubernetes.

We believe that an open source community is the most effective way to address
the complexity of the domain through teamwork, trust, merit, openness,
constructive dissent, diversity, commitment, and accountability.

CloudNativePG and its leadership embrace the following values:

- Technical excellence: Our mindset is to provide the best experience of
  PostgreSQL in Kubernetes, and this requires the highest skills in both
  technologies.

- Built-in Quality and Security: Automated testing is a way to improve
  the quality directly in the product, avoiding manual inspection (citing
  Dr. Deming). Similarly, security must be part of the development process.

- Openness: Communication and decision-making happen in the open and are
  discoverable for future reference. As much as possible, all discussions
  and work take place in public forums and open repositories. Dissent, if
  constructive and expressed with respect and manners, is encouraged as it
  is seen as an innovation enabler.

- Fairness: All stakeholders have the opportunity to provide feedback and submit
  contributions, which will be considered on their merits.

- Community over Product or Company: Sustaining and growing our community takes
  priority over shipping code or sponsors' organizational goals. Each
  contributor participates in the project as an individual, and no single
  organization controls project direction regardless of how many contributors
  it employs.

- Inclusivity: We innovate through different perspectives and skill sets, which
  can only be accomplished in a welcoming and respectful environment.

- Participation: Responsibilities within the project are earned through
  participation, and there is a clear path up the contributor ladder into
  leadership positions, regardless of organizational affiliation.

## Project Structure

CloudNativePG separates **governance authority** from **technical authority**:

- The **Steering Committee** owns project-wide governance: vision, the CNCF
  interface, adding/removing subprojects, subproject maintainer committee
  oversight, security response coordination, and changes to this document. It
  has one seat per subproject plus 1 to 3 Community Representative seats (5 to
  7 with four subprojects), capped at **2 per organization**, the mechanism
  that keeps governance authority from concentrating in one company (see
  [Organizational Cap Enforcement](#organizational-cap-enforcement)). Its
  foundational decisions are org-balanced; its day-to-day business, including
  acting as backstop for a subproject maintainer committee, is decided like
  any committee's, per person. See [Voting](#voting) for the full split.
- **Subproject Maintainer Committees** own technical authority within their
  subproject: code review, merge, release, and day-to-day decisions by lazy
  consensus. Technical decisions stay per-person, regardless of
  organization.

This split exists so that organizational diversity in governance does not come
at the expense of the deep technical expertise that got CloudNativePG here.
See [Voting](#voting) for exactly which decisions use which mechanism.

```mermaid
flowchart TD
    subgraph GOV["Governance authority (org-balanced)"]
        SC["Steering Committee<br/>one seat per subproject plus 1-3<br/>Community Representatives,<br/>max 2 per organization"]
        CR["Community Representative seats<br/>up to 3, elected by all<br/>CNPG Organization Members"]
    end

    subgraph TECH["Technical authority (per person)"]
        CPC["Core<br/>Maintainer Committee"]
        SUC["Supply Chain<br/>Maintainer Committee"]
        CDC["Community, Docs and Ecosystem<br/>Maintainer Committee"]
        EXC["Extensibility<br/>Maintainer Committee"]

        CPR[("Repositories<br/>e.g. cloudnative-pg, api,<br/>machinery")]
        SUR[("Repositories<br/>e.g. charts, container images")]
        CDR[("Repositories<br/>e.g. docs, website")]
        EXR[("Repositories<br/>e.g. cnpg-i, plugin-barman-cloud")]

        CPC --> CPR
        SUC --> SUR
        CDC --> CDR
        EXC --> EXR
    end

    GREPO[("governance, .project, .github,<br/>cnpg-infra, cnpg-template<br/>administered directly by Steering,<br/>not part of any subproject")]
    SC --> GREPO

    CPC ==>|selects representative| SC
    SUC ==>|selects representative| SC
    CDC ==>|selects representative| SC
    EXC ==>|selects representative| SC
    CR -.-> SC

    SC -.->|"backstop: removes a stuck<br/>committee member,<br/>simple majority, per person"| CPC
    SC -.-> SUC
    SC -.-> CDC
    SC -.-> EXC

    CPC -.->|"backstop: stalled repo or<br/>too few Component Owners"| CPR
    SUC -.-> SUR
    CDC -.-> CDR
    EXC -.-> EXR

    classDef gov fill:#fff4e0,stroke:#c9822a,stroke-width:2px,color:#1a1a1a;
    classDef committee fill:#eef4ff,stroke:#3b6fd6,stroke-width:1px,color:#1a1a1a;
    classDef repo fill:#eef9ee,stroke:#3a8a4d,stroke-width:1px,color:#1a1a1a;

    class SC,CR gov;
    class CPC,SUC,CDC,EXC committee;
    class CPR,SUR,CDR,EXR,GREPO repo;
```

## Individual Subproject Governance

CloudNativePG is organized into four subprojects, aligned directly with the
repository groupings maintained in the [subprojects/](subprojects/README.md)
folder, one file per subproject.

| Subproject | Groupings (see `subprojects/`) |
| :---- | :---- |
| [**Core**](subprojects/core.md) | (no groupings; one flat listing) |
| [**Supply Chain**](subprojects/supply-chain.md) | Distribution, Container Images, Libraries & Automation, Testing & Automation |
| [**Community, Docs & Ecosystem**](subprojects/community-ecosystem.md) | (no groupings; one flat listing) |
| [**Extensibility**](subprojects/extensibility.md) | Interface & Plugins (CNPG-I), External Dependencies, PostgreSQL Extensions & Tooling |

A subproject is made up of one or more **components**, each a GitHub
repository, no more and no less. Each subproject's
maintainer committee has technical authority over every component listed in
its file under [subprojects/](subprojects/README.md).

Component Owner authority and GitHub write access are granted at the
component (repository) level, not automatically across the subproject:
owning one component does not by itself grant access to, or a vote over,
the subproject's other components. Subproject Maintainer Committee
membership, which does carry subproject-wide access and a subproject-wide
vote, is a separate, higher tier built out of established Component
Owners; see [CONTRIBUTOR_LADDER.md](CONTRIBUTOR_LADDER.md) for the full
progression.

> **Example:** Ana, Ben, and Cleo are Component Owners of `docs`. Ana and Cleo
> are also on the Community, Docs & Ecosystem Maintainer Committee, which
> gives them (not Ben) authority across every component in that subproject and
> a say in selecting its Steering representative. See [CONTRIBUTOR_LADDER.md's
> worked example](CONTRIBUTOR_LADDER.md#worked-example) for the full
> walk-through.

Five repositories sit outside any subproject, administered directly by the
Steering Committee:

- `governance`: this document set
- `.project`: CNCF project metadata for landscape/tooling automation
- `.github`: org-wide default Code of Conduct, Contributing guide, and
  other community health files other repositories fall back to
- `cnpg-infra`: tooling that manages GitHub settings, teams, and
  `CODEOWNERS`
- `cnpg-template`: the template every new org repository, including these
  five, is created from

Current subproject maintainer committee membership is kept in
[MAINTAINERS.md](MAINTAINERS.md), not here; committee membership changes
follow the self-selection process in
[Changes in subproject maintainer committee membership](#changes-in-subproject-maintainer-committee-membership)
and don't require a governance vote on this document.

Reorganizing which grouping belongs to which subproject, adding a new
grouping, or moving a component to a different grouping is a routine
editorial change to the relevant `subprojects/*.md` file and does not
require a governance vote. Creating or retiring a subproject itself, i.e.
changing this table, is a Steering Committee decision (see [Voting](#voting)).

### Proposing a New Component

Anyone, inside or outside the project, may propose that a new repository
join CloudNativePG as a component. The proposal is opened as a GitHub issue
against the [governance repository](https://github.com/cloudnative-pg/governance),
using the
[New Component Proposal issue template](.github/ISSUE_TEMPLATE/new_component_proposal.yml),
which collects:

- The proposed repository's name and purpose
- Which existing subproject it belongs to, or, if none fit, a case for why
  a new subproject is needed instead (see
  [Adding New Subprojects](#adding-new-subprojects))
- Confirmation that whoever holds rights to the repository's code is in a
  position to license it under the Apache License 2.0, with a Developer
  Certificate of Origin sign-off on every contribution, and to transfer
  any project trademark and logo assets to the Linux Foundation (CNCF
  Charter §11). CloudNativePG asks for no copyright assignment and
  operates no CLA. Either the rights are already in that position, or the
  proposal describes a concrete plan to get there
- Active development and a real user base, for a repository that already
  has one
- Code and design quality in line with the rest of the project
- The initial Component Owner(s) proposed for it (GitHub handles)
- A description of the proposer's, or proposed owners', long-term
  commitment to maintaining it

Where the repository already has its own contributor base (e.g. an
existing external project), they hold an internal consensus vote to join
CloudNativePG before this proposal is opened.

An external contribution, whether or not it already has a codebase, is
presented at the first available community meeting and added to its
agenda for open discussion (see [Meetings](#meetings)) before the vote
below. A subproject's own maintainer committee proposing a wholly new,
empty repository for its own tooling has no external contributor or
codebase to discuss, so it skips straight to that vote. The target
subproject's maintainer committee then reviews and decides by the
same simple-majority, per-person vote it uses for its own membership (see
[Changes in subproject maintainer committee membership](#changes-in-subproject-maintainer-committee-membership));
a proposal is only accepted once the committee has confirmed the
licensing and IP transfer above. Accepting a proposal is a routine edit
to that subproject's `subprojects/*.md` file, no separate Steering vote
needed. A
proposal that fits no existing subproject is escalated to Steering
instead, as a request to [add a new subproject](#adding-new-subprojects).

Once accepted, onboarding the repository itself is automated end-to-end
by [`cnpg-infra`](https://github.com/cloudnative-pg/cnpg-infra) (see
[Infrastructure Administration](#infrastructure-administration)); this
executes a decision already made above and has no bearing on who makes
it.

A component that isn't yet ready for full status, but is otherwise a good
fit, may instead be accepted as an **Experimental Component**. It joins on
the same terms as any other component and is marked "Experimental" in its
repository and on the website, so adopters can see what they are taking
on. The subproject's committee reviews its Experimental components at
least twice a year and decides, by the same vote it used to accept them,
whether each has matured to full status, should stay Experimental, or
should be archived. A component stays Experimental until that vote says
otherwise.

A component that goes inactive, or stops meeting the project's basic
health expectations (security response, Code of Conduct compliance,
maintained CI), may be archived by the same committee vote, removing it
from the subproject's file, the addition process in reverse. This needs a
Steering vote only if archiving it would leave the subproject with no
components at all, which becomes a
[subproject removal](#removing-subprojects) instead.

<!-- Intake/archival path adapted from Crossplane's Community Extension
     Project lifecycle, scoped to CNPG's single-org repository model. -->

### Subproject Maintainer Committees

A member of a subproject's maintainer committee is what CloudNativePG
simply called a "Maintainer" before this restructuring, back when there was
only one project-wide group by that name. The role hasn't changed, only its
scope has: a committee member is now a CloudNativePG *Subproject*
Maintainer, named for the subproject they serve, matching the section
names already used in [MAINTAINERS.md](MAINTAINERS.md):

- **CloudNativePG Core Maintainer**
- **CloudNativePG Supply Chain Maintainer**
- **CloudNativePG Community, Docs & Ecosystem Maintainer**
- **CloudNativePG Extensibility Maintainer**

Any unqualified "Maintainer" elsewhere in this document means a member of
one of these four committees, regardless of which.

Each subproject has its own maintainer committee, responsible for:

- Technical direction within the subproject
- Code review, merge, and release
- Regular releases and issue triage
- Holding regular subproject-wide discussions on issues and planning
- Making final decisions on subproject changes that involve controversial
  trade-offs
- Responding to security reports within the subproject's scope, escalating to
  the [Security Response Team](#security-response-team) as needed
- Supporting the Code of Conduct within the subproject and referring
  violations to the addresses in [Code of Conduct](#code-of-conduct),
  rather than handling them within the committee
- Selecting the subproject's representative to the Steering Committee
- Regularly attending the project's recurring community meetings
- Periodically attending Steering Committee meetings to provide input, when
  invited or when subproject business is on the agenda

#### Organizational Diversity

A subproject can end up dominated by a single organization even when
CloudNativePG as a whole is not, so each subproject should aspire to
organizational diversity in its own maintainer committee. The Steering
Committee reviews per-subproject diversity at least annually, alongside
the [MAINTAINERS.md](MAINTAINERS.md) Organization column, and gently
encourages a concentrated subproject's committee to grow outside
participation.

#### Changes in subproject maintainer committee membership

Each subproject always has a maintainer committee, of at least three
members. If a committee falls below three, the Steering Committee acts as
caretaker for that subproject, holding its technical authority, until the
committee is back to three; a committee that cannot return to three within
a reasonable period is grounds for reviewing whether the subproject should
be merged or retired. In caretaker mode the committee is, by definition,
too small to self-select: Steering decides additions to it by simple
majority, per person, until it is back to three (see [Voting](#voting)).

Subproject maintainer committees are self-selecting, with Steering
oversight. Eligibility is scoped to established Component Owners of that
subproject's repositories; being named on a path in `CODEOWNERS` doesn't
count. This gives contributors to charts,
plugins, container images, or documentation the same path to governance
influence as contributors to the core operator. A nominee is proposed via
the [Committee Add issue template](.github/ISSUE_TEMPLATE/committee_member_add.yml)
and added by simple majority of the existing committee, per person,
uncapped by organization, deliberately a lighter bar than removal (see
below). Steering's oversight is passive here; it doesn't hold a second
vote on every addition.

A committee removes an unresponsive, CoC-violating, or out-of-remit member
via the [Committee Remove issue template](.github/ISSUE_TEMPLATE/committee_member_remove.yml),
by ⅔ majority of the committee, per person, with the member under review
expected to abstain rather than vote on their own removal. This assumes
the committee can reach that majority without the member's own vote,
which a small or deadlocked committee might not manage.
Steering is the backstop for that case only: it doesn't act on its own
initiative, only when another committee member requests it *and* the
committee's own ⅔ vote has already failed or is demonstrably impossible to
convene. That request is made on the same Committee Remove issue,
escalating it to Steering, which then removes the member by simple
majority of its own members, per person.

Inactivity has a lighter route, since a member who has gone silent isn't
contesting anything. Once a member has been
[inactive](CONTRIBUTOR_LADDER.md#inactivity) for the period defined there,
any committee or Steering member may open a Committee Remove issue for them
and notify them there and through any other channel the project has for
them. If the
member doesn't respond on that issue within 30 days, the committee may
remove them by simple majority, per person, instead of ⅔. A response from
the member, in their capacity as a maintainer, ends the process. The
member under review abstains and the Steering backstop applies exactly as
above, at simple majority here too.

<!-- Committee/Steering split mirrors the CNCF project-template's
     GOVERNANCE-subprojects.md individual-subproject-governance mechanism. -->

### GitHub Teams and Communication Channels

Team membership on GitHub is only visible to other members of the GitHub
organization, never to the public, regardless of a team's "Visible" or
"Secret" setting; the same is true of private Slack channels. That makes
neither one suitable as the document of record for who holds authority:
[MAINTAINERS.md](MAINTAINERS.md) is, and stays, the public source of
truth for that. GitHub Teams and Slack channels exist only
to *enforce* and support what it already says, never as an
alternative way to find out who's on a committee. The actual team slugs,
grants, and channel names, and how they roll out as each subproject
committee is formalized, are operational detail kept in
[subprojects/README.md](subprojects/README.md).

## Steering Committee

The Steering Committee holds project-wide governance authority. **No single
organization may hold more than 2 of its seats**, regardless of how many of
its employees serve across subproject maintainer committees (see
[Organizational Cap Enforcement](#organizational-cap-enforcement)). The
Committee does not replace the technical authority of subproject maintainer
committees; it exists to ensure that authority over vision, CNCF relations,
and cross-project decisions is not concentrated in a single organization.

**Composition:** 5 to 7 seats with today's four subprojects.

- **Subproject seats:** one per subproject, held by a member of that
  subproject's maintainer committee and selected by that committee.
- **Community Representative seats:** one to three, elected by all [CNPG
  Organization Members](CONTRIBUTOR_LADDER.md#cnpg-organization-member).
  Steering may change the number before nominations open for any annual
  election. A decrease takes effect only as terms end, and a seat that is
  dropped ends with its term.

Adding a subproject adds its seat; removing one ends its seat. Neither changes
the number of Community Representative seats.

**Terms:** every seat has a 2-year term, staggered so that some come up each
year. Terms start and end on anniversaries of the date the Committee was first
seated. Where a new subproject's seat is first filled between anniversaries,
its first term ends on the first anniversary at least one year later. A member
whose term has ended continues until their successor takes office, unless the
seat itself has ended. There is no limit on consecutive terms. A person holds
at most one seat.

**Vacancies:** a vacant seat does not stop the Committee from acting.
Per-person votes are measured against the members in office, and org-balanced
votes as described in [Organization-level
decisions](#organization-level-decisions).

**The first Committee** is formed under [BOOTSTRAP.md](BOOTSTRAP.md), which
also sets its first terms, its number of Community Representatives, and the
voting rules that apply until it is seated.

Members are expected to represent CloudNativePG as a whole rather than
their own subproject or employer, and to deal with other participants
professionally and in keeping with the Code of Conduct.

### Steering Committee Duties

**The Steering Committee owns:**

- **Foundational** (org-balanced, see [Organization-level
  decisions](#organization-level-decisions)):
  - Curating and proposing changes to this document, ratified by the Steering
    Committee itself
  - Ownership of [CONTRIBUTOR_LADDER.md](CONTRIBUTOR_LADDER.md): the ladder's
    structure, promotion criteria, and any numeric thresholds are a Steering
    Committee decision. Advancement itself is not: every promotion is decided
    per repository or per committee, by the bodies the ladder names
  - Reviewing and deciding on new subprojects to add; removing subprojects
    that have become inactive
  - Setting the number of Community Representative seats, and removing a
    Community Representative
- **Standard duties** (day-to-day, per person, see [Voting](#voting)):
  - Project vision and strategic direction
  - The CNCF interface: due diligence responses, public comment, foundation
    communications, and organizing participation in CNCF/LFX programs (for
    example mentorship initiatives) and CNCF events
  - Arbitrating inter-subproject disagreements (for example, a conflict
    between Extensibility and Core over CNPG-I plugin framework
    direction)
  - Code of Conduct reports: reviewing them and ratifying enforcement
    decisions today, and constituting the standing committee that will
    take that over (see [Code of Conduct](#code-of-conduct))
  - Security response coordination (who triages, who patches, the escalation
    path across subprojects) and acting on other escalated code-quality
    issues a subproject can't resolve on its own
  - Resolving other issues that an individual subproject is unable to
    resolve internally
  - Administering project infrastructure, intellectual property, and shared
    resources, including oversight of who holds GitHub organization
    administration and access to sensitive credentials (secrets, CI/CD
    provider accounts). Steering owns this responsibility structurally, so
    it survives individual turnover, but may delegate day-to-day execution
    to a named Infrastructure Team, the same pattern used for security
    response above
  - Determining overall direction for brand, advocacy, and marketing
  - Issuing official statements on behalf of CloudNativePG and its
    subprojects
  - Passive oversight of subproject maintainer committee composition, and
    removal of a committee member when that committee cannot act on its own
    (see [Changes in subproject maintainer committee membership](#changes-in-subproject-maintainer-committee-membership))

**The Steering Committee does not own**, deferring instead to subproject
maintainer committees for:

- Code review and merge decisions
- The release process
- Day-to-day technical decisions within a component or repository, handled
  by lazy consensus among that component's owners (see
  [Voting](#voting) for what "lazy consensus" means); subproject-wide
  decisions spanning multiple components follow the same principle at the
  subproject committee level

### Steering Committee Elections

#### Changes in Steering Committee composition

**Selecting a subproject representative.** Each subproject maintainer
committee selects its representative from among its own members, by simple
majority, per person, in a public issue in this repository. It does so before
nominations open for the annual election that precedes the end of the term, so
that the election knows how many seats each organization already holds, or at
least 60 days before the end of the term if no election is held that year. A
committee in caretaker mode still makes this selection itself, with whatever
members it has; Steering never makes it on a committee's behalf.

**Replacing a representative.** A committee may replace its representative at
any time by the same vote. A representative who leaves the committee leaves
the seat. In both cases the replacement serves the rest of the term.

**Stepping down.** A member may step down at any time by saying so in a public
issue in this repository, with the date it takes effect. The seat is vacant
from that date, and whoever fills it serves the rest of the term.

**Removing a Community Representative.** Steering may remove a Community
Representative by ⅔ majority, one vote per organization, for failing to carry
out the role. If they have been [inactive](CONTRIBUTOR_LADDER.md#inactivity)
and do not respond within 30 days of a public notice, a simple majority, one
vote per organization, is enough. The member under review abstains. A Code of
Conduct report about them goes to the CNCF Code of Conduct Committee, whose
decision the project applies (see [Code of Conduct](#code-of-conduct)). The
vacancy is filled as described in [Community Representative Election
Process](#community-representative-election-process).

#### Community Representative Election Process

An election is held each year in which at least one Community Representative
seat is due to be filled.

- **Election Officers:** before nominations open, Steering appoints two or
  three CNPG Organization Members from more than one organization to run the
  election. An Officer cannot be a candidate. Officers maintain the voter
  list, publish announcements, and conduct the vote. They serve until the next
  Officers are appointed, and also run any special election in that time.
- **Electorate:** everyone who is a CNPG Organization Member, with an LFID as
  described in [Determining Organizational
  Affiliation](#determining-organizational-affiliation), on the day
  nominations open.
- **Nomination:** at least 60 days before the anniversary, Steering opens a
  public GitHub Discussion in the [governance
  repository](https://github.com/cloudnative-pg/governance) stating how many
  seats are open. Any CNPG Organization Member may nominate up to two
  candidates there, including themselves. Nominations close 30 days before the
  anniversary.
- **Candidates:** a candidate does not need to be a CNPG Organization Member.
  Before nominations close, they must accept the nomination, have an LFID as
  above, and be endorsed in the Discussion by CNPG Organization Members, other
  than the candidate, from two different organizations. A nominator may also
  endorse, and an unaffiliated endorser counts as one organization. There are
  no other requirements.
- **Ballots:** each organization casts one ranked ballot. Its members in the
  electorate agree among themselves how to produce it and send it to the
  Election Officers; unanimity is not required. An organization that sends
  none, or sends conflicting ballots and does not settle on one before voting
  closes, casts none. Unaffiliated individuals each cast their own.
- **Voting:** open for 14 days, closing at least 14 days before the
  anniversary. Ballots are counted by the Condorcet method with Schulze
  completion, on an open ranked-choice tool such as
  [CIVS](https://civs1.civs.us/). The highest-ranked candidates fill the open
  seats, subject to the [organizational cap](#organizational-cap-enforcement),
  and take office on the anniversary. If the seats end at different times, the
  higher-ranked candidates take the longer terms. A tie is broken by a public
  draw run by the Election Officers.
- **Unfilled seats:** if there are fewer eligible candidates than open seats,
  a special election is held for the rest. Outgoing holders continue in those
  seats meanwhile; if there are more of them than unfilled seats, a public
  draw decides who does.
- **Vacancies:** a seat vacated mid-term goes to the next-highest-ranked
  candidate of the election that filled it, if they accept and the cap
  permits. Otherwise, or if the seat was not filled by an election, a special
  election is held. Either way the new holder serves the rest of the term.
- **Special elections:** follow the rules above, except that nominations open
  within 30 days of the need arising and stay open for 14 days, voting opens
  when they close, and the winner takes office when the result is posted. If
  nominations for an annual election open within 90 days, the seat is added to
  that election instead.

<!-- Nomination/election/vacancy mechanics adapted from Crossplane's
     GOVERNANCE.md, a graduated CNCF project with a similar Steering model. -->

#### Organizational Cap Enforcement

No single organization may hold more than 2 Steering seats, counting
subproject and Community Representative seats together. The cap applies from
the first appointment: the purpose of this structure is to end a single
organization's implicit majority.

- **At a subproject selection:** a committee cannot select someone who would
  breach the cap, counting the seats that will be held when the new term
  starts. If two committees' selections compete for an organization's last
  available seat, the one decided first stands.
- **At an election:** a candidate who would breach the cap is skipped in favor
  of the next-highest-ranked candidate who would not.
- **When a committee makes no permissible selection:** if every member of a
  committee would breach the cap or already holds another seat, or if the
  committee has not selected anyone within 60 days of the seat falling due
  (its term ending, its holder leaving, or a new subproject's committee
  reaching three members), the seat is filled by an election under the rules
  above, open to any eligible candidate. It does not count toward the one to
  three Community Representative seats. The elected holder serves until the
  first anniversary at least one year after taking office; the seat then
  returns to the committee. Until then the committee cannot replace them, and
  they are removed and succeeded like a Community Representative.
- **On an affiliation change** (an acquisition, a merger, or a member changing
  employer): if an organization now holds more than 2 seats, enough of its
  members resign to restore the cap within 30 days of the change. If they have
  not agreed who by then, the unaffected Steering members decide by simple
  majority, per person. The vacated seats are filled in the usual way for
  their type.

#### Determining Organizational Affiliation

The cap and org-balanced voting both depend on knowing which organization a
person belongs to. The reference is the current employer on that person's
Linux Foundation ID (LFID) profile, with their GitHub account linked to it.
Every Steering Committee member, Maintainer, and Component Owner must hold an
LFID and keep it current.

The public record is copied from the LFID profile:
[MAINTAINERS.md](MAINTAINERS.md)'s Organization column for committee members,
and [`cnpg-infra`](https://github.com/cloudnative-pg/cnpg-infra)'s
`people.yaml` for Component Owners. If a record and the profile disagree, the
profile is right and the record is corrected. A wrong or missing employer can
hide a breach of the cap, so nobody takes a Steering or Maintainer seat, or
takes part in an org-balanced vote, until theirs is recorded.

- **Related companies:** a company, its subsidiaries, and any entities under
  common control are one organization. A dispute over whether two entities are
  one organization is decided by the unaffected Steering members, by simple
  majority, per person.
- **Contractors and consultants** count with the organization that pays for
  most of their project time.
- **Unaffiliated individuals** are those whose profile lists no employer
  because they have none, or lists "Independent". Each counts separately and
  they never combine into one organization. Employees of the CNCF or the Linux
  Foundation are treated the same way.
- **A change of employer** is recorded within 30 days (see
  [CONTRIBUTOR_LADDER.md's Keeping affiliation
  current](CONTRIBUTOR_LADDER.md#keeping-affiliation-current)). It applies to
  votes opened after it is recorded, never to one already open.

## Code of Conduct

CloudNativePG has adopted the [CNCF Code of Conduct](CODE_OF_CONDUCT.md)
unchanged. A report can be made in either of two places, and a reporter
never has to choose correctly for it to be handled:

- [conduct@cloudnative-pg.io](mailto:conduct@cloudnative-pg.io), which
  reaches the project.
- [conduct@cncf.io](mailto:conduct@cncf.io), the CNCF Code of Conduct
  Committee, which is independent of this project and can act on any
  report regardless of who it concerns.

**Who handles a report today.** The Steering Committee reviews reports
sent to the project address, confidentially and in closed session, acting
in that capacity rather than as the project's governing body. Where it
finds a violation it decides a response scaled to its severity, from a
private conversation up to expulsion from the project; a demotion or
expulsion is ratified by the Steering Committee in closed session before
it takes effect.

**Where that is not appropriate.** If a report concerns a member of the
Steering Committee, or the reporter would rather it not be read by anyone in
CloudNativePG's leadership, it goes to the CNCF Code of Conduct Committee
instead, whose decision the project applies. The project treats every such
report as transferred to that committee, so it is not returned to Steering for
lack of jurisdiction. Steering does not review a report about one of its own
members, and does not need to be told that a report has been made to the CNCF.

**CNCF obligations.** In handling reports, the Steering Committee follows the
[CNCF Jurisdiction
Policy](https://github.com/cncf/foundation/blob/main/code-of-conduct/coc-committee-jurisdiction-policy.md),
which sets out when a report must be transferred to the CNCF Code of Conduct
Committee, and requires that committee to be notified of every report and its
outcome. Linux Foundation legal counsel is consulted before anyone is
suspended or banned for more than two months, or publicly named as accused of
a violation, including in a removal issue, and whenever one of the legal risk
factors listed in the policy is present.

**Where this is heading.** Handling reports inside Steering is workable while
the project's leadership is small, but it is not the arrangement this project
wants: the reviewer and the governing body should not be the same people. The
target is a standing **Code of Conduct Committee** of 3 to 5 people, selected
by Steering for diverse representation (employer, gender, race, background,
and region) rather than project seniority, not limited to existing
CloudNativePG contributors, with at least one member rotated out each year to
avoid reviewer fatigue. Steering constitutes it and records the roster in
[MAINTAINERS.md](MAINTAINERS.md); until that happens, this section describes
what actually occurs.

## Adding New Subprojects

A Steering Committee member proposes a wholly new subproject (as opposed to a
new component joining an existing one, see [Proposing a New
Component](#proposing-a-new-component)), when a candidate doesn't fit any of
the existing subprojects, typically Steering reorganizing existing components
into a new grouping. Anyone may prompt that proposal without being on Steering
themselves, either by asking for it directly or by opening a component
proposal that turns out to fit no existing subproject (see [Proposing a New
Component](#proposing-a-new-component)); only a Steering member can put it
forward. The candidate should show:

- A mission consistent with CloudNativePG's own;
- Appropriate licensing and a compatible governance model, or willingness
  to adopt one;
- Active development and a real user base;
- Code and design quality in line with the rest of the project.

Before applying, the candidate's own contributors hold an internal consensus
vote to join CloudNativePG. Steering then decides by ⅔ majority, one vote per
organization (see [Organization-level
decisions](#organization-level-decisions)), the same bar as amending this
document, since each subproject holds its own Steering seat (see [Steering
Committee](#steering-committee)). If accepted, Steering assigns one of its
members to help the new subproject integrate (GitHub Teams, `CODEOWNERS`, its
`subprojects/*.md` entry); as part of that integration, whoever holds rights
to the candidate's code confirms the same licensing and trademark terms as for
a new component (see [Proposing a New Component](#proposing-a-new-component)).
The new subproject's first committee is formed under the caretaker rule in
[Changes in subproject maintainer committee
membership](#changes-in-subproject-maintainer-committee-membership), and its
Steering seat is due from the day that committee reaches three members.

## Removing Subprojects

Any Steering Committee member may propose retiring a subproject that has gone
inactive, become unmaintainable, or asked to leave, decided by the same vote
as adding one. Its Steering seat and its maintainer committee end when the
removal takes effect. Its components are reassigned to another subproject by
that subproject's committee, or archived per [Proposing a New
Component](#proposing-a-new-component) if none fits; CloudNativePG has no
separate namespace to move an entire subproject into.

## Amendments

This document is amended by a ⅔ majority of the Steering Committee, one vote
per organization (see [Organization-level
decisions](#organization-level-decisions) for the full decision-type table,
including [CONTRIBUTOR_LADDER.md](CONTRIBUTOR_LADDER.md) and subproject
changes). An amendment is proposed as a pull request against this repository,
and the vote is held on that pull request, so the diff under discussion is the
proposal itself. The vote stays open for at least one week even if it would
already pass, so an amendment is genuinely circulated for comment before it's
adopted.

Every change to this document is an amendment, including one that looks
purely editorial: the vote opens on any pull request that touches it,
with no exception for a typo. That is deliberate, and it is the reason
the repository listings live in
[subprojects/](subprojects/README.md) instead, where reorganising a
component grouping is routine editorial work needing no vote (see
[Individual Subproject Governance](#individual-subproject-governance)).

## Contributors, Reviewers and Component Owners

The project recognizes different levels of responsibility, forming a
contributor ladder that rewards participation and commitment. The ladder
itself (role definitions, requirements, and promotion/removal process) is
documented in [CONTRIBUTOR_LADDER.md](CONTRIBUTOR_LADDER.md), owned by the
Steering Committee (see [Voting](#voting)); this section only summarizes the
three rungs below Subproject Maintainer: a Contributor adds value without a
defined area of ownership, a Reviewer is trusted with review within one
component, optionally of named paths, and a Component Owner owns an entire
component. Their requirements, promotion process, and GitHub access are
defined in [CONTRIBUTOR_LADDER.md](CONTRIBUTOR_LADDER.md), not here, to avoid
keeping the same rules in two places. Component Owners are recorded in their
own component's `COMPONENT_OWNERS.md`, and Contributors in that same
repository's `CONTRIBUTORS.md`, rather than in
[MAINTAINERS.md](MAINTAINERS.md), which lists the committees. Both files are
generated from [`cnpg-infra`](https://github.com/cloudnative-pg/cnpg-infra),
so a promotion is recorded once and lands wherever it applies. See
[CONTRIBUTOR_LADDER.md's Component Owner
section](CONTRIBUTOR_LADDER.md#component-owner) for what being named in
`CODEOWNERS` does and doesn't mean, and the full promotion mechanism including
the subproject committee's backstop role; not repeated here.

## Meetings

Meeting cadence, format, and joining details for the community, the Steering
Committee, and each subproject are published on the
[CloudNativePG GitHub organization profile](https://github.com/cloudnative-pg),
not fixed here, so they can evolve without a governance edit. The Steering
Committee's own regular meeting is open to all contributors, with minutes
published for the community; each subproject maintainer committee holds
regular subproject-wide discussions of its own (see
[Subproject Maintainer Committees](#subproject-maintainer-committees)).

Closed meetings are also held for two kinds of report. A security report is
discussed by the Security Response Team with the Component Owners and
maintainer committee of each affected subproject, and anyone else the team
brings in for that report. A Code of Conduct report is discussed by the
Steering Committee alone, as described in [Code of Conduct](#code-of-conduct).
Other sensitive matters, such as removing a Maintainer, may also be handled in
a closed meeting at the discretion of the Steering Committee or the relevant
subproject committee; see [Voting](#voting) for the principle that governs
this.

## CNCF Resources

Any Maintainer may suggest a request for CNCF resources by creating a new
[GitHub discussion under the "Maintainers room" category](https://github.com/cloudnative-pg/cloudnative-pg/discussions/categories/maintainers-room),
or during a meeting. The Steering Committee approves the request as
standard, day-to-day business (see [Voting](#voting)): lazy consensus,
falling back to a simple majority per person. The Steering Committee may
also choose to
delegate working with the CNCF to non-Steering community members.

## Security Response

CloudNativePG uses a hybrid, repository-first model, matching how CVEs are
already handled in the `cloudnative-pg` repository today: a single intake
point at [security@cloudnative-pg.io](mailto:security@cloudnative-pg.io),
triaged by a named Security Response Team, then routed to that component's
Component Owners to develop and validate the fix under embargo. Subproject
maintainer committees own the fix and disclosure timeline for issues within
their own scope; beyond triage, the Security Response Team gets directly
involved only to coordinate across subprojects (for example, a vulnerability
in a component one subproject owns that also affects a plugin or tool
maintained by another subproject), to coordinate CNCF-level disclosure, or
when a subproject can't resolve an issue on its own. Reporters only ever need
to know the single intake address, not CloudNativePG's internal component
structure.

The Steering Committee oversees the process and ensures coverage when
personnel change. It does not see embargoed reports unless the Security
Response Team brings a member in for a specific one.

### Security Response Team

The **Security Response Team** is the named group that watches the intake
address, triages what arrives, decides severity and embargo, and routes each
report to the Component Owners who can fix it. It is a separate roster from
the Steering Committee, not a role Steering members hold by default. At the
restructuring it carries over unchanged from the existing Maintainers who held
this role before, and it is expected to grow as contributors outside them take
on security work.

Steering adds and removes members as ordinary Steering business (lazy
consensus, falling back to a simple majority per person), via the [Delegated
Team Membership issue
template](.github/ISSUE_TEMPLATE/delegated_team_membership.yml). A member is
onboarded by being added to the roster in [MAINTAINERS.md](MAINTAINERS.md), to
the intake address, and to the private channel where embargoed reports are
discussed (see [Communication
Channels](subprojects/README.md#communication-channels)); removal reverses all
three, and is also the step taken when someone steps back or becomes
unreachable. Current membership is recorded in
[MAINTAINERS.md](MAINTAINERS.md)'s Security Response Team section, which is
the public record; the same people, with the email addresses reports reach
them at, are listed in [SECURITY-INSIGHTS.yml](SECURITY-INSIGHTS.yml)
(`project.administrators` and `repository.core-team`), and that file must be
updated in the same pass.

## Infrastructure Administration

The Steering Committee is responsible for the project's infrastructure:
GitHub organization administration, and access to sensitive credentials
such as CI/CD secrets and cloud accounts used by automation, so
responsibility survives individual turnover rather than being tied
informally to whoever happens to hold that access today. In practice,
GitHub team membership and repository permissions are managed
declaratively through the
[`cnpg-infra`](https://github.com/cloudnative-pg/cnpg-infra) repository
rather than by hand, so that access always reflects a committed,
reviewable configuration instead of undocumented manual changes.

Steering delegates day-to-day execution of this responsibility to a named
**Infrastructure Team**: the existing `admins` GitHub team, which holds
`Admin` on every repository in the GitHub organization (`cnpg-infra`'s
`global_admin_teams`) and access to the sensitive credentials above. It is not
a ladder rung and not the same body as the Steering Committee, even though
their membership may overlap.

Steering adds or removes Infrastructure Team (`admins`) members via the
[Delegated Team Membership issue template](.github/ISSUE_TEMPLATE/delegated_team_membership.yml),
per [Voting](#voting): lazy consensus, falling back to a simple majority
per person, the same as its other day-to-day business. Current membership is
recorded in [MAINTAINERS.md](MAINTAINERS.md)'s Infrastructure Team
section; a membership change means updating that roster and reconciling
`cnpg-infra`'s config and the GitHub team from it, same as any other team
in this document.

## Voting

There are three ways a decision is made:

| Method | Used for | How it works |
| :---- | :---- | :---- |
| **Lazy consensus** | Most business | Accepted if nobody with standing over the decision objects within a reasonable review window |
| **Per-person vote** | Technical decisions, committee membership, and Steering's day-to-day business | Each eligible person has one vote |
| **Org-balanced vote** | Decisions that shape the project's structure | Each organization has one vote |

Any Maintainer or Steering Committee member may demand a vote instead of lazy
consensus.

**Thresholds.** A threshold is measured against everyone eligible to vote, not
against the votes cast, so not voting has the same effect as voting against.

- **Simple majority** is strictly more than half: 3 out of 4, or 3 out of 5.
- **⅔ majority** is at least two thirds: 3 out of 4, or 4 out of 5. When a
  member of a committee of three to five is under review and abstains, all the
  others must agree.

**Running a vote.** Votes happen in the open, on a public GitHub issue,
discussion, or pull request, and whoever called the vote posts the final
tally. A vote stays open for two weeks, closing early once the threshold is
met, though an amendment stays open for at least one week. These rules are
policy; the tool used to apply them (currently
[gitvote](https://github.com/cncf/gitvote), see [.gitvote.yml](.gitvote.yml))
may change without a governance edit.

**Private discussion.** The Steering Committee or a subproject committee may
discuss a vote privately, in its private channel or a closed meeting, for
example for a Maintainer removal or a security matter (see
[Meetings](#meetings)). The decision and its rationale, redacted where needed,
are still announced publicly.

### Organization-level decisions

These decisions shape the project's structure or Steering's own composition.
The rules below apply to votes opened after the first Committee is seated;
until then, Steering decides per person (see
[BOOTSTRAP.md](BOOTSTRAP.md#decisions-until-the-committee-is-seated)).
The seat cap alone would still give an organization with 2 seats twice the say
of one with a single seat, so each organization gets one vote instead:

1. Every Steering member states their own position.
2. If all of an organization's members who voted for or against agree, that is
   the organization's vote. If they differ, or none did, the organization
   abstains.
3. Each member with no organization counts as one of their own.
4. The threshold is measured against all organizations holding a seat when the
   vote opens. An abstention therefore has the same effect as a vote against.
   Vacant seats are not counted.

> **Example:** seven members from four organizations vote on an amendment.
> Organizations A and C are in favor, B's two members disagree, and D is
> against. That is 2 out of 4 in favor, below ⅔, so the amendment does not
> pass, even if 5 of the 7 people supported it.

The voting tool counts people, not organizations, so its result is not final:

- **Early closing:** if the tool closes the vote before the organizational
  threshold is reached, voting continues by comment until the full two weeks
  have passed.
- **Tally:** within 3 days of the vote closing, whoever called it (the author,
  for a vote opened automatically on a pull request) posts each organization's
  vote. If they don't, any Steering member may. This tally is the result of
  record.
- **Contesting:** any Steering member may contest the tally within 3 days of
  its being posted. The members the question doesn't affect then decide by
  simple majority, per person.
- **Taking effect:** the decision takes effect, or the pull request is merged,
  only after those 3 days and once any contest is settled.

| Decision Type | Who Votes | Mechanism |
| :---- | :---- | :---- |
| Governance changes (this document, see [Amendments](#amendments)) | Steering Committee | ⅔ majority, one vote per organization |
| Changes to [CONTRIBUTOR_LADDER.md](CONTRIBUTOR_LADDER.md) | Steering Committee | ⅔ majority, one vote per organization |
| Adding/removing subprojects | Steering Committee | ⅔ majority, one vote per organization |
| Number of Community Representative seats (one to three) | Steering Committee | Simple majority, one vote per organization |
| Removing a Community Representative for cause | Steering Committee, with the member under review abstaining | ⅔ majority, one vote per organization |
| Removing an inactive Community Representative, after 30 days' notice | Steering Committee, with the member under review abstaining | Simple majority, one vote per organization |
| Electing Community Representatives | All CNPG Organization Members, across all subprojects | Ranked choice, one ballot per organization (see [Community Representative Election Process](#community-representative-election-process)) |

Everything else Steering decides is per person, not org-balanced:

| Decision Type | Who Votes | Mechanism |
| :---- | :---- | :---- |
| Infrastructure Team and Security Response Team membership | Steering Committee | Lazy consensus, falling back to simple majority per person |
| Adding a member to a committee in caretaker mode (below three members) | Steering Committee | Simple majority, per person |
| Everything else Steering owns (see [Steering Committee Duties](#steering-committee-duties)) | Steering Committee | Lazy consensus, falling back to simple majority per person |

### Subproject-level decisions

Subproject technical decisions are per-person, uncapped by organization,
in recognition of the engineering investment individual contributors and
their employers make (see [Project Structure](#project-structure)).

| Decision Type | Who Votes | Mechanism |
| :---- | :---- | :---- |
| Adding a subproject maintainer committee member | The existing members of that committee | Simple majority, per person |
| Removing a subproject maintainer committee member for cause (committee route) | That committee, with the member under review abstaining | ⅔ majority, per person |
| Removing an inactive subproject maintainer committee member, after 30 days' notice (committee route) | That committee, with the member under review abstaining | Simple majority, per person |
| Removing a subproject maintainer committee member (Steering backstop) | Steering Committee | Simple majority, per person |
| Selecting or replacing the subproject's Steering representative | That subproject's committee | Simple majority, per person, within the [organizational cap](#organizational-cap-enforcement) |
| Accepting a new component into the subproject | That subproject's committee | Simple majority, per person |
| Confirming an Experimental component has reached full status | That subproject's committee | Simple majority, per person |
| Archiving a component | That subproject's committee | Simple majority, per person |

Repository-level decisions follow the same per-person principle, one level
further down; see [Contributors, Reviewers and Component Owners](#contributors-reviewers-and-component-owners)
above, and [CONTRIBUTOR_LADDER.md's At a Glance table](CONTRIBUTOR_LADDER.md#at-a-glance)
for the full breakdown.
