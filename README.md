# AI-Powered Competitor News Monitor & Weekly Digest

The workflow uses n8n to monitor recent AI and automation news, combine information from multiple sources, summarize the most relevant developments with an LLM, and send a weekly digest through Gmail.

## Workflow

<img width="1920" height="949" alt="n8n_AI-Powered Competitor News Monitor & Weekly Digest" src="https://github.com/user-attachments/assets/536e3550-b497-4281-8555-30e943ad45e6" />

The workflow runs every Monday at 9:00 AM and follows this process:

1. Fetch recent AI and automation news from Google News RSS.
2. Fetch technical AI and machine learning updates from the Hugging Face Blog RSS.
3. Parse both RSS feeds from XML into structured JSON.
4. Merge the two sources.
5. Clean, filter, deduplicate, and prepare the articles before sending them to the AI model.
6. Use GPT-5.4 Mini to generate a weekly summary and key takeaways.
7. Format the generated output into Markdown and HTML.
8. Send the final digest through Gmail.

## Workflow Components

### 1. Schedule Trigger

The workflow starts with an n8n Schedule Trigger configured to run once a week on Monday at 9:00 AM.

Using a scheduled trigger keeps the workflow fully automated and makes sure the digest is generated at a consistent time every week without any manual action.

### 2. Google News RSS Fetch

The first HTTP Request node retrieves AI and automation news from Google News RSS.

The RSS query focuses on recent artificial intelligence and automation-related stories and is limited to articles published within the last seven days.

Google News is used as the broader source in the workflow because it provides coverage from a wide range of publishers and industry publications.

### 3. Hugging Face Blog RSS Fetch

The second HTTP Request node retrieves posts from the Hugging Face Blog RSS feed.

This source adds more technical AI and machine learning content to the workflow, including updates related to models, tooling, research, and the broader AI ecosystem.

Using Hugging Face alongside Google News gives the workflow a mix of broad industry coverage and more technical AI-focused content.

### 4. XML Parsing

Each RSS response is returned as XML, so both feeds pass through separate XML nodes before they are combined.

The XML nodes convert the RSS content into structured JSON that can be processed more easily by the later steps in the workflow.

This makes fields such as article title, publication date, source, description, and link available for filtering and transformation.

### 5. Merge News Sources

After both RSS feeds are parsed, the Merge node combines them into one processing path.

Keeping the two feeds separate during ingestion makes each source easy to inspect and troubleshoot, while merging them at this stage allows the remaining workflow to process the articles together.

### 6. Filter & Prepare Articles

The first JavaScript Code node handles the preprocessing before the articles are passed to the LLM.

It performs the following steps:

- removes unnecessary HTML from RSS descriptions,
- keeps only articles published within the last seven days,
- removes duplicate articles using normalized titles,
- sorts the articles by publication date,
- tracks which feed each article came from,
- keeps both Google News and Hugging Face represented in the candidate article set,
- limits the final input to 20 articles.

The goal of this step is to keep the model input relevant and manageable while preventing one higher-volume RSS feed from taking over the entire article set.

### 7. GPT-5.4 Mini Summarization

The prepared articles are passed to GPT-5.4 Mini through the OpenAI node in n8n.

The model is asked to analyze the supplied articles and return structured JSON containing:

- an executive summary,
- 3–5 key takeaways,
- up to 5 top stories,
- the source of each story,
- a short summary,
- a “Why it matters” explanation,
- the original article link.

The prompt also includes grounding instructions that tell the model to rely only on the supplied article titles and descriptions and avoid adding unsupported facts.

If an RSS article does not contain enough information in its description, the model is instructed to either use it only for high-level trend identification or leave it out of the final Top Stories section.

### 8. Format Weekly Digest

The second JavaScript Code node takes the structured JSON returned by GPT-5.4 Mini and converts it into the final weekly digest.

It creates two versions:

- a Markdown version,
- an HTML version.

The Markdown version keeps the digest available in a simple portable format, while the HTML version is used for the final Gmail delivery.

The formatted digest contains:

- the current week/date,
- the monitored sources,
- the executive summary,
- numbered key takeaways,
- selected top stories,
- source attribution,
- “Why it matters” context,
- clickable links to the original articles.

### 9. Gmail Delivery

The final Gmail node sends the HTML version of the digest by email.

Using HTML makes the digest easier to read by providing clear headings, spacing, numbered sections, bold labels, and clickable links.

The recipient address and Gmail credentials have been removed from the public workflow export and must be configured after importing the workflow.

## News Sources

The workflow currently monitors:

- Google News RSS
- Hugging Face Blog RSS

I chose Google News to provide broad and timely coverage across AI and automation, while Hugging Face adds a more technical source focused on machine learning, models, and developments in the AI ecosystem.

## Article Processing

Before the content reaches the AI node, the workflow performs several preprocessing steps:

- keeps articles published within the last 7 days,
- removes duplicate articles based on normalized titles,
- removes unnecessary HTML from RSS descriptions,
- sorts articles by publication date,
- keeps both monitored feeds represented in the candidate article set,
- limits the final input to 20 articles.

This keeps the model input focused and prevents one higher-volume source from completely dominating the content sent for summarization.

## AI Summarization

The workflow uses **GPT-5.4 Mini** through the OpenAI node in n8n.

The model is instructed to analyze only the provided article content and return structured JSON containing:

- an executive summary,
- 3–5 key takeaways,
- up to 5 top stories,
- source information,
- a short summary for each story,
- a “Why it matters” explanation,
- the original article link.

The prompt also includes grounding instructions so the model does not add unsupported facts or claims that are not present in the provided article titles or descriptions.

## Final Digest

The generated weekly digest includes:

- the week/date,
- monitored sources,
- an executive summary,
- 3–5 key takeaways,
- selected top stories,
- source attribution,
- short story summaries,
- “Why it matters” context,
- clickable links to the original articles.

The workflow produces both a Markdown version and an HTML version of the digest. The HTML version is used for Gmail delivery so the final email is easier to read.

## Workflow File

The public n8n workflow export is included in this repository:

`AI-Powered_Competitor_News_Monitor_Weekly_Digest_FINAL_PUBLIC.json`

Personal credentials, email details, and account-specific identifiers have been removed from the public JSON file.

The workflow structure, node configuration, connections, prompts, RSS sources, JavaScript Code nodes, and model settings are preserved so the workflow can still be reviewed or imported into n8n.

## Importing the Workflow

To import and test the workflow:

1. Download the workflow JSON file from this repository.
2. Open n8n.
3. Select **Import from File**.
4. Choose the downloaded JSON file.
5. Configure your own OpenAI credentials or supported n8n AI access.
6. Configure your own Gmail credentials.
7. Update the recipient email address in the Gmail node.
8. Test the workflow.
9. Publish it to enable the scheduled Monday execution.

## Tools Used

- n8n
- JavaScript
- RSS / XML
- Google News RSS
- Hugging Face Blog RSS
- GPT-5.4 Mini
- Gmail
