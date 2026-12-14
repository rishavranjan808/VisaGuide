# VisaGuide AI

**A source-grounded AI assistant for UK immigration and visa guidance.**

VisaGuide AI is a conversational immigration assistant built with Streamlit, Groq, and the official GOV.UK Search API.

It retrieves relevant UK government guidance, extracts information from official immigration pages, and uses an LLM to generate contextual answers with source citations and direct GOV.UK links.

The system is designed to keep immigration responses grounded in published government guidance rather than relying solely on the model's internal knowledge.

> GOV.UK retrieval. Grounded reasoning. Cited immigration guidance.

## What it does

- **Official source retrieval:** Searches the GOV.UK Search API for relevant immigration guidance.
- **Page extraction:** Retrieves and extracts content from official `gov.uk` and `www.gov.uk` pages.
- **Grounded response generation:** Uses Groq to generate answers based on retrieved government guidance.
- **Source citations:** Attaches numbered citations and direct GOV.UK links to responses.
- **Answer guardrails:** Uses prompts and validation rules to reduce unsupported claims and avoid guessing immigration requirements.
- **Conversational context:** Maintains multi-turn chat context for follow-up questions.
- **Topic navigation:** Provides a sidebar reference for common UK immigration routes and conversation reset functionality.

## Retrieval and Answer Pipeline

```mermaid id="visaguide01"
flowchart TD
    A([User Immigration Query]) --> B[Streamlit Chat Interface]
    B --> C[GOV.UK Search API]
    C --> D[Relevant Search Results]
    D --> E[Official Page Retrieval]
    E --> F[Content Extraction]
    F --> G[Retrieved Guidance + Chat Context]
    G --> H[Prompt and Guardrails]
    H --> I[Groq LLM Inference]
    I --> J[Grounded Answer Generation]
    J --> K[Numbered Source Citations]
    K --> L[Direct GOV.UK Links]
    L --> B
```

## Immigration Coverage

The assistant supports questions across multiple UK immigration routes and related topics:

| Category | Topics |
|---|---|
| Work routes | Skilled Worker, Health and Care Worker, Scale-up Worker |
| Study routes | Student visa, Graduate visa |
| Family routes | Family and Spouse visas |
| Visitor routes | Standard Visitor visa |
| Talent and business | Global Talent, Innovator Founder, High Potential Individual |
| Immigration administration | Sponsor licences, self-sponsorship context |
| Settlement | Indefinite Leave to Remain (ILR), British citizenship |

Coverage depends on the availability and relevance of retrieved GOV.UK guidance.

## Source and Response Handling

| Stage | Implementation |
|---|---|
| User interaction | Streamlit chat interface |
| Search | GOV.UK Search API (`gov.uk/api/search.json`) |
| Source filtering | Official GOV.UK domains |
| Content retrieval | Official immigration guidance pages |
| Context management | Multi-turn conversation history |
| LLM inference | Groq API |
| Response generation | Retrieval-grounded prompting and guardrails |
| Citations | Numbered references with direct source URLs |

## Technology Stack

| Layer | Technology |
|---|---|
| Language | Python |
| LLM inference | Groq |
| Knowledge source | GOV.UK |
| Search integration | GOV.UK Search API |
| Retrieval | HTTP-based search and page extraction |
| Application interface | Streamlit |
| Configuration | Python dotenv |

## Project Structure

```text
uk-visa-chatbot/
│
├── app.py
│   Main Streamlit application
│   Chat interface, GOV.UK retrieval,
│   LLM orchestration, and response generation
│
├── requirements.txt
│   Python dependencies
│
├── .env
│   Local API credentials (not committed)
│
└── README.md
```

## Running Locally

**Requirements:** Python 3.10+, Groq API key, and internet access.

```bash
git clone https://github.com/rishavranjan808/uk-visa-chatbot.git
cd uk-visa-chatbot

python -m venv .venv
```

Activate the environment:

```powershell
# Windows PowerShell
.venv\Scripts\Activate.ps1
```

```bash
# macOS / Linux
source .venv/bin/activate
```

Install dependencies:

```bash
pip install -r requirements.txt
```

Create a `.env` file:

```env
GROQ_API_KEY=your_groq_api_key
```

Launch:

```bash
streamlit run app.py
```

## Engineering Considerations

- **Authoritative source retrieval:** Immigration information is retrieved from official GOV.UK pages rather than relying exclusively on LLM knowledge.
- **Domain filtering:** Source extraction is restricted to official GOV.UK domains.
- **Grounded generation:** Retrieved guidance is supplied as context for response generation.
- **Citation handling:** Answers include numbered source references and direct links to the underlying guidance.
- **Conversational continuity:** Chat history supports follow-up questions within the same conversation.
- **Uncertainty handling:** Guardrails aim to reduce unsupported answers when retrieved information is insufficient.

## Limitations and Next Steps

VisaGuide AI is an informational prototype, not a regulated immigration advice service.

Potential improvements include:

- Retrieval evaluation using a curated immigration question-answer dataset.
- Citation accuracy and source-grounding evaluation.
- Query expansion and improved search relevance.
- Better handling of conflicting or outdated guidance.
- Effective dates and last-updated metadata for retrieved sources.
- Structured eligibility questionnaires for individual visa routes.
- Conversation memory and user-specific case context.
- Retrieval tracing, latency monitoring, and structured error reporting.
- Automated tests for source filtering and citation generation.

## Disclaimer

VisaGuide AI provides general immigration information for educational purposes only. It does not provide regulated legal or immigration advice, determine individual eligibility, or guarantee the accuracy or currency of generated responses. Immigration rules can change. Always verify requirements against current [GOV.UK guidance](https://www.gov.uk/) and consult an appropriately regulated immigration adviser for personal cases.
