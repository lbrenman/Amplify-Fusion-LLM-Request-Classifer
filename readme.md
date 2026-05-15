# Amplify Fusion LLM Request Classifer

An Amplify Fusion LLM Request Classifer that can be used in an LLM Orchestration/Router applications. It uses a hybrid approach to classifying user prompts in order to route them to the most suitable LLM model. Combines fast keyword-based heuristics with an LLM-powered fallback classifier for ambiguous requests. The keyword-based heuristics is provided as a Java Service and the entire classifier is delivered as a Service that encapsulates the LLM-powered fallback classifier.

The Java Service can be run on a **shared data plane**.

The model router itself is not implemented as it is application specific but could be implemented as a Switch component in yout Fusion integrations.

A project export is provided for installation in your Fusion tenant.

## Architecture

```
User prompt
     │
     ▼
┌──────────────────────────┐
│  Fusion Java Service     │
│  (Keyword Heuristic)     │
│                          │
│  Returns:                │
│  - category              │
│  - confidence            │
│  - matchCount            │
└──────────┬───────────────┘
           │
           ▼
    confidence is
    high or medium?
       /        \
     YES         NO (low / none)
      │           │
      ▼           ▼
  Use category   ┌─────────────────┐
  directly       │  Groq Classifier │
      │          │  (LLM fallback)  │
      │          └────────┬────────┘
      │                   │
      ▼                   ▼
┌─────────────────────────────────┐
│         Model Router            │
│                                 │
│  coding        → Claude Sonnet  │
│  creative      → Claude Opus    │
│  analysis      → GPT-4o         │
│  math          → Claude Sonnet  │
│  doc_gen       → Claude Sonnet  │
│  translation   → GPT-4o        │
│  general_chat  → Claude Haiku   │
└─────────────────────────────────┘
```

## How It Works

### Step 1: Keyword Heuristic (Fusion Java Service)

The `LLMRouter_ClassifyRequest` Java service runs as the first step in a Fusion pipeline. It uses `String.contains()` keyword matching (since `java.util.regex` is not on the shared data plane whitelist) to classify prompts into one of seven categories.

**Categories:** `coding`, `document_generation`, `creative_writing`, `math`, `analysis`, `translation`, `general_chat`

**Scoring:** Each category has multiple keyword groups. Each group that matches counts as +1. The highest-scoring category wins.

**Confidence levels:**
- `high` — 3+ keyword groups matched (or code block / code syntax detected)
- `medium` — 2 keyword groups matched
- `low` — 1 keyword group matched
- `none` — no keywords matched, defaults to `general_chat`

**Early exit:** If the prompt contains triple-backtick code blocks or direct code syntax (`const`, `import`, `function`, `def`, `=>`, etc.), it immediately returns `coding` with `high` confidence, skipping all other checks.

### Step 2: Routing Decision

- **High or medium confidence** → use the heuristic's category directly and route to the target model. No LLM call needed.
- **Low or none confidence** → call the Groq classifier for a more accurate classification.

### Step 3: Groq Classifier (LLM Fallback)

When the heuristic isn't confident enough, a fast Groq call determines the category. Use `llama-3.3-70b-versatile` or `llama-3.1-8b-instant` for speed.

**API call:**

```json
{
  "model": "llama-3.3-70b-versatile",
  "messages": [
    {
      "role": "system",
      "content": "You are a request classifier. Classify the user's request into exactly one category.\n\nCategories:\n- coding: writing, debugging, or explaining code; questions about programming languages, frameworks, APIs, databases, DevOps tools, or software architecture\n- document_generation: writing formal or professional documents such as letters, memos, emails, reports, proposals, resumes, articles, blog posts, press releases, or essays\n- creative_writing: writing fiction, poetry, songs, screenplays, stories, or other imaginative/narrative content\n- math: calculations, equations, proofs, statistics, algebra, calculus, or any numerical/mathematical problem\n- analysis: comparing options, evaluating trade-offs, summarizing information, SWOT/ROI analysis, pros and cons, or reviewing data and trends\n- translation: translating text between languages, localization, or internationalization\n- general_chat: greetings, casual questions, trivia, opinions, recommendations, or anything that does not fit the above categories\n\nRespond with ONLY the category name, nothing else. No explanation, no punctuation, no formatting."
    },
    {
      "role": "user",
      "content": "{{original_user_prompt}}"
    }
  ],
  "temperature": 0,
  "max_tokens": 20
}
```

Key settings: `temperature: 0` for deterministic output, `max_tokens: 20` since only one word is needed. Typical response time is under 100ms.

## Fusion Java Service Setup

### Input Panel

| Name | Type |
|---|---|
| `prompt` | String |

### Output Panel

| Name | Type |
|---|---|
| `category` | String |
| `confidence` | String |
| `matchCount` | Number |
| `error` | String |

### Notes

- The service targets the **shared data plane** — no external libraries are used.
- Only whitelisted classes are used (`java.util.*`).

## When the Heuristic Gets It Wrong

The keyword approach breaks down when domain-specific keywords appear in prompts that aren't actually asking for code. Common patterns:

| Prompt | Heuristic Says | Groq Corrects To | Why |
|---|---|---|---|
| Compare React vs Vue vs Angular | coding | analysis | Framework names trigger coding, but intent is comparison |
| Write a Python tutorial for beginners | coding | document_generation | Language name triggers coding, but ask is to write a document |
| Write a story about a programmer who debugs the matrix | coding | creative_writing | "debug" and "program" trigger coding, but it's fiction |
| Draft an email about the new Docker deployment | coding | document_generation | "Docker" + "deploy" trigger coding, but ask is to draft an email |
| Calculate the ROI of migrating to Kubernetes | coding | analysis | "Kubernetes" triggers coding, but intent is ROI analysis |
| Is GraphQL better than REST? | coding | analysis | Tech keywords trigger coding, but it's a comparison question |

These cases are exactly why the hybrid approach exists. Most of them have `low` confidence from the heuristic and would be routed to Groq automatically. A few have `medium` confidence — if this proves problematic in practice, tighten the threshold to only trust `high` confidence.

## Test Data

A test suite of 69 prompts is provided in `test_data.json`, covering all 7 categories across all confidence levels. The last 12 entries include a `groq_override` field showing where the Groq classifier would return a different (typically more accurate) result than the heuristic, along with explanatory notes.

Examples where the LLM is used and determines a different category that the Keyword Heuristics

* Compare React vs Vue vs Angular for enterprise applications
* Translate this Python error message into plain English