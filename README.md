# EC2 Monitoring and Remediation System - ServiceNow Implementation
This document provides an overview of the automated EC2 monitoring and remediation system
developed on the ServiceNow platform for Netflix's streaming infrastructure. The system was
designed to address a critical business problem that impacted streaming quality for millions of
viewers.

## System Overview

Last week, a critical AWS EC2 instance failure in the US-East region caused buffering issues for
viewers. The incident went undetected for 45 minutes because our existing monitoring system
lacked integration with ServiceNow. As a result, DevOps engineers had to manually find
remediation procedures, which delayed the response and led to potential subscriber churn.
This project's goal was to build a semi-automated incident response system that automatically
detects EC2 failures, creates incidents, and provides immediate remediation guidance to the
DevOps team, all within ServiceNow. The system integrates our internal AWS monitoring server
with ServiceNow, enabling quick, informed, and centralized incident response.

### Implementation Steps

**1. Core System Setup**

- Scoped Application and Tables: I created a new scoped application named EC2 Monitoring and
Remediation. This application houses two custom tables:

- EC2 Instance: This table is automatically populated with real-time EC2 health data, including
Instance status from the AWS Integration Server. When an instance fails, its status changes to
"OFF," which triggers the remediation workflow.

- Remediation Log: This table logs all remediation attempts, providing a complete audit trail of
actions taken by the DevOps team.

- Secure Integration: I configured a secure connection between ServiceNow and the external
AWS Integration Server using a Connection & Credential Alias, an HTTP Connection, and Basic
Auth Credentials. This setup allows the system to make authenticated API calls for remediation.

- Knowledge Base Integration: A knowledge article containing remediation steps, was created
and configured to be discoverable by AI Search.

**2. DevOps Team Workflow**

- One-Click Remediation: I implemented a client-side UI Action named Trigger EC2 Remediation
on the EC2 Instance form. This button allows DevOps engineers to trigger an immediate fix
directly from the ServiceNow record.

- Server-Side Logic: The UI Action (button) calls a server-side Script Include named
EC2RemediationHelper. This script is responsible for making the API call to the AWS Integration
Server to restart the failed instance and for logging the attempt in the Remediation Log table.


**3. Automated Incident Response**

- Flow Designer Workflow: The core of the system is a single Flow Designer workflow. This flow
is triggered automatically when the Instance status on an EC2 record changes to "OFF."

- AI-Powered Guidance: The flow uses a custom AI Search action to automatically retrieve
relevant knowledge articles based on the incident. It finds the article "Run the UI Action 'Trigger
EC2 Remediation' on the associated record" which provides immediate, actionable guidance.

- Instant Notifications: The flow sends a Slack notification to the DevOps channel, including the
retrieved knowledge article. This ensures the team is instantly alerted and has the information
they need to resolve the issue without manual searching. 

- Incident Creation: Finally, the flow automatically creates an incident record for the failed EC
instance, centralizing the issue in the IT Service Management system.

### Outcome and Remediation Process

*When an EC2 instance fails, here's how the new system automates the response:*

- Detection: The AWS Integration Server detects the failure and updates the EC2 Instance table
in ServiceNow, changing its status to "OFF."

- Automation: The Flow Designer workflow immediately triggers. It retrieves the relevant
knowledge article, sends a Slack notification to the DevOps team with the guidance, and
creates a new incident record.

- Notification: An automated Slack message alerts the team to an EC2 failure. The message
includes a direct, one-click link to the incident and the relevant knowledge article.

- Remediation: The engineer navigates to the incident or the EC2 record. The AI-provided
knowledge article recommends clicking the "Trigger EC2 Remediation" button.

- Resolution: Clicking the button makes a REST API call to restart the instance. The entire
process is logged for auditing and review in the Remediation Log table.

**Optimization**

The final system was optimized for both efficiency and user experience. The Flow Designer
workflow now uses a robust *for every update* trigger that guarantees it will run for every state
change. The Slack notification was optimized with a direct hyperlink for one-click access to the
knowledge article, enhancing the DevOps team's workflow.

This new workflow reduces the mean time to resolution by centralizing information and
automating key steps, preventing future service disruptions like the one that occurred last week.


**System Architecture Diagram**
The diagram.png file shows the seamless flow from EC2 failure detection to automated incident
creation, AI-powered guidance, and one-click manual remediation, with all actions logged for
auditing.

