# Sayari findings: the Megaspeed network

Pulled from Sayari's knowledge graph on Nov 30, 2026: corporate registries (Singapore ACRA, Malaysia SSM), Malaysian and Indonesian customs records, and the BIS Entity List.
Entity links: `https://graph.sayari.com/resource/entity/<ID>`

## 1. The 7 companies blacklisted on Nov 23, 2026

Sayari had already ingested the designation: all 7 carry `usa_bis` and `export_controls` risk flags.

| Entity | Where / registration no. | Incorporated | Owner per Sayari | Sayari ID |
|---|---|---|---|---|
| Megaspeed International Pte Ltd (formerly **7Road International**) | Singapore, UEN 201535940Z | 2015-09-28 | **Swiftdata Pte Ltd 100%** (current); **7Road International HK Ltd 100%** (former) | `FN6-5HO_izVKgXRmQfy1jg` |
| Swiftdata Pte Ltd | Singapore, UEN 202343345K | **2023-10-31** | **Tan Yong Pong 100%** | `suMpm_3sU-j4OqC5_21HYA` |
| SpeedMatrix Sdn Bhd | Malaysia, 202401005674 | 2024-02-07 | Megaspeed International Pte Ltd | `mT36ZKxU6CJ3k_iSvPbE7g` |
| MSFusion Sdn Bhd | Malaysia, 202401009375 | 2024-03-07 | **WFCT Cayman Holdings 100%** (current); SpeedMatrix and Megaspeed (former) | `iIGaqak0QygB_eecCv2FTQ` |
| Megaspeed International Sdn Bhd (alias "PT Megaspeed International") | Malaysia, 202401026595 | 2024-07-03 | Megaspeed International Pte Ltd 100% | `URvHx-DKHorck1VqtP1WTg` |
| Megaspeed (Thailand) Co., Ltd. | Thailand (no reg. no.) | – | Not shown; aliases include "7Road International" | `0zUxR6GkANFU7u5pxANFRw` |
| Apex Enterprise Solutions (Singapore) Pte Ltd | Singapore, UEN 202328612H | 2023-07-19 | Cloud Intelligence (Cayman) Holding Ltd 100% | `kgOzK8ClxChEhBBegmWmcQ` |

**Further up the chain:** Sayari traces the former owner, 7Road International HK Ltd (Wanchai, Hong Kong), to **深圳第七大道科技有限公司 (Shenzhen 7Road Technology)**, USCC 914403006718876931. This is the mainland China parent. Sayari marks the path as partial.

**Apex = Alibaba?** Apex's registered address is **Lazada One** (Lazada is Alibaba's Southeast Asia arm). Its parent's name matches Alibaba Cloud Intelligence, its stated purpose is "procurement activities for group companies", and its auditor is PwC. Sayari does **not** name Alibaba explicitly. This is our inference.

## 2. People

- **HUANG LE**: listed as a *former director* of Megaspeed International Pte Ltd. This is probably the "Alice Huang / Huang Le" in the news (name and Singapore residence match), but there is no date of birth or passport number to confirm it.
- **Tan Yong Pong**: sole owner and director of Swiftdata, and a director of Megaspeed and SpeedMatrix. A related Acuris record ("Yong Pong Tan") carries a `reputational_risk_financial_crime_recent` flag.
- **Kang Kai**: a director of Megaspeed Sdn Bhd and a former director of Megaspeed Pte. **Kang Wei**, Alice Huang's reported partner, does **not** appear in Sayari. Same surname, different given name: an unresolved lead, not a match.
- **Ang Kong Siang**: company secretary of **all three** Malaysian entities. Flagged `mass_business_registration` (registered against many companies).
- 4 of Megaspeed Pte's 13 director records are flagged `mass_business_registration`, a common sign of nominee or corporate-secretarial directors.

## 3. Shell-company red flags

1. **Rename:** a Chinese video-game publisher's Singapore subsidiary (7Road) became a GPU "cloud provider" (Megaspeed). The business purpose on file changed from "publishing of games software" to "data processing / hosting".
2. **New vehicles in a hurry:** 5 new companies in Singapore and Malaysia in about 12 months (Jul 2023 – Jul 2024), right after the U.S. export rules of Oct 2022 and Oct 2023.
3. **Shared plumbing:** one company secretary for all the Malaysian entities, a shared director (El Regina Bte Tajudin), and **adjacent office units B0341 and B0342** in the same Johor block.
4. **Offshore layers:** MSFusion moved under WFCT Cayman Holdings; Apex sits under a Cayman holding company administered by Vistra.
5. **Circular-looking ownership:** MSFusion's former owners include both SpeedMatrix and SpeedMatrix's own parent.
6. **"Care of" addresses:** SpeedMatrix is registered "c/o" data centres and a freight forwarder, not its own offices.

## 4. The customs trail

Malaysian customs, Jan 2025 – Feb 2026, plus Indonesian customs:

| Receiver | Records | What the rows say |
|---|---|---|
| SpeedMatrix Sdn Bhd (Malaysia) | **2,033 shipments received** from 43 suppliers | Top supplier **AIVRES Systems** (US arm of Inspur): 1,294 shipments. Sayari flags AIVRES as owned by a BIS-listed and Pentagon "1260H" Chinese-military-company entity. Also **Giga Computing** (Gigabyte's server arm, Taiwan): 181 shipments, including "MODULE NVIDIA GPU BASE BOARD" (2026-02-26). Also H3C (80) and Chinese optical-module makers. |
| Megaspeed International Pte Ltd | 5 received / 67 sent | "**MODULE NV GPU B200 AIR SINGLE 4PCS**", Taiwan to Malaysia, 2025-12-10 |
| PT Megaspeed International Indonesia | 256 received / 57 sent | "**MODULE NVIDIA GPU H100 SINGLE**" (Dec 2025 – Jun 2026); many base boards carrying **RMA (repair/return) numbers**. Another supplier, Beijing Audient Trading, is flagged as having exported to an OFAC-sanctioned entity. |

Important context: Nvidia put Megaspeed on its "no sell" list in **June 2025**. NYT reporting (summarized on Wikipedia) says the Malaysian subsidiary kept receiving more than **$800M** of export-controlled Nvidia technology for 8 months afterward, mostly through third-party server makers. The customs rows above fit that pattern: the GPUs arrive from **server makers**, not from Nvidia directly.

## 5. The other cases in Sayari

- **Super Micro Computer** (`FY0jHLQ-wpNNXVpBMlmqMg`): flagged `law_enforcement_action` and `export_to_soe`. Co-founder **Wally Liaw** (`YQd-lGnftfT98MgA_Y5Iqg`) is flagged `law_enforcement_action_recent`. Sayari shows no edge between Supermicro and Megaspeed.
- **Earthmade Computer Corp** (`ob7j-81fFqM7oiphErBjLQ`): California corp ID 05975234, registered 2023-11-10, business "Resell Computer Hardware". **Greg Lui is CEO, director and registered agent: one person in every role.** The Oct 2026 charges are not yet reflected in Sayari.
- **NVIDIA Corp** (`3XdagCdYmWpdouFzXY7ZTg`): `export_controls_adjacent`, `sanctioned_adjacent`, `regulatory_action`. The closest graph link to Megaspeed is a trade edge: SpeedMatrix ships to "NVIDIA International Inc", possibly repair returns. The direct path query timed out.

## 6. What Sayari does NOT show
- Kang Wei, "Huang Le Limited" or "7Road Holdings" by name
- Ownership transfer dates or prices
- Who owns WFCT Cayman Holdings
- Any GPUs shipped onward from Megaspeed into mainland China
- A direct sale from Nvidia Corp to Megaspeed
- Dollar values (we pulled shipment counts only)
