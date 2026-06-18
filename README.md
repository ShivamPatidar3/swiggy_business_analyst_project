# 🍽️ Swiggy Business Analyst Project

Hey! This is a project I built while learning Power BI — I wanted to go a step beyond just making charts and actually turn it into something that *looks* like a real product dashboard, not just a default report. So I styled it with a dark, Netflix-inspired theme (black background, red accents, clean white text) instead of the usual white Power BI look.

It's based on Swiggy food delivery data and digs into revenue, orders, restaurant performance, and customer behavior.

## 📊 What the dashboard covers

- **Total Revenue:** $165M across **200K orders**
- **Revenue per restaurant:** ~2.93K average
- **Order status split:** 80% Delivered, ~10% Cancelled, ~10% Delayed
- **City-wise performance:** BTM leads with $7.9M in revenue, followed by Koramangala 5th Block and HSR
- **Top restaurants:** Cafe Coffee Day, Onesta, and Empire Restaurant top the revenue charts
- **Customer type breakdown:** New customers drive the most orders (45K), followed by Returning (37K) and Premium (9K)
- **Revenue vs Rating vs Cost:** a bubble chart showing how pricing tier (Budget/Mid-Range/Premium) relates to ratings and revenue

## 🖼️ Preview

![Dashboard Preview](Swiggy%20analysis%20project/swiggy_dashboardpreview.png)

More screenshots of the build process are in the `swiggy report_preview` folder.

## 📁 What's in this repo

| File | What it is |
|------|-----------|
| `swiggy analysis report.pbix` | The full Power BI report — open this in Power BI Desktop to explore it yourself |
| `dataset.xlsx` | The raw data used to build the report |
| `CALCULATED COLUMNS AND MEASURES` | The DAX formulas/measures I created for the analysis |
| `swiggy_dashboardpreview.png` | A snapshot of the final dashboard |
| `swiggy report_preview/` | Screenshots taken along the way |

## 🛠️ Tools used

- Power BI Desktop & Power BI Service
- DAX for calculated columns and measures
- A custom dark theme (JSON) for the Netflix-style look

## 💭 Why I built this

I wanted hands-on practice with real-world style business data — revenue trends, customer segmentation, order patterns — and to push myself on the design side too, since most beginner dashboards stop at "functional" and don't think about how it actually *looks*. This was as much a design exercise as an analytics one.

## 🚀 What I'd add next

- Drill-through pages for individual restaurants
- A delivery time / SLA analysis
- Mobile-optimized layout

---

Feel free to open the `.pbix` file in Power BI Desktop to explore the visuals and DAX yourself!
