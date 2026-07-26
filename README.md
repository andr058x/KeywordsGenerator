# AI-Assisted Amazon Ads Keyword Generator

*A lightweight web application for generating Amazon Sponsored Products advertising keywords using a Large Language Model.*

---

# Overview

This repository contains the software artefact developed as part of a Master's thesis in Computer Science. The application was designed to assist authors, self-publishers, and small publishing companies in generating advertising keywords for Amazon Sponsored Products campaigns through the use of a Large Language Model (LLM).

The application provides a lightweight browser-based interface that automatically generates a structured portfolio of advertising keywords from a small amount of textual information describing a book. Users are required to provide only the book title, an optional subtitle, and the book description. Based on these inputs, the application constructs predefined prompts and communicates with the Anthropic Claude API to generate keyword candidates suitable for Amazon advertising campaigns.

Unlike traditional keyword generation approaches that produce a single unordered list of search terms, the developed software organises the generated keywords into six predefined semantic categories. Each category represents a different aspect of user search behaviour, allowing the final keyword portfolio to capture broad topical searches, specific search intentions, commercial purchase intent, thematic concepts, comparative searches, and conversational search queries.

Keyword generation is performed through six sequential interactions with the language model. After each category has been generated, the accepted keywords are automatically incorporated into an exclusion list that is passed to subsequent prompts. This mechanism reduces duplicate keywords across categories while encouraging semantic diversity throughout the final keyword portfolio.

The application also performs multiple validation stages before presenting the generated results. These include validation of user input, verification of the JSON response received from the language model, duplicate removal within each category, duplicate removal across categories, and final validation before exporting the complete keyword portfolio. The validated keywords can then be copied directly from the browser interface or exported as a CSV file suitable for configuring an Amazon Sponsored Products campaign.

The software was intentionally implemented using only standard web technologies, including HTML5, CSS3, and Vanilla JavaScript (ECMAScript 6). No frontend frameworks, backend services, databases, or additional runtime environments are required. All processing is performed locally within the user's web browser, with the exception of communication with the external Anthropic Claude API, which is used to generate keyword suggestions through the Claude Sonnet 4.6 Large Language Model.

Although the software was developed and evaluated within the context of a Master's thesis, the application can also serve as a practical demonstration of how Large Language Models may support keyword generation workflows for digital advertising. Its lightweight architecture, transparent implementation, and minimal software dependencies make the artefact suitable for software engineering research, educational purposes, and future experimental extensions.

---

# Features

The current version of the application implements the following functionality:

## User Interface

- Lightweight browser-based graphical user interface
- No software installation required
- Responsive layout implemented using HTML5 and CSS3
- Simple input form requiring only:
  - Book title
  - Optional subtitle
  - Book description
  - Anthropic API key

## Keyword Generation

- Automatic prompt construction from user input
- Keyword generation using the Anthropic Claude API
- Claude Sonnet 4.6 Large Language Model
- Six sequential API requests
- Automatic prompt adaptation for each semantic category
- Dynamic exclusion list passed to each subsequent request
- Automatic generation of a portfolio containing up to **150 advertising keywords**

## Semantic Categories

The generated keyword portfolio is organised into six predefined semantic categories:

1. Core Keywords
2. Long-Tail Keywords
3. Purchase Intent
4. Themes and Genre
5. Comparative Searches
6. Reader Questions

Each category is generated independently while considering keywords accepted in previous categories to minimise duplication.

## Validation Pipeline

The application performs multiple validation stages throughout the generation workflow:

- Client-side validation of required user inputs
- Validation of API responses
- JSON structure verification
- Removal of duplicate keywords within each category
- Removal of duplicate keywords across all categories
- Validation of generated keyword candidates before presentation
- Final duplicate verification before export

## Result Presentation

After validation, the generated keywords are:

- displayed inside the browser
- grouped according to their semantic category
- individually copyable
- collectively copyable through a single command
- exportable as a CSV file

## CSV Export

The application exports the validated keyword portfolio as a standard CSV file containing two columns:

- Category
- Keyword

The exported file preserves the semantic category assigned to each keyword while consolidating all validated keywords into a single dataset suitable for configuring an Amazon Sponsored Products campaign.

## Lightweight Architecture

The software was intentionally designed to minimise external dependencies.

Implemented characteristics include:

- HTML5 interface
- CSS3 styling
- Vanilla JavaScript (ES6)
- No frontend framework
- No backend
- No database
- No server-side storage
- No cookies
- No persistent user data

## Privacy

The application does not permanently store any user information.

All processing occurs locally within the browser session.

Only the prompt constructed from the user-provided book information is transmitted to the Anthropic Claude API for keyword generation.

No generated keywords are stored after the browser session ends.

---

# Workflow

The keyword generation workflow consists of a sequence of automated operations designed to produce a validated keyword portfolio from a small amount of textual information describing a book.

The workflow begins when the user opens the application in a standard web browser. After the graphical user interface has been loaded, the user enters the book title, an optional subtitle, and the book description. A valid Anthropic API key is also provided to enable authenticated communication with the external language model service.

Before keyword generation begins, the application performs client-side validation to verify that all mandatory information has been entered correctly. If required fields are missing, the application displays an error message and prevents execution until valid input has been provided.

Following successful validation, the application automatically constructs the first prompt by combining the user-provided information with predefined prompt instructions that specify the semantic objective, keyword length constraints, output format, and validation requirements for the selected category.

The application then sends a secure HTTPS request to the Anthropic Claude API using the Claude Sonnet 4.6 Large Language Model. Once the response is received, the application validates the returned JSON structure and extracts the generated keyword candidates.

Each accepted keyword is stored in an internal exclusion list. This list is automatically incorporated into every subsequent prompt, preventing identical keywords from being generated multiple times across different semantic categories.

The generation and validation process is repeated sequentially for all six semantic categories until the complete keyword portfolio has been produced.

Throughout execution, the application continuously performs duplicate detection and validation. Duplicate keywords identified either within a category or across previously generated categories are automatically removed before the results are presented to the user.

After all categories have been successfully processed, the validated keywords are displayed within the graphical user interface while preserving their semantic grouping. Although the categories remain visible, they collectively form a single keyword portfolio intended for deployment within one Amazon Sponsored Products campaign.

Finally, users may either copy the generated keywords directly from the interface or export the complete validated keyword portfolio as a CSV file. Before export, one final validation step confirms that identical keywords are not duplicated within the exported dataset.

The workflow concludes without permanently storing any user information. All generated data exists only during the active browser session, ensuring that each execution represents an independent keyword generation process based solely on the textual information supplied by the user.


# Software Architecture

## Architecture Overview

The software artefact follows a lightweight client-side architecture specifically designed to minimise implementation complexity while maintaining the functionality required for automated keyword generation. The application executes entirely within a standard web browser and does not require a backend application server, database management system, or additional middleware. This architectural approach reduces software dependencies, simplifies deployment, and improves reproducibility by allowing the application to be executed on any modern operating system equipped with a standards-compliant web browser.

The architecture consists of four primary functional components:

- Graphical User Interface (GUI)
- Application Logic
- External Large Language Model Service
- Output Generation

These components cooperate sequentially during keyword generation while maintaining a clear separation of responsibilities.

---

## Graphical User Interface

The graphical user interface is implemented using standard HTML5 and CSS3 technologies without relying on external frontend frameworks. The interface provides a simple workflow in which users supply the information required to generate advertising keywords.

The input form consists of four fields:

- Book Title
- Optional Subtitle
- Book Description
- Anthropic API Key

After successful validation, the generated keyword portfolio is displayed directly within the browser. Keywords remain grouped according to their semantic category, allowing users to inspect the generated output before copying or exporting the results.

The interface also provides dedicated controls for:

- generating keywords;
- copying individual keywords;
- copying the complete keyword portfolio; and
- exporting the validated keyword portfolio as a CSV file.

---

## Application Logic

All application logic is implemented using Vanilla JavaScript (ECMAScript 6). The application performs every processing step locally within the browser, including input validation, prompt construction, API communication, response processing, duplicate detection, validation, keyword organisation, and CSV generation.

The software architecture intentionally avoids external JavaScript libraries or frontend frameworks in order to maintain transparency and minimise software dependencies.

The application logic coordinates the complete keyword generation workflow by executing each processing stage sequentially. Once user input has been validated, the software constructs the prompt corresponding to the first semantic category and submits it to the external language model. The returned keywords are validated before being accepted into the global keyword portfolio. This process is repeated until all semantic categories have been generated.

---

## Large Language Model Integration

Keyword generation is performed through the Anthropic Claude API using the Claude Sonnet 4.6 Large Language Model.

Communication between the application and the external service is established through secure HTTPS requests. All requests and responses use the JavaScript Object Notation (JSON) format.

The application dynamically constructs a separate prompt for each semantic category while preserving a common prompt structure. As categories are generated sequentially, previously accepted keywords are accumulated in an exclusion list that is automatically incorporated into subsequent prompts. This mechanism reduces duplicate keyword generation across the complete keyword portfolio while encouraging semantic diversity.

The application itself remains model-agnostic. Although the implementation described in this repository employs Claude Sonnet 4.6, the communication layer could be adapted to compatible Large Language Model APIs with limited architectural modifications.

---

## Keyword Generation Strategy

The generated keyword portfolio consists of six predefined semantic categories designed to capture different search behaviours that potential Amazon customers may exhibit during the book discovery process.

The implemented categories are:

1. Core Keywords
2. Long-Tail Keywords
3. Purchase Intent
4. Themes and Genre
5. Comparative Searches
6. Reader Questions

Rather than generating all keywords simultaneously, the software performs six sequential API requests. After each generation cycle, validated keywords are inserted into an internal exclusion list. This exclusion list becomes part of every subsequent prompt, preventing previously generated keywords from being repeated while encouraging the language model to produce semantically complementary keyword candidates.

This sequential generation strategy contributes to the diversity of the final keyword portfolio while maintaining a reproducible and deterministic workflow.

---

## Validation Pipeline

The application implements multiple validation stages throughout the generation process.

### Input Validation

Before any communication with the external API occurs, the application verifies that all mandatory user inputs have been completed. Invalid or incomplete input prevents the execution of the generation workflow.

### Response Validation

Each API response is examined to verify that a valid JSON object has been returned and that the expected data structure is present.

### Duplicate Detection

Duplicate detection is performed at multiple levels throughout execution.

The application removes duplicate keywords appearing within the same semantic category while simultaneously preventing keywords already accepted in previous categories from being generated again.

### Portfolio Validation

After all six categories have been generated, the complete keyword portfolio undergoes a final validation stage before presentation and export.

This final validation confirms that identical keywords do not appear multiple times within the exported dataset.

---

## Output Generation

Following successful validation, the generated keywords are presented inside the browser according to their semantic categories.

Although the categories remain visually separated within the interface, they collectively form a single keyword portfolio intended for deployment within one Amazon Sponsored Products advertising campaign.

The application supports two output mechanisms.

### Copy to Clipboard

Users may copy either individual keywords or the complete validated keyword portfolio directly from the browser interface.

### CSV Export

The complete keyword portfolio can be exported as a Comma-Separated Values (CSV) file.

The exported dataset preserves the semantic category assigned during generation while consolidating all validated keywords into a single file.

The CSV contains two columns:

| Column | Description |
|---------|-------------|
| Category | Semantic category assigned during generation |
| Keyword | Validated advertising keyword |

This format enables straightforward inspection, documentation, and subsequent configuration of Amazon Sponsored Products campaigns.

---

# Technologies Used

The software was intentionally implemented using a minimal technology stack to maximise portability, transparency, and reproducibility.

| Technology | Purpose |
|------------|---------|
| HTML5 | Graphical user interface structure |
| CSS3 | User interface styling |
| Vanilla JavaScript (ES6) | Application logic |
| Anthropic Claude API | Large Language Model communication |
| Claude Sonnet 4.6 | Keyword generation |
| HTTPS | Secure API communication |
| JSON | Data exchange format |
| CSV | Export format for generated keyword portfolios |
| Git | Version control |
| GitHub | Source code hosting and repository management |

No additional frameworks, databases, build tools, runtime environments, or package managers are required.

---

# Installation

## Prerequisites

Before running the application, users should have:

- a modern web browser;
- an active Internet connection;
- a valid Anthropic API key.

No installation of Node.js, Python, Docker, databases, or web servers is required.

---

## Running the Application

Clone the repository:

```bash
git clone https://github.com/your-username/your-repository.git
```

Navigate to the project directory:

```bash
cd your-repository
```

Open the main HTML file directly in a modern web browser.

No compilation, dependency installation, or build process is necessary.

---

# Usage

Using the application requires only a few steps.

1. Open the application in a web browser.

2. Enter the following information:

   - Book Title
   - Optional Subtitle
   - Book Description

3. Enter a valid Anthropic API key.

4. Click **Generate the 150 Keywords**.

5. Wait while the application performs six sequential keyword generation cycles.

6. Review the generated keyword portfolio organised into six semantic categories.

7. Copy individual keywords, copy the complete portfolio, or export the validated dataset as a CSV file.

Each execution starts a completely new keyword generation process. No information from previous browser sessions is retained or reused.

# CSV Output

## Overview

After the keyword generation workflow has been successfully completed, the application provides functionality to export the validated keyword portfolio as a Comma-Separated Values (CSV) file. The exported dataset is intended to facilitate the review, documentation, and subsequent use of the generated keywords outside the application.

The export operation is performed entirely within the browser after all validation stages have been completed. Before the CSV file is generated, the application executes a final duplicate verification step to ensure that identical keywords do not appear multiple times within the exported dataset.

The exported CSV preserves the semantic category assigned during keyword generation while consolidating all validated keywords into a single file. Consequently, although the application internally generates six semantic groups, the exported dataset represents one complete keyword portfolio intended for deployment within a single Amazon Sponsored Products advertising campaign.

---

## CSV Structure

The exported file contains two columns.

| Column | Description |
|---------|-------------|
| Category | Semantic category assigned during keyword generation |
| Keyword | Validated advertising keyword |

Each row represents one validated keyword belonging to one of the six predefined semantic categories.

A typical CSV structure is illustrated below.

| Category | Keyword |
|----------|---------|
| Core Keywords | passive income |
| Core Keywords | AI income |
| Long-Tail Keywords | passive income step by step |
| Purchase Intent | passive income book |
| Themes and Genre | digital business |
| Comparative Searches | books like passive income with AI |
| Reader Questions | how to build passive income |

The complete exported dataset contains up to **150 validated keywords**, organised into six semantic categories of twenty-five keywords each.

---

## Export Process

The CSV export is executed only after the complete keyword generation workflow has been successfully completed.

The export process consists of the following stages:

1. Collection of all validated keywords generated during the six sequential generation cycles.

2. Final duplicate verification across the complete keyword portfolio.

3. Association of every keyword with its semantic category.

4. Construction of a CSV dataset containing the Category and Keyword columns.

5. Generation of a downloadable CSV file within the browser.

No server-side processing is involved during the export operation.

---

## Data Integrity

The exported CSV contains only keywords that have successfully passed the application's validation pipeline.

These validation stages include:

- client-side input validation;
- API response validation;
- JSON structure verification;
- duplicate removal within each semantic category;
- duplicate removal across categories; and
- final portfolio validation before export.

As a result, the exported dataset represents the validated keyword portfolio generated during the current browser session.

---

# Project Structure

The repository follows a deliberately simple structure in order to maximise readability, portability, and reproducibility.

```
project-root/
│
├── index.html          # Main application
├── README.md           # Project documentation
├── LICENSE             # Software license
└── assets/             # Optional images or documentation resources
```

The implementation is intentionally contained within a single HTML file that integrates the graphical user interface, application logic, and styling.

This design decision simplifies deployment by eliminating the need for additional source files, package managers, or build systems.

---

## Main Application

### index.html

The `index.html` file contains the complete software artefact.

Its responsibilities include:

- graphical user interface;
- user input handling;
- client-side validation;
- prompt construction;
- communication with the Anthropic Claude API;
- sequential keyword generation;
- duplicate prevention;
- keyword validation;
- keyword presentation;
- clipboard functionality; and
- CSV export.

Because all functionality is implemented within this file, the application can be executed simply by opening it in a modern web browser.

---

## Documentation

### README.md

The README provides technical documentation describing:

- software objectives;
- architecture;
- implementation details;
- installation;
- workflow;
- configuration;
- limitations; and
- future development directions.

The documentation is intended to support both software users and researchers interested in reproducing the application.

---

## License

The repository includes a software license defining the conditions under which the source code may be used, modified, and redistributed.

The specific license may be adapted according to the intended publication model.

---

## Assets

The optional `assets` directory may contain supplementary resources such as screenshots, diagrams, or documentation images.

The application itself does not depend on these resources for execution.

---

# Configuration

## Anthropic API Key

The application requires a valid Anthropic API key in order to communicate with the external Large Language Model.

The API key is entered directly through the graphical user interface before keyword generation begins.

Authentication is performed for each API request submitted during the six sequential keyword generation stages.

The API key is used exclusively to authenticate communication with the Anthropic Claude API.

It is not permanently stored by the application.

---

## Internet Connection

An active Internet connection is required while generating keywords because each semantic category is produced through communication with the external language model.

The remaining application functionality, including validation, duplicate detection, keyword organisation, clipboard operations, and CSV export, executes locally within the browser.

---

## Browser Requirements

The application is designed to operate in modern standards-compliant web browsers supporting:

- HTML5
- CSS3
- ECMAScript 6
- HTTPS requests
- JSON processing
- Clipboard API
- Blob-based file generation

No browser extensions or additional plugins are required.

---

# Limitations

The current implementation was intentionally designed as a lightweight research prototype developed within the scope of a Master's thesis.

Consequently, several limitations should be acknowledged.

## External API Dependency

Keyword generation depends entirely on the availability of the Anthropic Claude API.

If the external service is unavailable, keyword generation cannot be completed.

---

## Model Dependency

The experimental evaluation reported in the accompanying thesis was conducted using Claude Sonnet 4.6.

Different language models or future model versions may generate different keyword portfolios under identical input conditions.

---

## Exact Duplicate Detection

The application removes exact duplicate keywords but does not currently perform semantic similarity analysis.

Consequently, keywords expressing similar meanings using different wording may remain within the generated portfolio.

---

## Single Book Processing

The current implementation generates keywords for one publication at a time.

Batch processing of multiple books is not supported.

---

## Fixed Portfolio Size

The software generates a predefined portfolio consisting of six semantic categories containing twenty-five keyword candidates each.

Users cannot currently modify the number of generated categories or keyword candidates.

---

## Marketplace Scope

The application generates English-language keywords intended for Amazon Sponsored Products campaigns.

The software does not currently customise keyword generation according to different Amazon marketplaces or languages.

---

## Campaign Integration

The generated keyword portfolio must be manually imported into Amazon Advertising.

The application does not communicate directly with Amazon Ads and does not automatically create advertising campaigns.

---

## Local Session

The application does not persist generated data.

Closing the browser session permanently removes the generated keyword portfolio unless it has been copied or exported.



# Future Improvements

The current implementation was intentionally designed as a lightweight research artefact to support the experimental evaluation presented in the accompanying Master's thesis. The primary objective of the software was to demonstrate the feasibility of using a Large Language Model to generate structured keyword portfolios for Amazon Sponsored Products campaigns while maintaining a transparent, reproducible, and easily deployable architecture.

Although the application satisfies the functional requirements defined for the research, several opportunities exist for future development. The following improvements represent realistic extensions that could increase both the practical usefulness of the application and its value as a research platform.

---

## Semantic Duplicate Detection

The current implementation removes only exact duplicate keywords. Consequently, semantically equivalent keywords expressed using different wording may still appear in the generated portfolio.

Future versions could incorporate semantic similarity analysis based on text embeddings or transformer-based sentence representations. Rather than comparing keywords as plain text, the application could evaluate their semantic distance and automatically identify keywords expressing nearly identical concepts.

Such an approach could further improve keyword diversity while preserving the intended semantic coverage of each category.

Possible techniques include:

- embedding-based similarity search;
- cosine similarity between sentence embeddings;
- clustering algorithms for semantic grouping; and
- configurable similarity thresholds.

---

## Configurable Portfolio Size

The current implementation always generates a portfolio consisting of six semantic categories with twenty-five keywords per category.

Future versions could allow users to customise:

- the total number of generated keywords;
- the number of semantic categories;
- the number of keywords generated within each category; and
- category-specific generation strategies.

This flexibility would enable users to adapt the generated keyword portfolio to different advertising budgets and campaign strategies.

---

## Support for Additional Amazon Marketplaces

The software currently generates English-language keywords intended for Amazon Sponsored Products campaigns.

Future versions could support marketplace-specific keyword generation by adapting prompts according to the linguistic and commercial characteristics of individual Amazon marketplaces.

Examples include:

- Amazon United Kingdom
- Amazon Germany
- Amazon France
- Amazon Italy
- Amazon Spain
- Amazon Canada
- Amazon Australia
- Amazon Japan

Marketplace-specific prompt engineering could improve linguistic consistency while accommodating differences in customer search behaviour across geographical regions.

---

## Support for Multiple Large Language Models

Although the current implementation employs Claude Sonnet 4.6 through the Anthropic API, the overall software architecture remains largely independent of a specific language model.

Future versions could introduce an abstraction layer allowing users to select different LLM providers without modifying the application logic.

Potential providers include:

- Anthropic Claude
- OpenAI GPT models
- Google Gemini
- Mistral AI
- Meta Llama (through compatible APIs)
- locally hosted open-source language models

Supporting multiple providers would facilitate comparative evaluations and improve the long-term sustainability of the software as language model ecosystems continue to evolve.

---

## Automatic Amazon Ads Campaign Creation

The current workflow concludes with the export of a validated keyword portfolio.

The generated keywords must subsequently be imported manually into Amazon Advertising.

A future extension could integrate the Amazon Advertising API to automate campaign configuration directly from the generated keyword portfolio.

Possible functionality includes:

- campaign creation;
- ad group creation;
- keyword upload;
- match type assignment;
- bid configuration; and
- budget configuration.

Such functionality would transform the application from a keyword generation tool into a more comprehensive advertising campaign management system.

---

## Keyword Performance Feedback

The present implementation generates keywords without considering historical advertising performance.

Future research could investigate feedback-driven optimisation in which advertising performance metrics are incorporated into future keyword generation cycles.

Examples of relevant metrics include:

- impressions;
- clicks;
- click-through rate (CTR);
- cost per click (CPC);
- advertising cost of sales (ACOS);
- return on ad spend (ROAS); and
- conversion rate.

Historical campaign data could be analysed to refine prompt construction or prioritise keyword generation strategies based on observed advertising outcomes.

Such a feedback loop would allow the application to evolve from static keyword generation towards adaptive recommendation systems.

---

## Batch Processing

The current implementation generates keywords for a single publication during each execution.

Future versions could support batch processing of multiple books simultaneously.

Possible capabilities include:

- importing multiple book descriptions;
- automatic sequential processing;
- generation of independent keyword portfolios;
- consolidated CSV exports; and
- automatic organisation of generated datasets.

Batch processing would improve scalability for publishers managing larger catalogues.

---

## Enhanced User Interface

Although the current interface intentionally prioritises simplicity, future versions could introduce additional usability improvements.

Possible enhancements include:

- configurable generation parameters;
- generation progress indicators;
- keyword search and filtering;
- category collapsing and expansion;
- interactive keyword editing;
- dark mode support; and
- improved accessibility features.

These additions could improve user experience while preserving the lightweight architecture of the application.

---

## Advanced Export Formats

The software currently supports CSV export only.

Future implementations could additionally support:

- Microsoft Excel (.xlsx);
- JSON;
- XML;
- PDF reports; and
- direct export to cloud storage services.

Providing multiple export formats would facilitate integration with different advertising workflows and analytical tools.

---

## Research Opportunities

Beyond software engineering improvements, several research directions remain open.

Future studies could investigate:

- comparisons between different Large Language Models;
- optimisation of prompt engineering strategies;
- automated evaluation of keyword relevance;
- semantic diversity metrics;
- multilingual keyword generation;
- marketplace-specific optimisation;
- adaptive prompt refinement using advertising performance;
- human evaluation of generated keyword quality; and
- long-term studies investigating campaign performance generated from AI-assisted keyword portfolios.

These research directions could contribute to a broader understanding of the role of Large Language Models in digital advertising and keyword generation.

---

# License

This repository is released under the terms of the **MIT License**.

A copy of the license should be included in the `LICENSE` file located in the root directory of this repository.

If this software is redistributed or modified, users should ensure that the applicable license terms are respected.

> **Note:** Replace this section if a different open-source license is selected prior to publication.

---

# Citation

If you use this software in academic research, please cite the accompanying Master's thesis.

### BibTeX

```bibtex
@mastersthesis{YourSurname2026,
  author       = {Your Name},
  title        = {An Empirical Evaluation of an LLM-Based Keyword Generation System for Amazon Sponsored Search Advertising: Design, Implementation, and Empirical Evaluation of an AI-Assisted Keyword Generation System},
  school       = {Linnaeus University},
  year         = {2026},
  type         = {Master's Thesis},
  address      = {Växjö, Sweden},
  note         = {Replace this placeholder with the final publication details.}
}
```

---

# Acknowledgements

This software artefact was developed as part of a Master's thesis in Computer Science.

The project combines principles from software engineering, prompt engineering, and applied Large Language Models to investigate AI-assisted keyword generation for Amazon Sponsored Products advertising.

The implementation was intentionally designed to prioritise simplicity, transparency, reproducibility, and ease of experimentation. Its lightweight architecture makes the application suitable both as a practical prototype and as a foundation for future academic research investigating the integration of Large Language Models into digital advertising workflows.
