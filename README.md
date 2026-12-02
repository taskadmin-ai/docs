# TaskAdmin docs

Documentation for the TaskAdmin API and MCP endpoint: how a program or an AI
agent reads the conversations a TaskAdmin chat agent had with a business's
visitors.

Pages are Markdown (MDX). The site is built by [Mintlify](https://mintlify.com)
from this repository. Everything merged to `main` is published.

## Layout

| Path          | What it holds                                              |
| ------------- | ---------------------------------------------------------- |
| `docs.json`   | The site's settings and navigation                         |
| `index.mdx`   | What the API is for                                        |
| `quickstart.mdx` | From a key to a first answer                            |
| `security.mdx` | What a key can reach, what is recorded, retention         |
| `guides/`     | API keys, the MCP endpoint, connecting an agent            |
| `api/`        | The GraphQL operations a key can call, limits and errors   |

## Preview locally

```sh
npm install
npm run dev
```

The site opens at `http://localhost:3000`. To check for broken links and
invalid settings:

```sh
npm run check
```

## For agents

`AGENTS.md` has the writing rules. The published site serves `llms.txt`,
`llms-full.txt`, and a Markdown version of every page (add `.md` to its
address).
