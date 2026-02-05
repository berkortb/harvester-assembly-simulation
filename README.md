# Harvesting Machine Assembly Line Simulation

## Overview
This project presents a digital simulation of a harvesting machine assembly line developed using **Siemens Tecnomatix Plant Simulation**. The model represents an end-to-end manufacturing and logistics system, designed to analyze production planning, material flow, and operational efficiency in a factory environment **without on-site raw material storage**.

The simulation serves as a flexible reference model for assembly lines producing multiple product variants under constrained logistics conditions.

## Objective
The primary objective of this project was to design and simulate a manufacturing layout that:
- Supports multiple harvester configurations
- Operates under a pull-based system without internal raw material storage
- Enables analysis of throughput, bottlenecks, and service levels
- Supports production planning and layout decision-making in a digital factory environment

## System Description
- **Manufacturing layout:** Line-based assembly system with multiple processing and assembly stations
- **Logistics concept:** Central storage outside the factory, with parts prepared and delivered on demand
- **Production system:** Pull system triggered by customer orders
- **Product variants:** T, X, and S series harvesters with different configurations and processing times

## Simulation Scope
- Modeled the complete manufacturing sequence from order creation to final shipping
- Implemented preparation and delivery constraints reflecting limited workforce and transport capacity
- Simulated multiple harvester variants to evaluate system flexibility and flow behavior
- Included machine failures, availability, and repair times to reflect real production conditions

## Key Analyses
- Throughput time and production volume per product variant
- Service and utilization levels of manufacturing and assembly stations
- Bottleneck identification in preparation, delivery, and assembly processes
- Impact of logistics constraints on production flow and waiting times

## Results & Insights
- Preparation and delivery stations were identified as primary bottlenecks due to limited capacity
- Higher-complexity harvester variants exhibited longer throughput times
- Simulation results demonstrated how workforce allocation and logistics capacity directly affect system performance
- The model provides a reusable framework for evaluating alternative layouts, staffing levels, and production scenarios

## Tools & Technologies
- Siemens Tecnomatix Plant Simulation
- Digital factory modeling
- Production planning and operations management
- Assembly line and logistics simulation

## Academic Context
This project was developed as part of an academic study in Mechanical Engineering and demonstrates the application of digital manufacturing simulation techniques to real-world production systems.
