---
date: '2026-12-07T08:00:00+01:00'
title: 'mcpfold: code mode for MCP, as a Go library and a command'
tags: ["go", "ai", "mcp", "open-source", "mcpfold"]
showToc: true
TocOpen: false
draft: false
hidemeta: false
comments: false
disableHLJS: true
disableShare: false
hideSummary: false
searchHidden: true
ShowReadingTime: true
ShowBreadCrumbs: true
ShowPostNavLinks: true
featuredImage: "/images/mcpfold001.jpg"
images: ["/images/mcpfold001.jpg"]
code:
  maxShownLines: -1
cover:
    image: "/images/mcpfold001.jpg"
    alt: "mcpfold: code mode for MCP"
    caption: ""
    relative: false
    hidden: false
---

Give a model a few MCP servers and it gets dozens of tools. The schema of every tool sits in its context before it does anything. Then each step is a tool call and a result, and the next call and its result stack on top. With many tools and many steps, the context keeps growing, and every token costs money.

mcpfold is my answer to that. It brings code mode to MCP: the model writes one short script, the script calls the tools in a sandbox, and only the final value comes back. I made a short video that walks through it, and the rest of this post follows the same path.

{{< youtube wul0-T_3ObQ >}}

## What code mode is

In normal MCP the model is the loop. It calls a tool, reads the whole result, decides, and calls the next one. Every intermediate result passes through its context, even when the model only needs one field of it to make the next call.

With code mode the model writes the loop instead. It knows how to write code, so it writes a script that calls the tools as functions and passes one result into the next call:

```js
const orders = tools.list_orders({ status: "late" });
const ids = orders.map((o) => o.customer);
const people = tools.get_customers({ ids });
return people.map((p) => p.email);
```

The orders and the customers never reach the model. Only the list of emails does. The context stays small, however many tools there are and however many calls the script makes.

## Two tools: search and execute

mcpfold serves a whole tool API through two MCP tools.

`search` finds tools by keyword. It returns TypeScript declarations instead of JSON schemas, because they are shorter and a model reads them easily:

```ts
/** Get the weather. */
"get-weather"(input: {
  /** city name */ city: string;
  units?: string
}): { temp: number };
```

With `detail: "names"` it lists every tool in one line each, so the model can see the whole catalog first and then ask for the declarations it needs.

`execute` runs the JavaScript. The code is the body of a function: tool calls are synchronous, a failing tool throws an error the script can catch, and `return` sends the value back. `console.log` output comes back too, as logs.

## The sandbox

The script is code written by a model, so it runs in a sandbox. It gets only the `tools` object and the console: no files, no network, no timers, no environment. Each run also has limits. By default that is 30 seconds, 100 tool calls, 64 KiB of output and 64 MiB of memory, and you can change all of them.

There are two backends:

- **QuickJS** runs on WebAssembly with wazero, with no cgo. Every run gets a fresh instance with a memory cap. Use it for code you do not trust, which is the normal case.
- **goja** is pure Go and lighter, but it has no memory limit. Use it for code you trust.

## The Go library

In server mode you add your own Go functions. mcpfold builds their schemas from the Go types, and the descriptions from the `jsonschema` struct tags:

```go
type addInput struct {
    A float64 `json:"a" jsonschema:"first number"`
    B float64 `json:"b" jsonschema:"second number"`
}

s := mcpfold.New(&mcp.Implementation{Name: "demo", Version: "0.1.0"}, quickjs.New())
s.Add(mcpfold.NewTool("add", "Add two numbers.",
    func(_ context.Context, in addInput) (float64, error) { return in.A + in.B, nil }))
s.Run(ctx, &mcp.StdioTransport{})
```

In proxy mode you put mcpfold in front of an MCP server you already have. `AddUpstream` lists its tools once and registers them with a prefix, so tools from different servers do not collide:

```go
s := mcpfold.New(impl, quickjs.New())
s.AddUpstream(ctx, cs, "files_")
s.Run(ctx, &mcp.StdioTransport{})
```

The server is built on the official [Go SDK for MCP](https://github.com/modelcontextprotocol/go-sdk), so anything the SDK runs, mcpfold runs.

## The mcpfold command

Proxy mode is the one most people need, and it should not require writing Go. So mcpfold also ships as a command. Give it the command that starts your MCP server, then add mcpfold to your client in place of that server:

```bash
mcpfold npx -y @modelcontextprotocol/server-everything
```

For more than one server, each `-upstream` flag adds one, with its own prefix. An upstream can be a local command over stdio, a remote server over streamable HTTP, or an SSE URL. Clients reach mcpfold over stdio or over HTTP:

```bash
mcpfold -upstream 'fs_=npx -y @modelcontextprotocol/server-filesystem /tmp' \
        -upstream 'gh_=https://example.com/mcp' -header 'Authorization: Bearer TOKEN' \
        -transport http -addr :8080
```

Other flags pick the sandbox, the limits and the log level. The instructions mcpfold sends to clients list each upstream with its name and prefix, so the model can tell the servers apart.

## Try it

Download the command for Linux, macOS or Windows from the [releases](https://github.com/henomis/mcpfold/releases), install it with Go, or run it in Docker:

```bash
go install github.com/henomis/mcpfold/cmd/mcpfold@latest
docker run -i --rm mcpfold -upstream https://example.com/mcp
```

The Docker image has to be built from the repository first, with `docker build -t mcpfold .`.

Add `mcpfold npx -y @modelcontextprotocol/server-everything` to your MCP client as a stdio server, and ask:

```text
Echo back "hello from code mode", then add up the numbers
from 1 to 10 using only the tool that sums two numbers, one pair at a time.
Tell me the echo and the total.
```

The model should find the tools on its own and do the nine additions in one script, so the partial sums never pass through its context. The answer is the echoed message and a total of 55.

## Open source, and still young

mcpfold is open source under the Apache 2.0 license, and the API may still move. Everything starts at [simonevellei.com/mcpfold](https://simonevellei.com/mcpfold), with the guide, and the code and the examples are in the [repository](https://github.com/henomis/mcpfold). If you put it in front of your own servers, tell me in an issue what worked and what got in your way.

The more tools a model has, the more MCP costs. mcpfold lets the model write the loop in code, so only the answer reaches its context, for your own Go tools or in front of any MCP server.
