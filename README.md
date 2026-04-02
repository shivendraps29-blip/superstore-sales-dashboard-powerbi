# superstore-sales-dashboard-powerbi
Power BI dashboard on Superstore Sales dataset — Sales by  Ship Mode, Sub-Category, Segment &amp; Payment Mode with  region slicer and state-wise map across 5 report pages.


# 🛒 Superstore Sales Dashboard | Power BI Project

## About This Project

This was my first end-to-end Power BI project. The dataset 
is the classic Superstore Sales dataset — used it because 
it's rich enough to practice multiple types of visuals 
and slicers without the data being too complex to 
understand at the start.

The goal was to build a dashboard that gives a clear 
picture of where sales are coming from — by shipping 
method, product sub-category, customer segment, payment 
mode and geography — all filterable by region using 
a slicer.

---

## Report Structure

The workbook has 5 pages:

**Objective** — an intro page explaining what the 
dashboard is built to answer and the business context 
behind it.

**Report 1** — the main analysis page with all the 
core charts. This is where most of the work is.

**Report 2** — a geographic view using a map visual 
plotted by State to show regional sales distribution 
across the US.

**Description** — notes on the dataset, what each 
column means and how the data is structured.

**Learning** — personal notes on what I learned 
building this — DAX concepts, visual choices and 
things I would do differently next time.

---

## Visuals Built

**Sales by Ship Mode** — clustered bar chart showing 
which delivery method (Standard Class, Second Class, 
First Class, Same Day) generates the most sales. 
Standard Class dominates by a significant margin.

**Sales by Sub-Category** — clustered bar chart 
breaking down sales across product sub-categories. 
Phones, Chairs and Binders tend to be the top 
performers in this dataset.

**Sales by Category** — clustered bar chart for 
the three main categories: Technology, Furniture 
and Office Supplies.

**Sales by Segment** — donut chart splitting 
revenue between Consumer, Corporate and Home Office. 
Consumer segment typically leads at around 50%.

**Sales by Payment Mode** — donut chart showing 
how customers pay — useful for understanding 
whether the business is cash, card or 
online payment driven.

**State Map** — map visual on Report 2 plotting 
sales by state across the US, giving a geographic 
picture of where the business is concentrated.

**KPI Cards** — summary cards showing key 
top-line numbers at a glance.

**Region Slicer** — filters all visuals on the 
page simultaneously by East, West, Central or 
South region. This was the most useful interactive 
element for comparing regional performance.

---

## Dataset

- **Name:** SuperStore Sales Dataset
- **Entity used:** SuperStore_Sales_Dataset
- **Columns analyzed:** Sales, Profit, Quantity, 
  Category, Sub-Category, Ship Mode, Segment, 
  Payment Mode, Region, State

---

## What I Was Figuring Out While Building This

The slicer and cross-filtering behavior was the 
thing that took the most time to get right. 
When you have multiple charts on one page and 
you want a region slicer to filter all of them 
together — the visual interactions setting 
in Power BI is something you have to set 
manually for each chart pair, which wasn't 
obvious at first.

The map visual also needed the State column 
to be correctly categorized as a geographic 
field in the data model — Power BI doesn't 
always detect this automatically depending 
on how the column is named.

---

## Tools Used

- **Power BI Desktop** — data modeling, 
  DAX measures, all visuals and dashboard design
- **Superstore Sales Dataset** — standard 
  retail dataset widely used for BI practice

  ## Screenshots

  <img width="1316" height="749" alt="Screenshot 2026-04-02 052641" src="https://github.com/user-attachments/assets/487d5704-04ca-45f2-950f-31e48043cba5" />

  <img width="1267" height="723" alt="Screenshot 2026-04-02 052653" src="https://github.com/user-attachments/assets/4e893206-41e9-4235-b123-eef7dd8b8b6f" />
