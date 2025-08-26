# MCP: A USB‑C for AI – Chatting with Elasticsearch without DSL

## Introduction

Large language models (LLMs) are great at understanding natural language, but they are isolated without context. Model Context Protocol (MCP) fixes that by acting like a USB‑C port for AI applications: a standard way to plug an LLM into data sources and tools. Instead of hard‑wiring your model to a specific API, MCP defines a protocol where clients (agents) request information and servers provide it through well‑defined resources and tools. It’s open, language‑agnostic and supports a growing list of integrations.

This article introduces MCP for developers who struggle with Elasticsearch’s Query DSL. We’ll explore how to run the experimental Elasticsearch MCP server, wire it into Claude Desktop, and query your search indices in natural langage, English. If you enjoy tinkering with servers and containers, you’re in for a treat—no management speak, just code and ports.

## What is MCP

At its core, Model Context Protocol standardizes how an application gives context to an LLM. The official documentation describes it as an open protocol that “standardizes how applications provide context to large language models”. MCP is like plugging a laptop into a dock: once connected, the model can access drives, displays and network cables. In AI terms, the dock exposes pre‑built integrations for common systems, a standard way to build your own integrations, and the flexibility to switch between apps while keeping your context. [Getting Started](https://modelcontextprotocol.io/docs/getting-started/intro) .

The [modelcontextprotocol/servers](https://github.com/modelcontextprotocol/modelcontextprotocol?tab=readme-ov-file) GitHub repository illustrates this philosophy. It is a collection of reference implementations for the protocol, along with links to community‑built [servers](https://github.com/modelcontextprotocol/servers) . Each server is built using an MCP SDK—there are official SDKs in C#, Go, Java, Kotlin, Python, Ruby, Rust, Swift and TypeScript—showcasing how LLMs can be given secure, controlled access to tools and data sources.

## MCP vs Without MCP
![MCP vs no MCP](mcp_intro.png)

## Why combine MCP with Elasticsearch?

For many developers, Elasticsearch’s Query DSL is powerful but verbose. Even simple tasks like filtering on a Client IP in event logs of a Web Server. It can involve several lines of JSON. 

The Elastic Labs blog imagines a different experience: what if interacting with your data was as easy as chatting with a colleague? With MCP, you can ask questions like “ I want to see how many log event related to 83.149.9.216 IP in idx_mondai_logs ” and get accurate answers—no queries required. MCP acts as a translator between natural language and API calls, transforming complex requests into natural conversations.


### Question
![Question](question.png)


### Under The Hoods

#### First Query
AI tries to construct queries DSL itself to find IP

```json
{
  "body": {
    "size": 0,
    "query": {
      "match": {
        "clientip": "83.149.9.216"
      }
    }
  },
  "index": "idx_mondai_logs"
}
```
#### First Intermediate Response

```json
{
    "took": 1,
    "timed_out": False,
    "_shards": {
        "total": 1,
        "successful": 1,
        "skipped": 0,
        "failed": 0
    },
    "hits": {
        "total": {
            "value": 0,
            "relation": "eq"
        },
        "max_score": None,
        "hits": []
    }
}
```

#### Second Query
AI will search for log events related to the IP address 83.149.9.216 in the idx_mondai_logs data stream.
```json
{
  "body": {
    "size": 0,
    "query": {
      "multi_match": {
        "type": "phrase",
        "query": "83.149.9.216",
        "fields": [
          "*"
        ]
      }
    }
  },
  "index": "idx_mondai_logs"
}
```
#### Second Intermediate Response
After first DSL query AI finds any logs with that specific IP format. Let me try a different approach, as the IP might be stored in a different field or format:
```json
{
    "took": 9,
    "timed_out": False,
    "_shards": {
        "total": 1,
        "successful": 1,
        "skipped": 0,
        "failed": 0
    },
    "hits": {
        "total": {
            "value": 23,
            "relation": "eq"
        },
        "max_score": None,
        "hits": []
    }
}
```


#### Third Query
Let's see a sample of these logs to understand their structure:

```json
{
  "body": {
    "size": 0,
    "query": {
      "multi_match": {
        "type": "phrase",
        "query": "83.149.9.216",
        "fields": [
          "*"
        ]
      }
    }
  },
  "index": "idx_mondai_logs"
}
```
#### Third Intermediate Response

```json
{
    "took": 4,
    "timed_out": False,
    "_shards": {"total": 1, "successful": 1, "skipped": 0, "failed": 0},
    "hits": {
        "total": {"value": 23, "relation": "eq"},
        "max_score": 1.0,
        "hits": [
            {
                "_index": ".ds-idx_mondai_logs-2025.03.02-000001",
                "_id": "KsopV5UBCxHQM_fULRuM",
                "_score": 1.0,
                "_source": {
                    "@timestamp": "2025-03-02T14:01:08.809Z",
                    "input": {"type": "filestream"},
                    "fields": {"log_type": "mondai-logs"},
                    "agent": {
                        "version": "8.17.2",
                        "ephemeral_id": "7ff5e048-352d-4360-9fb1-a09da8cb6d8a",
                        "id": "1506f876-df4a-4d97-8032-68ef7ab7ce0d",
                        "name": "LAPTOP-FTPONOOH",
                        "type": "filebeat",
                    },
                    "ecs": {"version": "8.0.0"},
                    "host": {
                        "ip": [
                            "fe80::b0a6:dd21:d67f:6d7f",
                            "169.254.106.150",
                            "fe80::659f:a6f7:4f44:5e9d",
                            "169.254.20.165",
                            "fe80::becc:5e21:ca9:e225",
                            "169.254.97.75",
                            "fe80::302a:179a:4b7a:5271",
                            "169.254.145.189",
                            "2a02:842a:853b:9401:848c:4b52:e188:dcce",
                            "2a02:842a:853b:9401:702e:9878:3da1:2f61",
                            "fe80::1c56:ada8:e621:954e",
                            "192.168.1.43",
                            "fe80::4605:9710:601a:a5d7",
                            "169.254.85.196",
                        ],
                        "mac": [
                            "00-FF-C0-E1-92-72",
                            "E8-6F-38-7B-02-E5",
                            "E8-6F-38-7B-02-E6",
                            "E8-D8-D1-DB-B2-17",
                            "EA-6F-38-7B-02-E5",
                            "FA-6F-38-7B-02-E5",
                        ],
                        "hostname": "LAPTOP-FTPONOOH",
                        "architecture": "x86_64",
                        "os": {
                            "build": "26100.3194",
                            "type": "windows",
                            "platform": "windows",
                            "version": "10.0",
                            "family": "windows",
                            "name": "Windows 11 Home",
                            "kernel": "10.0.26100.3194 (WinBuild.160101.0800)",
                        },
                        "name": "laptop-ftponooh",
                        "id": "5e7a79c8-138b-4f24-95ce-64956a0ef013",
                    },
                    "log": {
                        "offset": 0,
                        "file": {
                            "path": "C:\\Program Files\\Filebeat\\app_logs\\apache_logs.log",
                            "idxhi": "3211264",
                            "idxlo": "26742",
                            "vol": "1479696651",
                        },
                    },
                    "message": "83.149.9.216 - - [17/May/2015:10:05:03 +0000] \"GET /presentations/logstash-monitorama-2013/images/kibana-search.png HTTP/1.1\" 200 203023 \"http://semicomplete.com/presentations/logstash-monitorama-2013/\" \"Mozilla/5.0 (Macintosh; Intel Mac OS X 10_9_1) AppleWebKit/537.36 (KHTML, like Gecko) Chrome/32.0.1700.77 Safari/537.36\"",
                },
            }
        ],
    },
}
```

### Results
![Response](response.png)


## Explanation
MCP achieves this by introducing clients and servers:

Clients are agents (for example, Claude Desktop) that interpret user intent and decide which tools to call.

Servers expose resources and tools on top of existing systems. They handle the heavy lifting—connecting to Elasticsearch, listing indices, retrieving mappings and executing search queries.

When connected to Elasticsearch, an MCP server allows an agent to explore, query and analyse indices in real time. Agents can orchestrate multiple tools (list indices, get mappings, run searches) and refine queries on the fly. They even remember previous interactions, so context persists across requests. Instead of retrieving a pre‑computed answer, the agent constructs and executes tasks dynamically[10]. This is not your typical retrieval‑augmented generation—it’s interactive search.

### Introducing the Elasticsearch MCP server

Elastic maintains an experimental MCP server that connects agents directly to your Elasticsearch data[11]. When you run this server, you unlock a set of tools that Claude or other MCP clients can call:

| Tool | Description |
| --- | --- |
| list_indices | List all available Elasticsearch indices. |
| get_mappings | Retrieve field mappings for a specific index. |
| search | Perform a search using Query DSL. |
| esql | Execute Elasticsearch SQL (ESQL) or SQL-like queries and return tabular results. |
| get_shards | Get shard and shard allocation information for indices. |
These tools are exposed over MCP’s supported transports (stdio, streamable‑HTTP and, optionally, SSE). The server is distributed as a Docker image (docker.elastic.co/mcp/elasticsearch), and you configure it via environment variables—ES_URL for your cluster URL, plus either ES_API_KEY or basic auth credentials. Running the container in stdio mode looks like this:

```sh
docker run -i --rm -e ES_URL -e ES_API_KEY \  docker.elastic.co/mcp/elasticsearch stdio
```

Alternatively, you can start an HTTP server that supports streaming responses:
```sh
docker run --rm -e ES_URL -e ES_API_KEY -p 8080:8080 \  docker.elastic.co/mcp/elasticsearch http
```

The repository README warns that this server is experimental, so expect rapid changes. Supported Elasticsearch versions are 8.x and 9.x.


### Plugging the server into Claude Desktop

Claude Desktop includes a built‑in MCP client. To connect it to your Elasticsearch server, go to Settings → Developer → MCP Servers and add a new entry. For stdio, your configuration might look like this:

``` json
{
    "mcpServers": {
        "elasticsearch-mcp-server": {
            "command": "docker",
            "args": [
                "run",
                "-i",
                "--rm",
                "-e",
                "ES_URL",
                "-e",
                "ES_API_KEY",
                "docker.elastic.co/mcp/elasticsearch",
                "stdio"
            ],
            "env": {
                "ES_URL": "https://your-cluster:9200",
                "ES_API_KEY": "your-api-key"
            }
        }
    }
}
```

When you start a conversation in Claude, the agent automatically connects to this server. The first time you ask a question about your data (e.g. “Find orders over €500 from last month”), the agent might call list_indices to discover the index name, get_mappings to understand field types, and then search with a properly constructed DSL query. From your perspective, you’re simply chatting. The agent orchestrates these steps and returns results with highlighted text.

### A code‑centric example

If you prefer the command line over GUIs, you can interact with an MCP server programmatically. The following Python snippet uses the mcp‑client library (a work‑in‑progress example) to run the list_indices and search tools directly. This code assumes the server is reachable via the streamable‑HTTP endpoint at http://localhost:8080/mcp

``` python
import asynciofrom mcp_client import MCPClient  # hypothetical client libraryasync
# Define MCPClient before
async def main():
    # connect to MCP server
    client = MCPClient(
        url="http://localhost:8080/mcp", auth=("Authorization", "ApiKey YOUR_API_KEY")
    )
    # list indices
    indices = await client.call_tool("list_indices", {})
    print("Available indices:")
    for idx in indices["indices"]:
        print(f"  - {idx['index']} ({idx['docs_count']} docs)")
        # search orders over 500 euros in last month (DSL built automatically)
        query = {
            "query": {
                "bool": {
                    "filter": [
                        {"range": {"order_date": {"gte": "now-1M/M", "lte": "now/M"}}},
                        {"range": {"total": {"gte": 500}}},
                    ]
                }
            }
        }
        response = await client.call_tool("search", {"index": "orders", "body": query})
        for hit in response["hits"]:
            order = hit["_source"]
        print(f"Order {order['id']} total={order['total']} date={order['order_date']}")


asyncio.run(main())
```

In a production agent, the model would generate the JSON DSL query on your behalf. Here we build it manually to demonstrate how MCP passes arguments through. You can also experiment with the esql tool if you prefer Elastic’s new SQL‑like language.

## Conclusion

For developers who dread writing verbose Query DSL, MCP + Elasticsearch is a game changer. It lets you chat with your indices through a standardised interface, while still giving you the full power of the underlying API. MCP is open, extensible and language‑agnostic; the reference servers show how to hook up everything from file systems to Git repositories. The experimental Elasticsearch server exposes useful tools like list_indices, get_mappings and search, making it trivial to explore data in real time.

The technology is still young—Elastic’s server is marked as experimental —but the direction is clear. By treating AI models as first‑class clients of our systems, we can build workflows that blend search, analytics and execution without friction. If you’re tired of crafting DSL queries by hand, give MCP a try. Plug your model into your data and start asking questions the way humans do.

## References

[Link for Claude Conversation](https://claude.ai/share/317ed0b0-6682-40dc-8a6b-3a5e53430342)