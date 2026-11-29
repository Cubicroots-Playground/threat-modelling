```mermaid
flowchart LR
    subgraph Internet
        %% External Entities
        Client[Web Browser / Client]
        iCalServer[iCal Server]
        MatrixServer[Matrix Server]
        MatrixUser[Matrix User]

        %% Trust Boundary: Intranet
        subgraph Intranet
            %% Trust Boundary: Docker Network
            subgraph Docker [Trust Boundary: Docker Network]
                subgraph DockerNE [Trust Boundary: Exposed]
                    APIs((Webserver \nwith APIs))
                    Metrics((Metrics Server))
                end

                Database[(MySQL \nDatabase)]

                Daemon((Daemon))
            end

            %% Trust Boundary: Tooling
            subgraph Tooling [Trust Boundary: Tooling]
                PMA((PHP My Admin))

                Gateway((Gateway))
                Prometheus((Prometheus))
            end

            %% Trust Boundary: External Authentication
            subgraph Auth [Trust Boundary: External Authentication]
                SSO((SSO))
            end
        end
    end

    %% Data Flow 1: user requests
    Client -->|1.1 Request \nHTTPS + Bearer Auth| Gateway
    Gateway -->|1.2 Forward Request \nHTTP + Bearer Auth| APIs
    APIs -->|1.3 read/write| Database

    %% Data Flow 2: PMA debug access
    Client -->|2.1 HTTPS + SSO| Gateway
    Gateway -->|2.2 Authenticate \nHTTP| SSO
    Gateway -->|2.3 Request \nHTTP| PMA
    PMA -->|2.4 read/write| Database

    %% Data Flow 3: Prometheus scraping
    Prometheus -->|3.1 Scrape \nHTTP| Metrics
    Metrics -->|3.2 read| Database

    %% Data Flow 4: Matrix interaction
    Daemon <-->|4.1 Stream or push data \nHTTPS + Auth| MatrixServer
    Daemon -->|4.2 read/write| Database
    MatrixUser <-->|4.x Get or push data| MatrixServer

    %% Data Flow 5: iCal interaction
    Daemon -->|5.1 Get data \nHTTPS| iCalServer
    Daemon -->|5.2 read/write| Database

```