# AI-Powered Real Estate Lead Qualification & CRM Automation

## Project Overview

An AI-powered automation system designed to streamline real estate lead collection, qualification and customer relationship management using n8n, Google Gemini and Google Sheets.

The system interacts with potential property buyers through a conversational AI chatbot, extracts relevant customer information, validates inputs, classifies leads based on purchase urgency and records confirmed leads in a centralized CRM spreadsheet.
## Project Demonstration

### 1. Workflow Architecture
<img width="1300" height="506" alt="image" src="https://github.com/user-attachments/assets/b9e81c6a-21a9-4b62-b8a6-2813bdf125f0" />

### 2. AI Chatbot and Lead Qualification
<img width="1364" height="598" alt="Screenshot (1076)" src="https://github.com/user-attachments/assets/788427ee-733a-4c8c-802b-312ab0ec0969" />


### 3. Google Sheets CRM Integration
<img width="1366" height="475" alt="Screenshot (1077)" src="https://github.com/user-attachments/assets/bb5edd20-34a6-4649-87a0-2ad1bd973645" />


## Key Features

- AI-powered conversational chatbot
- Automated customer information extraction
- Conversational memory
- Automatic property budget calculation
- JavaScript-based data validation
- Hot, Warm and Cold lead classification
- Human-in-the-loop confirmation before saving
- Automated Google Sheets integration
- Centralized lead management

## Technology Stack

| Technology | Purpose |
|---|---|
| n8n | Workflow automation |
| Google Gemini | Large language model |
| JavaScript | Data processing and validation |
| Google Sheets | CRM and data storage |
| OAuth 2.0 | Google authentication |
| Simple Memory | Conversation context |

## Workflow Architecture

```mermaid
flowchart TD
    A[Customer Chat Input] --> B[AI Agent]
    B --> C[Extract Buyer Information]
    C --> D[Validate and Classify Lead]
    D --> E[Display Buyer Preview]
    E --> F[Customer Confirmation]
    F --> G[Google Sheets CRM]
    G --> H[Confirmation Message]
```

## Lead Classification

| Priority | Purchase Timeline |
|---|---|
| Hot | Within 3 months |
| Warm | More than 3 and up to 6 months |
| Cold | More than 6 months or exploring |

## Business Applications

- Real estate agencies
- Property consultants
- Real estate developers
- Sales and customer support teams
- Lead qualification and CRM automation

## Installation

1. Install and launch n8n.
2. Import the workflow JSON file.
3. Configure Google Gemini credentials.
4. Connect Google Sheets using OAuth 2.0.
5. Configure the destination spreadsheet and column mappings.
6. Test the chatbot using fictional buyer details.
7. Confirm the preview using the SAVE command.

## Project Status

Core workflow successfully tested locally, including buyer information extraction, lead classification and Google Sheets data entry.

## Future Improvements

- Automated email and WhatsApp follow-ups
- Improved duplicate lead detection and testing
- Sales analytics dashboard
- Flexible confirmation commands
- Cloud deployment

## Author

**Saurav Panigrahi**

Information Technology Engineering Student | AI Engineering & Automation

[GitHub Profile](https://github.com/saurav11p05)
