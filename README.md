# LinkedIn & Blog Content Pipeline for a B2B Software Consultancy

**An n8n workflow that turns a week of industry news into two ranked, on-brand article drafts, each with a bilingual LinkedIn post and a branded infographic, ready for human review.**

**Status:** functional. The original workflow was tested end to end on n8n Cloud. This repository contains an anonymised copy of it.

![Diagram of the n8n workflow](workflow.png)

## The Business Problem

IT consultancies and founders sell expertise, and LinkedIn is where they show it. Producing that content by hand breaks down for predictable reasons:

- **The experts are the bottleneck.** The people who know the subject are also the ones delivering client work.
- **Consistency and quality compete.** Posting every week tends to mean thin content. Writing carefully tends to mean long gaps. The company this was built for had published 25 articles, at an irregular pace, and nothing for almost 12 weeks when the project started.
- **Topic choice is ad hoc.** Without a record of what has been covered, teams repeat themselves and miss their own services. One regulatory service with a 2027 deadline had no articles at all.
- **Generic AI text does not fix it.** Without company context, a model produces copy that could belong to any competitor.

The goal was to automate research, prioritisation and first drafts, and leave judgement and sign-off to a person.

## The Solution & Architecture

Each LinkedIn post is derived from a researched article, not from a bare prompt. The pipeline runs every Monday at 08:00 (Europe/Madrid).

```mermaid
flowchart TD
    subgraph IN["1. Input"]
        A[Brand memory<br/>Google Doc]
        B[Published articles<br/>Google Sheet]
        C[Team topic ideas<br/>n8n form to Sheet]
        D[4 RSS feeds<br/>last 8 days]
    end
    subgraph RES["2. Research and filtering"]
        E[Claude Sonnet + web search<br/>8 to 15 topics, 5 scores each]
        F[Code node<br/>weighted total, sort, pick top 2]
    end
    subgraph GEN["3. AI generation"]
        G[Claude Opus + web search<br/>article in Catalan and Spanish]
        H[Claude Sonnet<br/>LinkedIn post + image brief]
        I[Gemini image model<br/>1:1 infographic]
    end
    subgraph REV["4. Human review"]
        J[Email to reviewer<br/>drafts, posts, images]
    end
    subgraph OUT["5. Output"]
        K[Reviewer adds logo<br/>and publishes manually]
        L[(Google Sheets + Drive<br/>ranking, drafts, creatives)]
    end
    A & B & C & D --> E --> F --> G --> H --> I --> J --> K
    F --> L
    G --> L
    I --> L
    L -. "covered topics feed the next run" .-> B
```

**Nothing is published automatically.** The workflow ends with an email; a person edits, approves and posts.

## Key Engineering Decisions

### The model scores, code decides
Claude rates each topic from 0 to 10 on five criteria. A Code node clamps the scores, applies the weights, breaks ties on timeliness and selects the top two. The weights are explicit and editable, and the full ranking is logged with a reason for each topic.

| Criterion | Weight |
|---|---|
| Relevance to the company's services | 30% |
| Timeliness | 25% |
| Gap in existing content | 20% |
| Business priority | 15% |
| Audience interest | 10% |

### Prompt engineering
- **Separate prompts for separate jobs:** ranking, article drafting and LinkedIn copy each have their own prompt and output format.
- **JSON contracts:** each prompt specifies the exact JSON to return, so later nodes work with fields instead of free text.
- **Factual guardrails:** prompts forbid invented figures and named clients. Article prompts also ask for links to original sources.
- **Structured image briefs:** the copy step returns a headline, layout type (comparison, flow, list or phrase) and short text elements. Code assembles these into the final image prompt.

### Brand voice as editable data
- Services, audience, tone, LinkedIn style and editorial rules live in one document, which is sent as the system prompt for all three Claude steps.
- The marketing team can change the voice in Google Docs. The next run picks it up without a workflow change.
- LinkedIn rules are specific: a hook of up to 12 words, 80 to 150 words of body, one idea, 1 or 2 emojis at most and 3 to 5 hashtags.
- Spanish and Catalan versions are adapted, not translated literally.

### Modularity
- Models, document IDs, reviewer address and image style sit in one configuration node. Two exceptions are listed under [Setup](#how-to-run--setup).
- Preparing a request, calling the API and parsing the response are separate nodes, so each can be inspected or rerun alone.
- The creative stage was added as a second phase on top of the article pipeline.

### Error handling

| Failure | Behaviour |
|---|---|
| Claude API error | Up to 3 attempts, 5 seconds apart |
| Refused, paused, truncated or non-JSON response | Run stops with a specific error message |
| RSS feed unavailable | Run continues with the remaining sources |
| Image generation fails | 2 attempts, then the text is still delivered and the email flags the missing image |

### Cost and token control
- **Model routing:** Sonnet handles ranking and social copy. Opus is used only for the two long-form articles.
- **Rank before writing:** 8 to 15 topics are scored, but only two are drafted.
- **Bounded inputs:** at most 60 headlines, 8 web searches for ranking and 5 per article, and the first 4,000 characters of an article for its LinkedIn post.

### Version control
The whole workflow, including prompts and scoring logic, is one exported JSON file. Keeping it in Git makes prompt changes reviewable as diffs and gives a known version to re-import. API keys stay in n8n's credential store and are not in the export.

## Tech Stack

| Layer | Tool |
|---|---|
| Orchestration | n8n (31 nodes, schedule and form triggers) |
| Custom logic | JavaScript in n8n Code nodes |
| Ranking and LinkedIn copy | `claude-sonnet-5-5` (Anthropic Messages API) |
| Article drafting | `claude-opus-5-5` (Anthropic Messages API) |
| Research | Anthropic web search tool, RSS |
| Image generation | Gemini `gemini-3.1-flash-image` |
| Storage | Google Sheets, Google Docs, Google Drive |
| Review delivery | Gmail |
| Development | Claude, used to help build the workflow and its documentation |

## Repository Structure

```text
.
├── README.md                 # This file
├── workflow.png              # Diagram of the n8n workflow: every node and connection
├── n8n_blog_agent.json       # Importable n8n workflow: nodes, prompts and scoring logic
├── memoria_marca.md          # Brand memory template: services, audience, tone, editorial rules, LinkedIn style
├── configuracio_n8n.md       # Setup guide for the article pipeline (Catalan)
├── configuracio_creatius.md  # Setup guide for LinkedIn posts and images (Catalan)
├── articles.csv              # Sheet template: catalogue of published articles, with one example row
├── full_temes_proposats.csv  # Sheet template: topics proposed by the team
├── full_ranking.csv          # Sheet template: weekly topic scores
├── full_esborranys.csv       # Sheet template: article drafts
└── full_creatius.csv         # Sheet template: LinkedIn copy, image links and prompts
```

In this anonymised version, company details are replaced with `[EMPRESA]`, `[DOMINI]` and example values.

Workflow node names, prompts and guides are in Catalan, the client team's working language.

## How to Run / Setup

**Prerequisites:** an n8n instance (Cloud or self-hosted), an Anthropic API key with credit, a Gemini API key with billing enabled, and a Google account.

1. **Get the files and open n8n.** Skip `npx n8n` if you use n8n Cloud.

   ```bash
   git clone https://github.com/janprat/linkedin-blog-automation-pipeline.git
   cd linkedin-blog-automation-pipeline
   npx n8n   # opens at http://localhost:5678
   ```

2. **Create the Google Sheet** with these exact tab names, importing one CSV into each:

   | Tab | File |
   |---|---|
   | `articles` | `articles.csv` |
   | `temes_proposats` | `full_temes_proposats.csv` |
   | `ranking` | `full_ranking.csv` |
   | `esborranys` | `full_esborranys.csv` |
   | `creatius` | `full_creatius.csv` |

3. **Create the brand memory:** replace `[EMPRESA]`, `[DOMINI]` and the `example.com` links in `memoria_marca.md` and the workflow JSON with your own values. Paste `memoria_marca.md` into a Google Doc. Create a Drive folder for the images.

4. **Import the workflow:** in n8n, choose *Import from File* and select `n8n_blog_agent.json`.

5. **Fill in the `Configuració` node.** The workflow does not read a `.env` file; these fields replace it.

   | Field | Value |
   |---|---|
   | `SHEET_ID` | Google Sheet ID |
   | `MEMORIA_DOC_ID` | Google Doc ID |
   | `DRIVE_FOLDER_ID` | Drive folder ID |
   | `EMAIL_REVISOR` | Reviewer's email address |
   | `MODEL` | Article model (default `claude-opus-5-5`) |
   | `MODEL_XARXES` | LinkedIn copy model (default `claude-sonnet-5-5`) |
   | `GEMINI_IMAGE_MODEL` | Image model (default `gemini-3.1-flash-image`) |
   | `ESTIL_IMATGE` | Visual style added to every image prompt |

   Two values are set elsewhere: the Sheet ID must also go in `Guarda tema proposat`, and the ranking model (`claude-sonnet-5-5`) is set in the code of `Prepara context`.

6. **Add credentials in n8n.** Never put keys in the workflow file.

   | Credential | Type | Header name |
   |---|---|---|
   | Anthropic | Header Auth | `x-api-key` |
   | Gemini | Header Auth | `x-goog-api-key` |
   | Sheets, Docs, Drive, Gmail | Google OAuth2 | n/a |

7. **Test, then activate.** Set `EMAIL_REVISOR` to your own address and execute from the `Cada dilluns 8:00` node. Check the Sheet, the Drive folder and the email, then switch the workflow to *Active*.

## Results & Impact

The original workflow was tested end to end on n8n Cloud.

**What one complete run delivers**
- 8 to 15 topics scored and logged
- 2 articles, each in Catalan and Spanish, with slug, meta description, tags and sources
- 2 LinkedIn posts, each in both languages, with hashtags and alt text
- 2 square infographics in the brand palette
- 1 review email containing everything

Time saved, cost per run and LinkedIn engagement have not been measured yet.

## Next Steps / Roadmap

1. **Analytics feedback loop:** record LinkedIn results per post and use them to adjust the ranking weights.
2. **Publishing after approval:** let the reviewer approve a draft in the Sheet, then schedule the post through the LinkedIn API. Human sign-off stays mandatory.
3. **Automatic logo placement:** add the logo to the reserved corner of each image, which is currently a manual step.

## Author

**Jan Prat López**, Business & Technology @ UAB

AI & Automation Portfolio: [github.com/janprat](https://github.com/janprat)
