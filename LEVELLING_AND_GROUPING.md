# Levelling, grouping and splitting rules

How work is placed on the line **VS Epic > Feature > Epic > Story**, how Features are grouped, how work is split, where outcomes are recorded, and how milestones and Delivery RAID tickets are kept from becoming orphans.

**Status: proposal, 3 December 2026.** These rules were agreed in discussion and tested once, by hand, against a real roadmap of about 180 lines, of which about 110 could be read. They are not yet reflected in the [white paper](whitepaper/WHITE_PAPER.md) or the other guides; where this file and those differ, this file is the newer position. Nothing here has been run on a real Jira. Section 12 lists what is still open.

On today's Data Center the VS Epic issue type is called Capability and the Feature issue type is called Initiative. This file uses the white paper's names.

## Contents

1. The problem this solves
2. Rules by level
3. The group: what it is and how to explain it
4. The twelve groups
5. Programmes
6. What is not a Feature
7. Splitting and merging
8. Where outcomes are recorded
9. Foundational teams, orphan milestones and orphan RAID
10. How this is held in Jira
11. Options considered for a layer above Feature
12. What was tested, and what is open

## 1. The problem this solves

Management has fixed the top level at three permanent themes: strengthen the foundations, connect the ecosystem, and move towards the target state. Three items that never end are too wide to manage by, so product owners added their own grouping between the theme and the Feature. A review of that grouping found four different ways of grouping mixed in one column:

| Grouped by | Why it is a problem |
| --- | --- |
| Application ("improve usability of application A", then the same for application B) | One theme of work is split into several groups, and the application is recorded twice |
| Who asked ("feedback from a user group") | Says where the request came from, not what it is |
| Region | Same |
| A single deliverable, written as a sentence | The group is the Feature written twice |

The result is a grouping that depends on who wrote it. The rules below replace it with tests that give the same answer whoever applies them.

## 2. Rules by level

Nature decides the level. Size never moves work up or down a level; it only forces a split within the level.

| Level | What it is | How to name it | Rule to place it | Size limit | Outcome it carries | Who owns it |
| --- | --- | --- | --- | --- | --- | --- |
| VS Epic | One of the three themes: why the work is done | Fixed by management | Chosen as the Feature's parent, on purpose. It is not derived from the group. | None, permanent | Two to four measured targets for the year | Management |
| Programme (optional tag) | A finite build that takes several Features and several PIs | A noun phrase with no application name | Only if the Feature is part of a build that will one day be finished. Otherwise left empty. | Has an end date | The business outcome of the build, with figures | A named product lead |
| Group (tag) | The kind of change: a category, not work | One of twelve fixed values | The first "yes" in the ordered questions of section 4 | None, permanent | None | The intake owner keeps the list |
| Feature | A change someone can use, a control someone can evidence, or a decision someone can take | No application or segment name | A sponsor can accept or reject it as one thing | One PI | One expected benefit: the figure today, the figure expected, the date it is checked | Product lead; the architect or technical lead for enabler work |
| Epic | One application's share of one Feature | Reads as its Feature once the application name is removed | One parent Feature only | Five sprints | None | Product owner of the application |
| Story | One team's piece | Free | Under one Epic | One sprint | None | Team |

Every Feature therefore carries three things: a parent VS Epic, one group, and a programme only where one applies.

A small Feature delivered by one application has a single Epic with almost the same name. That is expected: the Feature carries the commitment and the acceptance, the Epic carries the team's work.

## 3. The group: what it is and how to explain it

**The group is a label that says what kind of change a Feature is. It is not a piece of work.**

Every Feature answers four questions, and each has its own place:

| Question | Where it is recorded |
| --- | --- |
| Where is it built? | The project of each Epic |
| When? | Target PI |
| Why? | The parent VS Epic, the regulatory field and the intake request |
| What kind of change is it? | **The group** |

What the group is:

- **A classification, like a category on an expense claim.** Nobody creates or names it. It is chosen from the list.
- **Permanent.** "Access and entitlements" exists every year, whatever the projects are. Features come and go inside it.
- **The same across all applications.** A usability improvement in one application and a usability improvement in another are the same kind of change and sit in the same group.

What the group is not:

- **Not a deliverable.** It has no end date, no owner and no acceptance, and nothing is ever "done" at that level.
- **Not a bigger Feature.** A group written as a sentence with an outcome in it is a Feature or a programme.
- **Not an application, a team, a region or a requester.**
- **Not something a product owner can add to.** If nothing fits, the Feature goes in "New capability" and the intake owner reviews the list once per PI.

**The one test:** could this name still be on the list in three years, with completely different Features under it? If yes, it is a group. If it would be finished by then, it is a Feature or a programme.

Why product owners should care: management reads the portfolio by group, so a wrong group puts the work in the wrong line; and two applications building the same kind of thing show up side by side before it is built twice.

## 4. The twelve groups

Ask the questions in order. The first "yes" wins. **The order is the tie-break:** when two seem to fit, the earlier one wins and there is no debate.

| Order | Group | Yes/no test |
| --- | --- | --- |
| 1 | Access and entitlements | Does it change who can see or do something? |
| 2 | Legacy migration and retirement | Does it retire a system, or move a function from one system to another? |
| 3 | Inbound integration | Does the platform start receiving data from a system outside it? |
| 4 | Outbound integration | Does the platform start supplying data to a system outside it? |
| 5 | Cross-application journeys | Do two applications inside the platform start handing work to each other? |
| 6 | Coverage extension | Does an existing function reach a new market, client segment or legal entity? |
| 7 | Business controls | Does it add or change a rule that prevents or detects an error? |
| 8 | Data integrity | Does it make existing data correct, consistent or traceable? |
| 9 | Resilience and operations | Is it performance, environments, monitoring or testing, with no change to what a user can do? |
| 10 | Reporting | Does it produce a report or figures for people to read? |
| 11 | Journey simplification | Same users, same function, fewer steps or less typing? |
| 12 | New capability | None of the above: something no user can do today |

Rules around the list:

- Product owners pick a value. Only the intake owner adds or changes one, once per PI.
- No group name contains an application name.
- The group does not decide the VS Epic. The themes say why the work is done and the groups say what kind of change it is; an access change can serve the target state as easily as the foundations.
- Review the default group, "New capability", each PI. If it holds more than a third of the Features, the list is missing a value.

## 5. Programmes

About half of the grouping lines in the roadmap reviewed were not categories at all. They were finite builds: one product built and then scaled, a phased integration, a new capability delivered over several PIs. These are what product owners actually manage, and the groups would scatter each one across several categories.

A **programme** keeps such a build together:

- It is an optional second tag on the Feature. A stand-alone Feature has none, so no ticket or name is created just to hold it.
- It is finite: it has an owner, an outcome and an end date.
- Its Features may sit in different groups and, if they must, under different VS Epics.
- It is listed in a programme register, one Confluence page: name, owner, outcome, end date, status.
- Only the intake owner adds a programme to the list.

**Test:** will this one day be finished? If yes and it takes more than one Feature, it is a programme. If it will never be finished, it is a group or a theme.

## 6. What is not a Feature

| What it looks like | What to do with it |
| --- | --- |
| "Assess ...", "Define ...", "discovery completed" | Keep as an enabler Feature marked as exploration. Its acceptance is a decision taken, and it fits one PI. |
| Running the service, with no end | Not a Feature. It is capacity, shown in the capacity table of the PI plan. |
| A request one team finishes in one sprint | A Story under an existing Feature |
| A line too vague to accept ("functional enhancements") | Rewrite until a sponsor could say yes or no, or split |
| A line that names a build lasting several PIs | A programme, with Features beneath it |

## 7. Splitting and merging

| Level | Split when | Split by, in order of preference | Never split by | Check after |
| --- | --- | --- | --- | --- |
| Feature | It cannot finish in one PI; it fits two groups; two parts are useful without each other; two sponsors would accept the parts; it has been open more than two PIs; one application has three or more Epics under it | 1. User group, market or client segment. 2. Step of the journey or business rule, simplest case first. 3. Data scope. 4. Minimum usable version first, improvements after. 5. Enabling work first as its own enabler Feature. | Application (that is what Epics are for), team, discipline, phase, sprint | Each piece passes the Feature test on its own |
| Epic | It exceeds five sprints; it ships in two releases; it serves two Features | Release, or parent Feature | Discipline | One parent, one application |
| Story | It exceeds one sprint | Step, rule or data variation | Discipline (use sub-tasks) | Done in a sprint |
| Merge upward | One team finishes it in one sprint | | | It becomes a Story |

What a product owner may and may not do:

- May split their own Epic into two under the same Feature, for example by release.
- May not create an Epic that is a different kind of change from its parent Feature.

Signs of an umbrella Feature, which a monthly list can catch: open for more than two PIs; three or more Epics in one application; acceptance criteria that cannot be tested as one thing.

## 8. Where outcomes are recorded

An **output** is what gets delivered: "role-based access live in every application". An **outcome** is what changes because of it: "access removed within one day of a person leaving, down from ten".

| Level | What it holds | Who sets it | When it is checked |
| --- | --- | --- | --- |
| VS Epic | Two to four measured targets for the year, each with a starting figure, a target figure and a date | Management, with the product leads | Each PI close |
| Programme | The business outcome of the build, with figures and an end date | The programme's product lead | Each PI close, and at the end |
| Group | Nothing | | |
| Feature | One expected benefit: the measure, the figure today, the figure expected, the check date, and which VS Epic target it moves | Product lead, agreed by the sponsor | One PI after release |
| PI | The PI objectives: what each team commits to achieve this PI | Teams, at PI planning | PI close |

How it flows:

1. **Intake:** the request states the benefit in the requester's words.
2. **Design:** the product lead turns it into the expected benefit on the Feature, with figures.
3. **Release:** the Feature closes when the output is live.
4. **One PI later:** the intake owner checks the figure and records it. This is the "close the loop" step of the intake routine.
5. **PI close:** the Feature results are read against the VS Epic targets.

A Feature is not ready for PI planning without a parent VS Epic, a group and an expected benefit.

## 9. Foundational teams, orphan milestones and orphan RAID

The concern: an application whose work is all foundational may have only delivery milestones and dependencies raised on other teams, with nothing above them. Its milestones and Delivery RAID tickets would then be orphans, outside the line and outside the views.

### 9.1 Foundational work is on the line

- Foundational work is **enabler** work: exploration, architecture, infrastructure or compliance. It is managed as Features and Epics by the same rules as business work.
- It sits under a VS Epic as enabler Features, with Epics in the team's own project. The rule "every Epic has a parent Feature" applies to these teams too.
- If a foundational application has no product person, its technical lead is named as Feature owner. It does not default to the delivery lead.

### 9.2 The no-orphan rules

| Ticket | Must be linked to | Why |
| --- | --- | --- |
| Milestone | At least one Feature that has to finish for it | A date with nothing behind it cannot be tracked or defended |
| Delivery RAID, type Dependency | The Epic that is waiting | The dependency board shows who waits on whom from this link |
| Delivery RAID, type Risk or Issue | The Epic or Feature it threatens, at the level the impact is felt | A risk nobody is exposed to is not a risk |
| Epic | One parent Feature | Otherwise the work is invisible above the application |

A weekly hygiene filter lists any Milestone or Delivery RAID ticket with no link. The delivery lead clears the list.

### 9.3 A go-live that needs another team to change

This is usually not a dependency. If one application cannot go live until another changes something, that is **one Feature with an Epic in each application**. The shared Feature joins the work.

A dependency ticket is raised only when the two teams have not agreed, or the date is at risk. If a foundational team raises dependencies on every consumer with no shared Feature, the result is exactly the orphans described above.

### 9.4 What a dependency ticket must contain

A one-line ask cannot be answered, and a full requirement written by the requester is the supplier's backlog written by someone else. The ticket carries a brief the supplier can say yes or no to:

1. What is needed, as an outcome and not a solution.
2. Which work is waiting (the linked Epic), and what happens if it is late.
3. The date needed, and why that date.
4. How delivery will be recognised: one or two acceptance checks.
5. A link to any specification, interface or data definition that already exists.
6. What the requester will provide: test data, an environment, a named contact.
7. The named person to talk to.

The supplier may send back an ask that lacks any of these, and the five-working-day answer clock starts only when the brief is complete. The detailed requirements are then written in the supplier's own Epic, with the requester in the room. Nobody creates requirement tickets in another team's project.

### 9.5 Who owns what

| Thing | Owner |
| --- | --- |
| A Feature | The product lead; the architect or technical lead for an enabler Feature |
| The PI plan, the dependency and risk register, the milestones | The delivery lead, across all Features |
| An ask, and a promise to deliver | The product owners of the waiting and supplying applications |

The delivery lead is never the assignee of a Feature. The role that challenges the plan should not own its content.

### 9.6 Effect on the views

- **Unchanged:** the dependency board, the team matrix, the PI plan, the Feature-by-application view.
- **Changed:** the portfolio dashboard and the roadmap. Three permanent VS Epics never change status, so those two views are grouped by group and by programme instead.
- **New:** the investment mix shows how much of a PI goes to enabler work, which is the useful figure for foundational teams.

## 10. How this is held in Jira

| Item | Now, on Data Center | With the Cloud build |
| --- | --- | --- |
| VS Epic | The parent of the Feature | The same |
| Group | A controlled tag on the Feature. With no new fields available this is a label from an agreed list, for example with the prefix `grp-`. | A single-choice field |
| Programme | A controlled tag on the Feature, for example a label with the prefix `prog-`, plus the register page in Confluence | A real level between VS Epic and Feature, with its own ticket, owner and status |
| Expected benefit | A fixed block at the top of the Feature's description | Fields, so that it can be filtered and charted |
| VS Epic targets | The VS Epic's description, with the running figures on one Confluence page | The same, or a goals feature if one is available |

Two costs to know:

- **Labels can be mistyped.** The weekly hygiene filter must list Features with no `grp-` label, or with more than one.
- **A real level has a price.** In Jira's hierarchy a ticket's parent must be on the level directly above. If programmes become a level, a stand-alone Feature needs a pass-through ticket above it. This is believed from the product's documentation and has not been tested.

## 11. Options considered for a layer above Feature

The underlying problem: three VS Epics that never end cannot carry a status, an end date, a business case or a limit on work in progress.

| # | Option | For | Against |
| --- | --- | --- | --- |
| 1 | No extra layer; Features become broad areas | Nothing to build | Features no longer fit a PI and Epics become cross-application. Rejected. |
| 2 | Controlled tags on each Feature | No administrator change; works today; tolerates uneven sizes | The tag has no ticket, so no status or owner of its own |
| 3 | Treat the three as strategic themes, and let VS Epics be the real outcomes (ten to twenty of them) | Cleanest; matches published practice, where themes sit above epics | Contradicts what management has decided |
| 4 | Push everything down a level | Uses existing levels | Epics stop belonging to one application project. Rejected. |
| 5 | A real new level between VS Epic and Feature | The level gets a ticket, an owner, a status and a roll-up | Needs central administration and a new issue type |

**Recommendation: option 2 now, in the form of two tags (group and programme), and option 5 with the Cloud build, holding programmes.** The roadmap reviewed is evidence for option 3: product owners already manage fifteen to twenty-five finite programmes at the level the three themes occupy. The two tags work until Cloud, but they are a workaround for that.

## 12. What was tested, and what is open

**The test.** A first draft of the group list, with eleven values, was applied by hand to the lines of a real roadmap that could be read, about 110 of roughly 180. The counts are approximate.

| Result | Share |
| --- | --- |
| Fitted one group cleanly | About 7 in 10 |
| Could go in two groups | About 1 in 7 |
| Was not a Feature at all (an assessment, running the service, Story-sized, or too vague) | About 1 in 7 |

The draft failed its own bar, which was that no more than 1 line in 20 should cause an argument. Five changes followed and are included above: programmes were added; the rule that the group decides the VS Epic was dropped; a Reporting group was added; question 2 was reworded so that retiring a validation or an unused flow no longer counts as legacy migration; and the order was declared the tie-break.

**Open.**

- The twelve groups in this version have not been re-tested against the roadmap.
- Product owners need a one-line test from management for each of the three themes, since the VS Epic is now chosen on purpose.
- Whether the three themes have measured targets. Without them, Features have nothing to point at.
- Almost every existing grouping and Feature name carries an application or segment name. Renaming them is a one-off job that has not been sized.
- Whether labels are acceptable to the Jira administrator as the carrier for group and programme.

**What rests on judgement, not on a published source.** Published practice supports the size limits (a Feature fits a PI, a Story fits a sprint), enabler work managed by the same rules as business work, measured objectives on themes and a benefit statement on each Feature. The following are this framework's own proposals: that nature decides the level; the split lines and their order; the dependency brief; the check one PI after release; and the choice of tags over a level.
