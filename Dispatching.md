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
                cloud_client["Cloud DispatchAPIClient (producer)"]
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
            dispatch_actor["DispatchForwardingActor"]
            subgraph sdk_edge["SDK (Edge)"]
                edge_client["Edge DispatchAPIClient (consumer)"]
            end

            edge_client -->|"(4)"| dispatch_actor
            dispatch_actor -->|"Forwards Dispatch (5a)"| edge_actor1
            dispatch_actor -->|"Forwards Dispatch (5b)"| edge_actor2
        end
    end
```