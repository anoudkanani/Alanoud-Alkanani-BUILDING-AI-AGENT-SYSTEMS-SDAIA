
# Wasil (واصل) with @SDAIAAcademy

**A bilingual (Arabic and English) AI passenger support assistant for Darb public transportation, combining tool execution, Retrieval-Augmented Generation (RAG), and bounded agentic reasoning.**

Developed as part of **SDAIA Academy's "Building AI Agent Systems" (AE-203)** training program.
---
## Table of Contents

- [Overview](#overview)
- [Problem Statement](#problem-statement)
- [Key Features](#key-features)
- [System Architecture](#system-architecture)
- [Tools and Technologies](#tools-and-technologies)
- [Project Structure](#project-structure)
- [Installation and Setup](#installation-and-setup)
- [Running the Application](#running-the-application)
- [Usage Examples](#usage-examples)
- [Evaluation and Testing](#evaluation-and-testing)
- [Project Development Journey](#project-development-journey)
- [Limitations](#limitations)
- [Contributors](#contributors)
- [Acknowledgments](#acknowledgments)

---
## Overview
**Wasil (واصل)** is an AI-powered passenger support assistant built for **Darb**, a fictional public transportation authority. It streamlines commuter interactions by unifying real-time trip lookups, complaint registration, and policy question answering into a single conversational interface.

Created within **SDAIA Academy's Building AI Agent Systems (AE-203)** training program, the project demonstrates how to design and deploy reliable, bounded AI agents capable of structured data extraction, external tool invocation, and grounded document retrieval in both **Arabic** and **English**.

---
## Problem Statement

Public transit passengers frequently encounter friction across fragmented support channels:

- **Delayed Trip Visibility:** Checking trip status or schedule updates often requires navigating rigid menus or waiting for live agents.
- **Complex Policy Navigation:** Understanding rules around refunds, delays, and passenger rights requires reading dense policy documents, leading to confusion or misinformation.
- **Cumbersome Complaint Filing:** Registering service issues typically involves lengthy manual forms, and missing details delay resolution.

Wasil addresses these challenges by interpreting natural-language requests in Arabic or English, asking targeted follow-up questions when details are missing, executing structured backend tools, and grounding policy answers strictly in retrieved documentation.

---

## Key Features

- **1. Trip Status Inquiry (`get_trip_status`)**
  - Retrieves trip details using the `get_trip_status` tool backed by synthetic Darb transportation data.
- **2. Complaint Registration (`create_ticket`)**
  - Registers passenger complaints via the `create_ticket` tool, returning a confirmation ticket reference on success or communicating clear failure messages if an error occurs.
- **3. Policy Question Answering (RAG)**
  - Uses Retrieval-Augmented Generation (RAG) to search transportation policy documents, ground responses with document references, and abstain when retrieved evidence is insufficient.
- **4. Bilingual Communication**
  - Understands and responds naturally to passenger inquiries in both **Arabic** and **English**.
- **5. Reliable & Bounded Agent Behavior**
  - Extracts structured entities from unstructured user prompts.
  - Requests clarification when mandatory parameters are missing.
  - Operates within a bounded execution loop to prevent infinite reasoning cycles.
  - Gracefully handles tool execution errors and out-of-scope requests.

---

## System Architecture
Wasil processes every incoming passenger query through a structured, bounded pipeline that separates intent extraction, deterministic tool execution, and evidence-grounded generation:

```mermaid
flowchart TD
    A[Passenger Request<br/>Arabic / English] --> B[Input Validation]
    B --> C[Intent & Structured Data Extraction]
    C --> D{Required Info<br/>Complete?}
    D -- No --> E[Request Clarification from Passenger]
    D -- Yes --> F{Task Routing<br/>Bounded Agent Loop}
    F -- Trip Inquiry --> G[Execute get_trip_status Tool]
    F -- Complaint --> H[Execute create_ticket Tool]
    F -- Policy Question --> I[RAG: Retrieve Policy Documents]
    I --> J{Sufficient<br/>Evidence?}
    J -- No --> K[Abstain / State Insufficient Evidence]
    J -- Yes --> L[Generate Grounded Answer with References]
    G --> M[Response Generation]
    H --> M
    L --> M
    K --> M
    E --> M
