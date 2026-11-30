# Method: how we investigated

## Step 1: Get the story straight (Tavily)
- Searched for the latest news: "Nvidia news November 2026", "Nvidia chips smuggling China shell companies", "Jensen Huang Alice Huang", "Megaspeed entity list".
- Used **Tavily Extract** to read primary documents in full: NVIDIA's own press releases (Nov 8, 12 and 23) and the DOJ indictment announcement.
- Cross-checked the Wikipedia chronology against the press releases.

**Key takeaway:** the scandal kept pointing at one company, **Megaspeed**. So we turned the investigation to that company.

## Step 2: Look under the hood (Sayari)
| Question | Sayari tool | What we learned |
|---|---|---|
| Which "Megaspeed" is the right one? | `search_entities` | A Singapore company, UEN 201535940Z, formerly 7Road International |
| Who owns it? | `find_beneficial_owners` | Swiftdata (Tan Yong Pong) now; 7Road HK → Shenzhen 7Road before |
| What does it own? | `find_downstream_entities` | SpeedMatrix, Megaspeed Sdn Bhd, MSFusion, Megaspeed Australia |
| Is it flagged? | `check_watchlist`, `get_entity_summary` | All 7 Entity List firms already flagged `usa_bis` |
| How are the companies connected? | `traverse_network`, `get_entity_profile` | Shared company secretary, shared director, adjacent offices |
| What's actually being shipped? | `search_suppliers`, `search_shipments` | H100 and B200 GPU modules arriving from Taiwan server makers |
| Is NVIDIA directly linked? | `find_shortest_path` | Timed out; closest link is a trade edge (probably repair returns) |

## Step 3: Separate fact from inference
For every claim we asked: *does the record say this, or are we connecting the dots?* Anything inferred is labeled in [`sayari-findings.md`](sayari-findings.md), for example "Apex = Alibaba" and "Huang Le = Alice Huang".
