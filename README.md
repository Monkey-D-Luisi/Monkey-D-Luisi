<img align="right" src="https://monkeydluisi.com/assets/brand/ribbon-color.svg" alt="" width="68" height="68">

# Luis Bahillo

**Backend engineer · .NET, distributed systems and AI automation**

I build software for the parts of a workflow where mistakes are expensive. What happens when an invoice doesn’t add up, an email arrives twice, or an assistant is about to act on someone’s behalf?

[Portfolio in Spanish](https://monkeydluisi.com/) · [LinkedIn](https://www.linkedin.com/in/luis-bahillo/) · [contact@monkeydluisi.com](mailto:contact@monkeydluisi.com)

## Two decisions you can trace through the code

### [Document Processor](https://github.com/Monkey-D-Luisi/document-processor)

A model extracts invoice fields from PDFs and images. C# rules check the arithmetic, including VAT and currency precision. A mismatch sends the document to a reviewer. You can follow one example from the failing total to the review flag.

[Validation rules](https://github.com/Monkey-D-Luisi/document-processor/blob/main/src/DocumentProcessor.Application/Documents/Analysis/Services/DocumentAnalysisPolicy.cs) · [Regression tests](https://github.com/Monkey-D-Luisi/document-processor/blob/main/tests/DocumentProcessor.Application.Tests/Documents/Analysis/DocumentAnalysisPolicyTests.cs) · [Five-document evaluation](https://github.com/Monkey-D-Luisi/document-processor/blob/main/docs/MODEL-EVALUATION-2026-10-21.md)

### [Smart Inbox Automation](https://github.com/Monkey-D-Luisi/email-automation)

If an integration retries the same email, the API returns the original record. PostgreSQL coordinates workers so two of them can’t claim the same message at once. The local demo uses synthetic mail and lets a reviewer approve a draft without sending it.

[API tests](https://github.com/Monkey-D-Luisi/email-automation/blob/main/tests/SmartInbox.API.Tests/Messages/MessageEndpointsTests.cs) · [Worker concurrency tests](https://github.com/Monkey-D-Luisi/email-automation/blob/main/tests/SmartInbox.Infrastructure.Tests/Messages/Classification/InboundMessageProcessingPostgresTests.cs)

## In production

[Converso](https://monkeydluisi.com/proyectos/converso/) powers the assistant on my portfolio. It answers from approved material and asks for confirmation before submitting a project enquiry.

To try it, open [**Cuéntame tu proyecto**](https://monkeydluisi.com/) and describe a task you do by hand. You can explore an idea without sharing contact details.
