# Lark / Feishu adapter

Optional. Needs [lark-cli](https://github.com/larksuite/cli) installed and logged in.

1. Check the setup: `bash adapters/lark/preflight.sh`. If it fails, deliver the Markdown file and
   tell the user to run `lark-cli auth login --recommend` themselves.
2. Search for prior notes (Step 2 of the skill): 
   `lark-cli drive +search --query "<company>" --doc-types docx,wiki --format json`.
   This needs the `search:docs:read` scope. Cite anything found as `INTERNAL`.
3. After the user approves, make sure the first line of the saved Markdown is `# <Company>: First Meeting Brief`, then:
   `lark-cli docs +create --api-version v2 --doc-format markdown --content @briefs/<file>.md --as user --format json --jq '.data.document | {document_id, url}'`
4. Sending the link in chat is opt-in. Ask first.

Never fetch a Lark URL with a plain web fetch; it returns a login page. Use lark-cli.
