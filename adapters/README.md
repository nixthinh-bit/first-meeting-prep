# Delivery adapters

The skill itself only writes a Markdown file. An adapter is a short instruction file that tells the
agent how to deliver the approved brief somewhere else. Add your own (Notion, Confluence, Google Docs,
email, a CRM note) as a new folder with an `ADAPTER.md`.

An adapter must: run only after the user approves the brief, never send or publish without a clear
yes, and say how internal sources are searched, if it supports that.

Included: `lark/` (Lark or Feishu Doc through lark-cli).
