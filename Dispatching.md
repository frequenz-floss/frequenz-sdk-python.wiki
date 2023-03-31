Briefly put, **dispatching** is making an energy source available for executing a given set of instructions at a given time.

Following is a rough diagram of the dispatch architecture.

```mermaid
flowchart TB
    subgraph cloud["Cloud"]
        api["DispatchService (daemon)\nExposes gRPC API"]

        subgraph ui["UI"]
            user["UI User"]
        end

        subgraph cloud_app["Cloud App"]
            cloud_actor["App Actor\n(ex: TradingActor)"]
            subgraph sdk_cloud["SDK (Cloud)"]
                cloud_client["DispatchAPIClient (producer)"]
            end

            cloud_actor -->|"Creates Dispatch (1a)"| cloud_client
        end
    end

    user -->|"Creates Dispatch (1b)"| api
    cloud_client -->|"(2)"| api
    api -->|"(3)"| edge_client

    subgraph edge["Edge"]
        subgraph edge_app["Edge App"]
            edge_actor1["Use Case Actor 1"]
            edge_actor2["Use Case Actor 2"]
            subgraph sdk_edge["SDK (Edge)"]
                edge_client["DispatchAPIClient (consumer)"]
                edge_dispatch_actor["DispatchBroadcastingActor"]
            end

            edge_client -->|"(4)"| edge_dispatch_actor
            edge_dispatch_actor -->|"Broadcasts Dispatch (5a)"| edge_actor1
            edge_dispatch_actor -->|"Broadcasts Dispatch (5b)"| edge_actor2
        end
    end
```