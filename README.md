# ShopAssist: AI-Powered Customer Support Automation

ShopAssist is an AI-powered customer support assistant built with n8n, OpenAI and Google Sheets. It automates routine e-commerce enquiries, retrieves customer information and escalates complaints requiring human intervention.

## The Problem

E-commerce support teams spend considerable time handling repetitive enquiries about orders, deliveries, returns and complaints. ShopAssist explores how AI and workflow automation can reduce this workload while maintaining accurate customer communication.

## Tech Stack

- **n8n Cloud:** Workflow automation
- **OpenAI GPT-4o mini:** AI agent
- **Google Sheets:** Order records, policy database and escalation tracking
- **Simple Memory:** Conversation context retention

## Key Features

- **Order Lookup:** Retrieves order information using customer-provided order IDs.
- **Policy Retrieval:** Answers questions about returns, refunds, exchanges and cancellations.
- **Conversation Memory:** Maintains context across multiple messages.
- **Human Escalation:** Logs complaints, customer information and priority levels in Google Sheets.

## Workflow Architecture

Customer Message → AI Agent → Information Retrieval / Escalation → Customer Response

## Screenshots

### Workflow Architecture
![ShopAssist Workflow](assets/ShopAssist%20Workflow.png)

### Customer Interaction
![ShopAssist Testing](assets/ShopAssist%20Testing.png)

### Escalation Tracking
![ShopAssist Escalation](assets/shopassist-escalation.png.png)

## Testing

Tested scenarios include order enquiries, policy retrieval, damaged-item complaints, missing order IDs and multi-message conversations.

## Limitations

This is a prototype using fictional customer and order data. It does not process actual refunds, cancellations or live e-commerce transactions.

## Future Improvements

- E-commerce platform integration
- Automated escalation notifications
- Human support handoff
- Customer support analytics
