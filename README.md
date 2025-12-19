# Dremio vs ClickHouse: Apache Iceberg Lakehouse Comparison

A hands-on performance comparison of Dremio and ClickHouse as query engines for Apache Iceberg data lakes on AWS.

## Overview

This project compares two approaches to querying Iceberg tables:
- **Dremio**: Lakehouse-native engine that queries Iceberg directly from S3
- **ClickHouse**: High-performance OLAP database with Parquet ingestion from S3

## Architecture

```
┌────────────────────────────────────────┐
│     AWS EKS Cluster (1-2 nodes)        │
│                                        │
│  ┌──────────┐      ┌───────────┐     │
│  │  Dremio  │      │ ClickHouse│     │
│  │ (single) │      │  (single) │     │
│  │  4GB RAM │      │   4GB RAM │     │
│  └────┬─────┘      └─────┬─────┘     │
└───────┼──────────────────┼────────────┘
        │                  │
        └────────┬─────────┘
                 ▼
        ┌────────────────┐
        │   Amazon S3    │
        │ Iceberg Tables │
        │  (10GB data)   │
        └────────┬───────┘
                 ▼
        ┌────────────────┐
        │   AWS Glue     │
        │Iceberg Catalog │
        └────────────────┘
```

## Dataset

- **user_events**: 5M rows (~5GB) - clickstream data with partitioning
- **product_catalog**: 100K rows (~100MB) - product master data
- **sales_transactions**: 3M rows (~3GB) - transaction history with partitioning
- **Total**: 8.1M rows, ~8-10 GB

## Test Scenarios

### Scenario 1: Dashboard Queries (5 queries × 5 iterations)
- Daily active users
- Top products by revenue
- Hourly event counts
- Category performance
- User engagement metrics

### Scenario 2: Analytical Queries (5 queries × 1 iteration)
- Conversion funnel analysis
- Cohort analysis
- Full table scan aggregations
- Complex multi-table joins
- Time series with window functions

## Quick Start

### Prerequisites
- AWS account with CLI configured
- kubectl, eksctl installed
- Python 3.9+ with pip

### Setup

1. **Follow the setup guide:**
   ```bash
   # See detailed commands in setup.md
   cat setup.md
   ```

2. **Create AWS infrastructure:**
   ```bash
   # Create EKS cluster
   eksctl create cluster --name iceberg-comparison --region us-east-1 ...

   # Create S3 bucket and Glue catalog
   # See setup.md for complete commands
   ```

3. **Deploy query engines:**
   ```bash
   # Deploy Dremio
   kubectl apply -f k8s/dremio.yaml

   # Deploy ClickHouse
   kubectl apply -f k8s/clickhouse.yaml
   ```

4. **Generate Iceberg data:**
   ```bash
   pip install "pyiceberg[s3fs,glue]" pandas numpy faker boto3
   export BUCKET_NAME="iceberg-comparison-<account-id>"
   python scripts/generate_data.py
   ```

5. **Run benchmarks:**
   ```bash
   pip install psycopg2-binary clickhouse-driver pandas matplotlib

   # Terminal 1: Port forward Dremio
   kubectl port-forward -n dremio svc/dremio 31010:31010

   # Terminal 2: Port forward ClickHouse
   kubectl port-forward -n clickhouse svc/clickhouse 9000:9000

   # Terminal 3: Run benchmarks
   python scripts/benchmark.py
   ```

6. **Analyze results:**
   ```bash
   python scripts/analyze.py
   ```

## Project Structure

```
.
├── README.md                    # This file
├── setup.md                     # Detailed setup commands
├── goals.md                     # Project goals and objectives
├── implementation-plan.md       # Detailed implementation guide
├── blog-content.md             # Blog post template
├── k8s/
│   ├── dremio.yaml             # Dremio Kubernetes manifest
│   └── clickhouse.yaml         # ClickHouse Kubernetes manifest
├── scripts/
│   ├── generate_data.py        # Iceberg data generation
│   ├── queries.py              # Query definitions
│   ├── benchmark.py            # Benchmark runner
│   └── analyze.py              # Results analysis
├── results_dremio.json         # Dremio benchmark results
├── results_clickhouse.json     # ClickHouse benchmark results
├── comparison.csv              # Comparison table
└── comparison.png              # Performance chart
```

## Results

After running the benchmarks, you'll get:
- **JSON files**: Detailed timing data for each query
- **CSV file**: Comparison table with all results
- **PNG chart**: Visual comparison of query performance
- **Console output**: Summary statistics and winner analysis

## Cleanup

```bash
# Delete all AWS resources
eksctl delete cluster --name iceberg-comparison --wait
aws s3 rm s3://${BUCKET_NAME} --recursive
aws s3 rb s3://${BUCKET_NAME}
aws glue delete-database --name iceberg_db
aws iam delete-policy --policy-arn arn:aws:iam::${ACCOUNT_ID}:policy/IcebergComparisonPolicy
```

## Key Learnings

_To be filled after completing the benchmarks..._

### Dremio Strengths
- Zero data duplication (queries S3 directly)
- Seamless Iceberg integration
- Reflections for query acceleration

### ClickHouse Strengths
- Extremely fast query execution
- Predictable performance
- Mature OLAP features

### Trade-offs
- **Dremio**: Lower operational cost, lakehouse-native
- **ClickHouse**: Higher performance, requires data ingestion

## Documentation

- **[setup.md](setup.md)**: Complete step-by-step commands
- **[goals.md](goals.md)**: Project objectives and evaluation criteria
- **[implementation-plan.md](implementation-plan.md)**: Detailed implementation phases
- **[blog-content.md](blog-content.md)**: Blog post template for sharing results

## Contributing

This is a personal learning project. Feel free to fork and adapt for your own comparisons.

## License

MIT

## Author

_Add your information here_

---

**Note**: This project is designed for learning and evaluation. For production deployments, consider high-availability configurations, proper monitoring, and security hardening.
