# Serenity Clinic AI Workflow

*A working prototype that turns a physiotherapy clinic's paper-and-phone appointment process into a triaged, staff-reviewed digital workflow.*

`Dify` `Gemini API` `Zapier` `Google Forms` `Google Sheets` `Prompt engineering`

> All testing used invented patients and invented data. This is a  prototype, not clinical software.

## The problem

Serenity Wellness Clinic in Tema, Ghana serves about 60 active patients with paper intake forms, handwritten records, phone calls, and a wall calendar. Staff read long forms before every consultation, patients forget their exercises, bookings collide, and urgent symptoms hide in the paperwork.

## The solution

A patient fills in one online form. The system sorts the request, flags red-flag symptoms, writes a structured record, and alerts the receptionist. Three AI assistants help staff with intake records, exercise handouts, and general social posts. A person reviews every output, and nothing confirms an appointment automatically.

## How a request moves

```mermaid
flowchart LR
    A["Patient form<br/>Google Forms"] --> B["Bookings sheet<br/>Google Sheets"]
    B --> C["AI check<br/>Zapier"]
    C -->|writes tier and summary| B
    C --> D{"Alert type"}
    D -->|EMERGENCY| E["Phone-now alert to staff<br/>Emergency-care message to patient"]
    D -->|Anything else| F["Review alert to staff<br/>Not-yet-confirmed message to patient"]
```

## My role

I built the technical side of this project: the three Dify assistants, the Zapier automation, the Google Form and sheet, and the prompts. My teammates tested each step, reported what they found, and suggested how to improve the prompts. I used their feedback to improve the prompts.

## The three assistants

**Intake Assistant.** Staff paste a patient's own words. The assistant returns a structured record that quotes the patient, lists what is missing, and sets a red-flag tier. It never explains a cause.

**Education Assistant.** Staff paste an intake record and the exercises the physiotherapist prescribed. The assistant writes a one-page handout. It adds no exercise, no medicine advice, and no recovery time. A knowledge base of ten NHS leaflets supplies plain descriptions only.

**Content Assistant.** Staff name a topic. The assistant drafts a week of general posts, with no patient stories and no cure claims, for a person to approve.

Prompts for all three, and for the Zapier AI step, sit in `prompts/`.

## Design decisions

- **Higher tier wins.** When two risk tiers fit a message, the system picks the higher one, because a missed warning costs more than an extra review.
- **Fixed text for safety wording.** Emergency lines and handout sections use exact clinic-approved sentences, so the model has no chance to improvise advice.
- **Leaflets feed descriptions only.** NHS leaflets contain exercises and medicine advice, and the prompt bars the assistant from copying either.
- **Local languages go to a person.** Twi, Ga, and Pidgin messages always reach the physiotherapist, and the system never claims to understand them.
- **No automatic confirmation.** The receptionist checks the calendar and confirms by hand.

## What I tested, and what broke

Twenty client scenarios went into the log (`test-log/test_log.csv`). Eight passed, two partly passed, one failed and received a fix, three runs were invalid because test messages merged, and six did not run. Free-tier quota and overload errors blocked the retests.

Failures worth reading:
- A medicine question scored NONE, because no rule covered medicines. A new rule now sets REVIEW.
- A handout copied a posture tip from a leaflet. Fixed texts and a "never take from the documents" rule closed the gap.
- The Zap wrote results to the wrong row, because the Row field held a typed number. The field now follows the new entry.
- The form accepted a No on consent. A required checkbox replaced the Yes or No question.

## Limits and next steps

The red-flag list is a draft, and a licensed physiotherapist has not approved it. The automation ran on a 14-day Zapier trial. Free AI tiers cap daily requests and allow the provider to read content, so real patient data needs a paid tier and a privacy review. Retrieval sometimes pulls leaflets for other conditions. No real Twi or Ga sentence was available for testing. The crisis contact and the clinic phone number are blank on purpose. Next steps: clinician sign-off, the six untested scenarios, a shared calendar, and attendance follow-up.

## Repository map

```
prompts/        system prompts for each assistant and the AI step
docs/           Zapier configuration and the presentation
test-log/       test log, limits and errors, and the workbook
data-sources/   register of every source, with publisher, link, and retrieval date
CHANGELOG.md    which prompt edits were tested and which await a retest
```

## Run it yourself

1. Create a Dify Cloud account, add a Gemini API key under Model Provider, and create one Chatbot app for each prompt in `prompts/`.
2. For the Education Assistant, upload leaflets listed in `data-sources/data_sources.csv` as a knowledge base.
3. Build the Google Form and a linked sheet, then build the Zap as described in `docs/zapier-workflow.md`.
4. Test with invented patients only.
