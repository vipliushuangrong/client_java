# Prometheus Java Client Benchmarks

## Run Information

- **Date:** 2026-12-24T21:11:04Z
- **Commit:** [`2e480b5`](https://github.com/vipliushuangrong/client_java/commit/2e480b51e6a13f543e858a10d84d89578782583e)
- **JDK:** 25.0.5 (OpenJDK 64-Bit Server VM)
- **Benchmark config:** 3 fork(s), 3 warmup, 5 measurement, 1/4 threads
- **Hardware:** AMD EPYC 9V45 96-Core Processor, 4 cores, 16 GB RAM
- **OS:** Linux 7.0.0-1024-azure

## Results for PR head

### CounterBenchmark

| Benchmark | Score | Error | Units |
|:----------|------:|------:|:------|
| prometheusCachedLabelValuesInc | 705.53M | ± 29764.37K | ops/s |
| prometheusCachedLabelValuesIncSingleThread | 218.42M | ± 2856.19K | ops/s |
| prometheusLabelValuesInc | 206.36M | ± 4689.09K | ops/s |
| prometheusLabelValuesIncSingleThread | 96.57M | ± 1601.27K | ops/s |
| prometheusInc | 67.97K | ± 1.07K | ops/s |
| prometheusNoLabelsInc | 66.20K | ± 1.11K | ops/s |
| codahaleIncNoLabels | 61.09K | ± 3.18K | ops/s |
| prometheusAdd | 57.73K | ± 3.69K | ops/s |
| openTelemetryBoundInc | 53.52K | ± 744.91 | ops/s |
| openTelemetryBoundAdd | 47.49K | ± 1.33K | ops/s |
| openTelemetryInc | 35.29K | ± 419.65 | ops/s |
| openTelemetryIncNoLabels | 34.67K | ± 206.80 | ops/s |
| openTelemetryAdd | 29.30K | ± 237.42 | ops/s |
| simpleclientInc | 11.16K | ± 446.02 | ops/s |
| simpleclientNoLabelsInc | 11.00K | ± 180.58 | ops/s |
| simpleclientAdd | 10.24K | ± 386.76 | ops/s |

### HistogramBenchmark

| Benchmark | Score | Error | Units |
|:----------|------:|------:|:------|
| prometheusClassicPerThread | 14.70K | ± 62.02 | ops/s |
| prometheusClassic | 9.64K | ± 651.36 | ops/s |
| openTelemetryClassic | 7.75K | ± 1.01K | ops/s |
| simpleclient | 6.95K | ± 121.77 | ops/s |
| openTelemetryBoundClassic | 5.18K | ± 2.38K | ops/s |
| prometheusNative | 4.99K | ± 219.11 | ops/s |
| prometheusClassicSingleThread | 4.32K | ± 16.87 | ops/s |
| openTelemetryBoundExponential | 1.12K | ± 13.23 | ops/s |
| openTelemetryExponential | 945.38 | ± 33.23 | ops/s |

### HistogramTextFormatBenchmark

| Benchmark | Score | Error | Units |
|:----------|------:|------:|:------|
| openMetricsWriteToNull | 36.24K | ± 528.82 | ops/s |
| prometheusWriteToNull | 35.93K | ± 754.33 | ops/s |

### TextFormatUtilBenchmark

| Benchmark | Score | Error | Units |
|:----------|------:|------:|:------|
| prometheusWriteToNull | 839.97K | ± 50.18K | ops/s |
| prometheusWriteToByteArray | 803.26K | ± 37.27K | ops/s |
| openMetricsWriteToNull | 789.50K | ± 44.29K | ops/s |
| openMetricsWriteToByteArray | 758.13K | ± 28.42K | ops/s |

## Allocation per operation

JMH GC profiler `gc.alloc.rate.norm`, in bytes per benchmark operation (lower is better).
Delta is PR minus base, shown only for matching benchmark configurations. Values are descriptive, not statistical regression verdicts; — means unavailable or not comparable. Each benchmark defines its own operation.

| Benchmark | PR B/op | Base B/op | Delta B/op |
|:----------|--------:|----------:|-----------:|
| CounterBenchmark.codahaleIncNoLabels | 0.015 | — | — |
| CounterBenchmark.openTelemetryAdd | 0.032 | — | — |
| CounterBenchmark.openTelemetryBoundAdd | 0.020 | — | — |
| CounterBenchmark.openTelemetryBoundInc | 0.018 | — | — |
| CounterBenchmark.openTelemetryInc | 0.027 | — | — |
| CounterBenchmark.openTelemetryIncNoLabels | 0.027 | — | — |
| CounterBenchmark.prometheusAdd | 0.064 | — | — |
| CounterBenchmark.prometheusCachedLabelValuesInc | 0.000 | — | — |
| CounterBenchmark.prometheusCachedLabelValuesIncSingleThread | 0.000 | — | — |
| CounterBenchmark.prometheusInc | 0.054 | — | — |
| CounterBenchmark.prometheusLabelValuesInc | 48.000 | — | — |
| CounterBenchmark.prometheusLabelValuesIncSingleThread | 48.000 | — | — |
| CounterBenchmark.prometheusNoLabelsInc | 0.056 | — | — |
| CounterBenchmark.simpleclientAdd | 0.092 | — | — |
| CounterBenchmark.simpleclientInc | 0.084 | — | — |
| CounterBenchmark.simpleclientNoLabelsInc | 0.085 | — | — |
| HistogramBenchmark.openTelemetryBoundClassic | 0.212 | — | — |
| HistogramBenchmark.openTelemetryBoundExponential | 0.842 | — | — |
| HistogramBenchmark.openTelemetryClassic | 0.124 | — | — |
| HistogramBenchmark.openTelemetryExponential | 1.003 | — | — |
| HistogramBenchmark.prometheusClassic | 0.385 | — | — |
| HistogramBenchmark.prometheusClassicPerThread | 0.563 | — | — |
| HistogramBenchmark.prometheusClassicSingleThread | 0.650 | — | — |
| HistogramBenchmark.prometheusNative | 335792.773 | — | — |
| HistogramBenchmark.simpleclient | 0.137 | — | — |
| HistogramTextFormatBenchmark.openMetricsWriteToNull | 43648.097 | — | — |
| HistogramTextFormatBenchmark.prometheusWriteToNull | 43648.098 | — | — |
| TextFormatUtilBenchmark.openMetricsWriteToByteArray | 18424.001 | — | — |
| TextFormatUtilBenchmark.openMetricsWriteToNull | 18424.001 | — | — |
| TextFormatUtilBenchmark.prometheusWriteToByteArray | 18496.001 | — | — |
| TextFormatUtilBenchmark.prometheusWriteToNull | 18466.668 | — | — |

### Raw Results

```text
Benchmark                                            Mode  Cnt          Score        Error  Units
CounterBenchmark.codahaleIncNoLabels                thrpt   15      61093.156   ± 3182.246  ops/s
CounterBenchmark.openTelemetryAdd                   thrpt   15      29303.962    ± 237.419  ops/s
CounterBenchmark.openTelemetryBoundAdd              thrpt   15      47491.596   ± 1334.533  ops/s
CounterBenchmark.openTelemetryBoundInc              thrpt   15      53517.048    ± 744.912  ops/s
CounterBenchmark.openTelemetryInc                   thrpt   15      35285.020    ± 419.646  ops/s
CounterBenchmark.openTelemetryIncNoLabels           thrpt   15      34665.002    ± 206.800  ops/s
CounterBenchmark.prometheusAdd                      thrpt   15      57730.584   ± 3693.949  ops/s
CounterBenchmark.prometheusCachedLabelValuesInc     thrpt   15  705528255.778 ± 29764369.001  ops/s
CounterBenchmark.prometheusCachedLabelValuesIncSingleThread  thrpt   15  218420177.641 ± 2856194.885  ops/s
CounterBenchmark.prometheusInc                      thrpt   15      67970.494   ± 1070.623  ops/s
CounterBenchmark.prometheusLabelValuesInc           thrpt   15  206361790.517 ± 4689093.156  ops/s
CounterBenchmark.prometheusLabelValuesIncSingleThread  thrpt   15   96569530.921 ± 1601270.723  ops/s
CounterBenchmark.prometheusNoLabelsInc              thrpt   15      66198.789   ± 1113.193  ops/s
CounterBenchmark.simpleclientAdd                    thrpt   15      10235.514    ± 386.755  ops/s
CounterBenchmark.simpleclientInc                    thrpt   15      11155.822    ± 446.020  ops/s
CounterBenchmark.simpleclientNoLabelsInc            thrpt   15      11001.215    ± 180.582  ops/s
HistogramBenchmark.openTelemetryBoundClassic        thrpt   15       5183.551   ± 2376.158  ops/s
HistogramBenchmark.openTelemetryBoundExponential    thrpt   15       1121.884     ± 13.235  ops/s
HistogramBenchmark.openTelemetryClassic             thrpt   15       7754.198   ± 1005.351  ops/s
HistogramBenchmark.openTelemetryExponential         thrpt   15        945.381     ± 33.232  ops/s
HistogramBenchmark.prometheusClassic                thrpt   15       9641.537    ± 651.361  ops/s
HistogramBenchmark.prometheusClassicPerThread       thrpt   15      14696.308     ± 62.021  ops/s
HistogramBenchmark.prometheusClassicSingleThread    thrpt   15       4315.664     ± 16.873  ops/s
HistogramBenchmark.prometheusNative                 thrpt   15       4992.044    ± 219.108  ops/s
HistogramBenchmark.simpleclient                     thrpt   15       6953.628    ± 121.767  ops/s
HistogramTextFormatBenchmark.openMetricsWriteToNull  thrpt   15      36236.039    ± 528.817  ops/s
HistogramTextFormatBenchmark.prometheusWriteToNull  thrpt   15      35928.226    ± 754.335  ops/s
TextFormatUtilBenchmark.openMetricsWriteToByteArray  thrpt   15     758130.272  ± 28420.257  ops/s
TextFormatUtilBenchmark.openMetricsWriteToNull      thrpt   15     789498.038  ± 44289.220  ops/s
TextFormatUtilBenchmark.prometheusWriteToByteArray  thrpt   15     803257.759  ± 37265.635  ops/s
TextFormatUtilBenchmark.prometheusWriteToNull       thrpt   15     839970.063  ± 50182.076  ops/s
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
