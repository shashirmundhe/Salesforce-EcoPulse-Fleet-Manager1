EcoPulse Energy Solutions: Salesforce Admin Portfolio Project

☁️ Project Overview

EcoPulse Energy requires a centralized platform to manage commercial solar installations, track daily energy generation metrics, automate maintenance dispatching, and secure data access across regional teams. This project is a custom Salesforce application built to solve these business requirements using advanced declarative tools.

🛠️ Architecture & Data Model

Custom Objects: Solar_Installation__c (Hardware tracking), Energy_Readout__c (Daily telemetry metrics).

Relationships: Utilized Master-Detail relationships connecting Account -> Installation -> Readouts to enforce strict data ownership and enable Roll-Up Summary fields.

Data Integrity: Implemented cross-object formula fields and strict Validation Rules to ensure clean data entry upon hardware commissioning.

🔒 Security & Access Control

Designed a Principle of Least Privilege security model.

OWD: Set parent Account to Private, effectively locking down Master-Detail child records.

Permission Sets: Deployed custom Permission Sets (EcoPulse Field Technician) rather than Profile-based security to grant granular Object/Field access.

Sharing Rules: Created Criteria-Based Sharing Rules to open up record visibility to Technicians only when hardware status is "Active" or "Under Maintenance."

⚙️ Enterprise Automation (Flow)

Replaced legacy Process Builder/Workflow rules with a modern Record-Triggered Flow.

Proactive Maintenance Generator: A Flow that evaluates incoming Energy_Readout__c records. If the cross-object formula Efficiency_Rate__c drops below 70%, the Flow automatically provisions a High-Priority Case and routes it to the Field Operations Queue.
(Insert Screenshot of your Flow Canvas here)

🖥️ UI/UX & Analytics

Dynamic Forms: Upgraded Lightning Record Pages to use Dynamic Forms, utilizing Conditional Field Visibility to dynamically reveal the "Decommissioning Details" section only when relevant.

Dashboards: Built an Executive Operations Dashboard aggregating native Report types (Summary and Matrix) to visualize fleet capacity and outstanding maintenance bottlenecks.
(Insert Screenshot of your Dashboard here)
