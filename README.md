# Graph Analytics on NYC Taxi Data

Course project for CSE 511: Data Processing at Scale (Arizona State University).

## Summary

In this project I loaded NYC yellow taxi trips into a Neo4j graph database and ran graph algorithms on them. Each taxi zone is a node and each trip is a relationship from the pickup zone to the dropoff zone. The whole environment is built inside a Docker image, so the database, the plugin, and the data are all ready as soon as the container starts. From my laptop, a Python script connects to the container and runs PageRank and Breadth-First Search.

## Architecture

```mermaid
flowchart LR
    subgraph IMG["Docker image: Ubuntu 22.04 + Java 21 + Neo4j + GDS"]
        direction LR
        P["Yellow taxi parquet file<br/>(March 2022)"] --> F["pandas filter<br/>(Bronx trips only)"]
        F --> C["CSV file"]
        C --> L["Cypher LOAD CSV"]
        L --> N[("Neo4j graph<br/>42 Location nodes<br/>1,530 TRIP relationships")]
    end
    H["Python client on the host<br/>(PageRank / BFS)"] -->|"Bolt, port 7687"| N
```

The data loading happens while the image is being built. The Python client runs on the host and talks to Neo4j over the Bolt port.

## Tech stack

- Docker (base image: Ubuntu 22.04)
- Neo4j 2025.08.0
- Neo4j Graph Data Science (GDS) plugin 2.21.0
- OpenJDK 21
- Python with the `neo4j` driver, `pandas`, and `pyarrow`
- Cypher (`LOAD CSV`)
- Data: NYC TLC yellow taxi trip records, March 2022 (parquet)

## What I built

**1. A Dockerized Neo4j environment, fully automated at build time**

Starting from a plain Ubuntu 22.04 image, the build:

- installs OpenJDK 21 and sets `JAVA_HOME` so it works on both amd64 and arm64
- installs the Python packages (`neo4j`, `pandas`, `pyarrow`)
- installs Neo4j 2025.08.0 and the GDS 2.21.0 plugin
- downloads the March 2022 NYC TLC yellow taxi parquet file
- configures `neo4j.conf` (listen on `0.0.0.0`, HTTP on 7474, Bolt on 7687, allow `gds.*` and `apoc.*` procedures)
- sets the database password before the first start

**2. A data loader**

The loader filters the trips, converts them to CSV, and loads them into Neo4j as a graph.

**3. Graph algorithms in Python**

Two functions that run from the host against the container using the Neo4j driver:

- **PageRank** with a damping factor of 0.85, a configurable maximum number of iterations, and weights based on either trip distance or fare. It returns the highest-scoring and lowest-scoring locations.
- **Breadth-First Search** from a start location to a target location (by location ID). It returns the traversal path.

## How it works, step by step

1. The March 2022 file has about 3.6 million trips. The loader reads it with pandas.
2. It keeps only trips where both the pickup and the dropoff are in the Bronx, the distance is greater than 0.1, and the fare is greater than 2.5.
3. The filtered trips are written to a CSV file.
4. Cypher `LOAD CSV` reads the CSV:
   - `MERGE` makes one `Location` node per location ID. The `name` property holds the integer ID.
   - `CREATE` makes one directed `TRIP` relationship per trip, from pickup to dropoff, with `distance`, `fare`, `pickup_dt`, and `dropoff_dt`.
5. When a container starts from the image, Neo4j is already loaded with the graph.
6. The Python client connects over Bolt on port 7687.
7. For each algorithm call, it creates a GDS in-memory graph projection (keeping the natural pickup -> dropoff direction), runs the algorithm, and returns the result.

## Results

- 42 `Location` nodes
- 1,530 `TRIP` relationships
- The image was verified with a clean rebuild using no cache.
- Passed all the provided tests.

PageRank results:

> _TODO: add the highest-scoring and lowest-scoring locations here._

## Challenges I worked through

- **Timestamps.** Neo4j's `datetime()` needs a `T` between the date and the time. The CSV timestamps look like `2022-03-01 02:07:04`, so the space had to be replaced with a `T` during loading.
- **Keeping every trip.** Many trips go between the same two locations, and each one has to stay as its own relationship. The fix was to use `MERGE` for locations (so there is only one node per ID) and `CREATE` for trips (so no trips get combined).
- **Restarting a stopped container.** Restarting a stopped container failed with "Neo4j is already running" because Neo4j had left a stale PID file behind. Starting a fresh container from the image fixed it, and nothing was lost because the loaded data lives in the image.
- **GDS projection names.** GDS projections are in-memory and have names, so calling a function twice caused a name clash. Each call now drops the projection and creates it again.

## What I learned

- How to automate a full database environment in a Dockerfile so it builds with no manual steps.
- How to model trip data as a graph (nodes and relationships), and when a graph database fits better than tables.
- How PageRank and BFS work, and how to run them with Neo4j GDS projections.

## Screenshots

![Docker image build finishing](screenshots/01-docker-build.png)

![Node and relationship counts in Neo4j](screenshots/02-graph-counts.png)

![Graph view in Neo4j Browser](screenshots/03-graph-view.png)

![PageRank output](screenshots/04-pagerank-output.png)

![BFS output](screenshots/05-bfs-output.png)

---

Code is not included because this was a graded course assignment.
