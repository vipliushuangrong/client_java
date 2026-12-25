# Prometheus Java Client Benchmarks

## Run Information

- **Date:** 2026-12-25T10:16:06Z
- **Commit:** [`2e480b5`](https://github.com/vipliushuangrong/client_java/commit/2e480b51e6a13f543e858a10d84d89578782583e)
- **JDK:** 25.0.5 (OpenJDK 64-Bit Server VM)
- **Benchmark config:** 3 fork(s), 3 warmup, 5 measurement, 1/4 threads
- **Hardware:** AMD EPYC 7763 64-Core Processor, 4 cores, 16 GB RAM
- **OS:** Linux 7.0.0-1024-azure

## Results for PR head

### CounterBenchmark

| Benchmark | Score | Error | Units |
|:----------|------:|------:|:------|
| prometheusCachedLabelValuesInc | 554.95M | ± 11808.04K | ops/s |
| prometheusCachedLabelValuesIncSingleThread | 334.46M | ± 636.30K | ops/s |
| prometheusLabelValuesInc | 115.30M | ± 2903.10K | ops/s |
| prometheusLabelValuesIncSingleThread | 58.32M | ± 725.99K | ops/s |
| prometheusInc | 63.35K | ± 1.20K | ops/s |
| prometheusNoLabelsInc | 56.19K | ± 1.19K | ops/s |
| prometheusAdd | 50.40K | ± 937.97 | ops/s |
| codahaleIncNoLabels | 47.60K | ± 1.09K | ops/s |
| openTelemetryBoundInc | 37.76K | ± 727.37 | ops/s |
| openTelemetryBoundAdd | 31.66K | ± 520.44 | ops/s |
| openTelemetryInc | 22.56K | ± 364.69 | ops/s |
| openTelemetryIncNoLabels | 21.67K | ± 359.50 | ops/s |
| openTelemetryAdd | 18.55K | ± 406.04 | ops/s |
| simpleclientInc | 6.57K | ± 135.96 | ops/s |
| simpleclientNoLabelsInc | 6.29K | ± 151.48 | ops/s |
| simpleclientAdd | 6.08K | ± 356.98 | ops/s |

### HistogramBenchmark

| Benchmark | Score | Error | Units |
|:----------|------:|------:|:------|
| prometheusClassicPerThread | 11.98K | ± 188.09 | ops/s |
| prometheusClassic | 7.08K | ± 1.00K | ops/s |
| openTelemetryClassic | 4.85K | ± 676.26 | ops/s |
| prometheusClassicSingleThread | 4.53K | ± 14.14 | ops/s |
| simpleclient | 4.41K | ± 73.10 | ops/s |
| openTelemetryBoundClassic | 4.05K | ± 1.87K | ops/s |
| prometheusNative | 2.42K | ± 287.97 | ops/s |
| openTelemetryBoundExponential | 1.01K | ± 101.61 | ops/s |
| openTelemetryExponential | 953.66 | ± 92.73 | ops/s |

### HistogramTextFormatBenchmark

| Benchmark | Score | Error | Units |
|:----------|------:|------:|:------|
| openMetricsWriteToNull | 30.96K | ± 198.58 | ops/s |
| prometheusWriteToNull | 30.03K | ± 692.56 | ops/s |

### TextFormatUtilBenchmark

| Benchmark | Score | Error | Units |
|:----------|------:|------:|:------|
| prometheusWriteToNull | 518.37K | ± 4.48K | ops/s |
| prometheusWriteToByteArray | 508.90K | ± 3.13K | ops/s |
| openMetricsWriteToNull | 506.32K | ± 3.24K | ops/s |
| openMetricsWriteToByteArray | 504.78K | ± 4.72K | ops/s |

## Allocation per operation

JMH GC profiler `gc.alloc.rate.norm`, in bytes per benchmark operation (lower is better).
Delta is PR minus base, shown only for matching benchmark configurations. Values are descriptive, not statistical regression verdicts; — means unavailable or not comparable. Each benchmark defines its own operation.

| Benchmark | PR B/op | Base B/op | Delta B/op |
|:----------|--------:|----------:|-----------:|
| CounterBenchmark.codahaleIncNoLabels | 0.020 | — | — |
| CounterBenchmark.openTelemetryAdd | 0.050 | — | — |
| CounterBenchmark.openTelemetryBoundAdd | 0.030 | — | — |
| CounterBenchmark.openTelemetryBoundInc | 0.025 | — | — |
| CounterBenchmark.openTelemetryInc | 0.041 | — | — |
| CounterBenchmark.openTelemetryIncNoLabels | 0.043 | — | — |
| CounterBenchmark.prometheusAdd | 0.073 | — | — |
| CounterBenchmark.prometheusCachedLabelValuesInc | 0.000 | — | — |
| CounterBenchmark.prometheusCachedLabelValuesIncSingleThread | 0.000 | — | — |
| CounterBenchmark.prometheusInc | 0.058 | — | — |
| CounterBenchmark.prometheusLabelValuesInc | 48.000 | — | — |
| CounterBenchmark.prometheusLabelValuesIncSingleThread | 48.000 | — | — |
| CounterBenchmark.prometheusNoLabelsInc | 0.065 | — | — |
| CounterBenchmark.simpleclientAdd | 0.154 | — | — |
| CounterBenchmark.simpleclientInc | 0.142 | — | — |
| CounterBenchmark.simpleclientNoLabelsInc | 0.149 | — | — |
| HistogramBenchmark.openTelemetryBoundClassic | 0.262 | — | — |
| HistogramBenchmark.openTelemetryBoundExponential | 0.935 | — | — |
| HistogramBenchmark.openTelemetryClassic | 0.197 | — | — |
| HistogramBenchmark.openTelemetryExponential | 0.995 | — | — |
| HistogramBenchmark.prometheusClassic | 0.527 | — | — |
| HistogramBenchmark.prometheusClassicPerThread | 0.664 | — | — |
| HistogramBenchmark.prometheusClassicSingleThread | 0.644 | — | — |
| HistogramBenchmark.prometheusNative | 417713.557 | — | — |
| HistogramBenchmark.simpleclient | 0.213 | — | — |
| HistogramTextFormatBenchmark.openMetricsWriteToNull | 43648.114 | — | — |
| HistogramTextFormatBenchmark.prometheusWriteToNull | 43648.117 | — | — |
| TextFormatUtilBenchmark.openMetricsWriteToByteArray | 18424.001 | — | — |
| TextFormatUtilBenchmark.openMetricsWriteToNull | 18424.001 | — | — |
| TextFormatUtilBenchmark.prometheusWriteToByteArray | 18477.335 | — | — |
| TextFormatUtilBenchmark.prometheusWriteToNull | 18496.001 | — | — |

### Raw Results

```text
Benchmark                                            Mode  Cnt          Score        Error  Units
CounterBenchmark.codahaleIncNoLabels                thrpt   15      47604.161   ± 1088.545  ops/s
CounterBenchmark.openTelemetryAdd                   thrpt   15      18552.291    ± 406.042  ops/s
CounterBenchmark.openTelemetryBoundAdd              thrpt   15      31658.837    ± 520.441  ops/s
CounterBenchmark.openTelemetryBoundInc              thrpt   15      37756.288    ± 727.365  ops/s
CounterBenchmark.openTelemetryInc                   thrpt   15      22555.654    ± 364.686  ops/s
CounterBenchmark.openTelemetryIncNoLabels           thrpt   15      21665.516    ± 359.502  ops/s
CounterBenchmark.prometheusAdd                      thrpt   15      50403.649    ± 937.969  ops/s
CounterBenchmark.prometheusCachedLabelValuesInc     thrpt   15  554950385.663 ± 11808041.857  ops/s
CounterBenchmark.prometheusCachedLabelValuesIncSingleThread  thrpt   15  334459544.402 ± 636302.641  ops/s
CounterBenchmark.prometheusInc                      thrpt   15      63354.856   ± 1198.938  ops/s
CounterBenchmark.prometheusLabelValuesInc           thrpt   15  115301153.834 ± 2903103.588  ops/s
CounterBenchmark.prometheusLabelValuesIncSingleThread  thrpt   15   58322026.615 ± 725990.152  ops/s
CounterBenchmark.prometheusNoLabelsInc              thrpt   15      56187.387   ± 1185.510  ops/s
CounterBenchmark.simpleclientAdd                    thrpt   15       6083.302    ± 356.979  ops/s
CounterBenchmark.simpleclientInc                    thrpt   15       6566.894    ± 135.958  ops/s
CounterBenchmark.simpleclientNoLabelsInc            thrpt   15       6292.439    ± 151.484  ops/s
HistogramBenchmark.openTelemetryBoundClassic        thrpt   15       4052.933   ± 1866.401  ops/s
HistogramBenchmark.openTelemetryBoundExponential    thrpt   15       1011.658    ± 101.611  ops/s
HistogramBenchmark.openTelemetryClassic             thrpt   15       4851.314    ± 676.259  ops/s
HistogramBenchmark.openTelemetryExponential         thrpt   15        953.655     ± 92.731  ops/s
HistogramBenchmark.prometheusClassic                thrpt   15       7080.415   ± 1001.056  ops/s
HistogramBenchmark.prometheusClassicPerThread       thrpt   15      11976.350    ± 188.090  ops/s
HistogramBenchmark.prometheusClassicSingleThread    thrpt   15       4528.333     ± 14.140  ops/s
HistogramBenchmark.prometheusNative                 thrpt   15       2416.142    ± 287.974  ops/s
HistogramBenchmark.simpleclient                     thrpt   15       4413.302     ± 73.098  ops/s
HistogramTextFormatBenchmark.openMetricsWriteToNull  thrpt   15      30960.871    ± 198.579  ops/s
HistogramTextFormatBenchmark.prometheusWriteToNull  thrpt   15      30026.387    ± 692.559  ops/s
TextFormatUtilBenchmark.openMetricsWriteToByteArray  thrpt   15     504776.668   ± 4724.582  ops/s
TextFormatUtilBenchmark.openMetricsWriteToNull      thrpt   15     506316.005   ± 3241.460  ops/s
TextFormatUtilBenchmark.prometheusWriteToByteArray  thrpt   15     508901.780   ± 3127.962  ops/s
TextFormatUtilBenchmark.prometheusWriteToNull       thrpt   15     518369.627   ± 4480.315  ops/s
```

## Notes

- **Score** = the JMH primary metric; throughput is higher-is-better and latency is lower-is-better.
- **Error** = 99.9% confidence interval
- Scores for different benchmark methods are not ranked against one another; they may measure different workloads.

## Benchmark Descriptions

| Benchmark | Description |
|:----------|:------------|
| **CounterBenchmark** | Counter updates and label-value lookup (selected methods only) |
| **HistogramBenchmark** | Histogram observation performance (classic vs native/exponential) |
| **TextFormatUtilBenchmark** | Metric exposition format writing speed |
