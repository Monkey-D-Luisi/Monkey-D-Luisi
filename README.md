[![Luis Bahillo — Backend engineering and applied AI](./assets/header.svg)](https://monkeydluisi.com/)

I build APIs and background workers with **C#, ASP.NET Core and PostgreSQL**. My projects use AI to read documents and triage email, with explicit rules for what needs human review.

[**Portfolio** · ES](https://monkeydluisi.com/) &nbsp; · &nbsp; [LinkedIn](https://www.linkedin.com/in/luis-bahillo/) &nbsp; · &nbsp; [contact@monkeydluisi.com](mailto:contact@monkeydluisi.com)

## In production

**[Converso](https://monkeydluisi.com/proyectos/converso/)** is the assistant on my portfolio. It answers questions from approved project material and asks for confirmation before submitting an enquiry. You can try it in Spanish by choosing [**Cuéntame tu proyecto**](https://monkeydluisi.com/).

## Open-source projects

### [Document Processor](https://github.com/Monkey-D-Luisi/document-processor)

A model extracts invoice fields from PDFs and images. C# checks the line items, VAT and totals. If the numbers disagree, the document is flagged for review with a specific reason.

[Invoice rules](https://github.com/Monkey-D-Luisi/document-processor/blob/main/src/DocumentProcessor.Domain/Documents/DocumentFinancialRules.cs) · [Discount and VAT tests](https://github.com/Monkey-D-Luisi/document-processor/blob/main/tests/DocumentProcessor.Domain.Tests/Documents/DocumentFinancialRulesTests.cs) · [Evaluation on five sample documents](https://github.com/Monkey-D-Luisi/document-processor/blob/main/docs/MODEL-EVALUATION-2026-10-21.md)

### [Smart Inbox Automation](https://github.com/Monkey-D-Luisi/email-automation)

When the same email arrives twice, the API returns the original record. PostgreSQL prevents two workers from claiming it at once. The demo runs locally with synthetic email and a human review step.

[API tests](https://github.com/Monkey-D-Luisi/email-automation/blob/main/tests/SmartInbox.API.Tests/Messages/MessageEndpointsTests.cs) · [Concurrency and recovery tests](https://github.com/Monkey-D-Luisi/email-automation/blob/main/tests/SmartInbox.Infrastructure.Tests/Messages/Classification/InboundMessageProcessingPostgresTests.cs) · [Review workflow](https://github.com/Monkey-D-Luisi/email-automation/blob/main/docs/ARCHITECTURE.md#follow-a-review-in-the-browser)
