# Automated Lead Notification & Management System (n8n)

A production-ready, self-hosted lead intake and notification pipeline built with **n8n**, **Docker**, **Caddy (HTTPS)**, **n8n Data Tables**, and the **Telegram Bot API**.

Designed to eliminate slow lead response times, duplicate outreach, and lost inquiries by validating, deduplicating, prioritizing, storing, and alerting sales teams in real time.

---

## Business Problem & Value

Many service businesses lose high-value leads due to manual inbox monitoring, incomplete form submissions, and duplicate follow-ups. This system solves those issues automatically:

* **Instant response:** Sales receives a prioritized Telegram alert seconds after a lead submits a form.
* **Zero duplicate spam:** Repeat submissions from the same email address are blocked cleanly before alerting the team.
* **Clean lead data:** Names and emails are automatically trimmed, lowercased, and validated before storage.
* **Smart prioritization:** Incoming leads are tagged `HIGH`, `MEDIUM`, or `LOW` priority based on budget.
* **Honest error handling:** If Telegram fails after automatic retries, the webhook returns an accurate `502` error instead of a false `200 OK`.

---

## Architecture Overview

```text
Website Form / Client App
        │
        ▼ (HTTPS POST + X-Webhook-Secret)
┌─────────────────┐
│  Caddy Proxy    │  Automatic Let's Encrypt TLS (:443 → 127.0.0.1:5678)
└────────┬────────┘
         ▼
┌─────────────────┐
│    Webhook      │  Header Auth validation (403 on failure)
└────────┬────────┘
         ▼
┌─────────────────┐
│   Edit Fields   │  Trim/lowercase inputs, assign priority & ISO timestamp
└────────┬────────┘
         ▼
┌─────────────────┐
│ IF: Valid Lead? │──(False)──► Respond 400 (Invalid input)
└────────┬────────┘
      (True)
    ┌────┴──────────────────────┐
    ▼                           ▼
┌───────────────────┐   ┌───────────────────────┐
│ Check: New Lead   │   │ Check: Duplicate Lead │
│ (Does Not Exist)  │   │ (If Row Exists)       │
└────────┬──────────┘   └──────────┬────────────┘
         ▼                         ▼
┌───────────────────┐   ┌───────────────────────┐
│    Save Lead      │   │ Respond 409 Duplicate │
│  (Insert Row)     │   └───────────────────────┘
└────────┬──────────┘
         ▼
┌───────────────────┐
│  Telegram Alert   │  Retry 3× (1000ms wait)
└───┬──────────┬────┘
(Success)   (Error)
    │          │
    ▼          ▼
Respond 200  Respond 502
