# LogWatch AI - AI-Powered Security Event Monitoring

An AI-powered cybersecurity automation prototype built using n8n, JavaScript, Google Gemini, and Google Sheets. It classifies security events based on severity, analyses high-risk incidents using AI, and automatically maintains incident reports.

## 1. Problem Statement

Security events such as failed login attempts and unauthorized access can indicate potential cybersecurity threats. Manually reviewing and documenting these events can be time-consuming.

LogWatch AI demonstrates how workflow automation and AI can simplify security event classification, incident analysis, and reporting.

## 2. Project Objectives

- Automate security event severity classification.
- Identify high-risk security events using predefined rules.
- Generate AI-based analysis for high-severity incidents.
- Automatically record incident details in Google Sheets.
- Demonstrate a simple cybersecurity automation workflow.

## 3. Technology Stack

| Technology | Purpose |
|---|---|
| n8n | Workflow automation |
| JavaScript | Severity classification |
| Google Gemini | AI incident analysis |
| Google Sheets | Incident report storage |

## 4. Key Features

- Automated event processing.
- Low, medium, and high severity classification.
- Rule-based security event detection.
- AI-powered analysis of high-severity events.
- Automatic incident logging.
- Separate workflow paths for high and non-high severity events.

## 5. Workflow Architecture

The automation follows this process:

1. **Manual Trigger:** Starts the workflow.
2. **Edit Fields:** Supplies synthetic security event data.
3. **JavaScript Code:** Determines event severity using predefined rules.
4. **IF Node:** Routes events according to severity.
5. **Google Gemini:** Analyses high-severity events.
6. **Google Sheets:** Stores incident reports from both branches.

## 6. Repository Structure

```text
LogWatch-AI-n8n/
├── README.md
├── workflow/
│   ├── README.md
│   └── LogWatch_AI_Workflow.json
├── screenshots/
│   ├── README.md
│   ├── workflow-overview.png
│   ├── high-severity-execution.png
│   └── google-sheets-reports.png
└── documentation/
    ├── README.md
    └── testing.md
```

## 7. Testing

The prototype was tested using three synthetic security events:

| Event | Expected Severity | Result |
|---|---|---|
| Successful login | Low | Passed |
| Multiple failed login attempts | Medium | Passed |
| Unauthorized privileged access | High | Passed |

High-severity events were successfully analysed using Google Gemini, while all events were recorded in Google Sheets.

## 8. Setup and Usage

1. Download the workflow JSON from the `workflow` folder.
2. Import the JSON into your n8n instance.
3. Configure your own Google Gemini API credentials.
4. Configure Google Sheets OAuth credentials.
5. Select your own Google spreadsheet and worksheet in both Google Sheets nodes.
6. Execute the workflow using the Manual Trigger.
7. Review the generated incident reports in Google Sheets.

## 9. Limitations

- This is a prototype that uses synthetic security event data.
- It does not currently monitor live Windows system logs.
- Severity classification uses predefined JavaScript rules.
- AI analysis is performed only for high-severity events.
- The workflow requires configured external service credentials and internet access.

## 10. Future Enhancements

- Integration with live Windows Event Logs.
- Advanced threat detection rules.
- Real-time security alerts.
- Dashboard for incident monitoring.
- Additional log sources and event categories.

## 11. Documentation and Evidence

- [Workflow Documentation](workflow/README.md)
- [Testing and Validation](documentation/testing.md)
- [Workflow Screenshots](screenshots/)

## 12. Project Information

**Project:** LogWatch AI  
**Category:** Cybersecurity Automation  
**Platform:** n8n  
**AI Integration:** Google Gemini  
**Reporting:** Google Sheets

Developed as an educational cybersecurity automation project.

---

*LogWatch AI demonstrates how automation and AI can support security event analysis and incident reporting.*
