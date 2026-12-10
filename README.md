# Donovan LeDoux

I'm a senior product manager working on data and AI products. I also build software myself with Claude Code and Cursor.

Most of what's here is an agent setup I built on my own. Claude Code agents take a Linear issue from story to merged PR after I approve the story list, which is the only human step. I wrote the rules they follow and the checks that hold them to it.

## Projects

**[real-estate-deal-ecosystem-public](https://github.com/dpledoux/real-estate-deal-ecosystem-public)**
A prototype deal hub for commercial real estate syndication. Investors, brokers, lenders, attorneys and title officers each get their own view of the same deal. The agents built almost all of it, about 80 Linear issues taken to merged PRs.

**[claude-harness-public](https://github.com/dpledoux/claude-harness-public)**
The shared agent setup behind that project, installed once so every project on the machine uses it. It holds the specialist agents and the orchestrator. Hooks block secrets and check risky tool calls, and anything outside the rules gets sent to my phone for approval. It also includes product discovery skills for things like assumptions, experiments and interview scripts.

**[llm-wiki-engine](https://github.com/dpledoux/llm-wiki-engine)**
Code that builds and maintains a knowledge base from talks, blogs and research. My working copy has turned about 2,400 sources into roughly 1,400 linked articles. My agents check it before they search the web.

**Tools:** Claude Code, Cursor, TypeScript, React, PowerShell, Python, Linear











