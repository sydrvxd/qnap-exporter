# QNAP SNMP Exporter
Parses QNAP SNMP string values into Prometheus metrics.

## Usage
```bash
docker build -t qnap-exporter .
docker run -d -p 9117:9117 qnap-exporter
```
