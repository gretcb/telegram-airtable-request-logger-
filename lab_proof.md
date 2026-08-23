# Lab Proof | Telegram to Airtable Request Logger

## Scenario

This workflow captures client requests sent through Telegram and stores them in Airtable.

A small operations or support team could use it to keep incoming requests in one shared place instead of checking Telegram manually and copying messages into a tracker. Each Airtable record keeps the original message together with the sender, chat reference, timestamp and status, so the next person reviewing the request has enough context to act on it.

Technical behavior:

When a user sends a text message to the Telegram bot, n8n checks that the message contains text, normalizes the relevant fields and creates a new record in Airtable.

## Workflow

```text
Receive Telegram request
        ↓
Has message text?
   ├── false → stop
   └── true
        ↓
Normalize request fields
        ↓
Create Airtable record
```

The workflow stays intentionally small. Each node has one clear responsibility and the path can be understood directly from the canvas.

Evidence: `evidence/workflow.png`

## Source

The workflow starts with a Telegram Trigger configured for message events.

A live Telegram message was used for the final test:

```text
Hello, testing
```

The trigger returned one JSON item with the Telegram update and message data.

Relevant source paths used by the workflow:

```text
$json.message.text
$json.message.from.username
$json.message.from.first_name
$json.message.from.id
$json.message.chat.id
```

Evidence: `evidence/telegram_request.png`

## Guard Condition

Before storing anything, the workflow checks whether the incoming Telegram event actually contains message text.

Condition:

```text
{{ $json.message.text }}
```

Operator:

```text
is not empty
```

If the condition is true, the workflow continues. If it is false, the execution stops before anything is written to Airtable.

This avoids creating empty records from Telegram events that do not contain a text message.

Evidence: `evidence/Condition.png`

## Field Normalization

The `Normalize request fields` node converts the nested Telegram payload into flat fields that match the Airtable structure.

| Airtable field | n8n value | Purpose |
|---|---|---|
| Message Text | `{{ $json.message.text }}` | Keeps the original request |
| Timestamp | `{{ $now }}` | Shows when n8n processed the message |
| Sender | Username, with fallback to first name or sender ID | Keeps a usable sender reference |
| Chat | Telegram chat ID | Preserves the source conversation reference |
| Status | `New` | Gives each incoming request a clear initial state |

Flattening the fields before the Airtable node makes the mapping easier to inspect and keeps Telegram-specific nesting out of the destination step.

Evidence: `evidence/normalize_fields.png`

## Destination

The destination is the Airtable base `Client requests log`, using `Table 1`.

The fields used are:

```text
Message Text
Timestamp
Sender
Chat
Status
```

The final live test created this record:

```text
Message Text: Hello, testing
Timestamp: 23/8/2026 4:53pm
Sender: Gret
Chat: 876390364
Status: New
```

Evidence:

- `evidence/Airtable_record.png`
- `evidence/airtable_evidence.png`

## End-to-End Verification

The live test confirmed the full path:

```text
Telegram message
→ Telegram Trigger
→ message text check
→ field normalization
→ Airtable Create Record
```

The message `Hello, testing` appears in Airtable with the expected sender, chat reference, timestamp and `New` status.

One detail that became visible during testing was that the new record appeared further down the table instead of in the first visually empty row.

The table already contained several empty Airtable records created when the base was set up. Their cells looked empty, but the records already existed. Because the n8n Airtable node uses `Create Record`, Airtable added a new record after them instead of filling one of those existing blank records.

This was useful because it clarified the difference between an empty-looking row and a record that does not yet exist.

## Debugging During the Build

The first Airtable write failed because the `Timestamp` field did not accept the value sent by n8n.

n8n was sending a full date and time value:

```text
2026-08-23T16:53:28.637+02:00
```

The Airtable field was initially configured in a way that did not accept that value. The error message pointed directly to `Timestamp`, so the issue could be isolated without changing unrelated nodes.

After updating the Airtable field to accept date and time, the same workflow executed successfully.

A second behavior noticed during testing was the position of the new record in Airtable. Several blank-looking rows already existed as records, so the new message was created after them. This was expected once the table structure was understood.

## Operational Risk

The sender field is one of the more fragile parts of the workflow because it depends on nested Telegram data.

A Telegram user may not have a username, so relying only on:

```text
$json.message.from.username
```

could leave the sender empty.

The mapping therefore uses fallback values such as first name or sender ID.

If this part stopped working, I would first check the Telegram Trigger output and compare the real incoming JSON with the expression used in `Normalize request fields`. I would also check the normalized output before changing the Airtable node.

The Airtable schema is another point to watch. Field names and field types need to remain compatible with the values produced by n8n. The timestamp issue during testing showed why this matters.

## Workflow Export

The exported n8n workflow is included as:

```text
workflow.json
```

## Evidence

The supporting screenshots are stored in the `evidence` folder:

```text
evidence/
├── Airtable_record.png
├── airtable_evidence.png
├── Condition.png
├── normalize_fields.png
├── telegram_request.png
└── workflow.png
```
