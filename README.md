# MCP Tool Server

A small custom MCP (Model Context Protocol) server that exposes real tools to any MCP-compatible client, including Claude.

## Why this exists

MCP standardizes how an LLM client discovers and calls external tools, instead of every integration inventing its own function-calling glue. Building a server (not just consuming one) forces you to think about tool schemas, error handling, and what a model actually needs to use a tool reliably.

## What it does

The server exposes a small set of real tools, for example a calculator tool and a document search tool, over the MCP protocol so that any compliant client can discover and call them with proper schemas and typed responses.

## Architecture

A thin MCP server layer defines the available tools and their input/output schemas, delegates each call to a small handler function, and returns structured results back over the protocol. Each tool is implemented and tested independently of the protocol layer.

Tech stack: Python and the MCP SDK.

## Project status

Actively being built in small, incremental commits rather than one large drop. Check the Issues tab and the linked project board for the current sprint plan and roadmap.

## Getting started

Setup and usage instructions will land alongside the corresponding modules as they are implemented.

## License

MIT, see LICENSE.
