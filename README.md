# PROG101_FinalProject_BSEM1102F_Group4
This is Final Project for Programming Logic and Design. This project presents a comprehensive software design for SafePath; a Smart Disaster Prediction and Emergency Guidance system.


# PROG101_FinalProject_Class_GroupName

**PROG101 | PRINCIPLES OF PROGRAMMING LOGIC AND DESIGN**
**Final Group Project: Designing Digital Solutions for Sierra Leone Using Programming Logic, Digital Public Goods and Open Source Principles**

Limkokwing University of Creative Technology, Sierra Leone | Department of Information & Communications Technology | Semester 01, September 2026 to January 2027 | Examiner: Elijah Fullah

## Group Members

| No. | Name | Student ID |
| --- | --- | --- |
| 1 | | |
| 2 | | |
| 3 | | |
| 4 | | |

## Repository Contents

| File / Folder | Description |
| --- | --- |
| `README.md` | Project overview (this file) |
| `Final_Report.pdf` | Final Report (PDF) |
| `Flowcharts/` | Flowcharts |
| `Pseudocode/` | Pseudocode |
| `Project_Presentation/` | Project Presentation |
| `Meeting_Minutes/` | Meeting Minutes |
| `assets/` | Images used in this README |
| Git Commit History | Regular commits throughout the project |

---

# ABSTRACT

SafePath: Smart Disaster Prediction and Emergency Guidance System is a proposed digital solution developed in response to the need for stronger disaster preparedness and public safety in Sierra Leone. The project is aligned with Sustainable Development Goal 13 (Climate Action), particularly the goal of strengthening resilience and adaptive capacity to climate-related hazards and natural disasters. Communities exposed to flooding, landslides and severe storms may face serious risks when warnings arrive late, information is difficult to understand, or residents do not know which verified locations are safe. Events such as the 2017 Regent landslide and flooding, and the flooding and landslide incidents reported in Freetown in August 2022, demonstrate the importance of reliable early-warning communication, preparedness and coordinated emergency guidance.

The main aim of SafePath is to design a system that receives trusted weather forecasts, rainfall and river-level observations, environmental information and verified community reports; checks the quality and freshness of those inputs; and analyses relevant indicators using risk criteria approved by qualified authorities. Based on the available information, the system assigns a provisional risk category such as normal, watch, warning or emergency. Any public emergency alert must be reviewed and authorized by responsible disaster-management personnel before distribution. This human-review process is important because forecasts and risk indicators involve uncertainty and must not be presented as guarantees that a disaster will occur.

When an alert is approved, SafePath prepares a clear message identifying the hazard, affected area, update time, warning level and recommended action. It also checks a directory of verified emergency shelters and, where current road and hazard information is available, identifies route options that avoid known danger areas. If a safe route or shelter cannot be verified, the system must not invent directions; instead, it directs users to follow instructions from authorized emergency agencies and local responders. To reach people with different levels of access to technology, the proposed communication channels include SMS, radio, mobile notifications and community focal persons.

# 1. INTRODUCTION

Climate change is one of the major challenges facing countries around the world and Sierra Leone is one of them. Climate-related disasters can affect homes, roads, schools, businesses, farms and essential services. Communities need more than a general weather forecast: they need understandable information about the type of danger, the places that may be affected, what action to take and where they can go for help. Sierra Leone is vulnerable to several natural hazards, including flooding, landslides, heavy rainfall and severe storms. These events can affect communities in both urban and rural areas. In Freetown, for example, settlements located near rivers, low-lying areas and steep slopes may face different types of risk during periods of intense rainfall

This is why our group project proposes SafePath, a logical software design that connects risk information with practical public guidance. Its central purpose is to help reduce harm by supporting earlier preparedness, timely warnings and safer movement when an authorised evacuation is necessary.

# 2. BACKGROUND AND PROBLEM STATEMENT

## 2.1 Background in Sierra Leone

Sierra Leone is exposed to climate-related hazards including flooding, landslides, severe storms, drought and coastal hazards. The United Nations Development Programme explains that floods, droughts and severe storms affect communities and important sectors such as agriculture, fisheries, infrastructure and hydroelectric power. It also describes the need to strengthen climate monitoring and early-warning services in the country.

The August 2017 Regent landslide is an important local example. The Government of Sierra Leone's Rapid Damage and Loss Assessment describes a major landslide in the Regent area on 14 August 2017 after three days of intense rainfall. The event also worsened flooding in parts of the Western Area and affected thousands of people. This example shows why rainfall information, risk awareness, communication and preparedness matter.

Sierra Leone already has national work relating to climate information and early warning. SafePath is therefore presented as a proposed community-facing design that could complement and share authorized information from responsible agencies. It does not claim to replace the Sierra Leone Meteorological Agency or the National Disaster Management Agency.

## 2.2 Problem Statement

People in disaster-prone communities may receive warnings late, may not understand the level of danger, or may not know which safe location to use. Information can also be difficult to act on if it does not identify the affected area, explain what to do or provide a trusted route to a recognized shelter. People without internet access or smartphones may face additional communication barriers.

The problem addressed by this project is the absence of a single proposed community guidance workflow that brings together trusted hazard information, risk classification, clear alerts and verified safe-location guidance. SafePath is intended to make this information easier to understand and act upon, subject to approval by authorised agencies.

# 3. HISTORICAL BACKGROUND OF FLOOD AND LANDSLIDE DISASTERS IN SIERRALEONE

# 3.1 . The 14 August 2017 Regent Landslide and Floods

On 14 August 2017, Sierra Leone experienced one of the most devastating natural disasters in its history. After several days of unusually heavy rainfall, a large section of the Sugar Loaf Mountain slope in the Regent area, outside Freetown, collapsed. The collapse caused a major landslide, while heavy rainfall also produced severe flooding in Regent and other parts of Freetown.

The landslide carried large quantities of soil, rocks and debris down the hillside and into the surrounding valley. The movement of debris and floodwater affected communities downstream, including areas towards Juba, Kaningo and Lumley. Homes, roads and other infrastructure were damaged, and many families were displaced.

## Main contributing factors

- Heavy rainfall: Several days of intense rainfall saturated the soil and contributed to unstable slope conditions.

- Mountain slope conditions: The natural structure of the hillside and weaknesses in the underlying materials contributed to the collapse.

- Settlement in exposed areas: Homes and other development in vulnerable hillside and river-valley locations increased people's exposure.

- Flooding and drainage challenges: Heavy runoff and drainage difficulties contributed to flooding in surrounding communities.

## Impact on communities

The disaster affected thousands of people. Sierra Leone's 2017 Rapid Damage and Loss Assessment reported approximately 1,141 people dead or missing and around 6,000 people affected. Thousands were displaced, while many buildings and essential services were damaged. The disaster created serious challenges involving housing, public health, livelihoods and recovery.

The Government declared a state of emergency, and national and international organizations supported rescue operations, humanitarian assistance, health services and recovery activities.

# 3.2 .The August 2022 Freetown Floods and Landslides

In August 2022, Freetown experienced another period of persistent heavy rainfall, which caused flooding and landslides in several communities. Serious incidents were reported during the August–September 2022 disaster period, including flooding in low-lying neighborhood’s and landslides affecting settlements on or near steep hillsides.

Communities reported to have experienced flooding, landslides or related damage included Kanikay, Culvert, Kaningo, Tengbeh Town, Looking Town, Cassava Town and Brookfield. In Looking Town, a landslide affected two houses and resulted in deaths and injuries. Elsewhere, floodwater damaged homes and belongings, disrupted road travel and affected people's daily activities.

## Main contributing factors

- Persistent heavy rainfall: Continuous torrential rain increased surface runoff and caused water levels to rise.

- Drainage difficulties: Inadequate or obstructed drainage contributed to the accumulation of water in residential areas and along roads.

- Settlement in vulnerable locations: Some homes were located in low-lying areas or on steep hillsides, increasing exposure to flooding and landslides.

- Urban development challenges: Unplanned settlement and infrastructure limitations made some communities more vulnerable during heavy rainfall.

## Impact on communities

A joint assessment by the National Disaster Management Agency, Sierra Leone Red Cross Society and other humanitarian organizations reported that approximately 12,903 people, representing 1,817 households, were affected during the August–September 2022 disaster period. The assessment recorded eight deaths, 79 injuries and four people missing. Homes, household belongings and livelihoods were also affected.

The incident highlighted the continuing difficulties faced by communities living in areas exposed to flooding and landslides. It also showed how heavy rainfall can disrupt transportation, housing, education, business activities and access to essential services.

# 4. How These Incidents Support our SafePath Project

The two disasters provide a strong reason for proposing SafePath as a climate-action and disaster-preparedness system. The 2017 disaster demonstrates why monitoring rainfall, slope conditions and possible landslide risks is important. The 2022 incident demonstrates why communities also need timely flood information, accessible warnings and reliable emergency communication.

1. Weather monitoring: Collecting reliable rainfall and weather information.

2. Environmental monitoring: Considering river levels, slope conditions and community incident reports.

3. Risk identification: Analysing available information to identify possible hazards.

4. Authorised alerts: Preparing warnings for review and approval by responsible emergency authorities.

5. Emergency guidance: Providing information about verified shelters and approved routes.

6. Community communication: Supporting different communication channels so warnings can reach more people.

The incidents show that the need for disaster preparedness in Sierra Leone did not end after the 2017 Regent disaster. The 2022 floods and landslides further demonstrated the importance of continuous monitoring, public awareness and emergency response. SafePath is therefore proposed as a way to support these efforts through organized information and responsible communication. 

# 4.1 PROPOSED SOLUTION AND SYSTEM OVERVIEW

SafePath is a proposed multi-channel information system. It follows a cycle: collect data, validate it, analyse risk, prepare an alert, obtain authorised review, identify safe locations, communicate guidance and record the response.

![SafePath High-Level System Architecture](assets/safepath_system_architecture.png)

*Figure 1. High-level **SafePath** system architecture.*

## 4.2 Main Features of our system

- Weather and hazard monitoring receives forecasts and approved observations relating to rainfall, river levels, wind and other hazard indicators.

- Risk-level assessment: organises validated information into normal, watch, warning or emergency categories according to agency-approved rules.

- Early-warning messages: prepares concise messages in plain language and, where possible, relevant local languages.

- Safe-location directory: stores locations, capacity, accessibility information, contact details and verification dates for authorised shelters.

- Route guidance: proposes a route only when map, road and hazard information is sufficiently current; otherwise it tells users to follow official local instructions.

- Multiple communication channels: supports SMS, radio announcements, mobile notifications and community focal persons.

- Community feedback: allows authorised users to report blocked roads, changing conditions or shelter problems for verification.

- Administration and records: allows approved personnel to update information, review alerts and maintain an event history.

## 5. COMPUTATIONAL THINKING PROCESS

## 5.1 Decomposition

our problem was divided into smaller tasks: data collection, data validation, hazard analysis, alert preparation, human approval, safe-centre selection, route checking, message distribution and record keeping. Each task can be designed and tested separately.

## 5.2 Pattern Recognition

our system looks for combinations of indicators that may signal rising danger. For example, unusually heavy rainfall together with rising river levels may indicate an increased flood concern. Heavy rainfall combined with known slope vulnerability may indicate a need for landslide monitoring. These are design examples, not universal scientific rules.

## 5.3 Abstraction

Our system focuses on information needed for a decision: hazard type, location, observation time, data reliability, risk category, affected population, verified shelter status and safe route availability. It does not need unrelated personal details.

## 5.4 Decision-Making

 Our systems Decision-making structures determine whether data is valid, whether risk indicators require a higher alert level, whether an authorized warning is approved and whether a safe route can be identified. If reliable route information is unavailable, the system must not invent a route; it must direct users to follow official local instructions.

# 6. ALGORITHM DESIGN

1. Start the monitoring cycle.

2. Receive the latest approved weather forecast, rainfall observations, river-level readings, environmental reports and verified community reports.

3. Check each data item for source, time, location, completeness and duplication.

4. If critical data is missing or outdated, mark it as unreliable, request an update and avoid making a confident risk claim from that item.

5. Compare valid indicators with thresholds and guidance approved by qualified technical agencies.

6. Assign a provisional category: NORMAL, WATCH, WARNING or EMERGENCY.

7. Send the risk summary to an authorized disaster-management officer for review.

8. If the alert is rejected or needs more information, record the decision and continue monitoring.

9. If approved, create a public message with the hazard, location, time, risk category and action.

10. Retrieve verified shelters that are open, suitable and outside the affected hazard area.

11. Check road and route information. Exclude known blocked roads, flooded crossings and mapped hazard zones.

12. If a reliable route is available, provide it with the shelter details. If not, provide the shelter contact and tell people to follow official responders and local authorities.

13. Distribute the approved warning using available channels.

14. Record delivery results, feedback and any updates.

15. Repeat monitoring until the alert is cancelled or the incident is closed by authorized personnel.

16. Receive the affected area and hazard boundary from an authorized source.

17. Load the list of verified safe centers.

18. Remove centers that are closed, full, inaccessible or inside the affected hazard zone.

19. Check whether the remaining centers have suitable capacity and accessibility.

20. Use current road information to identify routes that avoid known hazard areas.

21. Rank suitable centers by safety status, accessibility and reasonable travel distance.

22. Show only verified options and the time at which the information was last checked.

23. If no safe option can be verified, do not recommend an unverified place; instruct users to follow local emergency authorities.

## 6.1 Risk Classification Table

The following categories demonstrate our system's logic only. Actual thresholds must be established, tested and approved by Sierra Leone's qualified meteorological, hydrological and disaster-management authorities. SafePath must not independently invent rainfall limits or claim that a disaster is certain.

| Category | Meaning in our proposed design | System response |
| --- | --- | --- |
| NORMAL | No current indicator meets the configured watch criteria. | Continue monitoring; show preparedness information. |
| WATCH | One or more indicators suggest that conditions may become hazardous. | Notify monitoring staff and share preparedness advice if authorized. |
| WARNING | Validated information indicates a significant potential danger to a defined area. | Request urgent authorized review; prepare targeted warning and shelter information. |
| EMERGENCY | An authorized agency confirms an immediate or active emergency. | Distribute approved emergency instructions and verified safe-location guidance. |

# 7. FLOW CHART FOR OUR SYSTEM SAFEPATH

![SafePath Flowchart](assets/safepath_flowchart.png)

# 8. PSEUDOCODE FOR OUR SYSTEM SAFEPATH

```text

Function Main

    Declare Boolean credibleHazard

    Output "Receive weather, rainfall, river-level and community data."

    Output "Check data source, time, location and completeness."

    Output "Process rainfall, river levels, slope and incident reports."

    Output "Is there credible hazard evidence? Enter True or False:"

    Input credibleHazard

    If credibleHazard

        Output "Classify risk level using approved agency guidance."

        Output "Trigger alert and inform relevant authorities, such as NEMA, NDMA and local protection teams."

        Output "Identify verified safe centres and safe evacuation routes."

        Output "Send alerts and instructions; advise people to move to safe areas."

        Output "Start site and route checks; maintain monitoring data."

    Else

        Output "Remain at GREEN level and continue monitoring."

        Output "Store data and update routine monitoring logs."

    End

    Output "All public warnings and evacuation instructions must be validated by authorized agencies."

End

```

# 9. MODULAR SYSTEM DESIGN

SafePath is divided into modules so that each part has a clear responsibility. This makes our design easier to understand, test, maintain and improve.

| Module | Purpose | Main input | Main output |
| --- | --- | --- | --- |
| 1. Data Collection | Receive weather, sensor and verified community information. | Forecasts, rainfall, river level, reports. | Raw data records. |
| 2. Data Validation | Check source, timestamp, location, completeness and duplication. | Raw data records. | Validated data and flagged records. |
| 3. Risk Analysis | Apply approved indicators and decision rules. | Validated data, risk guidance. | Provisional risk category. |
| 4. Alert Approval | Allow authorised personnel to review and approve warnings. | Risk summary, affected area. | Approved / rejected decision. |
| 5. Safe Centre Directory | Maintain verified shelter details and availability. | Centre records, capacity, status. | Suitable safe-centre list. |
| 6. Route Guidance | Check routes against known hazards and road status. | Centre list, map and hazard data. | Verified route or fallback guidance. |
| 7. Communication | Send approved messages through available channels. | Alert and guidance. | SMS, radio, app or community message. |
| 8. Administration & Reports | Manage access, records, feedback and performance. | User actions, delivery reports. | Audit log and summary reports. |

## 9.1 Module Interaction

The Data Collection Module passes information to Data Validation. Validated information moves to Risk Analysis. A provisional alert then goes to Alert Approval. Once approved, the Safe Centre Directory and Route Guidance Modules prepare location guidance. The Communication Module distributes the alert, while Administration and Reports stores the event and delivery information.

# 10. INPUT–PROCESSING–OUTPUT (IPO) DESIGN

| Input | Processing | Output |
| --- | --- | --- |
| Weather forecast, rainfall readings, river-level observations, location, time and verified reports. | Check approved source, freshness, completeness and location; remove duplicates. | Validated hazard information; flagged data-quality warnings. |
| Validated hazard indicators and agency-approved risk rules. | Compare indicators with approved criteria and assign provisional category. | NORMAL, WATCH, WARNING or EMERGENCY provisional status. |
| Provisional status, affected location and authorised officer decision. | Prepare alert and wait for authorised approval. | Approved alert or recorded rejection / request for more information. |
| Affected area, verified shelter records, shelter capacity and current road data. | Filter unsafe or unavailable centres; check routes against known hazard zones. | Verified shelter options and route guidance, or a safe fallback instruction. |
| Approved alert, user area and available communication channels. | Format simple messages and send via SMS, radio, app or community focal person. | Warning delivered; delivery status and acknowledgement. |
| Delivery reports, community feedback and incident updates. | Record, review and update information. | Event log, updated status and performance report. |

# 11. EXPECTED OUTPUTS AND SAMPLE SCENARIOS

## 11.1 Example Output: Heavy Rainfall Watch

| Field | Sample system output |
| --- | --- |
| Hazard | Heavy rainfall / possible local flooding |
| Area | Illustrative community area entered by authorized staff |
| Status | WATCH |
| Message | Heavy rainfall is being monitored. Avoid walking or driving through floodwater. Keep emergency contacts available and follow updates from local authorities. |
| Safe location | No evacuation center is recommended at WATCH level unless an authorized officer instructs otherwise. |

## 11.2 Example Output: Approved Flood Warning

| Field | Sample system output |
| --- | --- |
| Hazard | Flooding |
| Area | Area confirmed by the authorized emergency agency |
| Status | WARNING |
| Message | A flood warning has been issued for the named area. Move away from floodwater and follow the instructions of local emergency personnel. |
| Safe location | Verified Centre name and contact details, if confirmed open and suitable. |
| Route | Only a route checked against current road and hazard information; otherwise follow official responders. |
| Last updated | Date and time of the authorised update. |

## 11.3 Example Output: No Verified Route

If the system cannot confirm that a route is safe, it must not display a guessed direction. It should show: 'A safe route could not be verified. Follow instructions from local emergency authorities and community responders.' This fallback is an important safety feature.

## 11 User Inputs, System Processing and Expected Results

| User input | System processing | Expected result |
| --- | --- | --- |
| User selects community / location. | Match location to authorised risk information. | Relevant area status is displayed. |
| User chooses 'Find safe centre'. | Filter verified centres by status, capacity and hazard exposure. | List of verified options or a clear no-result message. |
| Community focal person submits a blocked-road report. | Record report and send it for verification. | Report appears as unverified until checked. |
| Officer reviews a draft alert. | Record approval or rejection and reviewer details. | Only approved public alerts are distributed. |

# 12. CONCLUSION

In conclusion, the SafePath – Smart Disaster Prediction and Emergency Guidance System is a proposed digital solution designed to address the need for better disaster preparedness, timely access to reliable information and improved communication between communities and emergency response organizations. Events such as the 2017 Regent landslide and flooding incidents in Sierra Leone demonstrate the importance of strengthening the way communities prepare for and respond to environmental hazards. These events remind us that disaster management should not only focus on responding after an emergency has occurred, but should also involve preparation, monitoring, public awareness and early warning.

The main purpose of SafePath is to support communities by providing a structured way of collecting, checking and analyzing weather and environmental information. Our proposed system considers important indicators such as rainfall, river levels, slope conditions and reported incidents. It then uses programmed conditions to help classify possible risk situations and prepare relevant information for review. One of its important features is the inclusion of authorized human approval before public warnings are issued. This is necessary because emergency information can influence people's decisions and safety. SafePath is therefore designed to support responsible decision-making rather than replace professional meteorologists, disaster-management agencies or emergency responders.

Another important part of the project is its proposed emergency guidance feature. By using information about verified shelters and approved routes, the system aims to help people access useful guidance during emergencies. It also considers different communication methods, including digital alerts, SMS, radio and community focal persons, depending on what is available. This approach recognizes that not everyone has reliable internet access or uses the same type of communication device. The system also highlights the importance of simple language, accessibility and community awareness so that emergency information can be understood by different groups of people.

Furthermore, SafePath supports Sustainable Development Goal 13: Climate Action, particularly the need to strengthen resilience and adaptive capacity to climate-related hazards and improve public awareness. Our project also demonstrates how technology can be used for public benefit.

In the long term, our group hopes that the SafePath concept can serve as a foundation for further research, development and collaboration with relevant institutions. With proper technical development, testing and responsible implementation, it has the potential to contribute to safer communities, stronger disaster preparedness and a more resilient Sierra Leone. This reflects the central message of the project: technology should not only make life easier; it should also help protect communities and prepare them for the challenges of the future.

# 13. REFERENCES

1.Government of Sierra Leone, World Bank, European Union, United Nations, & African Development Bank. (2017). Sierra Leone: Rapid damage and loss assessment of August 14th, 2017 landslides and floods. https://epa.gov.sl/wp-content/uploads/2021/12/Sierra-Leone-DaLA-report.pdf

2.United Nations Development Programme. (n.d.). Climate information and early warning systems. https://www.undp.org/sierra-leone/projects/climate-information-and-early-warning-systems

3.World Bank. (2024). Sierra Leone climate change and development report / climate change observed trends and projections. https://documents1.worldbank.org/curated/en/099070324142014317/pdf/P5019931ce169d0521969b1a7d8a9039ec5.pdf

4.United Nations. (n.d.). Goal 13: Take urgent action to combat climate change and its impacts. https://sdgs.un.org/goals/goal13

