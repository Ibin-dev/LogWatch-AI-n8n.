# Workflow

This folder contains the exported n8n workflow JSON for LogWatch AI.

## Workflow Overview

The automation:
- Receives security event test data.
- Classifies events into low, medium, and high severity.
- Uses Google Gemini to analyse high-severity events.
- Logs all incidents in Google Sheets.

## Requirements

- n8n
- Google Gemini API credentials
- Google Sheets OAuth credentials

Users importing the workflow must configure their own credentials.
