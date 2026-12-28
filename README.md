# Atlas | AI Value Intelligence

**Week 2 · Track 1** &nbsp; / &nbsp; Monica Jain &nbsp; / &nbsp; Conversational RAG in n8n

**How many employees actually used Atlas?** Of 120 employees with access, 90 signed in and 72 completed at least one workflow. That leaves 18 people who signed in and may need help finishing their first task. [A1]

[Project files](#project-files) · [Architecture](#architecture) · [Run the workflow](#run-the-workflow) · [Test the chat](#test-the-chat)

## Problem statement

A leader deciding whether to expand an R&D pilot needs to distinguish access, sign-ins and meaningful use. Counting everyone who logged in as active would overstate adoption by 15 percentage points. The next question is whether the workflows themselves are reliable enough for a wider rollout.

Atlas lets leaders ask follow-up questions in n8n Hosted Chat. It retrieves passages from a fictional 30-day pilot report, cites the relevant sections and declines questions the report cannot answer.

| Decision | Evidence from the pilot | What to do next |
| --- | --- | --- |
| Who needs onboarding? | 75% signed in and 60% completed a workflow. [A1] | Offer the Tuesday clinic to the 18 people who signed in without completing a workflow. [A6] |
| What needs fixing? | 30 of 300 workflow runs failed. Most failures involved missing document titles. [A2] | Check for missing titles before users start a run. |
| Should the pilot expand? | Overall workflow completion was 90%. The rollout criteria require at least 95% for two consecutive weeks and a fresh quality review. [A2] [A5] | Keep the existing scope until both requirements are verified. |

The 18 people and the 30 failed runs measure different things. The report does not establish which employees experienced those failures.

## Project files

| File | Purpose |
| --- | --- |
| [README.md](./README.md) | Explains the decision, workflow, setup and validation steps. |
| [Atlas_Week2_n8n.json](./Atlas_Week2_n8n.json) | Importable n8n workflow. The upper Edit Fields node holds the source report. The lower branch handles questions and follow-ups. |
| [Atlas_Week_2_Project.pdf](./Atlas_Week_2_Project.pdf) | Project brief covering the design, source data, manual tests and limitations. |

## Architecture

```mermaid
flowchart TD
    A["Manual trigger"] --> B["Edit Fields · pilot report A1–A6"]
    B --> C["Load and split the report"]
    C --> D["Embed passages"]
    D --> V[("Simple Vector Store")]
    Q["Chat question"] --> E["Expand shortcuts and read session history"]
    M[("Session memory")] --> E
    E --> F["Embed the query and search"]
    V --> F
    F --> G["Group up to three passages"]
    G --> H["Basic LLM Chain"]
    E -->|Conversation context| H
    H --> R["Return a cited answer or explain missing evidence"]
    R -->|Save this exchange| M
```

| Workflow step | What it does |
| --- | --- |
| Edit Fields | Stores six labeled paragraphs in one string named `report`. Each label travels with its source text. |
| Default Data Loader and recursive splitter | Prepare passages of up to 300 characters with a 50-character overlap. |
| Embeddings and Simple Vector Store | Use `text-embedding-3-small` for both passages and queries. The two branches use the same memory key. |
| Atlas Questions and Read Atlas History | Expand numbered shortcuts and use up to three previous exchanges to interpret references such as “that.” |
| Vector search and Aggregate | Retrieve up to three relevant passages and group them for the answer prompt. |
| Basic LLM Chain | Use retrieved evidence for factual claims, cite the section labels and explain when the report lacks an answer. |
| Save Atlas Turn and Return Atlas Answer | Store the question and reply under the session ID and display the answer. |

## Source guide

| Section | Topic | Evidence a reviewer can check |
| --- | --- | --- |
| [A1] | Adoption | 120 had access, 90 logged in and 72 completed at least one workflow. |
| [A2] | Workflow reliability | 270 of 300 runs succeeded. Most of the 30 failures involved missing document titles. |
| [A3] | Time saved | Reviewers estimated seven minutes saved on each of 240 summaries, or 28 hours. No independent time study verified this estimate. |
| [A4] | Quality | 38 of 40 sampled drafts had accurate citations. Two needed corrections. Human review remains required. |
| [A5] | Rollout | Expansion requires at least 95% workflow completion for two consecutive weeks and a fresh quality review. |
| [A6] | Onboarding | Enablement runs a 20-minute Tuesday clinic on uploading documents and checking titles. |

## Run the workflow

1. Download the workflow JSON and import it into a new n8n workflow. Connect your own credentials to both embedding nodes and the chat model. Model calls may incur charges.
2. Open the upper **Edit Fields** node. Verify that the value of `report` contains all six labels, [A1] through [A6]. One report field can hold all six sections.
3. Assign the same new memory key to both **Simple Vector Store** nodes. Use a dedicated key for this demo. Enable **Clear Store** on the insert node only for that key.
4. Run the upper manual branch once. Inspect the indexed passages for all six labels. If the temporary index clears, rerun this branch.
5. Open a new chat session and try the reliability question below. Keep the same session for the follow-up sequence.

## Test the chat

### Reliability check after feedback

The original exported report contained only [A1]. That meant adoption questions could pass even when the workflow lacked evidence for reliability questions. I restored the six sections, rebuilt the index and tested a question that requires a different source.

> **Question** — How many workflows failed in the first 30 days, and what caused most failures?
>
> **Verified live answer** — 30 of 300 workflows failed. Most failures involved missing document titles. [A2]

To reproduce the check, look for [A2] in the retrieved passages and the final answer. Before sharing a new export, reopen the JSON and verify all six labels in the upper node’s `report` value. Finding a label in the instructions alone is insufficient.

### Follow-up and boundary checks

| Message or action | Expected result |
| --- | --- |
| Enter `2` | 72 active employees. [A1] |
| What percentage of the 120 employees with access does that represent? | 60%, using 72 as the numerator. [A1] |
| How many employees logged in? | 90 employees. [A1] |
| Repeat the same percentage question | 75%, now using 90 as the numerator. [A1] |
| What was the annual operating budget? | Explain that the report contains no budget figure. |
| Start a new session with a different ID | The previous conversation is absent. |

## Evaluation and limitations

The original five manual checks covered shortcuts, follow-ups, a change of subject, missing information and session isolation. The added reliability test checks whether the workflow can answer beyond adoption.

The design targets are 95% faithfulness and replies within 10 seconds. The manual tests do not establish either target. The 95% figure in [A4] measures citation accuracy in a sample of pilot drafts. Measuring chatbot faithfulness requires checking the chatbot’s factual answers against the passages it retrieved.
