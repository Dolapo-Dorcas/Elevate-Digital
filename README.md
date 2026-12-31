# Elevate Digital — Lead Management Automation

**Workflow automation, CRM integration and data-driven lead qualification**  
Developed by Dolapo Dorcas Falusi

An end-to-end marketing enquiry workflow that turns prospect submissions into qualified leads, prioritised follow-up tasks and structured CRM records. The project demonstrates how existing business applications can be connected to reduce repetitive administrative work and support consistent customer communication.

## Business challenge

Marketing enquiries vary in budget, required services, business size and readiness to proceed. Manually reviewing submissions, prioritising leads, sending emails, notifying colleagues and maintaining records across multiple systems creates unnecessary delays and duplicate data entry.

## Solution

A 25-node n8n workflow connects the enquiry form to lead qualification, team collaboration and CRM management.

```mermaid
flowchart TD
 A[Typeform enquiry] --> B[Clean and standardise data]
 B --> C[JavaScript lead scoring]
 C --> D{Lead category}
 D -->|Hot| E[Hot lead spreadsheet]
 D -->|Warm| F[Warm lead spreadsheet]
 D -->|Cold| G[Cold lead spreadsheet]
 E --> H[Category-specific confirmation email]
 F --> H
 G --> H
 H --> I[Microsoft Teams notification]
 I --> J[Asana follow-up task]
 J --> K[Timed follow-up]
 K --> L[Follow-up email]
 L --> M[Airtable CRM record]
```

## Data-driven prioritisation

The scoring logic evaluates four dimensions, generates a qualification reason and assigns a category and priority.

| Input | Maximum contribution |
|---|---:|
| Monthly marketing budget | 40 |
| Project timeline | 30 |
| Services required | 20 |
| Company size | 10 |

| Lead score | Category | Priority |
|---|---|---|
| 70–100 | Hot | High |
| 40–69 | Warm | Medium |
| Below 40 | Cold | Low |

Each route writes to a dedicated Google Sheets destination, sends tailored Gmail messages, notifies the relevant Teams channel, creates an Asana task and records the lead in Airtable. The workflow includes timed follow-up so that subsequent communication can be managed consistently.

## Business value

- Structured, reusable enquiry data across sales and operational tools.
- Consistent criteria for identifying high-priority prospects.
- Less repetitive data entry and fewer manual handoffs.
- Better visibility of lead status and upcoming follow-up activities.
- Category-specific customer communication and a central CRM record.

## Technologies

n8n, JavaScript, Typeform, Google Sheets, Gmail, Microsoft Teams, Asana and Airtable.

## Implementation

The [workflow export](workflows/Elevate%20Digital%20Lead%20Management.json) contains the complete routing logic, field mappings, lead-scoring code, email templates and application integrations.

To adapt the workflow, import it into n8n, connect your own service credentials, select the appropriate form, sheet tabs, Teams channels, Asana workspace and Airtable base, and configure the follow-up intervals. Validate each category with sample submissions before enabling the trigger.

**Author:** Dolapo Dorcas Falusi
