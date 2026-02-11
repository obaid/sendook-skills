# Sendook Webhook Events

Detailed reference for all webhook event types and their payload structures.

## Payload Structure

Every webhook delivery sends a POST request to your configured URL with this structure:

```json
{
  "event": "message.received",
  "timestamp": "2025-01-15T10:35:00Z",
  "data": {
    // Event-specific payload
  }
}
```

## Event Types

### Inbox Events

#### `inbox.created`

Fired when a new inbox is created.

```json
{
  "event": "inbox.created",
  "timestamp": "2025-01-15T10:30:00Z",
  "data": {
    "id": "inbox_abc123",
    "name": "support",
    "domainId": "dom_xyz789",
    "email": "support@yourdomain.com",
    "createdAt": "2025-01-15T10:30:00Z"
  }
}
```

#### `inbox.deleted`

Fired when an inbox is deleted.

```json
{
  "event": "inbox.deleted",
  "timestamp": "2025-01-15T12:00:00Z",
  "data": {
    "id": "inbox_abc123",
    "name": "support",
    "domainId": "dom_xyz789",
    "email": "support@yourdomain.com",
    "createdAt": "2025-01-15T10:30:00Z"
  }
}
```

#### `inbox.updated`

Fired when inbox settings are changed.

```json
{
  "event": "inbox.updated",
  "timestamp": "2025-01-15T11:00:00Z",
  "data": {
    "id": "inbox_abc123",
    "name": "support-updated",
    "domainId": "dom_xyz789",
    "email": "support@yourdomain.com",
    "createdAt": "2025-01-15T10:30:00Z"
  }
}
```

### Message Events

#### `message.received`

Fired when a new email is received in an inbox.

```json
{
  "event": "message.received",
  "timestamp": "2025-01-15T10:35:00Z",
  "data": {
    "id": "msg_def456",
    "inboxId": "inbox_abc123",
    "from": "sender@example.com",
    "to": ["support@yourdomain.com"],
    "cc": [],
    "subject": "Question about my order",
    "text": "Hi, I have a question about order #12345...",
    "html": "<p>Hi, I have a question about order #12345...</p>",
    "labels": [],
    "threadId": "thread_ghi789",
    "createdAt": "2025-01-15T10:35:00Z"
  }
}
```

#### `message.sent`

Fired when an email is sent from an inbox.

```json
{
  "event": "message.sent",
  "timestamp": "2025-01-15T10:36:00Z",
  "data": {
    "id": "msg_jkl012",
    "inboxId": "inbox_abc123",
    "from": "support@yourdomain.com",
    "to": ["customer@example.com"],
    "cc": [],
    "subject": "Your order update",
    "text": "Your order #12345 has shipped.",
    "html": "<p>Your order #12345 has shipped.</p>",
    "labels": [],
    "threadId": "thread_mno345",
    "createdAt": "2025-01-15T10:36:00Z"
  }
}
```

#### `message.delivered`

Fired when email delivery is confirmed by the recipient's mail server.

```json
{
  "event": "message.delivered",
  "timestamp": "2025-01-15T10:36:30Z",
  "data": {
    "id": "msg_jkl012",
    "inboxId": "inbox_abc123",
    "from": "support@yourdomain.com",
    "to": ["customer@example.com"],
    "subject": "Your order update",
    "threadId": "thread_mno345",
    "createdAt": "2025-01-15T10:36:00Z"
  }
}
```

#### `message.bounced`

Fired when email delivery fails permanently.

```json
{
  "event": "message.bounced",
  "timestamp": "2025-01-15T10:37:00Z",
  "data": {
    "id": "msg_pqr678",
    "inboxId": "inbox_abc123",
    "from": "support@yourdomain.com",
    "to": ["invalid@nonexistent.com"],
    "subject": "Your order update",
    "bounceType": "permanent",
    "bounceReason": "Mailbox does not exist",
    "threadId": "thread_stu901",
    "createdAt": "2025-01-15T10:36:00Z"
  }
}
```

#### `message.complained`

Fired when a recipient marks the email as spam.

```json
{
  "event": "message.complained",
  "timestamp": "2025-01-15T14:00:00Z",
  "data": {
    "id": "msg_jkl012",
    "inboxId": "inbox_abc123",
    "from": "support@yourdomain.com",
    "to": ["customer@example.com"],
    "subject": "Your order update",
    "threadId": "thread_mno345",
    "createdAt": "2025-01-15T10:36:00Z"
  }
}
```

#### `message.rejected`

Fired when the recipient's mail server rejects the email.

```json
{
  "event": "message.rejected",
  "timestamp": "2025-01-15T10:37:00Z",
  "data": {
    "id": "msg_vwx234",
    "inboxId": "inbox_abc123",
    "from": "support@yourdomain.com",
    "to": ["blocked@strict-server.com"],
    "subject": "Hello",
    "rejectReason": "Policy rejection: sender domain not authorized",
    "threadId": "thread_yza567",
    "createdAt": "2025-01-15T10:36:00Z"
  }
}
```

## Express.js Webhook Handler

Complete example with routing by event type:

```typescript
import express from "express";

const app = express();
app.use(express.json());

app.post("/webhooks/email", async (req, res) => {
  // Return 200 immediately to acknowledge receipt
  res.status(200).send("OK");

  const { event, timestamp, data } = req.body;

  switch (event) {
    // Inbox events
    case "inbox.created":
      console.log(`Inbox created: ${data.email}`);
      break;
    case "inbox.deleted":
      console.log(`Inbox deleted: ${data.email}`);
      break;
    case "inbox.updated":
      console.log(`Inbox updated: ${data.email}`);
      break;

    // Message events
    case "message.received":
      console.log(`New email from ${data.from}: ${data.subject}`);
      await processIncomingEmail(data);
      break;
    case "message.sent":
      console.log(`Email sent to ${data.to.join(", ")}: ${data.subject}`);
      break;
    case "message.delivered":
      console.log(`Delivered to ${data.to.join(", ")}: ${data.subject}`);
      break;
    case "message.bounced":
      console.log(`Bounced: ${data.bounceReason}`);
      await handleBounce(data);
      break;
    case "message.complained":
      console.log(`Spam complaint from ${data.to.join(", ")}`);
      await handleComplaint(data);
      break;
    case "message.rejected":
      console.log(`Rejected: ${data.rejectReason}`);
      break;

    default:
      console.log(`Unknown event: ${event}`);
  }
});

async function processIncomingEmail(data: any) {
  // Process the incoming email asynchronously
  // e.g., store in database, trigger AI agent, forward to team
}

async function handleBounce(data: any) {
  // Handle bounced emails
  // e.g., remove invalid address from mailing list
}

async function handleComplaint(data: any) {
  // Handle spam complaints
  // e.g., unsubscribe the recipient, flag for review
}

app.listen(3000, () => {
  console.log("Webhook server listening on port 3000");
});
```

## Best Practices

- **Return 200 immediately** — Acknowledge the webhook before processing. If your endpoint doesn't respond within 10 seconds, the delivery is marked as failed and will be retried.
- **Process asynchronously** — Use a message queue (Bull, BullMQ, SQS) for heavy processing. The webhook handler should only receive and enqueue.
- **Handle duplicates** — Webhook deliveries may be retried. Use the message `id` field to deduplicate events.
- **Monitor delivery attempts** — Check webhook delivery history via `GET /webhooks/{webhookId}/attempts` to debug failed deliveries.
- **Test before going live** — Use `client.webhook.test(webhookId)` to send a test event and verify your endpoint is working correctly.
