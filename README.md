# Abdelrhman Automind Solutions: HR Automation with n8n

An HR system built with n8n. Candidates apply with a PDF CV and an AI model screens each application, while employees ask a chat assistant about company policy. The website talks to the real n8n workflows, so every question and application is a real run.

**Live site:** https://abdelrhman-54.github.io/OMNA-People-HR-Automation/

> The workflows run on a personal computer through an ngrok tunnel. When it is off, the site shows **Offline** and the application button is disabled.

## Workflows

| File | Trigger | What it does |
|---|---|---|
| `recruitment-1-intake.json` | Form | Validates the application, rejects duplicates, saves the PDF CV to Google Drive and logs the application in Google Sheets |
| `recruitment-2-ai-screening.json` | Schedule | Reads new applications, scores each CV with a Gemini model and emails the result |
| `recruitment-3-error-handler.json` | Error | Logs failures and sends alert emails |
| `rag-gpt.json` | Chat | HR assistant that answers only from the company policy handbook |
| `policy-loader.json` | n8n start, daily at 7:00, manual | Loads the handbook from Google Drive into the assistant’s knowledge base |

## Services used

- n8n (self-hosted with Docker) and ngrok for the public address
- Google Sheets, Google Drive and Gmail
- Google Gemini for CV screening, chat and embeddings
- GitHub Pages for the website

## Import the workflows

1. In n8n, create a workflow, open the **…** menu and choose **Import from File**. Repeat for each file in `workflows/`.
2. Create your own credentials (Google Sheets, Drive, Gmail and Gemini) and select them in every node that shows a warning.
3. In each Google Sheets and Google Drive node, choose your own spreadsheet and folder. The IDs in these files are placeholders.
4. Set `recruitment-3-error-handler` as the error workflow in the settings of the other workflows.
5. Create a Drive folder with your policy PDF, select it in the Policy Loader, then run **Reload Now** once.
6. Publish the workflows and use your own production URLs.

## Website

`index.html` is a single file. The `CONFIG` block at the top holds the ngrok address and the paths of the chat and form. Replace them with your own.
