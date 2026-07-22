# Job Army Knife

**A human-in-the-loop prompt toolkit for clearer, evidence-backed job applications.**

Job Army Knife packages two structured AI-assisted workflows for a recurring job-search challenge: turning real experience into focused, credible application materials without inventing achievements or losing the applicant's voice.

Created by [Max Sequeira](https://noospheracr.com/about) during The AI Exchange's Prompting for AI Ops program, this repository is maintained as a transparent learning project and practical reference. It is a prompt library—not a hosted application—and the final judgment always belongs to the user.

## What is included

| Workflow | Purpose | Primary inputs | Output |
| --- | --- | --- | --- |
| [Achievement Description Optimizer](./TOOL%201:%20JOB%20DESCRIPTION%20ITEM%20OPTIMIZER) | Reframe task-heavy résumé bullets around contribution, evidence, and impact. | Role, company, dates, and current experience bullets | A concise set of achievement-oriented résumé bullets |
| [Cover Letter Draft Generator](./TOOL%202:%20COVER%20LETTER%20DRAFT%20GENERATOR) | Build a tailored first draft grounded in the applicant's résumé and the target role. | Résumé, job description, company context, and relevant keywords | A structured, one-page cover-letter draft |

The source prompts were originally written for ChatGPT and the OpenAI Playground. They can be adapted to current chat interfaces or other general-purpose language models, but behavior will vary by model and provider.

## How the workflow works

```mermaid
flowchart LR
    A[Résumé evidence] --> D[Selected prompt workflow]
    B[Target role] --> D
    C[Company context] --> D
    D --> E[AI-assisted draft]
    E --> F[Accuracy, evidence, and tone review]
    F --> G[Final application material]
```

The operating principle is simple: **AI helps structure and challenge the draft; the applicant owns the facts, decisions, and final language.**

## Quick start

1. Choose the workflow that matches the task.
2. Open the corresponding prompt file and read the complete instructions.
3. Copy the workflow into your preferred AI assistant, adapting system-instruction placement to that interface.
4. Provide only the information the workflow requests.
5. Review every sentence against your source résumé and supporting evidence.
6. Revise for accuracy, tone, brevity, and fit before using the result.

No API setup or software installation is required for the prompt-only workflows. Access requirements and possible costs depend on the AI provider you choose.

## Prompt-design principles

The two workflows use a common structure:

- **Progressive context capture** before drafting.
- **Explicit output constraints** for focus and consistency.
- **Evidence grounding** to reduce unsupported claims.
- **Audience alignment** around the hiring manager and target role.
- **Human review gates** before any material is submitted.
- **Iterative revision** instead of treating the first response as final.

## Responsible use

- Never add metrics, credentials, employers, responsibilities, or outcomes that you cannot substantiate.
- Treat generated content as a draft, not as verified professional advice.
- Remove confidential client information, sensitive personal data, and unnecessary identifiers before sharing material with an AI provider.
- Check the privacy, retention, and acceptable-use terms of the provider you use.
- Preserve your own voice. A polished application should still sound like the person who will attend the interview.
- Follow each employer's application rules and disclose AI assistance when required.

This repository does not collect or process user data. Any information pasted into a third-party AI service is governed by that provider's policies.

## Project status

**Public learning project — usable, documented, and open to improvement.**

The current release contains the two original prompt workflows. The next iteration is intended to make the library more model-neutral and easier to evaluate with repeatable examples.

### Roadmap

- Modernize the individual prompt instructions for current AI interfaces.
- Add synthetic before-and-after examples that do not expose applicant data.
- Add an evidence and hallucination review checklist.
- Separate reusable prompt modules from provider-specific operating instructions.
- Document test cases for tone, factuality, and role alignment.

## Explore the wider system

Job Army Knife is one part of a broader portfolio covering MarTech, eCommerce, customer data, analytics, and practical agentic AI:

- [Job Army Knife project page](https://noospheracr.com/projects/job-army-knife)
- [Max Sequeira portfolio](https://noospheracr.com)
- [LinkedIn](https://www.linkedin.com/in/max-sequeira-g/)
- [GitHub profile](https://github.com/Noospheracr)

## Feedback

Questions, improvement ideas, and responsible-use observations are welcome through [GitHub Issues](https://github.com/Noospheracr/JobArmyKnife/issues).
