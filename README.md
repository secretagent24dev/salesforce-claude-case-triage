# Salesforce Case Triage with Claude

Automatically triage new Salesforce Cases with **Claude** (Anthropic). When a Case arrives by email or web, Claude reads it and fills in:

**📖 Step-by-step guide:** [Automatic Case Triage in Salesforce with Claude](https://secretagent24.com/salesforce-case-triage-claude)

| Field | What Claude does |
|---|---|
| **Type** | Picks a value from *your* Case Type picklist, only if Type is empty |
| **Priority** | Picks a value from *your* Case Priority picklist |
| **AI Sentiment** | Positive, Neutral or Negative |
| **AI Summary** | One sentence describing the customer problem |

Values that are not in your picklists are ignored, so Claude can never write invalid data. A Type set by a person is never overwritten.

## How it works

```
New Case (Email / Web)
      │  after insert
      ▼
CaseTriageTrigger ──► CaseTriageQueueable (async, 50 Cases per job)
                            │
                            ▼
                      CaseTriageService ──► ClaudeService ──► Named Credential "Anthropic" ──► Claude API
                            │                                       (returns JSON)
                            ▼
              Case.Type, Priority, AI_Sentiment__c, AI_Summary__c
```

The trigger stays thin, callouts run in a Queueable (triggers cannot make callouts), and large volumes are processed in chunks.

## Setup

### 1. Deploy and assign the permission set

```bash
sf org login web --alias my-org
sf project deploy start --target-org my-org
sf org assign permset --name AI_Case_Triage --target-org my-org
```

Assign **AI Case Triage** to every user who creates Cases, **including the Email-to-Case and Web-to-Case automated user**, because the triage runs as the user who created the Case. Add **AI Sentiment** and **AI Summary** to the Case page layout.

### 2. Connect Claude with a Named Credential

Same setup as in the **salesforce-claude-toolkit** repository:

1. **External Credential** `Anthropic`, protocol **Custom**, principal `ApiKeyPrincipal` with parameter `ApiKey` = your Anthropic API key, custom header `x-api-key` = `{!$Credential.Anthropic.ApiKey}`.
2. **Named Credential** `Anthropic`, URL `https://api.anthropic.com`, Generate Authorization Header unchecked, Allow Formulas in HTTP Header checked.
3. In the **AI Case Triage** permission set → **External Credential Principal Access** → add `Anthropic - ApiKeyPrincipal`.

### 3. Try it

Create a Case with **Origin = Email** and a realistic subject and description. After a few seconds, refresh the page: Type, Priority, AI Sentiment and AI Summary are filled in.

## Customize

- **Which Cases:** `CaseTriageService.TRIAGE_ORIGINS` (default Email and Web).
- **What Claude decides:** edit `buildSystemPrompt` in `CaseTriageService`, for example add a product field or a routing queue.
- **Model:** `ClaudeService.DEFAULT_MODEL`. Check [docs.claude.com](https://docs.claude.com) for current model names.

## Run the tests

```bash
sf apex run test --class-names CaseTriageTest --result-format human --target-org my-org
```

The tests read your org's real picklist values, so they pass in any org.

## Notes

- One callout per Case. Each background job handles 50 Cases and queues the next job for the rest.
- The Case subject and description are sent to the Anthropic API. Make sure this fits your company's data policies.

## License

MIT. See [LICENSE](LICENSE).

---

Built by **[Secret Agent 24](https://secretagent24.com)**: Salesforce consulting, Agentforce and AI integrations.

- 📖 Guide: [Automatic Case Triage in Salesforce with Claude](https://secretagent24.com/salesforce-case-triage-claude)
- 🛠️ Need this built for your org? [Salesforce Claude & OpenAI integration](https://secretagent24.com/salesforce-ai-integration)
- 📚 More: [all Salesforce guides](https://secretagent24.com/guides)

*Salesforce is a trademark of Salesforce, Inc. Claude is a trademark of Anthropic. This project is independent and not affiliated with either company.*
