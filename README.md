# Markdown to Google Docs Converter

This project converts structured Markdown meeting notes into a fully formatted
Google Doc using the Google Docs API. The solution runs entirely in Google Colab
and demonstrates programmatic document creation, formatting, and styling.

## Features

- Converts Markdown headings into Google Docs Heading 1 / 2 / 3
- Preserves nested bullet point hierarchy
- Converts Markdown checkboxes (`- [ ]`) into real Google Docs checkboxes
- Styles assignee mentions (e.g. `@sarah`) with distinct formatting
- Applies distinct styling for footer metadata
- Uses batched Google Docs API requests to avoid quota limits

## Tech Stack

- Python
- Google Docs API
- Google Colab

## Setup Instructions

1. Open the notebook in Google Colab
2. Run the authentication cell and sign in with your Google account
3. Execute the notebook top to bottom

## Dependencies

- google-api-python-client
- google-auth
- google-auth-oauthlib

## How It Works

1. Markdown input is parsed into structured Python objects
2. Content is inserted into a Google Doc sequentially
3. Paragraph-level formatting (headings, bullets, checkboxes) is applied
4. Text-level styling is applied for mentions and footer content
5. All formatting updates are batched to comply with Google Docs API quotas

## Output

A new Google Doc is created in your Google Drive with all formatting preserved.
The notebook prints a direct link to the generated document.
