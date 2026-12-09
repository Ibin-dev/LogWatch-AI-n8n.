# LogWatch AI Documentation

## Project Overview
LogWatch AI is an n8n-based cybersecurity automation prototype that classifies security events and generates AI-powered analysis for high-severity incidents.

## Technology Stack
- n8n: Workflow automation
- JavaScript: Security event severity classification
- Google Gemini: AI-based incident analysis
- Google Sheets: Incident report storage

## Workflow Process
1. A manual trigger starts the workflow.
2. Edit Fields supplies synthetic security event data.
3. A JavaScript Code node classifies the event as low, medium, or high severity.
4. An IF node routes high-severity events to Gemini for analysis.
5. All events are recorded in Google Sheets.

## Testing
The workflow was tested using synthetic low, medium, and high-severity security events.

## Limitations
This is a prototype using synthetic test data. It does not currently monitor live Windows system logs.
