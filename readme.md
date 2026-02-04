# Lord of the Rings Wars Analysis - Hadoop & Spark

Distributed big data analysis of Lord of the Rings universe wars using Apache Hadoop and Apache Spark on Docker containers.

---

## Overview

Large-scale data processing project analyzing wars in the Lord of the Rings universe. Implements distributed computing using Hadoop HDFS for storage and Apache Spark for analysis. Features multi-node cluster setup with JupyterLab for interactive analysis.

---

## Architecture

**Distributed Storage:** Hadoop HDFS (NameNode + 2 DataNodes)  
**Distributed Processing:** Apache Spark (Master + 2 Workers)  
**Interactive Analysis:** JupyterLab with PySpark integration  
**Containerization:** Docker Compose for cluster orchestration  
**Networking:** Custom Docker bridge network with fixed IPs  

---

## Project Structure

```
├── docker-compose.yml          # Multi-container orchestration
├── hadoop.env                  # Hadoop configuration
├── Hadoop-Spark-assignment.ipynb # Analysis notebook
├── datasets.zip                # Compressed datasets
│   ├── War.json               # Wars dataset
│   └── Weapon.json            # Weapons dataset
└── README.md
```

---

## Cluster Components

**Hadoop Ecosystem:**
- **NameNode** (10.20.30.11:9870) - HDFS metadata management
- **DataNode 1** (10.20.30.21) - Data block storage
- **DataNode 2** (10.20.30.22) - Data replication

**Spark Cluster:**
- **Spark Master** (10.20.30.31:8080) - Job coordination
- **Spark Worker 1** (10.20.30.32) - 5 cores, 4GB memory
- **Spark Worker 2** (10.20.30.33) - 2 cores, 2GB memory

**Analysis Platform:**
- **JupyterLab** (localhost:8888) - Interactive notebook environment
- Spark UI (localhost:4040) - Job monitoring

---

## Key Features

✓ **Distributed HDFS Storage:** Data replication across 2 datanodes  
✓ **Spark Processing:** Map/reduce and distributed SQL analysis  
✓ **Interactive Analysis:** JupyterLab with PySpark kernel  
✓ **Container Orchestration:** Docker Compose for easy deployment  
✓ **Data Sharing:** Shared volume across all containers  
✓ **Web Interfaces:** HDFS explorer, Spark dashboard, JupyterLab UI  

---

## Technologies

**Big Data Frameworks:** Apache Hadoop 3.2.1, Apache Spark 3.0.0  
**Distributed Computing:** HDFS, MapReduce, RDD/DataFrame transformations  
**Containerization:** Docker, Docker Compose  
**Data Processing:** PySpark (Python Spark API)  
**Interactive Computing:** JupyterLab notebook

---

## Getting Started

**Prerequisites:**
- Docker & Docker Compose installed
- Extract datasets.zip to shared_dir/

**Setup:**
```bash
# 1. Extract datasets
unzip datasets.zip -d shared_dir/

# 2. Launch cluster
docker-compose up -d
```

**Access Services:**
- JupyterLab: http://localhost:8888
- HDFS Explorer: http://localhost:9870/explorer.html
- Spark Dashboard: http://localhost:8080

**Upload Data to HDFS:**
```bash
# Enter namenode container
docker exec -it namenode bash

# Create directory and upload files
hdfs dfs -mkdir /homework3/dataset
hdfs dfs -put /shared_dir/War.json /homework3/dataset
hdfs dfs -put /shared_dir/Weapon.json /homework3/dataset
```

---

## Analysis Tasks

**Part 1: Hadoop Fundamentals**
- HDFS replication concepts
- Data block management and optimization
- File system operations via web UI

**Part 2: Spark Processing**
- RDD transformations vs actions
- DataFrame SQL queries on war data
- Distributed aggregations and joins
- War statistics and weapon analysis

---

## Dataset

**War.json:** Lord of the Rings universe wars
- War ID, name, participants, duration, outcomes

**Weapon.json:** Weapons used in wars
- Weapon specifications, damage metrics, usage stats

---

## Author

**Aroutin Nazarian**