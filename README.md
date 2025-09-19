# Data Lakehouse Retail - Modular Implementation

Based on the research "Data Lakehouse Implementation Strategies for the Retail Sector"

## 🏗️ Architecture
- Multi-hop Medallion Architecture (Bronze-Silver-Gold)
- Support for Structured, Semi-structured, and Unstructured data
- Real-time streaming capabilities

## 📊 Data Types Supported
- Structured: CSV, Parquet, JDBC
- Semi-structured: JSON, XML, Avro
- Unstructured: Images, Text, Binary files
- Streaming: Kafka, EventHub

## 🚀 Quick Start
```bash
pip install -r requirements.txt
python main.py --config config/dev_config.json
