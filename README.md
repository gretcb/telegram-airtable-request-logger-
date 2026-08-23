**# Telegram to Airtable Request Logger**

![n8n]\([https://img.shields.io/badge/n8n-workflow-orange](https://img.shields.io/badge/n8n-workflow-orange))

![Telegram]\([https://img.shields.io/badge/Telegram-trigger-blue](https://img.shields.io/badge/Telegram-trigger-blue))

![Airtable]\([https://img.shields.io/badge/Airtable-destination-yellow](https://img.shields.io/badge/Airtable-destination-yellow))

![Status]\([https://img.shields.io/badge/status-working-brightgreen](https://img.shields.io/badge/status-working-brightgreen))

\> An n8n workflow that captures Telegram requests and stores them in Airtable for easier tracking and follow-up.

\---

**## Overview**

The workflow receives a Telegram message, checks that it contains text, prepares the relevant fields and creates a new record in Airtable.

The goal is to avoid copying messages manually into a tracker and keep incoming requests in one place from the start.

\`\`\`text

Receive Telegram request

        ↓

Has message text?

   ├── false → stop

   └── true

        ↓

Normalize request fields

        ↓

Create Airtable record

What gets stored

Field   Description

Message Text    Original Telegram message

Timestamp   Date and time the request was processed

Sender  Telegram user reference

Chat    Telegram chat reference

Status  Initial request status

Stack

n8n

Telegram Bot API

Airtable

\## Workflow logic

1\. Receive Telegram request

The Telegram Trigger listens for incoming messages from the bot.

2\. Check for message text

An IF node checks that the event contains actual text before the workflow continues.

If there is no text, the execution stops.

3\. Normalize request fields

The Telegram payload is converted into a simpler structure before sending it to Airtable.

The workflow prepares:

Message Text

Timestamp

Sender

Chat

Status

4\. Create Airtable record

Each valid Telegram message creates a new record in the Airtable request log.

Validation

The workflow was tested end to end with a live Telegram message.

The test confirmed that the message was:

received by n8n

checked by the IF condition

normalized into the expected fields

stored successfully in Airtable

Supporting screenshots are available in the evidence folder.

Evidence

evidence/

├── Airtable\_record.png

├── airtable\_evidence.png

├── Condition.png

├── normalize\_fields.png

├── telegram\_request.png

└── workflow\.png

Repository structure

telegram-airtable-request-logger/

├── evidence/

├── workflow\.json

├── lab\_proof.md

└── README.md

Files

workflow\.json

Exported n8n workflow

lab\_proof.md

Detailed implementation notes, mappings, testing and debugging

evidence/

Screenshots from the live test