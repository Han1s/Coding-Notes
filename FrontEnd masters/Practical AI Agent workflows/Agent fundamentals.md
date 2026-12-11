
## Reasoning LLM vs Agents
- reasoning LLM has been trained to reason before answering
	- chain of thought prompting (decreases hallucinations a lot)
- LLMs run within agents. They are components of agents.
	- they take text input and produce text output. They cannot perform outside of their environment
- Agents are more than LLMs.
	- claude is an agent
	- they can act outside of the environment

## Tools
- Agents are just loops basically
- tools allow LLMs to interact with their environment

## MCP
- Model context protocol
- connecting tools and APIs to the LLMs
- MCP server provides us with the tools via MCP standard
- MCP client them communicates with the server to execute the tool
- information is then fed to the LLM
- MCP standardizes the transport/format but not the tool so it will work with any client (Claude, Copilot, etc)

## Skills
- **give instructions to your agent**
- skills are loaded in a way that protects context
- complements MCP, does not replace it
- can contain executable code, so only load skills from trusted sources

## RAG
- Retrieval augmented generation
- Steps
	- Ingest
	- Chunk
	- Embed
	- Store
	- Retrieve
	- Augment 
- relevance vectors
	- numerical representations of the meaning that are close to each other (e.g. couch and sofa)

## Context
- finite and expensive
- RAG helps to retrieve only what is relevant right now
- context can have a long term and short term memory within it

## Short term memory
- LLMs are stateless
- the context window is everything the model "knows" on that cal

## Long term memory
- everything that lasts after the context is cleared
	- semantic memory (docs, knowledge bases, product catalogues)
	- episodic memory (past conversations, logs, lessons learned)
	- procedural memory (weights, system prompt, how to act)
- usually you want to summarize the learning at the end of the conversation and store it in order to continue in it later