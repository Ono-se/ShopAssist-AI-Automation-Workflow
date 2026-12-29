# ShopAssist: AI-Powered Customer Support Automation

## Project Overview

ShopAssist is an AI-powered customer support assistant built with n8n to automate common e-commerce support enquiries.

The project demonstrates how AI agents can handle routine customer interactions, retrieve information from structured data sources, maintain conversation context, and escalate unresolved issues to human support.

It was designed to reduce repetitive support tasks while ensuring customers receive accurate, consistent responses.

<img width="569" height="274" alt="Screenshot 2026-12-29 152504" src="https://github.com/user-attachments/assets/cb3e9f70-7965-410a-a8f3-f05f1b3e8fea" />

## The Problem

E-commerce support teams regularly handle repetitive enquiries about:
- Order status and delivery updates.
- Return, refund and exchange policies.
- Damaged or incorrect items.
- Customer complaints requiring human intervention.

Handling these enquiries manually can increase response times and create additional workload for support teams.

ShopAssist explores how workflow automation and AI can help manage these interactions more efficiently.

## Project Objectives

- Automate responses to common customer enquiries.
- Retrieve accurate order and policy information from Google Sheets.
- Maintain conversation context across multiple messages.
- Identify issues that require human intervention.
- Record escalations automatically for follow-up.

## Tools and Technologies

| Tool | Purpose |
|---|---|
| n8n Cloud | Workflow automation and orchestration |
| OpenAI GPT-4o mini | AI-powered customer interactions |
| Google Sheets | Order records, policy database and escalation tracking |
| Simple Memory | Conversation context retention |

## Workflow Architecture

The workflow follows this sequence:

1. **Customer interaction:** A customer sends a message through the n8n Chat Trigger.
2. **AI processing:** The AI Agent interprets the enquiry and determines the appropriate action.
3. **Information retrieval:** Google Sheets tools retrieve order information or relevant store policies.
4. **Conversation memory:** Simple Memory maintains context across messages.
5. **Human escalation:** Issues requiring human intervention are recorded in the Escalations worksheet.
6. **Customer response:** The AI Agent provides an answer based on retrieved information or confirms a successful escalation.

## Key Features

### 1. Order Information Retrieval
Customers can enquire about their orders using an order ID. ShopAssist retrieves available order status, expected delivery dates and tracking information from Google Sheets.

### 2. Automated Policy Lookup
The assistant identifies policy-related questions and retrieves the relevant information from a structured policy database.

Supported topics include:
- Returns
- Refunds
- Exchanges
- Damaged items
- Cancellations

### 3. Conversation Memory
Simple Memory allows ShopAssist to retain relevant information from earlier messages within the same chat session.

For example, a customer can report a damaged item, respond to a follow-up question, and continue the conversation without having to repeat the original complaint.

### 4. Human Escalation
When an issue requires human support, ShopAssist records the available information in an Escalations worksheet.

The record includes:
- Date
- Customer name
- Order ID
- Issue type
- Issue description
- Priority
- Status

### 5. Information Accuracy
The assistant is instructed to use connected data sources rather than invent order details or store policies. It also avoids claiming that refunds, cancellations or other actions have been completed without confirmation.

## Testing and Validation

The prototype was tested against several customer-support scenarios:

| Test scenario | Expected behaviour | Result |
|---|---|---|
| Order status enquiry | Retrieve order information using an order ID | Tested |
| General return policy question | Retrieve the Returns policy without requesting an order ID | Passed |
| Damaged item complaint | Record the issue for human support | Passed |
| Complaint without an order ID | Retain the complaint context and handle missing information | Passed |
| Multi-message conversation | Retain relevant context across messages | Passed |

<img width="922" height="269" alt="Screenshot 2026-12-29 152741" src="https://github.com/user-attachments/assets/9b9d5b1c-f45c-46b9-90a0-aee605907c53" />

## Project Scope and Limitations

ShopAssist is a functional prototype built with fictional customer and order records.

It demonstrates information retrieval, conversational automation and escalation tracking. It does not currently connect to a live e-commerce platform, process actual refunds, cancel real orders, or send notifications to a human support team.

## Potential Improvements

- Integrate with a real e-commerce platform.
- Add email notifications for newly created escalations.
- Introduce a dedicated human handoff channel.
- Add analytics to monitor enquiry categories, escalation rates and resolution performance.
- Expand the workflow to support additional customer service scenarios.

## Project Outcome

ShopAssist demonstrates the application of AI agents and workflow automation to a practical business operations problem.

The project combines conversational AI, structured data retrieval, memory management and exception handling into one automated customer support workflow.
