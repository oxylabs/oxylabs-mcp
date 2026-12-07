<p align="center">
  <img src="https://storage.googleapis.com/oxylabs-public-assets/oxylabs_mcp.svg" alt="Oxylabs + MCP">
</p>
<h1 align="center" style="border-bottom: none;">
  Oxylabs MCP Server
</h1>

<p align="center">
  <em>The missing link between AI models and the real‑world web: one API that delivers clean, structured data from any site.</em>
</p>

[![Oxylabs promo code](https://raw.githubusercontent.com/oxylabs/product-integrations/refs/heads/master/banners/146-oxylabs-mcp.png)](https://oxylabs.io/pages/gitoxy?utm_source=github&utm_medium=referral&utm_content=oxylabs-mcp&utm_campaign=banner&groupid=877)

<div align="center">

<a href="https://oxylabs.io/?utm_source=github&utm_medium=referral&utm_content=oxylabs-mcp&utm_campaign=banner&groupid=877"><img src="https://img.shields.io/badge/🚀_Get_Started-FF6B35?style=for-the-badge" alt="Get started"></a>
<a href="https://developers.oxylabs.io/?utm_source=github&utm_medium=referral&utm_content=oxylabs-mcp&utm_campaign=banner&groupid=877"><img src="https://img.shields.io/badge/📚_Documentation-4A90E2?style=for-the-badge" alt="Documentation"></a>
<a href="https://dashboard.oxylabs.io/?utm_source=github&utm_medium=referral&utm_content=oxylabs-mcp&utm_campaign=banner&groupid=877"><img src="https://img.shields.io/badge/📊_Dashboard-2EA44F?style=for-the-badge" alt="Dashboard"></a>
<a href="https://discord.gg/Pds3gBmKMH"><img src="https://img.shields.io/badge/💬_Discord-5865F2?style=for-the-badge" alt="Discord"></a>
<a href="https://www.youtube.com/@oxylabs"><img src="https://img.shields.io/badge/▶️_YouTube-FF0000?style=for-the-badge" alt="YouTube"></a>

[![pypi package](https://img.shields.io/pypi/v/oxylabs-mcp?color=%2334D058&label=pypi%20package)](https://pypi.org/project/oxylabs-mcp/)
[![](https://dcbadge.vercel.app/api/server/eWsVUJrnG5?style=flat)](https://discord.gg/Pds3gBmKMH)
[![Licence](https://img.shields.io/badge/license-MIT-blue.svg)](LICENSE)
[![Verified on MseeP](https://mseep.ai/badge.svg)](https://mseep.ai/app/f6a9c0bc-83a6-4f78-89d9-f2cec4ece98d)
![Coverage badge](https://raw.githubusercontent.com/oxylabs/oxylabs-mcp/coverage/coverage-badge.svg)

<br/>
<a href="https://glama.ai/mcp/servers/@oxylabs/oxylabs-mcp">
  <img width="380" height="200" src="https://glama.ai/mcp/servers/@oxylabs/oxylabs-mcp/badge" alt="Oxylabs Server MCP server" />
</a>

</div>

---
- [Overview](#-overview)
- [MCP Tools](#-mcp-tools)
- [Prerequisites](#-prerequisites)
- [Configuration](#-configuration)
- [Logging](#-logging)
- [Key Features](#-key-features)
- [Why Oxylabs MCP?](#why-oxylabs-mcp-nbsp-)
- [Practical use cases](#practical-use-cases)
- [FAQ](#faq)
- [Learn more](#learn-more)
- [License](#-license)
- [About Oxylabs](#about-oxylabs)

## Disclaimer
This repository is still fully supported, but if you are using Oxylabs Web API please refer to Web API MCP repository:
[Web API MCP](https://github.com/oxylabs/web-api-mcp)

## 📖 Overview

The Oxylabs MCP server provides a bridge between AI models and the web. It enables them to scrape any URL, render JavaScript-heavy pages, extract and format content for AI use, manage CAPTCHA, and access geo-restricted web data from 195+ countries.

It is built on the [Model Context Protocol (MCP)](https://modelcontextprotocol.io/), the open standard for connecting AI assistants to external tools and data.

mcp-name: io.oxylabs/oxylabs-mcp

## 🛠️ MCP Tools

Oxylabs MCP provides two sets of tools that can be used together or independently:

### Oxylabs Web Scraper API tools

> **About these tools:** Web Scraper API is currently available to existing customers only — the documentation now lists it as *Web Scraper API (Classic)*. These four tools stay here for customers who already use it. For a new integration, use the [Oxylabs Web API MCP server](https://github.com/oxylabs/web-api-mcp) instead.

1. **universal_scraper**: scrapes any URL, with optional JavaScript rendering, geo-targeting, and Markdown/HTML/links output;
2. **google_search_scraper**: extracts results from Google Search, with optional parsing into structured JSON;
3. **amazon_search_scraper**: scrapes Amazon search result pages, with optional parsing into structured JSON;
4. **amazon_product_scraper**: extracts data from individual Amazon product pages.

### Oxylabs AI Studio tools

5. **ai_scraper**: scrapes content from any URL with AI-powered extraction, in JSON, CSV, Markdown, or TOON format;
6. **ai_crawler**: crawls a website from a starting URL based on a prompt and collects data across multiple pages;
7. **ai_browser_agent**: controls a real browser based on a prompt — navigates, clicks, fills forms — and returns the result;
8. **ai_search**: searches the web and optionally returns Markdown content of each result;
9. **ai_map**: maps a website's URLs, filtered by keywords or a prompt;
10. **generate_schema**: generates an OpenAPI-format JSON schema for structured extraction with the AI tools above.


## ✅ Prerequisites

Before you begin, make sure you have **at least one** of the following:

- **Oxylabs Web Scraper API account**: obtain an API token (or your username and password) from the [Oxylabs dashboard](https://dashboard.oxylabs.io/?utm_source=github&utm_medium=referral&utm_content=oxylabs-mcp&groupid=877);
- **Oxylabs AI Studio API key**: obtain your API key from [Oxylabs AI Studio](https://aistudio.oxylabs.io/settings/api-key?utm_source=github&utm_medium=referral&utm_content=oxylabs-mcp&groupid=877) (1000 credits free).

To run the server locally (Option 2 below) you will also need the [uv](https://docs.astral.sh/uv/) package manager:

```bash
# macOS and Linux
curl -LsSf https://astral.sh/uv/install.sh | sh
```

```powershell
# Windows
powershell -ExecutionPolicy ByPass -c "irm https://astral.sh/uv/install.ps1 | iex"
```

## 📦 Configuration

There are two ways to use the server: connect to the **hosted instance** (no installation)
or **run it locally** with credentials in environment variables.

### Option 1: Hosted server (no installation)

Oxylabs runs a hosted MCP server at:

```
https://mcp.oxylabs.io/mcp
```

Credentials are passed with request headers:

| Credential                                    | Header                                              |
|-----------------------------------------------|-----------------------------------------------------|
| Web Scraper API token (recommended)           | `Authorization: Bearer <token>`                     |
| Web Scraper API token (alternative)           | `X-Oxylabs-Api-Token`                               |
| Web Scraper API username and password         | `Authorization: Basic <base64(username:password)>`  |
| Web Scraper API username and password (alt.)  | `X-Oxylabs-Username` and `X-Oxylabs-Password`       |
| AI Studio                                     | `X-Oxylabs-AI-Studio-Api-Key`                       |

If both an API token and a username and password are passed, the token is used.

Setup with **Claude Code**:

```bash
claude mcp add --transport http oxylabs https://mcp.oxylabs.io/mcp \
  --header "Authorization: Bearer YOUR_API_TOKEN" \
  --header "X-Oxylabs-AI-Studio-Api-Key: YOUR_API_KEY"
```

Setup with **Cursor** or any client that supports remote MCP servers with custom headers:

```json
{
  "mcpServers": {
    "oxylabs": {
      "url": "https://mcp.oxylabs.io/mcp",
      "headers": {
        "Authorization": "Bearer YOUR_API_TOKEN",
        "X-Oxylabs-AI-Studio-Api-Key": "YOUR_API_KEY"
      }
    }
  }
}
```

The server is also listed on [Smithery](https://smithery.ai/servers/oxylabsmcp/oxylabs-mcp).

> **Note:** clients that only support OAuth for remote servers (for example, adding a custom
> connector in the claude.ai web UI) cannot pass headers yet — OAuth sign-in is on our roadmap.
> Use the local setup below with those clients in the meantime.

### Option 2: Run locally

#### Environment variables

Oxylabs MCP server supports the following environment variables:

| Name                        | Description                                   | Default |
|-----------------------------|-----------------------------------------------|---------|
| `OXYLABS_API_TOKEN`         | Your Oxylabs Web Scraper API token            |         |
| `OXYLABS_USERNAME`          | Your Oxylabs Web Scraper API username         |         |
| `OXYLABS_PASSWORD`          | Your Oxylabs Web Scraper API password         |         |
| `OXYLABS_AI_STUDIO_API_KEY` | Your Oxylabs AI Studio API key                |         |
| `LOG_LEVEL`                 | Log level for the logs returned to the client | `INFO`  |

For the Web Scraper API tools, set either `OXYLABS_API_TOKEN` or both `OXYLABS_USERNAME` and
`OXYLABS_PASSWORD`. If both are set, the token is used. For the AI Studio tools, set
`OXYLABS_AI_STUDIO_API_KEY`.

All tools are always listed; calling a tool without the credentials it needs returns an error
message explaining what to configure.

❗ **Important: only set the environment variables you have real credentials for.
Placeholder values make tool calls fail.**

#### Configure with uvx

Installs the [package from PyPI](https://pypi.org/project/oxylabs-mcp/) and runs it automatically:

```json
{
  "mcpServers": {
    "oxylabs": {
      "command": "uvx",
      "args": ["oxylabs-mcp"],
      "env": {
        "OXYLABS_API_TOKEN": "YOUR_API_TOKEN",
        "OXYLABS_AI_STUDIO_API_KEY": "YOUR_API_KEY"
      }
    }
  }
}
```

#### Configure with a local checkout

Useful for development — runs the server from a local clone of this repository:

```json
{
  "mcpServers": {
    "oxylabs": {
      "command": "uv",
      "args": [
        "--directory",
        "/<absolute-path-to-folder>/oxylabs-mcp",
        "run",
        "oxylabs-mcp"
      ],
      "env": {
        "OXYLABS_API_TOKEN": "YOUR_API_TOKEN",
        "OXYLABS_AI_STUDIO_API_KEY": "YOUR_API_KEY"
      }
    }
  }
}
```

#### Running as a remote HTTP server (self-hosting)

The server also supports the MCP streamable-HTTP transport. Start it with:

```bash
MCP_TRANSPORT=streamable-http MCP_HOST=0.0.0.0 MCP_PORT=8000 uvx oxylabs-mcp
```

With the HTTP transport, credentials are passed per request instead of environment variables:

| Credential                                    | How to pass it                                                        |
|-----------------------------------------------|-----------------------------------------------------------------------|
| Web Scraper API token (recommended)           | `Authorization: Bearer <token>`                                       |
| Web Scraper API token (alternative)           | `X-Oxylabs-Api-Token` header                                          |
| Web Scraper API username and password         | `Authorization: Basic <base64(username:password)>` (HTTP Basic auth)  |
| Web Scraper API username and password (alt.)  | `X-Oxylabs-Username` and `X-Oxylabs-Password` headers                 |
| AI Studio                                     | `X-Oxylabs-AI-Studio-Api-Key` header                                  |

Example client configuration:

```json
{
  "mcpServers": {
    "oxylabs": {
      "url": "https://your-host:8000/mcp",
      "headers": {
        "Authorization": "Bearer YOUR_API_TOKEN",
        "X-Oxylabs-AI-Studio-Api-Key": "YOUR_API_KEY"
      }
    }
  }
}
```

All tools are always listed regardless of provided credentials; calling a tool without the
credentials it needs returns an error message explaining exactly what to configure.

#### Setup with Claude Desktop

Navigate to **Claude → Settings → Developer → Edit Config** and add one of the configurations above to the `claude_desktop_config.json` file.

#### Setup with Cursor AI

Navigate to **Cursor → Settings → Cursor Settings → MCP**. Click **Add new global MCP server** and add one of the configurations above.


## 📝 Logging

The server provides additional information about the tool calls in `notification/message` events:

```json
{
  "method": "notifications/message",
  "params": {
    "level": "info",
    "data": "Create job with params: {\"url\": \"https://ip.oxylabs.io\"}"
  }
}
```

```json
{
  "method": "notifications/message",
  "params": {
    "level": "info",
    "data": "Job info: job_id=7333113830223918081 job_status=done"
  }
}
```

```json
{
  "method": "notifications/message",
  "params": {
    "level": "error",
    "data": "Error: request to Oxylabs API failed"
  }
}
```


## ✨ Key Features

<details>
<summary><strong> Scrape content from any site</strong></summary>
<br>

- Extract data from any URL, including complex single-page applications
- Fully render dynamic websites using headless browser support
- Choose full JavaScript rendering, HTML-only, or none
- Emulate Mobile and Desktop viewports for realistic rendering

</details>

<details>
<summary><strong> Automatically get AI-ready data</strong></summary>
<br>

- Automatically clean and convert HTML to Markdown for improved readability
- Use automated parsers for popular targets like Google, Amazon, and more

</details>

<details>
<summary><strong> Manage CAPTCHA & geo-restrictions</strong></summary>
<br>

- Navigate sophisticated automated request management systems with high success rate
- Reliably scrape even the most complex websites
- Get automatically rotating IPs from a proxy pool covering 195+ countries

</details>

<details>
<summary><strong> Flexible setup & cross-platform support</strong></summary>
<br>

- Set rendering and parsing options if needed
- Feed data directly into AI models or analytics tools
- Works on macOS, Windows, and Linux

</details>

<details>
<summary><strong> Built-in error handling and request management</strong></summary>
<br>

- Comprehensive error handling and reporting
- Smart rate limiting and request management

</details>


## Why Oxylabs MCP? &nbsp;🕸️ ➜ 📦 ➜ 🤖

Imagine telling your LLM *"Summarise the latest Hacker News discussion about GPT‑5"* – and it simply answers.
The Oxylabs MCP server makes that happen by doing the boring parts for you:

| What Oxylabs MCP does                                                      | Why it matters to you                    |
|----------------------------------------------------------------------------|------------------------------------------|
| **Manages automated request walls** with the Oxylabs global proxy network  | Enables website access and anonymity     |
| **Renders JavaScript** in headless Chrome                                  | Single‑page apps, sorted                 |
| **Cleans HTML → Markdown**                                                 | Drop straight into vector DBs or prompts |
| **Optional structured parsers** (Google, Amazon, etc.)                     | One‑line access to popular targets       |

---

## Practical use cases

| Use case | Which tool does the work |
| --- | --- |
| Reading any URL inside an AI assistant | `universal_scraper`, with optional JavaScript rendering and geo-targeting |
| Pulling Google results as structured JSON | `google_search_scraper` |
| Amazon search and product data | `amazon_search_scraper` and `amazon_product_scraper` |
| Feeding clean text into a prompt or vector database | HTML is converted to Markdown automatically |
| Reaching geo-restricted pages | Automatic IP rotation across a pool covering 195+ countries |
| Single-page applications | Full headless-browser rendering, with Mobile and Desktop viewports |

To evaluate our products before purchasing, you may request a free trial by submitting an inquiry. Free trials are subject to approval and involve no upfront commitment.

## FAQ

### Should I use this server or the Web API MCP server?

This repository is fully supported and built on Web Scraper API. If you are using the Oxylabs
**Web API**, use [web-api-mcp](https://github.com/oxylabs/web-api-mcp) instead — it is the server for
that product.

### What credentials does it need?

Your Oxylabs Web Scraper API username and password. The AI Studio tools use an AI Studio API key.
Both are set as environment variables — see [Configuration](#-configuration).

### Do I have to install anything?

Not for the hosted option. [Configuration](#-configuration) covers both the hosted server and running
it locally with `uv`.

### Which assistants does it work with?

Any MCP client. The configuration section covers the common ones, and the server runs on macOS,
Windows and Linux.

### Can it render JavaScript-heavy pages?

Yes. Rendering is a per-request option, so you can choose full JavaScript rendering, HTML only, or
none, and emulate a Mobile or Desktop viewport.

## Learn more

- [MCP documentation](https://developers.oxylabs.io/ai-workflows/mcp?utm_source=github&utm_medium=referral&utm_content=oxylabs-mcp&groupid=877)
- [Web Scraper API documentation](https://developers.oxylabs.io/products/web-scraper-api?utm_source=github&utm_medium=referral&utm_content=oxylabs-mcp&groupid=877)
- [All Oxylabs integrations](https://oxylabs.io/resources/integrations?utm_source=github&utm_medium=referral&utm_content=oxylabs-mcp&groupid=877)

Related repositories: [Web API MCP](https://github.com/oxylabs/web-api-mcp), [Agent Skills](https://github.com/oxylabs/agent-skills), [Web API Skills](https://github.com/oxylabs/web-api-skills)

## 🛡️ License

Distributed under the MIT License – see [LICENSE](LICENSE) for details.

---

## About Oxylabs

Established in 2015, Oxylabs is a market-leading web intelligence collection
platform, driven by the highest business, ethics, and compliance standards,
enabling companies worldwide to unlock data-driven insights.

[![image](https://oxylabs.io/images/og-image.png)](https://oxylabs.io/?utm_source=github&utm_medium=referral&utm_content=oxylabs-mcp&utm_campaign=banner&groupid=877)

<div align="center">
<sub>
  Made with ☕ by <a href="https://oxylabs.io/?utm_source=github&utm_medium=referral&utm_content=oxylabs-mcp&groupid=877">Oxylabs</a>.  Feel free to give us a ⭐ and a follow if our MCP saved you a weekend.
</sub>
</div>


## Solutions made based on this MCP:
[Michelin Detour](https://michelindetour.com/)
