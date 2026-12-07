# AI-Assisted Amazon Ads Keyword Generator

*A lightweight browser application that generates Amazon Sponsored Products advertising keywords for a book from its title, subtitle and description, using a Large Language Model.*

This repository contains the software artefact developed for the Master's thesis **"An Empirical Evaluation of an LLM-Based Keyword Generation Methodology for Amazon Sponsored Search Advertising"** (Andrea Mirenna, Master Degree Project in Computer Science, Linnaeus University, 2026; supervisor: Johan Hagelbäck).

---

## Version used in the thesis

The keyword portfolio evaluated in the thesis was generated with the version of `KeywordsGenerator.html` that was uploaded unchanged to this repository as its **initial commit, `eb6d8ba` (18 July 2026)**. That version contains the prompt reproduced in Appendix C of the thesis.

To inspect or run that exact version:

```bash
git clone https://github.com/andr058x/KeywordsGenerator.git
cd KeywordsGenerator
git checkout eb6d8ba
```

Later commits change the application and were **not** used in the study:

| Commit | Date | Change |
|--------|------|--------|
| `32bcd00` | 19 July 2026 | Revised the prompt, narrowed the word-count ranges of the category instructions, and added a cross-category exclusion list |
| `0183d9f` | 28 July 2026 | Minor interface change (element identifiers); no change to generation |
| later commits | from 26 July 2026 | README updates, explanatory code comments and a reworded API-key hint; no change to generation |

The sections below describe the thesis version first and then list how the current version differs.

---

## Overview

The application is a Single-Page Application (SPA) that runs entirely in the user's web browser. The user enters three pieces of information about a book, plus an Anthropic API key:

- book title (required)
- subtitle (optional)
- book description (required)

The application then asks the Large Language Model **Claude Sonnet 4.6** (API model identifier `claude-sonnet-4-6`) to generate **150 keywords**, organised into **six semantic categories of 25 keywords each**:

1. Core Keywords: short, general terms for the book's central topic
2. Long-Tail Keywords: longer, more specific phrases
3. Purchase Intent: phrases signalling the intent to buy or give a book
4. Themes and Genre: genre, tone, style and sub-themes
5. Comparative Search: phrases for finding similar books, without real titles or author names
6. Reader Questions: natural-language questions and informational searches

The categories are organisational: together they form one keyword portfolio intended for a single Amazon Sponsored Products campaign. The validated portfolio can be copied or exported as a CSV file for manual use when configuring the campaign.

The application does **not** create campaigns, submit data to Amazon Advertising, optimise bids or evaluate campaign performance.

---

## Workflow (thesis version, `eb6d8ba`)

1. The user enters the book information and an Anthropic API key. The application checks that title and description are filled in.
2. For each of the six categories, the application builds a prompt in two parts:
   - a **system prompt** with the model's role, the category name and instruction, the advertising context (natural English as searched on Amazon.com, Amazon.co.uk, Amazon.com.au and Amazon.ca), the required JSON format `{"voci": [...]}` and the mandatory rules (exactly 25 entries, English only, no duplicates, no brand names, real book titles, real author names or registered trademarks, no numbering or trailing punctuation);
   - a **user prompt** with the title, the subtitle if given, and the description.
3. The six requests are sent **one after another** to the Anthropic Claude API over HTTPS. They are independent: the same template is used each time, and only the category name and instruction change. No list of previously generated keywords is passed to the model.
4. Each response is validated:
   - any code formatting is removed and the JSON is parsed;
   - the `voci` array must be present;
   - entries are trimmed, empty entries are dropped and duplicates **within the category** are removed (case-insensitive).
5. If fewer than 25 unique keywords remain, the request is repeated, **up to four attempts per category**, and the valid keywords from each attempt are accumulated. The result is capped at 25. A category that still has fewer than 25 is marked as incomplete and can be retried.
6. The results are shown by category, sorted alphabetically. Each keyword can be copied with a click, and the whole portfolio can be copied (one keyword per line) or downloaded as `keyword-amazon-ads.csv` with two columns, `category` and `keyword`.

"Voci" is Italian for "entries": some identifiers in the code are in Italian because the project started in Italian (`nome` = name, `istruzione` = instruction, `titolo` = title, `sottotitolo` = subtitle, `descrizione` = description).

---

## Differences in the current version

The current version keeps the same architecture, model, six categories, 25 keywords per category and four-attempt retry. It differs from the thesis version as follows:

- **Exclusion list:** keywords accepted in earlier categories are passed to the following requests, and keywords already used in another category are discarded, so duplicates are removed **across categories** as well as within each category.
- **Copy and CSV export** also remove any remaining duplicates across the whole portfolio.
- **Revised system prompt:** a reworded role, a stricter instruction to respect the word-count range, and the cross-category duplicate rule. The explicit rule against brand names, real book titles, real author names and trademarks is no longer part of the prompt.
- **Narrower word-count ranges** in the category instructions (for example, Core 1–2 words and Long-Tail 3–4 words, instead of 1–3 and 3–6).
- Explanatory comments in the code.

Because the prompt changed, the current version may produce different keywords from the thesis version for the same input.

---

## Architecture

The application follows a lightweight client-side architecture with four functional layers:

- **Presentation layer:** the interface where the user enters the book information.
- **Application logic layer:** input validation, prompt construction, response processing, duplicate removal, retries.
- **External AI service layer:** the Anthropic Claude API, which performs all semantic reasoning.
- **Output presentation layer:** organises and displays the validated keywords, with copy and CSV export.

The application itself contains no machine learning or natural language processing models. It uses no database and stores nothing persistently: inputs and keywords exist only while the page is open, and each run starts from scratch.

---

## Technologies

| Technology | Purpose |
|------------|---------|
| HTML5 | Interface structure |
| CSS3 | Styling and responsive layout |
| JavaScript (ECMAScript 6), no libraries | Application logic |
| Anthropic Claude API, Claude Sonnet 4.6 (`claude-sonnet-4-6`) | Keyword generation |
| HTTPS and JSON | Communication with the API |
| CSV | Export format |
| Git and GitHub | Version control and public hosting |

There is no front-end framework, build process, package manager, backend server or database. The only external dependency is the Anthropic Claude API.

The software was developed in Visual Studio Code and tested in Chromium-based desktop browsers.

---

## Repository structure

```
KeywordsGenerator/
├── KeywordsGenerator.html                  # The complete application (interface, styling and logic)
├── KeywordsGenerator_fully_commented.html  # Same code as above, with explanatory comments in English
└── README.md                               # This documentation
```

### Second file: fully commented version

`KeywordsGenerator_fully_commented.html` contains **exactly the same code** as `KeywordsGenerator.html`: same interface, same prompts, same model, same six categories and the same 25 keywords per category. The only difference is that every part of the code, from the styling to each function, is explained by comments written in English, so that a reader without programming experience can follow what each portion does. Removing the comments from this file gives back `KeywordsGenerator.html`, and both files produce the same behaviour.

---

## Installation and execution

Requirements: a modern web browser, an Internet connection and a valid Anthropic API key (from console.anthropic.com). Nothing needs to be installed or compiled.

```bash
git clone https://github.com/andr058x/KeywordsGenerator.git
cd KeywordsGenerator
```

Then open `KeywordsGenerator.html` directly in the browser, or serve it with any local HTTP server (during development the Live Server extension for Visual Studio Code was used).

To reproduce the thesis version, run `git checkout eb6d8ba` before opening the file.

---

## Usage

1. Enter the book title, the optional subtitle and the book description.
2. Paste your Anthropic API key. The **Test key** button sends a minimal request to check that the key works.
3. Click **Generate the 150 keywords**. The six categories are generated one after another.
4. Review the keywords. Click a keyword to copy it, use **Copy all**, or **Download .csv**.
5. Review the keywords before using them in a campaign.

---

## API key and privacy

- The API key is typed into the page at runtime. It is kept only in the open page and is not saved anywhere.
- The key is sent only to the Anthropic Claude API, to authenticate each request, together with the prompt built from the book information.
- Nothing is stored after the page is closed, and no cookies are used.

Because the key is used directly from the browser, the application is intended for personal use by the key's owner. A public or multi-user deployment should keep the key on a server instead.

---

## Evaluation in the thesis

Following the Design Science Research paradigm, the portfolio generated with `eb6d8ba` (150 keywords, reproduced in Appendix D of the thesis) was evaluated in a live Amazon Sponsored Products campaign on Amazon.com from 13 to 20 July 2026. The campaign used manual targeting, all 150 keywords in Broad, Phrase and Exact match, fixed bids of USD 1.30 and a daily budget of USD 30, with no changes during the eight days.

The campaign recorded 14,231 impressions, 57 clicks, 18 attributed orders and USD 233.82 in attributed sales for USD 49.68 in spend (CTR 0.40%, CPC USD 0.87, conversion rate 31.58%, ACOS 21.25%, ROAS 4.71). All activity came from the Core and Long-Tail categories. The Search Term Report recorded 17 customer search queries, 11 of which led to purchases.

The study is exploratory, with one book, one marketplace, eight days and no control group. Its results show that the approach is feasible in a real campaign; they do not show that it performs better than other keyword research methods.

---

## Limitations

- Keywords are generated in English only, for the Amazon.com, .co.uk, .com.au and .ca marketplaces; there is no language or marketplace selection.
- Only exact duplicates are removed; keywords with similar meaning but different wording can remain.
- The portfolio size is fixed at six categories of 25 keywords.
- One book is processed at a time.
- Generation depends on the availability of the Anthropic Claude API.
- LLM output is not deterministic: the same input can produce a different portfolio on a different run, and a different model would also produce different keywords. The portfolio evaluated in the thesis is therefore fixed and published in Appendix D.
- Keywords must be added to Amazon Advertising manually.

---

## Future work

Directions identified in the thesis include:

- controlled comparisons with manual keyword research, commercial keyword tools and Amazon's automatic targeting;
- evaluation with more books, genres, languages and marketplaces, over longer periods;
- comparison of different LLMs, prompts and configurations;
- quantitative semantic similarity measures and evaluations with advertising professionals;
- an adaptive system that reads Search Term Reports and proposes new keywords.

Possible software extensions include language and marketplace selection, embedding-based detection of near-duplicate keywords and a configurable portfolio size.

---

## Citation

If you use this software in academic work, please cite the thesis:

```bibtex
@mastersthesis{Mirenna2026,
  author = {Andrea Mirenna},
  title  = {An Empirical Evaluation of an LLM-Based Keyword Generation Methodology for Amazon Sponsored Search Advertising},
  school = {Linnaeus University},
  year   = {2026},
  type   = {Master's thesis in Computer Science}
}
```
