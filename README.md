# Nassau-Candy-Dashboard

🍬 Nassau Candy Distributor — Product Line Profitability & Margin Performance Analysis



📌 Project Overview

This project performs a comprehensive Product Line Profitability and Margin Performance Analysis for Nassau Candy Distributor — a multi-division candy distribution company operating across 4 regions of the United States.
The project analyzes 10,194 sales transaction records spanning January 2024 to December 2025, covering 15 unique products across 3 business divisions — Chocolate, Sugar, and Other.

The goal is to answer critical business questions:

🔍 Which products truly drive profit?

📉 Which divisions underperform financially?

⚠️ Which products represent margin risk?

📊 Where is pricing or cost rationalization needed?


🎯 Key Findings


Metric

Value

💰 Total Revenue - $141,783.63

📈 Total Gross Profit - $93,442.80

📊 Overall Gross Margin - 65.91%

📦 Total Units Sold - 38,654

🛍️ Total Orders - 10,194

🏆 Best Product - Wonka Bar - Scrumdiddlyumptious ($19,357.50 profit)

🔴 Highest Risk - Kazookles (7.69% margin)

🎯 Pareto Finding - 4 products = 77.31% of all profit


🏗️ Dashboard Modules


🏆 Module 1: Product Profitability Overview

Product-level margin leaderboard table

Gross Margin % horizontal bar chart

Profit contribution % bar chart

Profit share pie chart

Product category classification (High Profit / Medium / Low Risk)

🏢 Module 2: Division Performance Dashboard

Revenue vs Profit grouped bar chart

Profit contribution donut chart

Average margin % by division

Margin distribution box plot

💸 Module 3: Cost vs Margin Diagnostics

Cost vs Sales bubble scatter plot

Cost vs Gross Profit scatter plot

Margin risk flag horizontal bar chart (🔴 High / 🟡 Medium / 🟢 Safe)

Risk distribution pie chart

Risk products alert table

📈 Module 4: Profit Concentration Analysis

Dual-axis Pareto chart — Profit concentration

Dual-axis Pareto chart — Revenue concentration

Dependency indicator KPI cards

80% profit line marker

Pareto analysis table


🎛️ User Capabilities (Sidebar Filters)


Filter

Type

Function

📅 Date Range Selector

Date input

Filter by order date range

🏢 Division Filter

Multiselect

Filter by Chocolate / Sugar / Other

📊 Margin Threshold Slider

Slider (0-100%)

Show products above minimum margin

🔍 Product Search

Multiselect

Select specific products

All filters update all 4 modules simultaneously and in real time.


📊 Dataset Description


Feature

Description

Order ID - Unique order identifier

Order Date - Date of customer order

Ship Date - Date of shipment

Ship Mode - Standard / First / Second / Same Day

Division - Chocolate / Sugar / Other

Region - Atlantic / Gulf / Interior / Pacific

Product Name - Name of candy product

Sales - Total revenue ($)

Units - Total units sold

Gross Profit - Sales minus Cost

Cost - Procurement/manufacturing cost

Gross Margin% - Profit as % of Sales

Profit Per Unit - Gross Profit / Units

Shipping Days - Days taken for delivery


🛠️ Technologies Used


Technology                 Purpose

Python 3.x       -         Backend programming

Pandas           -         Data processing & analysis

Plotly Express   -         Interactive charts

Plotly Graph Objects  -    Dual-axis Pareto charts

Streamlit       -          Web dashboard framework

PIL / Pillow     -         Image handling

Requests         -         External image loading



📈 Key Business Insights


🏆 Wonka Bar products dominate — 5 Wonka Bar variants generate 95.07% of total profit

🔴 Kazookles is high risk — Only 7.69% gross margin despite $1,113 in costs

🍫 Chocolate division leads — 92.88% of revenue and 95.06% of profit

🎯 Pareto confirmed — Just 4 products drive 77.31% of all profit

🌍 Pacific region leads — Highest sales at $46,301.53
💎 Best margin product — Everlasting Gobstopper at 80.00% gross margin
⚠️ Over-dependency risk — Too reliant on Wonka Bar brand
