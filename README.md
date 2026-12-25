# Automated Sales Intelligence System

An end-to-end automation project built with **n8n** that transforms raw sales data into reliable business insights, an AI-powered sales assistant, and automated email reports.

The project combines **Data Engineering, Data Analytics, AI Agents, Business Intelligence, and Workflow Automation** in a modular system using synthetic sales data.

## Project Objectives

- Automate the ingestion and processing of sales CSV files.
- Improve data quality through deduplication, standardization, and validation.
- Monitor processing results and rejected records.
- Enable natural-language analysis of sales and data quality.
- Generate and deliver a visual sales report by email on a schedule.

## System Architecture

```mermaid
flowchart TD
    A[Google Drive - CSV Files] --> B[Automated ETL Pipeline]
    B --> C[(Clean Sales)]
    B --> D[(Rejected Sales)]
    B --> E[(Pipeline Logs)]
    C --> F[AI Sales Analyst]
    D --> F
    G[Google Gemini + Memory] --> F
    C --> H[KPI Calculation]
    D --> H
    I[Schedule Trigger] --> H
    H --> J[HTML Sales Dashboard]
    J --> K[Gmail]
```

## 1. Automated Data Pipeline

The first workflow implements an ETL pipeline that detects new CSV files in Google Drive, processes the data, and stores the results in n8n Data Tables.

![Automated data pipeline showing ingestion, validation, storage, and monitoring](images/data-pipeline.png)

*Actual n8n workflow execution: five incoming records were processed into three valid and two rejected records.*

### Processing stages

| Stage | Implementation |
| --- | --- |
| Data ingestion | Detect and download new CSV files from Google Drive. |
| Data extraction | Parse CSV records into structured data. |
| Data cleaning | Remove duplicate transaction IDs within incoming data. |
| Data standardization | Normalize branch names and remove extra whitespace. |
| Data validation | Check that quantity and unit price are positive; isolate missing or invalid values. |
| Data transformation | Calculate total sales as quantity × unit price. |
| Data loading | Upsert valid and rejected records into separate Data Tables. |
| Error classification | Record the rejection reason for invalid transactions. |
| Pipeline monitoring | Calculate processing metrics and append them to the log table. |

### Data storage

| Table | Purpose |
| --- | --- |
| `salesclean` | Stores validated sales transactions and calculated revenue. |
| `sales_errors` | Stores rejected transactions and their rejection reasons. |
| `pipeline_logs` | Tracks file names, processing times, record counts, duplicate counts, rejection rates, and processing status. |

Upsert operations help prevent duplicate transaction records within each table during reprocessing. The monitoring table uses Insert to preserve processing history.

## 2. AI-Powered Sales Analyst

The second workflow uses a **Google Gemini-powered AI Agent** to analyze stored data through natural-language conversations.

![AI sales analyst with Gemini, conversational memory, and two data retrieval tools](images/ai-sales-analyst.png)

*Actual n8n workflow execution showing access to 12 valid sales records and four rejected records.*

### Agent components

- **Chat Trigger:** Receives user questions.
- **Google Gemini:** Interprets questions and produces analytical responses.
- **Simple Memory:** Maintains conversation context across follow-up questions.
- **Get Sales Data:** Retrieves valid sales records.
- **Get Error Data:** Retrieves rejected records for data quality analysis.
- **System Prompt:** Defines the agent's role, guides tool usage, and instructs the agent to retrieve current data rather than rely on prior conversation results.

Example questions:

- What is the total sales revenue?
- Which branch generates the highest revenue?
- What percentage of records were rejected, and why?
- Summarize sales performance and suggest improvements.

The agent uses data retrieval tools rather than relying solely on pretrained model knowledge. Revenue is distinguished from profit because the dataset does not contain product costs.

## 3. Automated Email Dashboard

The third workflow retrieves the latest stored sales and error data, calculates performance indicators, generates an HTML/CSS report, and sends it through Gmail.

![Scheduled email reporting workflow showing parallel data retrieval, KPI calculation, HTML generation, and Gmail delivery](images/email-dashboard-workflow.png)

*Actual n8n workflow execution showing 16 input records consolidated into one report and passed to the Gmail send node.*

### Key features

- Daily reporting schedule configured for 9:00 AM (Asia/Riyadh).
- Dynamic KPI calculations using JavaScript.
- Revenue breakdown by branch and product.
- Transaction counts, average sale, acceptance rate, and rejection rate.
- Visual HTML/CSS email report generated from the current stored data.
- Gmail integration for automated delivery.

The reporting workflow generates a cumulative snapshot of all stored data, rather than a daily-only sales report. It does not require Gemini, which avoids unnecessary AI API usage.

### Final Dashboard Preview

The report below was successfully received in Gmail on 22 December 2026. It presents the calculated KPIs, revenue by branch and product, data quality analysis, rejection reasons, and performance highlights.

![Actual sales performance dashboard received by email](images/sales-dashboard-preview.png)

*Actual HTML email report, assembled from three screenshots of the same message. Only the report content is shown; the Gmail interface was cropped for privacy.*

## Test Results

Two synthetic CSV datasets were used to test ingestion, validation, data storage, and retrieval of updated results by the AI Agent.

| Metric | Initial dataset | After second upload |
| --- | ---: | ---: |
| Total stored records | 11 | 16 |
| Valid records | 9 | 12 |
| Rejected records | 2 | 4 |
| Data acceptance rate | 81.82% | 75% |
| Rejection rate | 18.18% | 25% |
| Total recorded revenue (SAR) | 19,650 | 28,150 |

### Final sales performance

| Branch | Revenue (SAR) |
| --- | ---: |
| Jeddah | 17,750 |
| Makkah | 6,150 |
| Riyadh | 4,250 |
| **Total** | **28,150** |

The second upload was processed automatically, the AI Agent successfully retrieved the updated results, and the corresponding HTML sales report was delivered to Gmail. Acceptance and rejection rates are calculated after deduplication.

## Technologies

| Technology | Role |
| --- | --- |
| n8n | Workflow orchestration and automation |
| Google Drive | Input file storage |
| n8n Data Tables | Structured storage |
| Google Gemini API | LLM integration and AI Agent |
| JavaScript | Data transformations, processing metrics, and KPI aggregation |
| HTML & CSS | Email report design |
| Gmail | Report delivery |

## Reproducing the Project

To reproduce the system in your own n8n environment:

1. Create the three Data Tables described above.
2. Build the ingestion, AI Agent, and scheduled reporting workflows using the screenshots as references, or import the original workflow JSON exports when available.
3. Configure your own Google Drive folder, Gemini API credentials, and Gmail connection.
4. Test with synthetic CSV records containing `transaction_id`, `date`, `branch`, `product`, `quantity`, and `unit_price`.
5. Verify the stored data, agent responses, and email delivery before activating scheduled workflows.

Never commit API keys, OAuth tokens, private account details, or sensitive production data to a public repository.

## Scope and Future Improvements

This is a portfolio prototype tested with small, synthetic datasets. The provided documentation includes the workflow screenshots; original importable n8n JSON exports are not included in this documentation package.

Potential improvements include:

- Handling empty validation branches and logging failed executions.
- Reconciling records that move between the rejected and valid tables after correction.
- Adding automated data quality alerts and interactive analytics.
- Introducing a dedicated SQL database for larger datasets.
- Expanding testing, including recurring scheduled email delivery and AI output verification.

## Learning Outcomes

This project strengthened my practical understanding of ETL pipelines, data quality, processing monitoring, API integration, prompt engineering, LLM tool calling, conversational memory, business analytics, and automated reporting.
