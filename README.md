# AI Automation Savings Flow (n8n)

This repository contains an **n8n workflow** that calculates potential AI automation savings based on your inputs about assistant hours, salaries, and automatable tasks. It also generates a personalized message (both text and HTML) to communicate your findings, which can be logged to Google Sheets or sent via email.

---

## Overview

The workflow performs the following key steps:

1. **Collect Inputs**
   - Inputs are collected from the user, including:
     - `Annualized assistant salary`
     - `Your annualized salary`
     - `Hours assistant works per week`
     - `Hours assistant spends on automatable tasks per week`
     - Optional: `Your email` (used for sending a detailed summary)

2. **Calculate Salary and Hourly Ranges**
   - Maps input salary bands to numerical ranges.
   - Calculates annual hours and hourly rates for both the assistant and boss.
   - Computes the leverage factor of the boss’s hourly rate vs the assistant’s rate.

3. **Calculate Costs and Savings**
   - **Automatable cost:** What the assistant’s time on automatable tasks currently costs.
   - **Redeployment value:** What it would cost if the boss performed these tasks.
   - **Redeployment delta:** Difference between redeployment value and current cost.
   - **Automation savings:** Estimated savings accounting for efficiency transfer (25–50% of delta).

4. **Normalize Data for Logging**
   - Flattens all range fields into low/high columns for easy insertion into Google Sheets.
   - Adds `timestamp` and `email` fields for tracking.

5. **Generate Personalized Messages**
   - Outputs both **plain text** and **HTML** versions of a message summarizing potential savings.
   - Templates are dynamic and support placeholder replacement for values like savings amounts.

---

## Workflow Components

### 1. Trigger / Input Node
- Collects user inputs.
- Can be a **Webhook**, **Form**, or another input method.

### 2. Function Node: Calculate Savings
- Maps salary bands to numeric ranges.
- Computes hourly rates, leverage, costs, redeployment values, and automation savings.
- Returns a structured JSON object with all calculations.

### 3. Function Node: Normalize for Google Sheets
- Flattens range values into `_low` and `_high` columns.
- Adds `timestamp` and `email`.
- Outputs are ready for **Google Sheets Append Row** node.

### 4. Function Node: Generate Message
- Produces **textMessage** and **htmlMessage** based on dynamic templates.
- Uses placeholders for low/high savings amounts.
- Can be used for **email, Slack, or other communication nodes**.

### 5. Google Sheets Node (Optional)
- Logs all normalized records for tracking or reporting.

---

## How to Use

1. Clone this repository and import the workflow into your n8n instance.
2. Set up your **input node** (Webhook or Form) to collect user data.
3. Connect the **Calculate Savings Function** to process inputs.
4. Connect the **Normalize Function** to log data to Google Sheets.
5. Connect the **Generate Message Function** to send personalized summaries via email or Slack.
6. Optional: Modify the **message templates** in the function node for customized communication without changing code logic.

---

## Example Input

```json
{
  "Annualized assistant salary": "$75-85k/yr",
  "Your annualized salary": "$250-300k/yr",
  "Hours assistant works per week": "40-50 hrs",
  "Hours assistant spends on automatable tasks per week": "10-20 hrs",
  "Your email": "user@example.com"
}
