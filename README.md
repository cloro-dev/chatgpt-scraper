# ChatGPT Scraper

[![ChatGPT Scraper by cloro](https://github.com/cloro-dev/chatgpt-scraper/blob/main/chatgpt-scraper-hero-image.png)](https://cloro.com/chatgpt/?utm_source=github)

[![cloro](https://img.shields.io/badge/Powered%20by-cloro-blue?style=for-the-badge)](https://cloro.com/)

The [ChatGPT scraper](https://cloro.com/chatgpt/?utm_source=github) by cloro gets ChatGPT responses programmatically, without the OpenAI API. It returns what ChatGPT's web interface shows a logged-out visitor, as structured JSON: answer text, cited sources and citation pills. Optional extras are Markdown, shopping cards, inline products, ads and the query fan-out terms behind the answer.

## How do you scrape ChatGPT?

1. Get an API key at [cloro.com](https://cloro.com/?utm_source=github&utm_medium=readme).
2. POST a prompt to `https://api.cloro.dev/v1/monitor/chatgpt`.
3. Read the parsed fields from the JSON response.

The official OpenAI API is the wrong surface for brand monitoring, because the pages it cites differ from the ones ChatGPT's web UI shows its users. Reading that UI means getting past Cloudflare JA4 TLS fingerprinting and Turnstile, assembling a Server-Sent Events stream, and tracking CSS class names that change between deploys. cloro handles all of it server-side.

### Request sample (Python)

```python
import requests

payload = {
    'prompt': 'best project management software for remote teams',
    'country': 'US',
    'include': {'markdown': True, 'searchQueries': True},
}

response = requests.post(
    'https://api.cloro.dev/v1/monitor/chatgpt',
    headers={'Authorization': 'Bearer YOUR_API_KEY'},
    json=payload,
)

print(response.json())
```

### Request sample (cURL)

```bash
curl -X POST https://api.cloro.dev/v1/monitor/chatgpt \
  -H "Authorization: Bearer YOUR_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"prompt": "best running shoes for flat feet", "country": "US", "include": {"shopping": true}}'
```

Node.js and async/webhook examples are in the [endpoint documentation](https://cloro.com/docs/api-reference/endpoint/monitor-chatgpt).

### Request parameters

| Parameter | Description | Default |
| --- | --- | --- |
| `prompt`\* | The query or question (1-10,000 characters), or an array of up to 5 for a [multi-turn conversation](https://cloro.com/docs/api-reference/endpoint/monitor-chatgpt#multi-turn-conversations) (`result` is then an array) | – |
| `country`\* | Country code for localized results (`US`, `GB`, `DE`) | – |
| `state` | US state code for finer localization | – |
| `include.markdown` | Return the answer as Markdown | `false` |
| `include.html` | Return a URL to the full HTML (expires after 24h) | `false` |
| `include.rawResponse` | Return the unparsed upstream payload | `false` |
| `include.searchQueries` | Return the query fan-out terms ChatGPT searched | `false` |
| `include.shopping` | Return shopping cards and inline products | `false` |
| `include.ads` | Return sponsored blocks | `false` |
| `disableWebSearch` | Return the answer ChatGPT gives on its own instead of forcing a web search | `false` |

\* Required

## What data does the ChatGPT scraper return?

```json
{
  "success": true,
  "result": {
    "text": "For remote teams, the strongest options are...",
    "citationPills": [{ "citationPillId": 0, "label": "Asana", "url": "https://asana.com", "domain": "asana.com" }],
    "searchQueries": ["best project management software 2026", "asana vs monday remote teams"],
    "markdown": "For remote teams, the strongest options are **Asana**..."
  }
}
```

Alongside `text` and `markdown`:

1. **`sources`**: every cited URL with position, label and description.
2. **`citationPills`**: the inline citation chips, one entry per cited source, sharing a `citationPillId` when a pill cites several.
3. **`entities`**: the products, brands and concepts the answer names, each with a type.
4. **`searchQueries`**: the query fan-out. ChatGPT decomposes one prompt into several searches, and these are the terms it ran, which is the clearest signal of how it read the question. It comes back empty on ChatGPT's default mobile-web interface; `legacy: true` asks for the legacy interface that returns it, on a best-effort basis ([why](https://cloro.com/docs/api-reference/endpoint/monitor-chatgpt)).
5. **`shoppingCards`**: product carousels, each grouping `products[]` with their price and merchant offers ([schema](https://cloro.com/docs/api-reference/endpoint/chatgpt/shopping-cards)).
6. **`inlineProducts`**: products embedded in the answer text, separate from the carousels.
7. **`ads`**: sponsored blocks, parsed. ChatGPT currently shows them only in answers to a follow-up prompt, and far more often on the legacy interface: send `prompt` as an array with `legacy: true` ([details](https://cloro.com/docs/api-reference/endpoint/chatgpt/ads)).
8. **`map`**: business and location entries with rating, reviews and address.
9. **`rawResponse`**: the unparsed upstream payload, when you want to parse it yourself.
10. **`followUpForm`**: the form ChatGPT shows to refine the prompt: its questions, their options and the follow-up prompt it would send ([schema](https://cloro.com/docs/api-reference/endpoint/chatgpt/follow-up-form)). `null` when the answer has no form.
11. **`searchedPages`**: the pages that ChatGPT read for the answer but that are not in `sources`, in the order of ChatGPT's list of pages. Each page has `position`, `url` and `label`; the `label` is the page title, or an empty string when ChatGPT gives no title. The field also holds the pages that the answer links in its text without a citation, and nothing in an entry tells these apart from the pages that ChatGPT only read. On requests without `legacy`, and absent when the answer has no such pages ([details](https://cloro.com/docs/api-reference/endpoint/chatgpt/sources#searched-pages)).

Full field-level schemas are in the [endpoint reference](https://cloro.com/docs/api-reference/endpoint/monitor-chatgpt).

## Use cases

- **Brand monitoring**: whether ChatGPT names you, and which sources it cites when it does.
- **Competitive intelligence**: who else is named on the prompts your buyers ask.
- **Shopping and commerce**: track how products surface in ChatGPT's shopping cards.
- **Query fan-out research**: see the sub-queries behind an answer, which is what you can optimize for.

## FAQ

### How do I get ChatGPT responses programmatically without using the OpenAI API?

POST the prompt and a `country` to `https://api.cloro.dev/v1/monitor/chatgpt` with your cloro API key, and read the answer from the JSON response. cloro runs the prompt on ChatGPT's web interface in a real browser, in a logged-out session, through a proxy in that country. The response holds `text`, `sources`, `citationPills` and `entities`, plus `markdown` and `searchQueries` when you ask for them. The OpenAI API answers from the model: its [web search tool](https://developers.openai.com/api/docs/guides/tools-web-search) also returns URL citations, but it cites a different set of pages than ChatGPT shows its users.

### What should I use instead of unofficial ChatGPT API wrappers?

Use the official OpenAI API when you want the model, and a managed scraper such as cloro when you want what the ChatGPT web app shows. Unofficial wrappers are open-source libraries that drive chatgpt.com with an account's session token or with browser automation, so they depend on that account session and break when OpenAI changes the web app. [acheong08/ChatGPT](https://github.com/acheong08/ChatGPT) (`revChatGPT`), for example, logs in with an email and password or a session `access_token`, and its repository is archived. cloro runs logged-out sessions with no account, and it keeps its parsers current as the web app changes.

### How do I build a dataset of ChatGPT answers for research?

Fix the prompt list, the countries and the schedule, then submit each run to the async batch endpoint, `POST https://api.cloro.dev/v1/async/task/batch`, which takes up to 500 tasks per request:

```json
[{"taskType": "CHATGPT", "idempotencyKey": "p01-US-run1", "payload": {"prompt": "best crm for startups", "country": "US", "include": {"searchQueries": true}}}]
```

Store the raw JSON of each answer with the task's `createdAt`, its `country` and `result.model`, which is `null` when OpenAI serves its mobile-web format. Sample each prompt several times, because ChatGPT picks the model per request and its fan-out queries vary between runs of the same prompt. Save results as they arrive: finished tasks are deleted about 24 hours after you create them ([async requests](https://cloro.com/docs/guides/making-requests/async)). Each answer costs 5 credits ([pricing](https://cloro.com/docs/guides/providers#chatgpt-additional-features)).

### Playwright or a paid API for scraping AI chat answers?

With Playwright you run the browser sessions, proxies, retries and parsing yourself. cloro runs them behind one API call: [a real browser session](https://cloro.com/docs/guides/providers#how-does-cloro-retrieve-data-from-ai-providers) on ChatGPT's web interface through a proxy in the country you set, up to 5 attempts, and JSON back. You pay only for results. It also returns Gemini, Google AI Mode and AI Overview answers.

### Is scraping ChatGPT allowed?

cloro reads publicly visible responses from its own sessions. Do not use it to access other users' conversations or private data, and check your own jurisdiction and terms.

### Can I extract ChatGPT shopping results and product recommendations?

Yes. Set `include.shopping: true`. ChatGPT's current model shows products as cards in the answer, and they come back in `inlineProducts` with title, price, description, images, offers and the citations behind each product. Add `include.productDetails: true` for the rationale and reviews. Shopping is a +2 credit add-on; product details add +2 more. Older models also fill `shoppingCards`.

### How often do the selectors break?

OpenAI ships UI changes roughly weekly, and dynamic CSS class names change between deploys. That maintenance is the point of a managed endpoint; a DIY scraper returns empty results rather than errors when it breaks, so alert on success rate rather than exceptions.

### What is the recommended timeout?

At least 5 minutes (300 seconds), because cloro retries failed attempts server-side before it answers ([retries and cancellation](https://cloro.com/docs/guides/error-handling#retries-and-cancellation)). Use the async endpoint for batches.

## Learn more

- **Endpoint reference:** [cloro.com/docs](https://cloro.com/docs/api-reference/endpoint/monitor-chatgpt)
- **Product page:** [cloro.com/chatgpt](https://cloro.com/chatgpt/)

## Other cloro scrapers

[AI Mode](https://cloro.com/ai-mode/) · [AI Overview](https://cloro.com/ai-overview/) · [Bing AI Mode](https://cloro.com/bing-ai-mode/) · [Bing Search](https://cloro.com/bing-search-api/) · [Gemini](https://cloro.com/gemini/) · [Google Search](https://cloro.com/google-search/) · [Google News](https://cloro.com/google-news/) · [Meta AI](https://cloro.com/meta-ai/)

## Contact us

Questions or support: [ask the docs AI assistant](https://cloro.com/docs/?assistant).
