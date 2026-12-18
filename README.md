[![Luis Bahillo — Backend engineering and applied AI](./assets/header.svg)](https://monkeydluisi.com/)

I build APIs and background workers with **C#, ASP.NET Core and PostgreSQL**. My work ranges from real-time collaboration on Android to document processing and email triage with human review.

[**Portfolio** · ES](https://monkeydluisi.com/) &nbsp; · &nbsp; [LinkedIn](https://www.linkedin.com/in/luis-bahillo/) &nbsp; · &nbsp; [contact@monkeydluisi.com](mailto:contact@monkeydluisi.com)

## Products in use

### Convy · Shared shopping lists and tasks

I built Convy for my household and use it every week. If one of us adds milk by voice while the other is at the supermarket, the list updates on both phones in real time.

The Android app uses Kotlin Multiplatform. The ASP.NET Core API checks household permissions and pushes updates through SignalR. A ChatGPT integration can read shared lists and make limited changes with confirmation.

[Convy case study · ES](https://monkeydluisi.com/proyectos/convy/) · [Convy website](https://convyapp.com/) · Controlled release

### Converso · Portfolio assistant

I built Converso to answer questions about my work in Spanish. It draws on approved project material and asks visitors to confirm their details before submitting an enquiry.

[Converso case study · ES](https://monkeydluisi.com/proyectos/converso/) · [Try it under “Cuéntame tu proyecto”](https://monkeydluisi.com/)

## Open-source projects

### [Document Processor](https://github.com/Monkey-D-Luisi/document-processor)

A model extracts invoice fields from PDFs and images. C# checks the line items, VAT and totals. If the numbers disagree, the document is flagged for review with a specific reason.

[Invoice rules](https://github.com/Monkey-D-Luisi/document-processor/blob/main/src/DocumentProcessor.Domain/Documents/DocumentFinancialRules.cs) · [Discount and VAT tests](https://github.com/Monkey-D-Luisi/document-processor/blob/main/tests/DocumentProcessor.Domain.Tests/Documents/DocumentFinancialRulesTests.cs) · [Evaluation on five sample documents](https://github.com/Monkey-D-Luisi/document-processor/blob/main/docs/MODEL-EVALUATION-2026-10-21.md)

### [Smart Inbox Automation](https://github.com/Monkey-D-Luisi/email-automation)

When the same email arrives twice, the API returns the original record. PostgreSQL prevents two workers from claiming it at once. The demo runs locally with synthetic email and a human review step.

[API tests](https://github.com/Monkey-D-Luisi/email-automation/blob/main/tests/SmartInbox.API.Tests/Messages/MessageEndpointsTests.cs) · [Concurrency and recovery tests](https://github.com/Monkey-D-Luisi/email-automation/blob/main/tests/SmartInbox.Infrastructure.Tests/Messages/Classification/InboundMessageProcessingPostgresTests.cs) · [Review workflow](https://github.com/Monkey-D-Luisi/email-automation/blob/main/docs/ARCHITECTURE.md#follow-a-review-in-the-browser)
