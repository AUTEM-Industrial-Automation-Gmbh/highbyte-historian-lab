# HighByte Intelligence Hub & TimescaleDB — Quick Start Guide

A step-by-step tutorial for connecting an OPC-UA simulator to TimescaleDB using HighByte Intelligence Hub, all running in Docker containers.

---

## Prerequisites

- Docker and Docker Compose installed
- HighByte Intelligence Hub Docker image downloaded from [HighByte Downloads](https://www.highbyte.com/download-software)

Load the HighByte image into your local Docker environment:

```bash
sudo docker load -i HighByte-Intelligence-Hub-4.X.X_Docker_Build_xxx.tar
```

> [!IMPORTANT]
> Make sure to update the `docker-compose.yaml` file with the correct HighByte image name and version tag matching the image you loaded.

---

## Architecture Overview

```mermaid
graph LR
    subgraph Docker Network: industrial-lab
        OPC["🏭 OPC-UA Simulator\n:50000"]
        HB["⚙️ HighByte Intelligence Hub\nModel / Instance / Pipeline\n:45245"]
        TS["🗄️ TimescaleDB\nHypertable\n:5432"]
    end

    OPC -- "OPC-UA Read" --> HB
    HB -- "SQL Insert" --> TS
```

---

## Docker Compose — Services & Ports

### HighByte Intelligence Hub

| Port      | Description          |
|-----------|----------------------|
| **45245** | Web UI & REST API    |
| **1885**  | Internal MQTT Broker |
| **8885**  | REST Data Server     |
| **45345** | MCP Server           |

🔗 Web UI: [http://localhost:45245](http://localhost:45245)

---

### TimescaleDB (PostgreSQL)

| Port     | Description         |
|----------|---------------------|
| **5432** | PostgreSQL Database |

🔗 Connection string: `postgresql://admin:password@localhost:5432/postgres`

---

### OPC-UA Simulator

| Port      | Description   |
|-----------|---------------|
| **50000** | OPC-UA Server |

🔗 Endpoint: `opc.tcp://opcua-simulator:50000`

---

### Inter-Container Communication

```mermaid
graph LR
    HB["HighByte"]
    TS["timescaledb:5432"]
    OPC["opcua-simulator:50000"]

    HB -- "Database Writes" --> TS
    HB -- "OPC-UA Reads" --> OPC
```

> [!NOTE]
> When configuring connections inside HighByte, always use the **container hostname** (e.g., `timescaledb`), not `localhost`.

---

## Step-by-Step Configuration

```mermaid
graph TD
    A["1️⃣ Create Connections\nOPC-UA & TimescaleDB"] --> B["2️⃣ Create a Data Model\nDefine attributes"]
    B --> C["3️⃣ Create a Model Instance\nMap OPC-UA tags to model"]
    C --> D["4️⃣ Create a Pipeline\nSource → Destination"]
    D --> E["✅ Verify Data\nin TimescaleDB"]
```

---

### 1. Create Connections

#### OPC-UA Connection

Navigate to **Configure → Connections → New Connection** and create an OPC-UA connection:

![OPC-UA Connection Setup](./assets/image.png)

Then go to the **Inputs** tab and browse for available data points to verify the connection:

![OPC-UA Inputs Browse](./assets/image-1.png)

> [!NOTE]
> The **Inputs** tab acts as a catalog of available tags on this connection. Tags must be registered here before they can be mapped in model instances.

---

#### TimescaleDB Connection

Navigate to **Configure → Connections → New Connection** and create a TimescaleDB connection:

![TimescaleDB Connection Setup](./assets/image-2.png)

Then go to the **Outputs** tab and add a table definition for data storage:

![TimescaleDB Output Table](./assets/image-3.png)

---

### 2. Create a Data Model

Navigate to **Configure → Models → New Model** and define your data model:

![Data Model Creation](./assets/image-4.png)

---

### 3. Create a Model Instance

Navigate to **Configure → Instances → New Instance** and create an instance of your model:

![Instance Creation](./assets/image-5.png)

> [!NOTE]
> Select the OPC-UA connection and browse for the data points you want to read. Once selected, **drag and drop** the data points onto the corresponding model attributes.
>
> ![Drag and Drop Mapping](./assets/image-6.png)

---

### 4. Create a Pipeline

Navigate to **Configure → Pipelines → New Pipeline** to set up the data flow from OPC-UA to TimescaleDB:

![Pipeline Creation](./assets/image-7.png)

> [!WARNING]
> Make sure to select **Build Flow**, not **Empty Pipeline**.

Configure the source (OPC-UA) and destination (TimescaleDB):

![Pipeline Source & Destination](./assets/image-8.png)

Add TimescaleDB as the output target:

![TimescaleDB Target](./assets/image-9.png)

Configure the trigger (default timer settings work fine for testing):

![Pipeline Trigger](./assets/image-10.png)

Finally, **Save** and **Enable** the flow:

![Enable Flow](./assets/image-11.png)

---

## Verify Data in TimescaleDB

Connect to the database:

```bash
docker exec -it timescaledb psql -U admin -d postgres
```

Run some queries to verify data is flowing:

```sql
-- View the latest records
SELECT * FROM simulator_data ORDER BY _timestamp DESC LIMIT 10;

-- Check total record count (should be increasing)
SELECT COUNT(*) FROM simulator_data;
```

If you see rows appearing and the count increasing, congratulations — your data pipeline is up and running! 🎉

---

## Troubleshooting

| Issue                                                                       | Solution                                                                                      |
|-----------------------------------------------------------------------------|-----------------------------------------------------------------------------------------------|
| HighByte fails to start (`Failed to initialize application data directory`) | Run `mkdir -p ./highbyte/data && chmod -R 777 ./highbyte/data`                                |
| TimescaleDB connection shows "Not Connected"                                | Verify the host is set to `timescaledb` (not `localhost`)                                     |
| OPC-UA connection fails                                                     | Check that the endpoint URL is `opc.tcp://opcua-simulator:50000`                              |
| No data in TimescaleDB                                                      | Ensure the pipeline is **Enabled** and **Started**                                            |
| `undefined volume` error in Docker Compose                                  | Make sure the volume name in the `volumes:` section matches the one referenced in the service |
