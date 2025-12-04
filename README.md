# golang-kafka-lag-exporter
A fast, lightweight Kafka lag exporter written in Go. Provides accurate consumer-group lag using real Kafka timestamps, not interpolation. Exposes Prometheus metrics for offset lag and time lag, works with any Kafka cluster, requires minimal permissions, and runs easily in Docker or Kubernetes.
