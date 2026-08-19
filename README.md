# : E-commerce Checkout & Inventory Sync Redesign

**Role:** Business Analyst  
**Focus:** Process Redesign, Root Cause Analysis, API Requirements, Lifecycle Traceability  

## 📌 Executive Summary
A local marketplace was experiencing a 68% cart abandonment rate and receiving 40+ customer complaints monthly regarding orders placed for items that were actually out of stock. 

While the initial business request focused on reducing "checkout friction," my process mapping and root-cause analysis revealed a more fundamental architectural issue: **the website relied on a nightly batch synchronization for inventory.** This created a latency window where online stock counts became inaccurate, leading to overselling, post-payment cancellations, and severe customer trust issues.

This project outlines the redesign of the checkout flow, replacing the batch job with a **Real-Time API Double-Check Pattern** (validating inventory at both *Add-to-Cart* and *Checkout* stages) to eliminate overselling and logically reduce cart abandonment.

---

## 🎯 Target Business Impact

| Metric | Before Redesign | Target (Post-Launch) |
| :--- | :--- | :--- |
| **Cart Abandonment** | 68% | 58-60% |
| **Oversell Complaints** | 40+ per month | < 5 per month |
| **Inventory Accuracy** | 24-hour Latency (Nightly) | Real-Time |
| **Refund Processing** | Heavy Manual Intervention | Largely Automated / Avoided |
