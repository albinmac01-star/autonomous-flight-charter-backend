# 🛩️ Autonomous Private Flight Charter Backend

**Role:** Lead Integration Engineer  
**Tech Stack:** Make.com, Claude (Anthropic API), Stripe, JSON Modules  

## 📋 Project Overview
Built an autonomous, zero-touch backend routing system for a private flight charter company to process VIP bookings, parse unstructured requests via AI, and securely handle payments.

## 🏗️ System Architecture
![System Architecture](architecture1.png)

### The Data Flow:
1. **Trigger (Webhook):** Captures unstructured VIP booking requests.
2. **AI Parsing (Claude):** Routes the raw text into Claude via Anthropic's API. Claude is instructed with strict prompt engineering to extract origin, destination, passenger count, and date into a structured JSON array.
3. **Data Aggregation (JSON Modules):** The AI output is passed through JSON parsers to ensure perfect syntax formatting.
4. **Payment Gateway (Stripe):** A dynamic Stripe checkout link is generated based on the parsed flight parameters and sent to the client.

## ⚙️ The Engineering Challenge
The primary challenge was handling unpredictable, unstructured text from high-net-worth clients (e.g., *"Need a jet from LAX to JFK tomorrow for 4 people"*). Standard regex fails on this variance. 

**The Solution:** Implemented an LLM (Claude) in the middle of the webhook pipeline to act as a data normalization engine, guaranteeing that the final output sent to the payment gateway was perfectly structured JSON.

## 📁 Repository Contents
* `autonomous-flight-charter-backend.blueprint.json`: The raw Make.com export file containing the exact routing logic, API configurations, and error-handling paths.
