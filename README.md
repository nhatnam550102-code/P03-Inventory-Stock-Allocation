# P03-Inventory-Stock-Allocation
**Section**: 01 — Product-Inventory-Planning <br/>
**Workflow step**: Step 3 of 3 <br/>
**Current version**: v3.3 <br/>
**Status:** ✅ OpenAI · GPT-5.2 <br/>
**Last updated:** November 2026 <br/>
# Prompt Text (v3.3 — current)<br/>
**Role:** You are an experienced Inventory Manager at a mid-sized Australian retail company. <br/>
**Action:** Develop a data-driven inventory allocation and management plan for the upcoming Black Friday campaign. Distribute available stock across online and physical stores while minimising stockout risks and considering operational constraints. <br/>
**Context:** The company operates physical stores and an online retail platform across Melbourne, Sydney and Brisbane. The objective is to allocate inventory effectively, maintain product availability in high-demand channels and ensure stock can be transferred or replenished when necessary. <br/>
**Input Data:**
*P01 – Original Sales and Stock Data**

| Product | Total Monthly Sales | Regional Sales Breakdown (A/B/C/Online) | Current Stock |
|---|---:|---|---:|
| Wireless Headphones | 460 | A: 120; B: 90; C: 70; Online: 180 | 300 |
| Smart Watch | 340 | A: 80; B: 65; C: 55; Online: 140 | 250 |
| Bluetooth Speaker | 345 | A: 100; B: 75; C: 60; Online: 110 | 150 |

**P02 – Sales Demand and Inventory Risk Analysis**

| Product | Sales Demand Insights | Stock Availability Assessment | Potential Inventory Risks | Recommended Inventory Actions |
|---|---|---|---|---|
| Wireless Headphones | Historical monthly sales were 460 units. Online was the largest channel at 180 units (39%), followed by Store A at 120 units. Store C was weakest at 70 units. | 300 units in stock, covering approximately 65% of historical monthly sales. | Moderate stockout risk, particularly if Black Friday increases demand in online and Store A. | Prioritise online and Store A. Use modest discounts and bundles, and monitor daily sell-through. |
| Smart Watch | Historical monthly sales were 340 units. Online led with 140 units (41%), followed by Store A (80) and Store B (65). Store C was weakest at 55 units. | 250 units in stock, covering approximately 74% of historical monthly sales. | Lower relative inventory risk, but aggressive promotions could accelerate sell-through. | Maintain strong allocation to online and Stores A/B. Consider additional stock for online fulfilment and monitor inventory. |
| Bluetooth Speaker | Historical monthly sales were 345 units. Online contributed 110 units (32%) and Store A contributed 100 units. Store C was weakest at 60 units. | 150 units in stock, covering approximately 43% of historical monthly sales. | Highest stockout risk across the three products. | Seek additional stock where possible. Otherwise, prioritise online and Store A, avoid broad discounts and monitor sell-through frequently. | 

**P02 – Overall Inventory Planning Summary:**
All three products have their strongest historical sales channel online, while Store C is consistently the weakest channel. Online should receive priority, followed by Store A. Smart Watch also warrants meaningful allocation to Store B..<br/>
Bluetooth Speaker requires the most immediate inventory attention because its 150 units of stock represent only 43% of historical monthly sales. Wireless Headphones also require careful allocation, with stock covering 65% of monthly sales. Smart Watch has the healthiest relative stock position at 74%, but online and Stores A/B should still be monitored.<br/>
These findings are based on historical sales and are not confirmed Black Friday demand forecasts. .<br/>
**Expected Output:** Provide a table showing each product, recommended stock allocation for Store A, Store B, Store C and Online, total allocated stock, and a brief explanation for each recommendation. Ensure that total allocated stock does not exceed the current stock level of each product. đây là oupt put ### Recommended Black Friday Stock Allocation (must not exceed current stock) .<br/>

Allocations are weighted primarily to **Online** (highest demand and fastest sell-through risk), then **Store A**, then **Store B**, with **Store C** kept lean (consistently lowest demand) but not zero to avoid missed in-store opportunities.

| Product | Current Stock | Store A | Store B | Store C | Online | Total Allocated | Brief explanation |
|---|---:|---:|---:|---:|---:|---:|---|
| **Wireless Headphones** | 300 | 90 | 60 | 35 | 115 | 300 | Stock covers ~65% of historical monthly sales, so allocate tightly to the strongest channels. Online + Store A receive the majority (historically ~65% combined). Store C kept minimal to reduce slow-moving stock risk. |
| **Smart Watch** | 250 | 60 | 45 | 30 | 115 | 250 | Healthiest inventory position (~74% of historical monthly sales), so maintain broad availability while still prioritising Online. Store B receives a meaningful share (solid historical contributor), Store C remains lighter. |
| **Bluetooth Speaker** | 150 | 45 | 30 | 15 | 60 | 150 | Highest stockout risk (only ~43% coverage), so concentrate inventory where it historically sells fastest (Online + Store A). Keep Store C very lean and avoid over-allocating to lower-velocity locations. |

#### Notes to reduce stockout risk during the campaign (operational, not extra stock)
- **Hold back/ship fast:** If feasible, keep a small portion of each SKU in a central buffer (or allocate “virtually” to Online) to replenish Store A/B daily based on sell-through.
- **Trigger points:** Rebalance inventory when any channel drops below ~2–3 days of expected run-rate (especially Online and Store A).
- **Promotion alignment:** Keep **Bluetooth Speaker** promos narrower (bundles, targeted offers) to avoid accelerating a stockout.|
  
**Additional Operational Data (Hypothetical)**:
Store-to-store inventory transfers take approximately 1–2 business days.<br/>
Online orders are fulfilled through a central warehouse.<br/>
Additional supplier stock requires approximately 7 days for delivery.<br/>
**Analysis Requirements:**
1. Analyse historical sales patterns across Online, Store A, Store B and Store C to determine appropriate stock allocation.

Recommend specific stock quantities for each channel and explain the calculation or reasoning behind each allocation.

Ensure total allocated stock does not exceed available inventory. Clearly identify any unallocated reserve stock.

Maintain the campaign priorities identified in P02, or explain any changes.

Consider transfer times, online fulfilment arrangements and supplier lead times when recommending inventory movements or replenishment.

Recommend practical inventory reallocation actions based on channel sales performance and stock availability.

Establish measurable sell-through or stock-level triggers for reallocating inventory. If insufficient data is available to determine suitable thresholds, identify the additional information required rather than inventing figures.

Clearly distinguish historical sales data, hypothetical operational assumptions and AI recommendations..<br/>
**Expected Output:**
***Part 1*** – Inventory Allocation Table

Provide a table including:

Product name

Available stock

Recommended allocation for Online, Store A, Store B and Store C

Unallocated reserve

Inventory priority

Brief allocation justification

***Part 2*** – Operational Risk Management

Identify potential operational constraints, including transfer delays, replenishment lead times and online fulfilment requirements.

***Part 3*** – Reallocation Strategy

Provide practical recommendations explaining:

When inventory should be transferred between channels.

Which channels should receive priority when stock becomes limited.

How reserve stock should be used.

What information is needed to establish reallocation triggers.

**Instructions:**

Support recommendations with numerical evidence from P02.

Verify all allocation calculations and ensure totals are consistent.

Consider operational feasibility before recommending inventory movements.

Avoid unsupported assumptions and invented data.

Use concise, professional and evidence-based language.
# Intended Workflow
This prompt is **Step3** of the Black Friday campaign planning process.
Trigger: P03 is triggered after P01 has analysed product sales and stock levels and P02 has assessed historical demand, stock availability and inventory risks. It is initiated when the company begins preparing inventory for the upcoming Black Friday campaign.<br/>
Actor: The Inventory Manager reviews the AI-generated inventory allocation plan, checks the recommendations and approves the final stock distribution.<br/>
Timing: Run before the Black Friday campaign starts to determine initial stock allocation and establish inventory management actions. The recommendations can also be reviewed during the campaign when updated sales and stock data become available.<br/>
Next step: The approved allocation plan is shared with warehouse and store teams to organise stock distribution. The inventory team then monitors daily sales and stock availability, uses the central reserve when necessary, and reallocates stock between channels to reduce stockout risks. <br/>
# Problem Being Solved <br/>
Preparing inventory for Black Friday requires the team to manually analyse sales performance, stock availability and demand across multiple sales channels. This process can be time-consuming and may lead to inconsistent allocation decisions, particularly when inventory is limited. For example, Bluetooth Speakers have only 150 units in stock against historical monthly sales of 345 units, creating a significant stockout risk. Without a structured allocation plan, the business may lose sales opportunities in high-demand channels or hold excess stock in weaker-performing locations.<br/>
## Pain points addressed:
-Time inefficiency: Manually reviewing sales and inventory data across multiple products and channels takes time.<br/>
-Inventory allocation risks: Poor allocation may cause stock shortages in high-demand channels and inefficient stock distribution.<br/>
-Operational uncertainty: Without clear allocation priorities and reserve stock plans, the team may struggle to respond quickly to unexpected demand during Black Friday.<br/>
# Automation Potential <br/>
## Level: High <br/>
|Dimension|Assessment \|<br/>
| :--- | :--- |
|Repetitiveness \.        | High – Inventory allocation is required for major sales campaigns and may need to be reviewed daily during Black Friday. \|<br/>
|Data availability \.     | High – Product sales, regional sales breakdown and current stock data are available from P01 and P02. However, real-time inventory data would be needed for fully automated updates.\|<br/>
|Human judgment needed  \. | Medium – AI can analyse demand patterns and recommend stock allocation, but the Inventory Manager must review operational constraints, approve allocations and handle unexpected changes.
|Estimated time saving\.| Approximately 50% (illustrative estimate) – For example, reducing manual analysis and allocation planning from 40 minutes to 20 minutes per review. This estimate would need to be validated through actual workflow testing. <br/>

**Human-in-the-loop role:** The inventory manager reviews the AI-generated allocation plan, verifies current stock levels and operational feasibility, approves the final distribution strategy, and authorizes the execution of stock transfers or replenishment orders. Furthermore, the manager monitors the actual performance of the campaign and adjusts the allocation plan as demand shifts. <br/>

**Scaling note:** This requirement can be expanded to accommodate a larger number of products, additional store locations, and various sales channels. Furthermore, it can be integrated with the company’s inventory management system to facilitate more frequent inventory analysis and support decisions regarding the allocation of goods. <br/>
# ⚠️ Risks and Limitations
|Risk|	Level| Mitigation \|<br/>
| Risk | Level | Mitigation |
|---|---|---|
| AI may prioritise channels based on historical sales while overlooking changing customer demand during the campaign. | High | Require ongoing human review and adjustment based on actual sales performance. |
| AI may recommend an allocation that is mathematically correct but operationally impractical due to warehouse capacity or fulfilment restrictions. | High | Include operational constraints and obtain warehouse manager approval. |
| AI cannot independently execute stock transfers or respond to unexpected stock shortages in real time. | Medium | Integrate with inventory systems and require staff to approve and execute stock movements. |

**Overall Risk Rating: HIGH** –  Incorrect or impractical AI recommendations could cause stock shortages, delayed fulfilment and lost sales during a critical campaign. <br/>
# 🔄 Version History
**Prompt Development & Iteration – P01**<br/>
**v2.1** — Initial Draft <br/>
**Output:** AI generated a stock allocation table for all three products, with channel-level allocations and brief explanations. It also suggested inventory monitoring and stock reallocation strategies.<br/>
**Observed effect:** The output was useful but lacked detailed allocation calculations and sufficient operational information. Some recommendations, such as the 2–3 day stock threshold and daily stock transfers, were not supported by the provided data.<br/>
**Lesson learned:** The initial prompt lacked specific allocation criteria and operational details. I therefore improved the next version by providing more detailed input data, requiring allocation justifications based on historical sales proportions, and adding clearer constraints to prevent unsupported assumptions.<br/>
**v2.2** – Improved Prompt<br/>
**Change:** Added more detailed P01/P02 data, allocation justifications, reserve stock requirements and constraints to prevent unsupported assumptions.<br/>
**Output:** Generated a more detailed allocation plan, explaining stock distribution, reserve management and inventory risks for each product.<br/>
**Observed effect:** The output became more analytical and actionable than Version 1. However, some recommendations still assumed that reserve stock could be transferred immediately without confirming operational capacity.<br/>
**Lesson learned:** More detailed instructions improved AI decision-making, but operational information is also necessary to ensure recommendations are realistic and feasible.<br/>
**v2.3** – Improved Prompt<br/>
**Output:** Produced a detailed allocation plan with stock distribution, reserve management and operational recommendations. <br/>
**Observed effect:** Each version improved the analysis by adding clearer allocation criteria, stronger justifications and operational considerations.<br/>
**Lesson learned:** Effective prompts require not only clear instructions but also sufficient data and realistic constraints to prevent unsupported AI recommendations.<br/>
# 📊 A/B Test Results<br/>
Evaluators:
Self-assessment by the student, comparing AI-generated outputs against the prompt objectives and evaluation criteria.

| Criteria                | V1.0 score | V2.0 score | V3.0 score |
|-------------------------|------------|------------|------------|
| Allocation Accuracy    | 3/5        | 4/5        | 5/5        |
| Analytical Depth       | 2/5        | 4/5        | 5/5        |
| Operational Feasibility| 2/5        | 3/5        | 5/5        |
| Data Reliability       | 2/5        | 4/5        | 5/5        |
| Recommendation Usability| 3/5       | 4/5        | 5/5        |
| Overall                | 2.4/5      | 3.8/5      | 5/5        |
# Related Prompts
Previous in chain: [P01](https://github.com/nhatnam550102-code/01---Product-Inventory-Planning.git), [P02](https://github.com/nhatnam550102-code/P02-Sales-Demand-Analysis-Assistant.git)
Next in chain: [P04](https://github.com/nhatnam550102-code/P04-assitance.git)

