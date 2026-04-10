# Latent DB

Latent DB is vector database instrastructure for all your context. Toss in emails, calendar events, codebases, git commits, notes, docs, specs, anything you'd like. The built-in tagging and classification methods of the database natively support email classification, semantic code analysis and searching, and can be paired powerfully with docs, specs, and commits to not only search the codebase, but search the decisions behind it. Latent DB has 3 guiding tenants:

### 1. Personal
This is *your* database, with *your* context. When an agent, an app, or a manual searcher want to know something about you, this database is the be-all, end-all. The surrounding infrastructure and connectors allow for automatic, live, and effortless indexing of new information as it comes in, whether that be codebase edits, emails, calendar events, class notes, or memory items.

### 2. Local
You're in control. If a database is going to store anything you want it to, it needs to be trustworthy. Latent DB is meant to be run on your own device or your own server, with infrastructure that keeps you fully in command. Its easy to configure granular access - if an AI chatbot wants to search your email, you can approve specific searches, specific emails, specific agents, or specific time-frames, with one-time config or live one-click approvals. If a coding agent wants to search your codebase, limit it to relavent files or hide sensitive data, all without adding friction or limiting capabilities.

### 3. Universal
Anything can go in Latent DB. Your database can be for productivity tasks, administrative aid, a place for your own notes and thoughts, and a passive index of your entire codebase to stop wasting tokens on blind guesses and uninformed grep calls. The surrounding infrastructure filters results for different applications and contexts, so you can have a complete system of knowledge without letting external tools overstep their bounds or get confused by unrelated context. It is both a tool for you and your AI, and the capabilities of vector databases mean that you can do powerful things with classification, grouping, and finding connections without any extra overhead.

## Structure

Latent DB is not just a database, its a system of knowledge, broken into six key parts.

### 1. ChromaDB Vector Database
This is the heart of the project, the vector database that indexes all of your content, with unique functionality like triaging emails without trying to and connecting information across sources.

### 2. Connector and Retreival Backend
This handles aquiring data live, indexing it, and facilitating retrieval such as domain-relavent search, classification, and tagging. It wraps the database and is the entry and exit point for all of your data.

### 3. API
This lets any internet-connected tooling or application connect to your database, with the same authentication and granular control as any other access point.

### 4. MCP Server
This allows Ai agents, chatbots, and coding tools to search the database. Much of the same functionality, and the same security, just in an AI-palatable format.

### 5. Personal Web UI
This allows you to search your own knowledge and context, manage access, add/remove data sources, configure the server, and manually add info.

### 6. Mobile App
*Later project*
Allows for one-click 2FA and granular access control, as well as providing a native mobile UI to complement the web UI.

**This README will be expanded as implementation begings!**
