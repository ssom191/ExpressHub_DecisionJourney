# 📦 Supply Chain Network Optimisation & Express Hub Strategy

## Overview

A supply chain analytics and network optimisation project focused on evaluating whether a centralized Express Hub model could reduce freight costs while maintaining high service levels across a global distribution network.

Using FY2023 operational data, the project combined simulation modelling, inventory policy analysis, and scenario testing to evaluate how different hub configurations, replenishment strategies, and safety stock policies influence network cost, freight dependency, and operational resilience.

The analysis was conducted as part of an industry-facing capstone project within the healthcare manufacturing and distribution sector. All company-specific identifiers, operational details, and datasets have been anonymised due to confidentiality requirements.

---

## Business Challenge

The existing supply chain network relied heavily on direct factory-to-office replenishment using both sea and air freight.

While the model provided flexibility, urgent replenishments created significant dependency on air freight:

* air freight represented only a small percentage of shipment volume
* but contributed disproportionately to total freight costs

The project aimed to answer a central strategic question:

> Can a centralized regional Express Hub reduce network cost and air freight dependency while maintaining target service levels?

---

## Objectives

* Evaluate the feasibility of a centralized Express Hub network
* Reduce freight cost while maintaining service reliability
* Compare baseline and hub-based replenishment models
* Optimise inventory and replenishment policies
* Analyse trade-offs between cost, service level, and warehouse utilisation

---

## Supply Chain Context

The network consisted of:

* multiple manufacturing plants
* regional sales offices
* sea, air, and truck freight lanes
* weekly replenishment cycles
* rolling forecast and safety stock policies

The proposed Express Hub model introduced:

* centralized replenishment consolidation
* truck-based urgent replenishment
* reduced reliance on expensive air freight
* improved inventory responsiveness across the network

---

## Analytical Approach

### Data Preparation

The project integrated multiple operational datasets, including:

* weekly sales data
* rolling forecasts
* freight costs and lead times
* product volume data
* warehouse capacity data
* transit lane information

Key preparation steps included:

* data cleaning and restructuring
* merging operational datasets
* exploratory data analysis
* relationship and trend analysis
* inventory and replenishment modelling

---

## Modelling & Simulation

A tick-based weekly simulation model was developed to replicate real-world replenishment behaviour across the supply chain network.

### Simulation Features

* deterministic lead times
* weekly replenishment logic
* rolling forecast integration
* inventory pipeline modelling
* safety stock adjustments
* freight utilisation tracking
* warehouse capacity analysis

The simulation compared:

* the existing decentralized network
* multiple centralized hub candidates
* different inventory policy configurations

Scenario testing was performed using varying inventory control parameters to evaluate cost-service trade-offs and network robustness.

---

## Key Insights

* A centralized Express Hub model demonstrated strong potential to reduce air freight dependency while maintaining target service levels.
* One hub configuration consistently emerged as the most cost-efficient option across multiple simulation scenarios.
* Freight cost reductions were achieved without requiring additional warehouse capacity.
* Inventory policy adjustments significantly influenced both freight efficiency and service reliability.
* Product demand and shipment volume were highly concentrated across a small number of operational lanes and material groups.
* The simulation framework demonstrated that strategic inventory positioning can improve both cost efficiency and operational resilience.

---

## Strategic Recommendations

### Express Hub Implementation

* Implement a phased rollout of the centralized hub model
* Reduce dependency on urgent air freight replenishment
* Use truck-based replenishment for regional responsiveness

### Inventory Optimisation

* Continuously refine safety stock policies across hub and non-hub locations
* Improve forecast availability and replenishment visibility

### Long-Term Network Strategy

* Expand scenario testing using future operational datasets
* Incorporate additional variables such as holding costs and dynamic demand behaviour
* Continue evaluating network resilience under changing operational conditions

---

## 🛠️ Tools & Techniques

<p align="left">
  <img src="https://img.shields.io/badge/Supply%20Chain-Network%20Optimisation-blue?style=for-the-badge" />
  <img src="https://img.shields.io/badge/Simulation-Modelling-orange?style=for-the-badge" />
  <img src="https://img.shields.io/badge/Inventory-Replenishment%20Logic-blueviolet?style=for-the-badge" />
  <img src="https://img.shields.io/badge/Scenario-Testing-teal?style=for-the-badge" />
  <img src="https://img.shields.io/badge/EDA-Operational%20Analytics-green?style=for-the-badge" />
</p>

---

## Project Focus

What made this project particularly interesting was the balance between:

* operational realism
* strategic decision-making
* inventory optimisation
* cost-service trade-offs

Rather than focusing purely on theoretical optimisation, the project explored how simulation and analytical modelling can support practical supply chain decisions in complex global distribution environments.

---

## ❗ Confidentiality Notice

This repository intentionally contains only high-level project documentation.

All operational data, simulation models, company identifiers, internal processes, and business-sensitive information have been excluded or anonymised to comply with confidentiality obligations.
