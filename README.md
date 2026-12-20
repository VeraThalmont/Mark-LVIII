

## Benchmarks

We track performance across releases. Latest results (v1.2.0, macOS M2 Pro, 32GB RAM):

| Operation | p50 | p95 | p99 | Notes |
|-----------|-----|-----|-----|-------|
| GET /api/items | 3ms | 12ms | 28ms | N=1000 items |
| POST /api/items | 5ms | 15ms | 34ms | Including validation |
| Bulk insert (100) | 42ms | 98ms | 165ms | Single transaction |

Benchmark source: `benchmarks/` directory. Run with `./gradlew jmh`.
