# AI Support Ticket Triage Automation

An AI-powered customer support ticket triage system built using n8n, OpenAI, and Google Sheets.

## Overview

This workflow automates the classification and analysis of customer support tickets. It receives incoming tickets through a webhook, processes them using OpenAI, determines ticket sentiment and priority, and stores the results in Google Sheets for support teams to review.

## Features

- AI-powered support ticket analysis
- Automatic sentiment detection
- Priority classification
- Ticket categorization
- Suggested AI-generated replies
- Google Sheets integration
- No-code/low-code workflow using n8n

## Tech Stack

- n8n
- OpenAI API
- Google Sheets API
- Webhooks

## Workflow Architecture

1. Webhook receives customer support ticket
2. OpenAI analyzes the ticket
3. IF condition checks workflow logic
4. Ticket data is appended to Google Sheets

## Example Output

| Ticket | Priority | Category | Sentiment | Suggested Reply |
|--------|----------|-----------|------------|----------------|
| "I was charged twice..." | High | Billing | Negative | Apology + refund assistance |

## Google Sheet Columns

- Ticket
- Priority
- Category
- Sentiment
- Suggested Reply
- Timestamp

## Setup Instructions

### 1. Clone Repository

```bash
git clone https://github.com/yourusername/ai-support-ticket-triage.git
```

### 2. Import Workflow into n8n

- Open n8n
- Import the workflow JSON file
- Configure credentials

### 3. Configure OpenAI

Add your OpenAI API key inside the OpenAI node.

### 4. Configure Google Sheets

Connect your Google account and select the target spreadsheet.

### 5. Activate Workflow

Enable the workflow and test using webhook requests.

## Example Ticket Input

```json
{
  "ticket": "I was charged twice for my subscription and nobody has responded for 5 days."
}
```

## Future Improvements

- Slack notifications
- Email auto-response
- CRM integration
- Ticket escalation
- Dashboard analytics
- Multi-language support

## Screenshots

Add screenshots of:
- n8n workflow
- Google Sheets output
- OpenAI node configuration

## Author

Your Name

## License

MIT License