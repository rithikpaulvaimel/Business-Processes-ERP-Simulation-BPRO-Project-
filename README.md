# Business-Processes-ERP-Simulation-BPRO-Project-
## Overview

This repository documents my BPRO (Business Processes) project, where the objective was to simulate the complete lifecycle of a real life product using: 

1. **BPMN Schema** – Modelling the process flow 
2. **APplus ERP** – Structuring master data and simulating digital manufacturing
3. **SAP S/4HANA** – Executing the same processes across multiple integrated ERP modules
   
    The project was designed to bridge **business understanding and technical ERP execution**. This project was carried out as part of the BPRO module under the guidance of the faculty at Technische Hochschule Würzburg-Schweinfurt (THWS). We were required to contact a manufacturing company, obtain data about a product, and transform it into digital processes across multiple platforms. However, due to difficulties in obtaining detailed real-world data, we developed a realistic dataset based on industry assumptions. AI tools such as ChatGPT, Gemini, and Perplexity were used for guidance, research, and data generation throughout the project.

## Skills Demonstrated
- SAP S/4HANA (MM, PP, WM, FI)
- APplus ERP
- BPMN Process Modelling
- Material Master Management
- Bill of Materials (BOM)
- Routing & Work Centers
- Production Planning
- Procurement & Purchasing
- Inventory Management
- Cost Estimation
- Order-to-Cash Process
---
# Project Assigment & Strucutre 
- Step 1 (Product Selection & Research): Initially approached a manufacturing company to obtain product and process data. Due to limited access to detailed information, a Mechanical Office Stapler was selected and researched using multiple sources to develop a realistic manufacturing
- Step 2 (Data Collection) : Gathered and defined process-related data, including raw materials, procurement information, machinery requirements, machine processing times, material costs, component-level material consumption, and assembly times for semi-finished and finished products.
- Step 3 (BPMN): Modelled the complete product lifecycle digitally using BPMN, covering procurement, production, assembly, inventory, and sales processes.
- Step 4 (APplus ERP): : Created master data, bills of materials (BOMs), routings, and production structures. Simulated business processes and analysed production costs within the ERP environment.
- Step 5 (SAP S/4HANA): Recreated the same product data and business processes within SAP S/4HANA, working across MM, PP, WM, and FI modules to execute end-to-end ERP processes.

  This project provided practical insight into how manufacturing businesses manage their operations and how ERP systems capture, integrate, and support these processes in a structured digital environment.
  
-----
# Product Background - Novus Dahle 
  [Novus Dahle GmbH](https://www.novus-dahle.com/en/about/) was used as the reference company for this project. The selected product, a Mechanical Office Stapler, was modelled based on the company's product portfolio. Since detailed manufacturing and business process data were not available, a realistic artificial dataset was created using AI-assisted research and engineering assumptions.
  - Industry: Manufacturing of office and Home appliance
  - Mechinery Used: Stamping Machine, Heat Treatment, Cold Heading, Injection Modeling, Printing Process,  Cutting, Assembly and Quality Testing.
  - Chosen Product: Mechanical Office Stapler
---
# BPMN (Process Modelling with Camunda)
The task was to design a digital schema that outlines every key step in the lifecycle of the product – from procurement of raw materials to final customer delivery.

I used Camunda Modeller to build the BPMN diagram, and I also created a Process Profile (document) that defined all the process inputs, outputs, suppliers, and customers.
## Breif Overview of the Working 
   The BPMN model was developed using Camunda Modeler to represent the complete end-to-end lifecycle of the Mechanical Office Stapler. The process integrates all major business functions, including Customer Management, Sales, Finance, Procurement, Quality Management, Production, Logistics, and Supplier Collaboration.

The process begins when a customer submits a purchase request. The Sales department validates the order and checks product availability. If materials are not available, Procurement initiates the sourcing process by requesting quotations from multiple suppliers, evaluating pricing, lead times, and availability before issuing purchase orders.

Suppliers confirm orders, prepare shipments, generate Advance Shipping Notices (ASN), dispatch goods, and submit invoices. Upon receipt, incoming materials undergo Quality Inspection before being released for production.

The Production department reviews the Bill of Materials (BOM), confirms material availability, creates work orders, and manufactures the product through multiple parallel sub-processes, including the Base Assembly, Upper Assembly, Drive Mechanism Assembly, and Packaging Set. These sub-assemblies are merged into a final assembly before being transferred to Logistics.

Logistics manages packaging, labelling, shipment preparation, and customer delivery. Finance handles invoice verification, payment approval, and payment processing. The process concludes with product usage, customer feedback collection, complaint handling, and continuous improvement activities.

The BPMN model provides a comprehensive digital representation of how information, materials, and financial transactions flow across the organisation and its external suppliers throughout the product lifecycle.
## Key Process Areas

- Customer Order Management
- Sales & Order Processing
- Procurement & Supplier Management
- Finance & Payment Processing
- Quality Management
- Production Planning & Manufacturing
- Logistics & Distribution
- Customer Feedback & Complaint Handling
#### BPMN Diagram
  <img width="8220" height="5220" alt="sample_BPMN_New_RithikPaulVaimel_1" src="https://github.com/user-attachments/assets/d2910947-cb99-42c5-929a-912ca832c95b" />
  
-----
# AP Plus ERP
## Objective 
  The objective of this phase was to build the complete digital backbone of the company by creating and managing all master data required to simulate the manufacturing and business operations of the Mechanical Office Stapler within APplus ERP.

## Approach
  The ERP environment was configured from the ground up by creating and maintaining:
  - Material Masters
  - Bills of Materials (BOMs)
  - Routings
  - Work Centres
  - Machines and Production Resources
  - Customer Master Data
  - Vendor Master Data
  - Pricing Structures
    
The complete sales and procurement cycle was simulated within APplus ERP. Customer enquiries were converted into quotations based on predefined pricing structures and product configurations. After quotation approval, customer orders were created and processed through the system.

Procurement activities were triggered automatically when materials were unavailable. Vendor quotations were evaluated, purchase orders were generated, and incoming materials were received through the Goods Receipt process. Supplier invoices were recorded and matched against purchase orders and received quantities to ensure accurate procurement tracking.

Multiple customer orders were processed throughout the project, allowing production planning, procurement, inventory management, manufacturing, and financial transactions to be simulated in an integrated environment. APplus dashboards were used to monitor order progress, material flow, machine utilisation, and overall production performance in real time.

## Costing & Production Planning
A key aspect of the project was analysing planned costs versus target costs to evaluate production efficiency and identify potential optimisation opportunities. The system enabled detailed visibility into manufacturing costs at both component and finished-product levels.
## Production Scheduling Challenge
One of the final project requirements was to achieve a minimum machine utilisation rate of 80% across all production resources. To accomplish this, production orders were carefully planned and scheduled using the APplus Gantt Chart. Workloads, order priorities, and processing times were balanced to optimise resource allocation and ensure that each machine met the required utilisation target while maintaining a realistic production schedule.

This phase provided practical experience in ERP-based production planning, capacity management, manufacturing simulation, cost analysis, and resource optimisation.

----
# SAP S/4HANA
## Objective 
   The final part of the BPRO project focused on SAP S/4HANA, where the complete manufacturing and business processes of the Mechanical Office Stapler were recreated within an integrated ERP system.

This phase was more time-consuming, as it required working across multiple SAP modules:

- MM (Materials Management):Vendors, purchase orders and invoice verification.
- PP (Production Planning): BOMs, routings, work centres, MRP RUN , and production orders.
- WM (Warehouse Management): Goods receipts, goods issues and storage locations.
- FI (Financial Accounting): Invoices, payments, and financial postings.

The objective was to create all required master data and execute the complete procurement, production, inventory, and financial processes within SAP S/4HANA. 

## Approach 
   After structuring the data in APplus ERP, the same manufacturing scenario was recreated in SAP S/4HANA. I created the required master data, executed procurement processes, planned production, and validated inventory and financial transactions across the integrated SAP modules.

## Challenge 
   Unlike APplus, where the focus was on machine utilisation, the SAP project required generating **90+ production confirmations** through routing operations.

## Result 
   Successfully completed more than 90 production confirmations, validating the production, routing, inventory, and costing processes within SAP S/4HANA.
   

## Material Master Data  
| Material Code | Description | Type | UoM | Plant |
|---------------|-------------|------|-----|-------|
| BPW-MSTAPLER-4P | Mechanical Office Stapler | FERT | PC | 1000 |
| BPW-BASE-ASM-4P | Stapler Base Assembly 4P | HALB | PC | 1000|
| BPW-UPPER-ASM-4P | Stapler Upper Assembly 4P | HALB | PC | 1000 | 
| BPW-DRIVE-ASM-4P | Stapler Drive Mechanism Assembly | HALB | PC | 1000 |
| BPW-PACK-SET-4P | Stapler Packaging Set | HALB | PC | 1000 |
| BPW-BASE-4P | Stapler Base | HALB | PC | 1000 |
| BPW-HANGER-4P | Stapler Hanger | HALB | PC | 1000 |
| BPW-COVER-4P | Stapler Cover | HALB | PC | 1000 |
| BPW-MAG-4P | Stapler Magazine | HALB | PC | 1000 |
| BPW-MHEAD-4P | Stapler Metal Head | HALB | PC | 1000 |
| BPW-PBLADE-4P | Stapler Plunger Blade | HALB | PC | 1000 |
| BPW-ANVIL-4P | Stapler Anvil | HALB | PC | 1000 |
| BPW-HPIN-4P | Stapler Hinge Pin | HALB | PC | 1000 |
| BPW-RIVET-4P | Stapler Rivet | HALB | PC |  1000 |
| BPW-CAP-4P | Plastic Cap | HALB | PC | 1000 |
| BPW-BPAD-4P | Bottom Pad | HALB | PC | 1000 |
| BPW-SPRING-4P | Compression Spring | ROH | PC | 1000 |
| BPW-CARTON-4P | Carton Box | HALB | PC |  100 |
| BPW-LABEL-4P | Product Label | HALB | PC | 1000 |
| BPW-LCS-4P | Low Carbon Steel | ROH | KG | 1000 |
| BPW-AL-4P | Aluminium Alloy | ROH | KG | 1000 |
| BPW-SS-4P | Stainless Steel | ROH | KG | 1000 |
| BPW-ABS-4P | ABS Plastic | ROH | KG | 1000 |
| BPW-SBR-4P | Synthetic Rubber | ROH | KG | 1000 |
| BPW-CARDBRD-4P | Cardboard | ROH | KG | 1000 |
| BPW-PAPER-4P | Paper | ROH | KG | 1000 |
| BPW-LDPE-4P | LDPE Plastic Film | ROH | KG | 1000 |
| BPW-LDPE-4P | LDPE Film | ROK | KG |  1000 |

## Bill of Materials (BOM)
| Parent Component  | Sub Component  | Quantity | UoM | Notes|
|---------------|-------------|------|-----|-------|
| Mechanical Office Stapler 4P | Stapler Base Assembly 4P | 1.000 | PC | Level 1 Assembly |
|  | Stapler Upper Assembly 4P | 1.000 | PC | Level 1 Assembly |
|  | Stapler Drive Mechanism Assembly 4P | 1.000 | PC | Level 1 Assembly |
|  | Stapler Packaging Set 4P | 1.000 | PC | Level 1 Assembly |
| Stapler Base Assembly 4P | Stapler Base 4P | 1.000 | PC | Level 2 Component |
|  | Stapler Hanger 4P | 1.000 | PC | Level 2 Component |
|  | Stapler Anvil 4P | 1.000 | PC | Level 2 Component |
|  | Stapler Hinge Pin 4P | 1.000 | PC | Level 2 Component |
|  | Stapler Rivet Set 4P | 1.000 | PC | Level 2 Component |
|  | Stapler Bottom Pad 4P | 1.000 | PC | Level 2 Component |
| Stapler Upper Assembly 4P | Stapler Magazine 4P | 1.000 | PC | Level 2 Component |
|  | Stapler Metal Head 4P | 1.000 | PC | Level 2 Component |
|  | Stapler Cover 4P | 1.000 | PC | Level 2 Component |
|  | Stapler Plastic Cap 4P | 1.000 | PC | Level 2 Component |
| Stapler Drive Mechanism Assembly 4P | Stapler Plunger Blade 4P | 1.000 | PC | Level 2 Component |
|  | Spring 4P | 1.000 | PC | Raw Material |
| Stapler Packaging Set 4P | Stapler Carton Box 4P | 1.000 | PC | Packaging Material |
|  | Stapler Price Label 4P | 1.000 | PC | Packaging Material |
|  | LDPE Plastic Film 4P | 0.005 | KG | Raw Material |
| Stapler Base 4P | Low Carbon Steel 4P | 0.120 | KG | Raw Material |
| Stapler Hanger 4P | Low Carbon Steel 4P | 0.030 | KG | Raw Material |
| Stapler Anvil 4P | Aluminium Alloy 4P | 0.030 | KG | Raw Material |
| Stapler Hinge Pin 4P | Stainless Steel 4P | 0.005 | KG | Raw Material |
| Stapler Rivet Set 4P | Stainless Steel 4P | 0.015 | KG | Raw Material |
| Stapler Bottom Pad 4P | Synthetic Rubber 4P | 0.010 | KG | Raw Material |
| Stapler Magazine 4P | Low Carbon Steel 4P | 0.060 | KG | Raw Material |
| Stapler Metal Head 4P | Low Carbon Steel 4P | 0.050 | KG | Raw Material |
| Stapler Cover 4P | Low Carbon Steel 4P | 0.040 | KG | Raw Material |
| Stapler Plastic Cap 4P | ABS Plastic 4P | 0.010 | KG | Raw Material |
| Stapler Plunger Blade 4P | Low Carbon Steel 4P | 0.020 | KG | Raw Material |
| Stapler Carton Box 4P | Cardboard 4P | 0.050 | KG | Raw Material |
| Stapler Price Label 4P | Paper 4P | 0.001 | KG | Raw Material |

## Work Centers 

| Work Center | Plant | Category | Description |
|------------|--------|----------|-------------|
| BW-AS-4P | 1000 | 0003 | Sub-Assembly by BPRO-4P |
| BW-CH-4P | 1000 | 0003 | Cold Heading by BPRO-4P |
| BW-CU-4P | 1000 | 0003 | Cutting Station by BPRO-4P |
| BW-FA-4P | 1000 | 0003 | Final Assembly by BPRO-4P |
| BW-HT-4P | 1000 | 0003 | Heat Treatment by BPRO-4P |
| BW-IN-4P | 1000 | 0003 | Injection Molding by BPRO-4P |
| BW-PR-4P | 1000 | 0003 | Printing Process by BPRO-4P |
| BW-QU-4P | 1000 | 0003 | Quality Testing by BPRO-4P |
| BW-ST-4P | 1000 | 0003 | Stamping Machine by BPRO-4P |

## Routing 

The routing structure was created in SAP S/4HANA to define the manufacturing operations, work centers, processing times, and production sequence required to manufacture the Mechanical Office Stapler and its sub-components.

| Material Code | Material Description | Operation | Work Center | Activity Description |
|--------------|---------------------|-----------|------------|---------------------|
| BPW-BASE-4P | Stapler Base 4P | 0010 | BW-ST-4P | Stamping of the Base |
| BPW-HANGER-4P | Stapler Hanger 4P | 0010 | BW-ST-4P | Stamping Hanger 4P |
| BPW-ANVIL-4P | Stapler Anvil 4P | 0010 | BW-ST-4P | Stamping Anvil 4P |
| BPW-MAG-4P | Stapler Magazine 4P | 0010 | BW-ST-4P | Stamping Magazine 4P |
| BPW-MHEAD-4P | Stapler Metal Head 4P | 0010 | BW-ST-4P | Stamping Metal Head 4P |
| BPW-PBLADE-4P | Stapler Plunger Blade 4P | 0010 | BW-ST-4P | Stamping Push Blade 4P |
| BPW-HPIN-4P | Stapler Hinge Pin 4P | 0010 | BW-CH-4P | Cold Heading Pin 4P |
| BPW-RIVET-4P | Stapler Rivet Set 4P | 0010 | BW-CH-4P | Cold Heading Rivet 4P |
| BPW-CAP-4P | Stapler Plastic Cap 4P | 0010 | BW-IN-4P | Injection Molding Cap 4P |
| BPW-BPAD-4P | Stapler Bottom Pad 4P | 0010 | BW-IN-4P | Injection Molding Pad 4P |
| BPW-LABEL-4P | Stapler Price Label 4P | 0010 | BW-CU-4P | Cut & Shape Label 4P |
| BPW-CARTON-4P | Stapler Carton Box 4P | 0010 | BW-PR-4P | Print & Cut Carton 4P |
| BPW-BASE-ASM-4P | Stapler Base Assembly 4P | 0010 | BW-AS-4P | Stapler Base Assembly |
| BPW-UPPER-ASM-4P | Stapler Upper Assembly 4P | 0010 | BW-AS-4P | Stapler Upper Assembly |
| BPW-DRIVE-ASM-4P | Stapler Drive Mechanism Assembly 4P | 0010 | BW-AS-4P | Stapler Drive Assembly |
| BPW-PACK-SET-4P | Stapler Packaging Set 4P | 0010 | BW-AS-4P | Stapler Packing Assembly |
| BPW-MSTAPLER-4P | Mechanical Office Stapler 4P | 0010 | BW-FA-4P | Final Stapler Assembly |
| BPW-MSTAPLER-4P | Mechanical Office Stapler 4P | 0020 | BW-QU-4P | Quality Testing |

## Vendor Master Data

Vendor master records were created in SAP S/4HANA to support procurement activities for the raw materials and components required to manufacture the Mechanical Office Stapler.

| Vendor Code | Vendor Name | Location | Primary Supply |
|------------|-------------|----------|---------------|
| BPW-V01-4P | Schweinfurt Metal Works | Schweinfurt, Germany | Low Carbon Steel Components |
| BPW-V02-4P | Alloy Casting GmbH | Schweinfurt, Germany | Aluminium Alloy Materials |
| BPW-V03-4P | Main-Polymer Solutions | Schweinfurt, Germany | ABS Plastic & Synthetic Rubber |
| BPW-V04-4P | Eco-Pack & Film Ltd | Schweinfurt, Germany | Cardboard, Labels & LDPE Film |
| BPW-V05-4P | Precision Spring Corp | Schweinfurt, Germany | Springs & Precision Components |

## Customer Master Data

Customer master records were created in SAP S/4HANA to support the sales and distribution process for the Mechanical Office Stapler. These customers were used for quotation creation, sales order processing, delivery management, billing, and payment processing.

| Customer Code | Customer Name | Location |
|--------------|---------------|----------|
| BPW-C01-4P | Bavarian Office Supplies | Schweinfurt, Germany |
| BPW-C02-4P | Main-Spessart Stationery | Schweinfurt, Germany |
| BPW-C03-4P | Northern Desktop Retail | Schweinfurt, Germany |
| BPW-C04-4P | City Paper & Tools | Schweinfurt, Germany |
| BPW-C05-4P | Green Line Office Hub | Schweinfurt, Germany |

## Sales Price (Finished Product)
A sales pricing condition record was maintained in SAP S/4HANA to support quotation generation, sales order processing, and billing activities for the finished product.

| Sales Organization | Distribution Channel | Material Code | Material Description | Condition Type | Sales Price | Currency | Per | UoM | Valid From | Valid To |
|-------------------|---------------------|--------------|---------------------|---------------|------------|----------|-----|-----|------------|----------|
| 1000 | 00 | BPW-MSTAPLER-4P | Mechanical Office Stapler 4P | PR00 | 15.00 | EUR | 1 | PC | 01.01.2026 | 31.12.2027 |

## Purchasing Information Records

Purchasing information records were maintained in SAP S/4HANA to define the relationship between vendors and materials, including agreed purchasing prices used during procurement and cost calculations.

| Vendor | Material Code | Material Description | Order Quantity | UoM | Net Price (EUR) |
|---------|--------------|---------------------|---------------|-----|----------------|
| BPW-V01-4P | BPW-LCS-4P | Low Carbon Steel 4P | 5.000 | KG | 2.55 |
| BPW-V01-4P | BPW-SS-4P | Stainless Steel 4P | 5.000 | KG | 17.85 |
| BPW-V02-4P | BPW-AL-4P | Aluminium Alloy 4P | 5.000 | KG | 21.25 |
| BPW-V03-4P | BPW-ABS-4P | ABS Plastic 4P | 5.000 | KG | 8.20 |
| BPW-V03-4P | BPW-SBR-4P | Synthetic Rubber 4P | 5.000 | KG | 9.70 |
| BPW-V04-4P | BPW-CARDBRD-4P | Cardboard 4P | 5.000 | KG | 0.80 |
| BPW-V04-4P | BPW-PAPER-4P | Paper 4P | 5.000 | KG | 4.65 |
| BPW-V04-4P | BPW-LDPE-4P | LDPE Plastic Film 4P | 5.000 | KG | 7.15 |
| BPW-V05-4P | BPW-SPRING-4P | Spring 4P | 2.000 | PC | 1.44 |

## Purchasing Information Record

A purchasing information record was created in SAP S/4HANA to maintain vendor-specific procurement data for Aluminium Alloy, including supplier assignment, planned delivery time, pricing conditions, and purchasing organization details.

| Material Code | Material Description | Vendor | Purchasing Organization | Planned Delivery Time | Net Price | Currency | Price Unit | Valid To |
|--------------|---------------------|---------|------------------------|----------------------|-----------|----------|------------|----------|
| BPW-AL-4P | Aluminium Alloy 4P | BPW-V01-4P (Schweinfurt Metal Works) | 1000 | 2 Days | 3.75 | EUR | 1 KG | 31.12.2027 |

## Purchase Orders

Purchase Orders (POs) were created in SAP S/4HANA to procure the raw materials and purchased components required for manufacturing the Mechanical Office Stapler. The procurement process involved multiple vendors, each supplying specific materials defined in the Bill of Materials (BOM).

| Vendor | Materials Ordered |
|----------|------------------|
| BPW-V01-4P (Schweinfurt Metal Works) | Aluminium Alloy, Low Carbon Steel, Stainless Steel |
| BPW-V03-4P (Main-Polymer Solutions) | ABS Plastic, Synthetic Rubber |
| BPW-V04-4P (Eco-Pack & Film Ltd) | Cardboard, Paper, LDPE Plastic Film |
| BPW-V05-4P (Precision Spring Corp) | Spring |

## Sales Orders

Sales Orders were created in SAP S/4HANA to simulate customer demand for the Mechanical Office Stapler. Each customer order triggered the downstream sales, production, inventory, and billing processes within the ERP system.

| Sales Order | Customer | Material | Order Quantity | UoM | Net Value (EUR) |
|------------|----------|----------|---------------|-----|----------------|
| 714 | Srushti Raghavendra | BPW-MSTAPLER-4P | 10 | PC | 150.00 |
| 708 | Ujo Sabu | BPW-MSTAPLER-4P | 10 | PC | 150.00 |
| 691 | Jini C Joy | BPW-MSTAPLER-4P | 10 | PC | 150.00 |
| 649 | Margaret Paul | BPW-MSTAPLER-4P | 10 | PC | 150.00 |
| 498 | Rohan Jacob | BPW-MSTAPLER-4P | 10 | PC | 150.00 |

## Outbound Deliveries

Outbound deliveries were created in SAP S/4HANA to fulfill customer sales orders and manage the shipment of finished goods. The delivery process included picking, goods issue posting, and shipment scheduling.

| Delivery Number | Customer Code | Customer Name | Picking Date | Goods Issue Date | Delivery Date |
|----------------|--------------|---------------|-------------|------------------|--------------|
| 80000404 | BPW-C01-4P | Bavarian Office Supplies | 09.02.2026 | 09.02.2026 | 12.02.2026 |
| 80000438 | BPW-C02-4P | Main-Spessart Stationery | 10.02.2026 | 10.02.2026 | 13.02.2026 |
| 80000460 | BPW-C03-4P | Northern Desktop Retail | 10.02.2026 | 10.02.2026 | 13.02.2026 |
| 80000476 | BPW-C04-4P | City Paper & Tools | 11.02.2026 | 11.02.2026 | 16.02.2026 |
| 80000482 | BPW-C05-4P | Green Line Office Hub | 11.02.2026 | 11.02.2026 | 16.02.2026 |

## Customer Invoices

Customer invoices were generated automatically from the billing process in SAP S/4HANA. The invoices created accounting documents in Financial Accounting (FI) and recorded customer receivables.

| Customer Code | Customer Name | Accounting Document | Document Type | Document Date | Amount (EUR) |
|--------------|---------------|--------------------|--------------|--------------|-------------|
| BPW-C01-4P | Bavarian Office Supplies | 90000395 | RV | 20.01.2026 | 178.50 |
| BPW-C02-4P | Main-Spessart Stationery | 90000428 | RV | 20.01.2026 | 178.50 |
| BPW-C03-4P | Northern Desktop Retail | 90000448 | RV | 20.01.2026 | 178.50 |
| BPW-C04-4P | City Paper & Tools | 90000463 | RV | 21.01.2026 | 178.50 |
| BPW-C05-4P | Green Line Office Hub | 90000469 | RV | 21.01.2026 | 178.50 |
| **Total** |  |  |  |  | **892.50** |

## Product Cost Estimation

A material cost estimate was generated in SAP S/4HANA to calculate the manufacturing cost of the Mechanical Office Stapler based on its BOM structure, routing activities, and assigned work centers.

### Costing Summary

| Material | Cost of Goods Manufactured (EUR) |
|----------|----------------------------------|
| BPW-MSTAPLER-4P | 6.60 |

### Cost Breakdown

| Cost Type | Fixed Cost (EUR) | Variable Cost (EUR) | Total Cost (EUR) |
|------------|-----------------|---------------------|------------------|
| Cost of Goods Manufactured | 2.78 | 3.82 | 6.60 |

### Key Outcome

The cost estimate validated that all BOM components, routing operations, work centers, and procurement costs were correctly integrated within SAP S/4HANA. The calculated manufacturing cost was later used for production planning and profitability analysis.

## Production Orders & Confirmations

Production orders were generated for raw material processing, component manufacturing, sub-assemblies, packaging, and final assembly of the Mechanical Office Stapler.

### Confirmation Execution

- Used **CO11N** to record production confirmations against routing operations.
- Confirmed setup, processing, and labour activities for each manufacturing step.
- Linked production orders with Goods Issues (GI) and Goods Receipts (GR).
- Updated production progress and validated routing execution.

### Summary

Each routing operation required a confirmation to verify that the manufacturing activity had been completed successfully.

Confirmations were used to validate:

- Setup Time
- Processing Time
- Labour Time
- Goods Issues (GI)
- Goods Receipts (GR)

### Project Target

| Metric | Value |
|----------|---------|
| Required Confirmations | 90+ |
| Completed Confirmations | 125 |
| Plant | 1000 |
| Order Type | PP01 |
| Confirmation Method | CO11N |

### Sample Confirmation Log

| Production Order | Work Center | Activity | Status |
|------------------|------------|----------|---------|
| 1001913 | BW-ST-4P | 0010 | Confirmed |
| 1001914 | BW-CH-4P | 0010 | Confirmed |
| 1001915 | BW-HT-4P | 0010 | Confirmed |
| 1001916 | BW-IN-4P | 0010 | Confirmed |
| 1001919 | BW-PR-4P | 0010 | Confirmed |
| 1001921 | BW-CU-4P | 0010 | Confirmed |
| 1001972 | BW-AS-4P | 0010 | Confirmed |
| 1002052 | BW-FA-4P | 0010 | Confirmed |
| 1002179 | BW-QU-4P | 0020 | Confirmed |

### SAP Outcome

- Successfully completed more than **125 production confirmations**.
- Validated BOMs, routings, work centers, and production orders.
- Demonstrated end-to-end integration between **MM, PP, WM, and FI**.
- Verified the complete manufacturing flow from procurement through final production.

### Proof
<img width="945" height="611" alt="image" src="https://github.com/user-attachments/assets/0ce126b6-56bb-4ef0-a4ab-20fbee9c48d2" />
<img width="945" height="611" alt="image" src="https://github.com/user-attachments/assets/eb54b4ef-9007-465e-b477-26d0305b9fa2" />
<img width="945" height="138" alt="image" src="https://github.com/user-attachments/assets/d95cd776-3ed0-4874-add6-0ffe0bf6baec" />
<img width="945" height="1020" alt="image" src="https://github.com/user-attachments/assets/0b053b53-e4da-4354-91d3-0a6bc8b7a6d7" />
<img width="945" height="879" alt="image" src="https://github.com/user-attachments/assets/4b48ef02-4d55-4858-8797-589ca3d7e778" />
<img width="945" height="334" alt="image" src="https://github.com/user-attachments/assets/71834a7f-a8cf-4bb4-b7b4-b94223c68fb0" />

## Inventory Consumption Validation

To verify that the production process was executed successfully, all required raw materials and components were issued to production through Goods Issues (GI).

The inventory overview below shows that the available stock for the project materials was fully consumed, resulting in a stock balance of zero for the relevant items. This confirms that:

- Raw materials were successfully procured.
- Materials were issued to production orders.
- Production orders were executed successfully.
- Goods Receipts (GR) were posted for manufactured components and finished products.
- The complete production cycle was processed within SAP S/4HANA.

### Inventory Overview After Production
<img width="945" height="538" alt="image" src="https://github.com/user-attachments/assets/f8b1efb5-4ce9-4213-9968-240e8d15055c" />

## Summary

The SAP S/4HANA phase demonstrated the complete execution of an integrated ERP process, covering procurement, production, inventory management, sales, costing, and financial postings. By successfully creating and processing all required master and transactional data, including over **125** production confirmations, the full lifecycle of the Mechanical Office Stapler was validated within SAP.

----
# License

This repository is shared for viewing and portfolio purposes only.

Copyright © 2026 Rithik Paul Vaimel. All rights reserved.

No copying, reproduction, modification, distribution, or commercial use of the content contained in this repository is permitted without prior written permission.

All SAP system interfaces, outputs, screenshots, and trademarks are the property of SAP SE.

The academic coursework framework and project requirements are associated with Technische Hochschule Würzburg-Schweinfurt (THWS).

Only my own work, including master data creation, BPMN modelling, ERP configuration, analysis, and project documentation, is included here for demonstration and educational purposes.

---
# Supporting Documentation 
[SAP S/4HANA Manufacturing Project _Mechanical Office Stapler.pdf](https://github.com/user-attachments/files/29165966/SAP.S4HANA.Manufacturing.Project._Mechanical.Office.Stapler.pdf)

[Process_Profile_Github.pdf](https://github.com/user-attachments/files/29166037/Process_Profile_Github.pdf)

[Process Improvements_Github.pdf](https://github.com/user-attachments/files/29166034/Process.Improvements_Github.pdf)
