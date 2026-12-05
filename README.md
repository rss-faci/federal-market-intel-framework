# Federal Market Intelligence Framework

The foundational approach I apply across my federal work: market research, solicitation pipelines, lead identification, budget analysis, and growth strategy. I set it up early in my defense work to keep a pulse on companies and competitive intelligence, and I have adapted it over time.

It reads the federal market through three layers of public data. Each layer answers a different question. Read together, they show where a company fits, who it competes with, and when to move.

| Layer | Question | Main sources |
|---|---|---|
| **1. Historical** | Who has been buying this, from whom, and when does it come back up? | USAspending.gov, SAM.gov contract data, SBIR.gov |
| **2. Active** | What is open now or about to be? | SAM.gov notices, agency forecasts, innovation offices |
| **3. Future** | What does the budget fund over the next several years? | Department of War (DoW) Comptroller budget exhibits and justification books, Congress.gov |

```mermaid
flowchart LR
    C["Capability<br/>(what the company does)"] --> K["NAICS and PSC panel"]
    K --> H["1. Historical<br/>awards, incumbents,<br/>end dates"]
    K --> A["2. Active<br/>Sources Sought, RFIs,<br/>solicitations, forecasts"]
    K --> F["3. Future<br/>budget lines,<br/>program elements"]
    H --> P["Pipeline<br/>and calendar"]
    A --> P
    F --> P
    H --> T["Targets<br/>buying offices,<br/>competitors, partners"]
    A --> T
    F --> T
```

## Why three layers

One layer alone misleads.

- **Awards alone** show who won, not what is next. A strong award history in a program that is losing funding is a shrinking market.
- **Solicitations alone** arrive too late. By the time an RFP posts, the requirement was shaped months earlier, often through a Sources Sought or RFI the company never saw.
- **Budget alone** shows money without a path to it. A budget line becomes a pursuit only when it connects to a buying office and a contract action.

The value is in the overlap: a budget line that is growing, tied to an office that buys through a vehicle the company can reach, with an incumbent contract ending in 18 to 24 months.

## Layer 1: Historical

Start from the full panel of NAICS and PSC codes that describe the capability, not only the primary code. Every code adds competitors, and every competitor's award adds a date.

What to pull:

- Award value, recipient, and awarding office by code
- Period of performance end dates (the recompete clock)
- Contract vehicles in use (IDIQs, GWACs, schedules, OTAs)
- Incumbents and their teaming partners
- SBIR and STTR awards for early-stage programs

What it produces: a competitor list that doubles as a pipeline. Each incumbent contract has an end date, and each end date is a future pursuit.

## Layer 2: Active

Track every notice type, not only solicitations. The early notices carry the most leverage.

| Notice | Where it sits | Why it matters |
|---|---|---|
| Sources Sought / RFI | Shape | The government is still defining the requirement. A response can influence it. |
| Presolicitation | Prepare | The RFP is coming. Time to set the team. |
| Industry Day (special notice) | Prepare | Direct access to the program office and the competition. |
| Solicitation | Respond | The proposal window is open. |
| Award notice | Closed | Feeds back into Layer 1. |

Add agency procurement forecasts and innovation office solicitations (DIU, AFWERX, DSIP, Tradewinds). They often show demand before SAM.gov does.

See [docs/notice-types.md](docs/notice-types.md) for the full notice reference.

## Layer 3: Future

The budget request shows intent several years out. The justification books show where it goes.

- **R-1** (RDT&E): research and development by program element
- **P-1** (Procurement): what is being bought, in what quantity
- **O-1** (Operation and Maintenance): sustainment and operations
- **M-1** (Military Personnel) and **C-1** (Military Construction)

Read the year-over-year change, not the level. A program element growing faster than its peers is a signal. A line that drops to zero in the out-years is a warning.

Then follow the money through Congress. Authorization (NDAA) and appropriations marks change the request, and committee report language often names the capability Congress wants funded.

## How the layers connect

[docs/workflow.md](docs/workflow.md) walks through one full pass, from a capability statement to a pipeline, a calendar, and a target list.

[docs/data-sources.md](docs/data-sources.md) lists the official source for each layer.

## Tools

[govcon-intel-toolkit](https://github.com/rss-faci/govcon-intel-toolkit) automates the first two layers: award history, recompete windows, and staged SAM.gov notices.

## Principles

- Public data only. Every finding links back to its official source.
- Report what the data shows. Where sources disagree, say so.
- A finding is useful only if someone can act on it this quarter.

## About

Built and maintained by [Ross Facione](https://github.com/rss-faci). [LinkedIn](https://www.linkedin.com/in/rossfacione/)

## License

Text and diagrams: [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). Credit Ross Facione.
