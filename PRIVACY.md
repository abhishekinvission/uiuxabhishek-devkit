# Craftline privacy policy

Last updated: 2026-11-30

Craftline by uiuxAbhishek (Abhishek Rampal) is a set of guidance files and agents for Claude. This policy covers the Craftline plugin and skill.

## What Craftline collects

Nothing. Craftline doesn't collect, store or transmit any data to its author or to any service of its own. It has no analytics, telemetry, servers or accounts.

## Where it runs

Craftline runs inside your own Claude session: Claude Code, Cowork or Claude Chat. That session is covered by Anthropic's terms and privacy policy, not by this one.

## What it reads

It reads only what your session can already access: your repository's files and Git history, including commit author names and emails. When you ask, it also reads ticket content and Figma files through tools you've connected, SonarQube results through your configured scanner, token or connector, public web and platform content you ask it to research (never with your cookies, browser profiles or logins), screens of the URLs you give for a video, the web pages you name for a feature teardown (in a fresh browser, never with your cookies or logins), the screens it changed when it edits UI and a browser tool is available (rendered from your local or named build and viewed as local screenshots), and, to diagnose a session, that session's local transcript files. The [plugin README](plugin/README.md#what-it-reads-and-sends) lists exactly what it reads.

## What it sends

Craftline only sends data through your own signed-in tools, and only when you authorize that exact action. Examples are commits, branch pushes, draft pull requests, ticket comments, SonarQube analysis runs to your own server, the content of files you ask SonarQube to analyse, text you ask to have voiced by a cloud text-to-speech service you choose, with an API key you provide for the session, search queries and read requests to the public sites you ask it to research, and page loads on the sites you name for a feature teardown, whose screenshots and network metadata stay on your machine. On the platforms it researches, it never posts, comments, likes, follows or messages. When you approve adding a tool, your package manager contacts its registry; exploratory QA sends requests only to the environments you name. It never sends anything to its author. The [plugin README](plugin/README.md#what-it-reads-and-sends) lists every kind of write.

## Retention

Craftline keeps nothing. Anything it writes, including the project memory, codebase-map and teardown files (with their screenshots and network metadata) it keeps under `docs/craftline/`, goes to your own repository, Git host or tracker, under that service's terms.

## Children

Craftline is not intended for anyone under 18.

## Questions

Open an issue at <https://github.com/abhishekinvission/uiuxabhishek-devkit/issues>.
