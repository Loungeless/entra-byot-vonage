# Entra ID BYOT with Vonage Verify v2: AI-ready guide

Microsoft stops delivering Entra ID SMS and voice MFA codes on Feb 1, 2027 (Jul 1, 2027 for Global Admins and external users). This repo holds a fact-only Markdown guide to the Bring Your Own Telephony (BYOT) path, using Microsoft's Azure Function sample and Vonage Verify v2.

## Files

- [`entra-byot-vonage-ai-guide.md`](entra-byot-vonage-ai-guide.md): the structured, fact-only guide. Built to hand straight to an AI coding assistant.

## Using it with an AI assistant

Attach the guide, or give your assistant its raw URL, before you ask it to plan, build, or review an Azure Function adapter. It tells the assistant which Microsoft setup you have first, because workforce tenants and consumer apps follow different rules.

## Companion articles

Written up on [Loungeless](https://loungeless.substack.com):

- **Part 1, the overview:** [*Microsoft Is Hanging Up on Your MFA Texts*](https://loungeless.substack.com/p/microsoft-is-hanging-up-on-your-mfa)
- **Part 2, the build guide:** [*Building Entra ID BYOT with Vonage Verify v2*](https://loungeless.substack.com/p/building-entra-id-byot-with-vonage)
- **Why this spec exists:** [*Technical Docs Should Not Be Written for Humans Anymore*](https://loungeless.substack.com/p/technical-docs-should-not-be-written)

Checked Nov 23, 2026 against Microsoft Learn, `Azure-Samples/ExternalPhoneProvider-AzureFunction-Sample` (commit `51d5ac9`), and Vonage's public docs. Dates, APIs, and limits change, so confirm anything critical against the sources listed in the guide.

---

*Harrison Greanias · [Loungeless](https://loungeless.com). Lounge less, do more.*

*Disclosure: I work at Vonage. These thoughts are my own, and I'm not representing Vonage.*
