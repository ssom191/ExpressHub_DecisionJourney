# 📦 Express Hub Strategy & Replenishment Simulation

## Overview

A supply chain simulation and replenishment strategy project focused on evaluating whether a centralized Express Hub model could reduce freight costs while maintaining high service levels across a global healthcare distribution network.

Using FY2023 operational data, the project combined Python-based simulation modelling, Excel-supported operational analysis, and Power BI visualisation to evaluate how different hub configurations, replenishment strategies, and safety stock policies influence freight dependency, inventory behaviour, and overall network performance.

Rather than approaching the problem as a generic network optimisation exercise, the project focused specifically on:

* urgent replenishment behaviour
* air freight dependency
* inventory positioning
* service-level reliability
* operational responsiveness across regional sales offices

All company-specific identifiers, operational details, and datasets have been anonymised due to confidentiality requirements.

---

## Business Challenge

The existing replenishment model relied heavily on direct factory-to-office shipments using both sea and air freight.

While the network maintained strong service levels, urgent replenishments created significant dependency on expensive air freight:

* air freight represented a relatively small percentage of shipment volume
* but contributed disproportionately to total freight cost

The project aimed to answer a central operational question:

> Can a centralized Express Hub reduce urgent air freight reliance while maintaining service reliability and operational flexibility?

---

## Objectives

* Evaluate the feasibility of a centralized Express Hub replenishment model
* Reduce freight cost while maintaining ≥97% service level
* Simulate weekly replenishment behaviour across multiple network configurations
* Optimise inventory positioning between hub and non-hub locations
* Analyse cost-service trade-offs under different safety stock policies

---

## Network Context

The operational network consisted of:

* multiple manufacturing plants
* regional sales offices
* sea, air, and truck freight lanes
* rolling forecast and safety stock policies
* weekly replenishment cycles

The proposed Express Hub model introduced:

* centralized inventory consolidation
* truck-based urgent replenishment
* reduced dependency on air freight
* improved responsiveness for regional replenishment

The model evaluated multiple hub candidates and inventory configurations to determine the most operationally efficient replenishment strategy.

---

## Data Preparation & Analysis

The project integrated multiple operational datasets, including:

* weekly sales data
* rolling forecasts
* freight costs and transport lead times
* product volume data
* warehouse capacity data
* transit lane information

### Key Analytical Steps

* Data cleaning and restructuring
* Relationship and trend analysis
* Inventory flow analysis
* Exploratory data analysis (EDA)
* Data transformation and remapping
* Simulation-ready modelling preparation

Power BI was used to communicate operational insights and scenario outcomes, while Python supported simulation modelling and replenishment logic analysis.

---

## Simulation & Modelling Approach

A tick-based weekly simulation model was developed to replicate real-world replenishment behaviour across the supply chain network.

### Simulation Features

* deterministic lead times
* weekly replenishment logic
* rolling forecast integration
* inventory pipeline modelling
* freight utilisation tracking
* warehouse capacity analysis
* safety stock policy adjustments

The simulation compared:

* the baseline decentralized network
* multiple centralized hub candidates
* different inventory policy configurations

Scenario testing was performed using varying inventory control parameters to evaluate:

* freight cost efficiency
* service-level performance
* backorder behaviour
* operational robustness

---

## Key Insights

* A centralized Express Hub model demonstrated strong potential to reduce urgent air freight dependency while maintaining target service levels.
* One hub configuration consistently emerged as the most cost-efficient option across multiple simulation scenarios.
* Freight cost reductions were achieved without requiring additional warehouse capacity.
* Inventory policy adjustments significantly influenced both service reliability and freight utilisation.
* Product demand and shipment volume were highly concentrated across a small number of operational lanes and material groups.
* Weekly simulation modelling demonstrated how strategic inventory positioning can improve both operational responsiveness and cost efficiency.

---

## Strategic Recommendations

### Express Hub Deployment

* Implement a phased rollout of the centralized hub model
* Reduce dependency on urgent air freight replenishment
* Increase truck-based regional replenishment where operationally viable

### Inventory Policy Optimisation

* Continuously refine safety stock policies across hub and non-hub locations
* Improve forecast availability and replenishment visibility
* Use adaptive replenishment thresholds to balance cost and service performance

### Long-Term Operational Strategy

* Expand scenario testing using future operational datasets
* Incorporate dynamic demand variability into future simulations
* Continue evaluating network resilience under changing operational conditions

---

## Tools, Modelling & Analytics

<p align="left">
  <img src="https://img.shields.io/badge/Python-Simulation%20Modelling-3776AB?style=for-the-badge&logo=python&logoColor=white" />
  <img src="https://img.shields.io/badge/Power%20BI-Operational%20Visualisation-F2C811?style=for-the-badge&logo=powerbi&logoColor=black" />
  <img src="https://img.shields.io/badge/Excel-Scenario%20Analysis-217346?style=for-the-badge&logo=microsoftexcel&logoColor=white" />
  <img src="https://img.shields.io/badge/Replenishment-Strategy-blueviolet?style=for-the-badge" />
  <img src="https://img.shields.io/badge/Simulation-Scenario%20Testing-teal?style=for-the-badge" />
</p>

---

## Project Focus

What made this project particularly interesting was the balance between:

* operational realism
* inventory responsiveness
* freight efficiency
* service-level reliability
* strategic decision-making under supply chain uncertainty

Rather than focusing purely on theoretical optimisation, the project explored how simulation and analytical modelling can support practical replenishment decisions within a complex global distribution environment.

---

## ❗ Confidentiality Notice

This repository intentionally contains only high-level project documentation.

All operational data, simulation models, company identifiers, internal processes, and business-sensitive information have been excluded or anonymised to comply with confidentiality obligations.
