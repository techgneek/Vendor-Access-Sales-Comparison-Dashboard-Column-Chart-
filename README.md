# 📊 Splunk Lab - Charts and Graphs Using SPL (Splunk Query Language)

This repository showcases my hands-on Splunk labs, where I worked with **SPL (Search Processing Language)** queries, different indexes, and visualizations to aggregate and analyze data.  

The goal of these labs is to demonstrate how raw machine data can be transformed into **actionable insights** through dashboards, charts, and maps.

---

## 🔹 L1S1 – Comparing Web Purchases vs Vendor Sales  

**Query:**  
```spl
(index=web sourcetype=access_combined action=purchase status=200) 
OR (index=sales sourcetype=vendor_sales) 
| timechart span=1h count by sourcetype
````

**Explanation:**

* Pulls successful purchase events (`status=200`) from **web logs**.
* Joins with **vendor sales** data.
* Aggregates hourly counts by `sourcetype`.

**Visualization:**

* **Column Chart** comparing `access_combined` (web purchases) vs `vendor_sales`.
* Helps analyze trends across **two sales channels**.

<img width="1497" height="901" alt="Splunk Lab 1" src="https://github.com/user-attachments/assets/9b3683ea-8ef2-4822-97fc-54d98f6fac0f" />

---

## 🔹 L1S2 – Renaming for Business Context

**Query:**

```spl
(index=web sourcetype=access_combined action=purchase status=200) 
OR (index=sales sourcetype=vendor_sales) 
| timechart span=1h count by sourcetype 
| rename vendor_sales as retailSales, access_combined as webSales
```

**Explanation:**

* Same aggregation as L1S1, but renames fields.
* `webSales` = website sales, `retailSales` = vendor sales.

**Visualization:**

* **Column Chart** with **business-friendly labels**.
* Easier for stakeholders to interpret results.

<img width="1494" height="898" alt="Splunk Lab 2" src="https://github.com/user-attachments/assets/5d43818e-d3f0-47d3-8227-d12056fdd9c8" />

---

## 🔹 L1S3 – Failed Authentication Trend

**Query:**

```spl
index=security sourcetype=linux_secure fail* 
| timechart span=1d count by sourcetype 
| rename linux_secure as failures 
| trendline sma2(failures) as trend
```

**Explanation:**

* Tracks Linux authentication failures (`fail*`).
* Displays **daily totals** and applies a **moving average trendline**.

**Visualization:**

* **Line chart** showing both raw failures and smoothed trend.
* Helps detect **brute-force login attempts or anomalies**.

<img width="1494" height="899" alt="Splunk Lab 3" src="https://github.com/user-attachments/assets/d6b227e8-5040-409f-8a77-88a3dbee0fca" />

---

## 🔹 L1S4 – Strategy Game Sales (Single Value KPI)

**Query:**

```spl
index=sales sourcetype=vendor_sales categoryId="STRATEGY" 
| timechart span=1d count
```

**Explanation:**

* Filters for **strategy game sales**.
* Aggregates sales by day.
* Displays **single-value KPI** with trend compared to the previous day.

**Visualization:**

* Shows quick **daily performance snapshot** (e.g., 98 sales, ↓35 from previous day).

<img width="1495" height="900" alt="Splunk Lab4" src="https://github.com/user-attachments/assets/c49ad4ee-b0bd-45f0-a555-17f7597cb368" />

---

## 🔹 L1S5 – Vendor Sales by State

**Query:**

```spl
index=sales sourcetype=vendor_sales VendorID>3000 
| chart count by VendorStateProvince 
| geom geo_us_states VendorStateProvince, count, featureCollection
```

**Explanation:**

* Filters vendor sales where `VendorID > 3000`.
* Groups by U.S. state.
* Uses geographic overlay to show **regional sales density**.

**Visualization:**

* **Choropleth Map** of sales by state.

<img width="1496" height="899" alt="Splunk Lab 5" src="https://github.com/user-attachments/assets/ca57e25e-e0f0-4e1a-9027-3cfe75265f70" />

---

## 🔹 L1S6 – Product Sales by Client Location

**Query:**

```spl
index=web sourcetype=access_combined action=purchase status=200 sale_price=* 
| iplocation clientip 
| geostats globallimit=0 count by product_name
```

**Explanation:**

* Maps **client IPs** to geographic locations.
* Counts sales by `product_name`.

**Visualization:**

* **Cluster Map with pie charts** showing product distribution per region.
* Useful for spotting **regional demand patterns**.

<img width="1495" height="899" alt="Splunk Lab 6" src="https://github.com/user-attachments/assets/158adefa-1d54-4ff3-bebd-35e3284c665d" />

---

## 🔹 L1S7 – Retail Events by Country

**Query:**

```spl
index=sales sourcetype=vendor_sales 
| stats count as "Retail Events" by VendorCountry 
| appendpipe [ stats sum("Retail Events") as "Retail Events" | eval VendorCountry="Total" ]
```

**Explanation:**

* Counts retail events by country.
* Adds an overall **Total row** using `appendpipe`.

**Visualization:**

* **Table format** for easy comparison.
* Great for **regional sales reporting**.

<img width="1496" height="900" alt="Splunk Lab 8" src="https://github.com/user-attachments/assets/b515906f-06b3-4277-9f53-bec13292fa7d" />

---

## 🔹 LX1 – Internet Usage by Location

**Query:**

```spl
index=network sourcetype=cisco_wsa_squid usage!=Business 
| chart count over location by usage
```

**Explanation:**

* Excludes business-related traffic.
* Breaks down traffic into **personal, borderline, unknown, and violation**.

**Visualization:**

* **Pie charts per location** (Boston, London, San Francisco).
* Provides visibility into **non-business internet usage**.

<img width="1494" height="899" alt="Splunk Lab 7" src="https://github.com/user-attachments/assets/74a80364-e179-45f2-8fc6-0e24a648f8eb" />

---

## ✅ Key Takeaways

* **Timechart & Trendlines** → Spot anomalies in authentication or sales patterns.
* **Charts & Tables** → Summarize business insights (e.g., regional sales).
* **Maps (Choropleth & Cluster)** → Show **where activity is happening**.
* **Single Value KPIs** → Deliver **quick business health metrics**.
* **Renaming Fields** → Makes dashboards **business-readable**, not just technical.

---

## 📌 How to Use This Repo

* Each folder contains SPL queries and screenshots.
* Queries are reusable — copy into your **Splunk Search & Reporting app**.
* Screenshots show both **raw statistics** and **visualizations**.

---

## 🚀 Next Steps

I will expand this portfolio with:

* **Custom Splunk dashboards** for SOC analysis.
* **Alerts & scheduled reports** for proactive monitoring.
* **Integration with security data (Linux auth logs, web server logs)**.

