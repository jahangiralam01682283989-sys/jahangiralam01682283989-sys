# How can a small business automate lead follow-up?

**Short answer:** send every lead from every channel into one list, reply automatically within a minute, collect two or three details, alert a person, and follow up once or twice if there is silence.

## The flow

```text
form / ad lead form / chat message
        |
        v
  normalise fields  ->  already in the CRM?  -> yes: update the record
        |                                       no: create it
        v
  instant first reply (email or an approved WhatsApp template)
        |
        v
  alert the owner of the lead, with a deadline
        |
        v
  no answer after 1 day?  -> one helpful follow-up
  no answer after 4 days? -> one last polite message, then stop
```

## Fields to keep

| Field | Why |
|---|---|
| `name`, `phone`, `email` | to reply |
| `source`, `campaign`, `form` | to see which channel produces customers |
| `need` | so the first call starts in the right place |
| `consent` | which channels you may use |
| `status`, `owner`, `next_action_at` | so no lead is nobody's job |

## Rules that prevent trouble

- Search before you create, using email or phone, to avoid duplicates.
- Stop all automatic messages as soon as the person replies or says stop.
- Send errors to a real person. A flow that fails silently loses leads without anyone noticing.
- Keep a manual fallback for the days an API is down.

## Building it

n8n, Make and Zapier can all run this flow. Start with one channel, test it with a fake lead, check that exactly one record and one reply appear, then add the next channel.

## What to measure

Time to first reply, share of leads that answer, share that become conversations, and sales per source.

---

Written for small service businesses and online stores. Author: **Jahangir Alam**, digital marketer and AI automation builder (Grofast Digital). [Google business profile](https://g.page/r/CePIj-i1rDgvEBM) · [LinkedIn](https://www.linkedin.com/in/jahangiralamdgm/)
