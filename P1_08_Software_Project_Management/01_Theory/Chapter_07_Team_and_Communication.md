# Chapter 7: Team Management and Communication

## Team Organization for Software Projects

Effective team organization and communication are critical success factors — most project failures are people problems, not technical problems.

### Team Structures

| Structure | Description | Best For |
|---|---|---|
| **Chief Programmer Team** (Mills, 1971) | One senior programmer leads; supported by backup programmer, librarian, and specialists | Small projects requiring high productivity |
| **Egoless/Democratic** (Weinberg) | All members equal, collective code ownership | Research, innovative work |
| **Hierarchical** | Traditional management layers | Large teams, regulated environments |
| **Agile/Self-Organizing** | Cross-functional, self-managed, no assigned hierarchy | Dynamic requirements, iterative development |

### Chief Programmer Team Structure

```
                Chief Programmer
               /       |        \
          Backup    Librarian    Admin
         Programmer  (config,    Support
              |      docs)
         ┌────┼────┐
         │    │    │
        Dev  Dev  Dev
         1    2    3
```

### Communication Patterns

| Pattern | Description | Team Size Fit |
|---|---|---|
| **Hub (Star)** | One person coordinates all communication | Small (3–5 people) |
| **Network (Full mesh)** | Everyone communicates directly with everyone | Very small (< 5) |
| **Hierarchy** | Communication flows up/down the chain | Large teams |
| **Circle** | Sequential communication in a ring | Committee-style decisions |

### Communication Channels Formula

$$Channels = \frac{n(n-1)}{2}$$

| Team Size | Channels | Implication |
|---|---|---|
| 4 | 6 | Manageable |
| 7 | 21 | Effective maximum for Agile team |
| 10 | 45 | Need structured communication |
| 15 | 105 | Must sub-divide into smaller teams |
| 25 | 300 | Complex; need multiple coordination layers |
| 50 | 1,225 | Communication overhead dominates |

---

## Communication Planning

### Communication Plan Components

| Element | Description |
|---|---|
| Stakeholder list | All people who need information |
| Information needs | What each stakeholder needs to know |
| Frequency | How often (daily, weekly, monthly) |
| Method | Meeting, email, report, dashboard |
| Responsible | Who provides the information |
| Escalation path | How to raise issues that can't be resolved at team level |

### Communication Methods

| Method | Richness | Best For |
|---|---|---|
| Face-to-face meeting | Highest | Complex discussions, conflict resolution |
| Video conference | High | Distributed team collaboration |
| Phone call | Medium-High | Quick decisions, urgent matters |
| Instant messaging | Medium | Quick questions, status updates |
| Email | Medium-Low | Non-urgent information, documentation |
| Written report | Low-Medium | Formal status, decisions, audit trail |
| Dashboard/Wiki | Low | Passive information radiator |

### Agile Communication Practices

| Practice | Frequency | Duration | Purpose |
|---|---|---|---|
| Daily standup | Daily | 15 minutes max | What did I do? What will I do? Blockers? |
| Sprint planning | Per sprint start | 2–4 hours | Commit to sprint work |
| Sprint review | Per sprint end | 1–2 hours | Demo working software to stakeholders |
| Sprint retrospective | Per sprint end | 1–1.5 hours | Process improvement |
| Backlog refinement | Weekly | 1 hour | Clarify and estimate upcoming items |

---

## Personnel Management

### Staffing and Ramp-Up

**Rayleigh Curve:** Staff level typically follows a Rayleigh distribution — starts low, peaks during coding/integration, then decreases during testing/deployment.

```
Staff
Level     
│       ╱╲
│      ╱  ╲
│     ╱    ╲
│    ╱      ╲
│   ╱        ╲
│  ╱          ╲
│ ╱            ╲
│╱______________╲____
└──────────────────── Time
 Plan  Design  Code  Test  Deploy
       & Req         & Int
```

### Motivation Theories Applied to Software Teams

| Theory | Key Idea | Application |
|---|---|---|
| **Maslow's Hierarchy** | Meet basic needs before higher needs | Ensure job security, then provide challenging work |
| **Herzberg's Two-Factor** | Hygiene factors prevent dissatisfaction; motivators create satisfaction | Good salary/workplace (hygiene) + recognition/growth (motivators) |
| **McClelland's Needs** | Achievement, affiliation, power needs | Assign challenging tasks to achievement-oriented developers |
| **Theory X/Y (McGregor)** | X: people need coercion; Y: people are self-motivated | Software teams generally respond to Theory Y management |
| **Self-determination** | Autonomy, mastery, purpose | Agile emphasizes all three |

### Peopleware Principles (DeMarco & Lister)

- Quiet, private workspaces boost productivity (vs. open offices)
- Teams gel through shared values and trust — don't break up effective teams
- Overtime produces diminishing returns and increases defect rates
- Turnover is far more expensive than most managers realize
- Best productivity gains come from getting the right people, not better processes

---

## Conflict Management

### Sources of Conflict in Software Projects

| Source | Example |
|---|---|
| Technical disagreements | Architecture decisions, tool choices |
| Schedule pressure | Unrealistic deadlines |
| Resource competition | Shared developers across projects |
| Personality clashes | Different working styles |
| Priority conflicts | Conflicting stakeholder demands |
| Scope disputes | What's in/out of scope |

### Conflict Resolution Strategies

| Strategy | Description | When Appropriate |
|---|---|---|
| **Collaborating** (Win-Win) | Find solution satisfying all parties | Important issues; time available |
| **Compromising** | Each party gives up something | Equal power; need quick resolution |
| **Accommodating** | One party yields to the other | Issue more important to the other party |
| **Competing** (Forcing) | One party wins at other's expense | Emergency; clear right/wrong |
| **Avoiding** (Withdrawing) | Postpone or sidestep the conflict | Trivial issue; cooling-off needed |

---

## Distributed Team Management

### Challenges of Distributed Teams

| Challenge | Mitigation |
|---|---|
| Time zone differences | Define overlap hours; rotate meeting times |
| Cultural differences | Cultural awareness training; explicit communication norms |
| Communication barriers | Use video; over-communicate; document decisions |
| Trust building | Face-to-face kickoff; regular video calls; social activities |
| Coordination overhead | Clear processes, shared tools, defined responsibilities |
| Knowledge sharing | Wiki, recorded meetings, pair programming sessions |

### Tools for Distributed Teams

| Category | Examples |
|---|---|
| Communication | Slack, Microsoft Teams, Zoom |
| Project management | Jira, Azure DevOps, Trello |
| Code collaboration | GitHub, GitLab, Bitbucket |
| Documentation | Confluence, Notion, SharePoint |
| CI/CD | Jenkins, GitHub Actions, Azure Pipelines |
| Design collaboration | Figma, Miro |
