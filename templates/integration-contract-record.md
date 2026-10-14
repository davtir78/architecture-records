---
icr: "0.2"
id: "{ICR-XXXX}"
title: "{short name of the integration}"
status: "{draft | proposed | agreed | active | deprecated | retired}"
version: "{0.1.0}"
date: "{YYYY-MM-DD}"
pattern:
  id: "{pattern id, e.g. int-api-external}"
  url: "{link to the pattern}"
interaction: "{sync-request-response | async-event | async-message | stream | batch-file}"
provider:
  system: "{system offering the interface}"
  owner: "{accountable team}"
  contact: "{email or channel}"
consumers:
  - system: "{consuming system}"
    owner: "{accountable team}"
    contact: "{email or channel}"
interfaces:
  - type: "{openapi | asyncapi | odcs | cloudevents | wsdl | json-schema | other}"
    ref: "{path or URL to the authoritative specification}"
    version: "{interface version}"
data:
  classification: "{your organisation's classification}"
  personal-information: {true | false}
decisions: []
---

# {integration title}

<!-- Integration Contract Record (ICR), version 0.2 (a draft format). Replace every {…} with your own content.
One ICR records the agreement behind ONE integration: one provider offering one interface, to one or more consumers, following one pattern.
If two systems exchange data in two unrelated ways (an API and a nightly file, say), write two ICRs.
Write each section as short, testable statements, not prose: "Retries: 3, exponential from 2s, then dead-letter to booking.dlq", not "we will retry a few times".
A statement nobody could check in review, in a test or in production should be rewritten until somebody could.
Keep the headings and their order. A required section that does not apply says "Not applicable: {why it does not apply}" rather than disappearing.
Front matter: interaction is the ONE dominant style (never a mix), classification uses your own organisation's scheme; personal-information is a YAML boolean, so write true or false without quotes; no key may be added to those shown, except the optional supersedes (the id of the ICR this replaces) and review-by (the date it must next be reviewed).
A worked example is on the template's page. -->

## Purpose

<!-- Why the integration exists, in business terms: the capability it serves, and what breaks for the business if it stops. Two to four sentences.
Common failure: describing the technology instead of the purpose. -->

{The capability this integration serves, who depends on it, and what happens to them when it stops.}

## Parties and responsibilities

<!-- One row for the provider, each consumer, and any intermediary that matters (a gateway or platform team).
Common failure: naming systems but not the team accountable for each. "Responsible for" covers building, operating, monitoring, paying for and changing. -->

| Party | System | Responsible for |
| :--- | :--- | :--- |
| Provider | {provider system} | {what this party builds, operates, monitors and changes} |
| Consumer | {consumer system} | {what this party builds, operates, monitors and changes} |

## Interaction

<!-- Common failure: "real-time" with no number. Give volumes with units. If you deviate from the pattern, say how and why. -->

- Pattern: {pattern name}, {any deliberate deviation from it, and why}
- Direction and trigger: {who starts an exchange, and what starts it: a user action, an event, a schedule}
- Volume: typical {n per unit}, peak {n per unit}
- Ordering: {whether order matters, and what guarantees it}

## Interaction flows

<!-- Draw each flow as a Mermaid sequence diagram with an accTitle and an accDescr, then say the same thing in numbered steps beneath it: a diagram alone excludes readers who cannot see it.
One participant for each party in "Parties and responsibilities", plus any gateway or queue that matters; seven or fewer. Message and error names match the operations and errors in "Interface specification" and "Error handling".
Draw the failure the parties must handle (a timeout, a rejected request, an unavailable provider) as an alt branch, or as a second diagram. For a batch-file ICR, draw the upload, the checks, the receipt and the rejection.
Common failure: drawing only the happy path, so the retry and the dead letter appear nowhere until production. -->

{The main exchange, and the failure the parties must handle, in one sentence.}

```mermaid
sequenceDiagram
  accTitle: {The main exchange}
  accDescr: {Two or three sentences: who calls whom, what comes back, and what happens when a part fails.}

  participant C as {Consumer name}
  participant P as {Provider name}

  C->>P: {request message}
  alt normal path
    P-->>C: {response message}
  else a part fails
    P-->>C: {what the consumer is told}
  end
```

1. {Step, naming the party and the message}
2. {Next step, including how the failure is handled}

## Interface specification

<!-- Reference the machine-readable specification (OpenAPI, AsyncAPI, the Open Data Contract Standard, CloudEvents, WSDL); do not restate it. Where the ICR and the specification disagree about the SHAPE of the interface, the specification wins. Where they disagree about anything else (service levels, ownership, error handling), the ICR wins.
For a file exchange with no schema, give the file format, naming convention, encoding and structure here instead. -->

- {specification type} {specification reference} {interface version}: {what it covers}; authoritative copy: {where the authoritative copy lives}
- Design standard followed: {for example a national or organisational API design standard, or "none"}

## Examples

<!-- One example of the main exchange (a request and its response, an event with its envelope, or an excerpt of a file with its name) and one of the main error, in the form the consumer receives it.
Each is valid against the specification above; where a tool can check that, an acceptance criterion says so. Hold no real personal data.
Common failure: examples written by hand that the specification would reject, which the first consumer to copy one discovers. -->

The main exchange:

```
{The request and its response, the event with its envelope, or the file excerpt}
```

The main error, as the consumer receives it:

```
{The error}
```

<!-- This is an optional element. Feel free to remove. -->
## Environments and onboarding

- Environments: {test and production: where each is, and how they differ}
- Test data or sandbox: {what exists, and what it does not simulate}
- Access: {how a new consumer asks, who approves, how long it takes}
- First call: {the smallest exchange that shows a new consumer is connected}

## Data

<!-- Common failure: the classification is recorded but not which fields drive it. For a batch-file or stream ICR, also state the data quality rules; they are optional for other styles. -->

- Entities: {the business entities that cross the interface}
- Classification: {data classification}; driven by: {which fields}
- Personal information: {none, or which fields, and the basis for sharing them}
- Residency: {where the data may be stored and processed}
- Retention: provider {provider retention period}; consumer {consumer retention period}
- Data quality: {the rules the data must meet (completeness, validity, uniqueness), and who is told when they are broken}

## Security

<!-- Reference the controls the pattern already gives you instead of restating them, and list only what this integration adds. -->

- Authentication: {how each party proves who it is, for example OAuth 2.0 client credentials or mutual TLS}
- Credential issue and rotation: {who issues credentials, and how often they change}
- Authorisation: {what each consumer may and may not do}
- Transport: {protocol and minimum TLS version}
- Network path: {public internet, private link or dedicated connection, and any allow-listing}
- Pattern controls inherited: {the pattern}; additional controls: {what this integration adds}

## Service levels

<!-- Each promise is a measurable objective with the point it is measured at. Common failure: objectives with no measurement point. -->

- Availability: {availability target}, measured at {measurement point}
- Latency: {percentile and limit}, measured at {measurement point}
- Throughput: {throughput limit}, beyond it: {behaviour beyond the limit}
- Freshness: {how soon a change at the source is visible to consumers}
- How a consumer learns its limit and its use of it: {response headers or documentation}
- Recovery: time {how long the integration may be down}; point {how much it may lose}
- Support hours for these objectives: {support hours}

## Error handling

<!-- Common failure: retries specified without idempotency, which turns a transient failure into a duplicate. -->

- Errors and their meaning: {each error the provider returns or emits, and what it means to the consumer}
- Timeouts: {on each side}
- Retries: {who retries, how many times, with what backoff}
- Idempotency: {how a duplicate is recognised and made harmless}
- Failed messages or files: {where they go (dead-letter, quarantine) and who is alerted}
- Recovery after an outage: {how a consumer catches up: replay, resend window}

## Change and versioning

<!-- Optionally add a change log of released versions, newest first, as a ### sub-heading of this section. Extra material never gets its own ## heading. -->

- Interface versioning: {the scheme, for example a major version in the path}
- Breaking change means: {what counts as one}
- Notice before a breaking change or deprecation: {notice period}, via {notice channel}
- What each consumer relies on: {fields, behaviours and timings, or a link to its contract tests}
- Changing this ICR: {who approves}

## Observability

<!-- Common failure: logging and alerting on the provider only, so a consumer-side failure is invisible. -->

- Correlation identifier: {the identifier, and how it propagates}
- Logs: {what each side logs, without logging classified payloads unnecessarily}
- Metrics and alerts: {metric, threshold, recipient}

## Support and escalation

| Party | Contact | Hours | Escalation |
| :--- | :--- | :--- | :--- |
| {party name} | {email or channel} | {support hours} | {who is next} |

Severity levels and response targets: {each level, what it means and the response target}

## Acceptance criteria

<!-- Numbered, testable statements that must hold before the integration is agreed and stay true while it is active. Each should be expressible as an automated test (a contract test, a synthetic check or an alert), and says how it is proved. This is the section an AI coding agent turns into failing tests first. A bulleted list is not accepted: number every criterion. -->

1. {A testable statement} — proved by: {the test, synthetic check or alert}
2. {Another testable statement} — proved by: {the test, synthetic check or alert}

<!-- This is an optional element. Feel free to remove. -->
## Related records

- Pattern: {the pattern page}
- Decisions: {the decision records this contract rests on}

<!-- This is an optional element. Feel free to remove. -->
## Open issues

<!-- Unresolved questions, each with an owner and a date. An ICR with open issues cannot move to agreed or active: remove this section only when it is empty. -->

- {The question}: {owner of the question}, {date raised}
