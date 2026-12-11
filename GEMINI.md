# IsDiak Cloud

The `isdiak-cloud` MCP server gives you the IsDiak Cloud public APIs as tools. Tool names start with their domain:

- `hierarchy_` organizations, folders, projects and resource groups;
- `hosting_` web applications, databases and the application catalogue;
- `dns_` DNS zones and records, domains, transfers and DNSSEC;
- `mailbox_` mail domains, mailboxes and aliases.

How to work with it:

- Every call acts with the signed-in user's role in each organization; the API refuses what that role cannot do.
- Most tools need identifiers: list first (`hierarchy_list_organizations`, then `hierarchy_list_projects`), and never
  guess an organization, project or zone identifier.
- Read before you write. Before any tool that creates, changes or deletes something (domains, DNS records, mailboxes,
  web applications, databases), say what will change and ask the user to confirm.
- Deleting a zone, a domain, a mailbox, a web application or a database cannot be undone.
- If a call answers 401, ask the user to run `/mcp auth isdiak-cloud`. A 403 means the user's role does not allow
  the action in that organization. A 429 means the rate limit was reached: wait the number of seconds given by the
Retry-After header of that response before retrying.

Documentation: https://www.isdiak.cloud/docs/en/api-publique/mcp
