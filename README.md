# Prometheus Java Client Benchmarks

## Run Information

- **Date:** 2026-12-26T09:54:52Z
- **Commit:** [`2e480b5`](https://github.com/vipliushuangrong/client_java/commit/2e480b51e6a13f543e858a10d84d89578782583e)
- **JDK:** 25.0.5 (OpenJDK 64-Bit Server VM)
- **Benchmark config:** 3 fork(s), 3 warmup, 5 measurement, 1/4 threads
- **Hardware:** AMD EPYC 7763 64-Core Processor, 4 cores, 16 GB RAM
- **OS:** Linux 7.0.0-1024-azure

## Results for PR head

### CounterBenchmark

| Benchmark | Score | Error | Units |
|:----------|------:|------:|:------|
| prometheusCachedLabelValuesInc | 549.79M | ± 10360.67K | ops/s |
| prometheusCachedLabelValuesIncSingleThread | 334.96M | ± 217.53K | ops/s |
| prometheusLabelValuesInc | 115.30M | ± 1999.08K | ops/s |
| prometheusLabelValuesIncSingleThread | 57.10M | ± 2680.68K | ops/s |
| prometheusInc | 65.03K | ± 1.49K | ops/s |
| prometheusNoLabelsInc | 55.84K | ± 1.39K | ops/s |
| prometheusAdd | 50.99K | ± 1.00K | ops/s |
| codahaleIncNoLabels | 48.64K | ± 1.45K | ops/s |
| openTelemetryBoundInc | 37.59K | ± 801.57 | ops/s |
| openTelemetryBoundAdd | 31.85K | ± 728.33 | ops/s |
| openTelemetryIncNoLabels | 23.04K | ± 442.34 | ops/s |
| openTelemetryInc | 22.60K | ± 437.65 | ops/s |
| openTelemetryAdd | 18.79K | ± 373.80 | ops/s |
| simpleclientInc | 6.60K | ± 113.87 | ops/s |
| simpleclientNoLabelsInc | 6.34K | ± 111.33 | ops/s |
| simpleclientAdd | 6.19K | ± 211.22 | ops/s |

### HistogramBenchmark

| Benchmark | Score | Error | Units |
|:----------|------:|------:|:------|
| prometheusClassicPerThread | 11.96K | ± 235.49 | ops/s |
| prometheusClassic | 7.41K | ± 1.47K | ops/s |
| openTelemetryClassic | 4.69K | ± 1.10K | ops/s |
| prometheusClassicSingleThread | 4.52K | ± 21.41 | ops/s |
| simpleclient | 4.45K | ± 107.33 | ops/s |
| openTelemetryBoundClassic | 3.48K | ± 643.68 | ops/s |
| prometheusNative | 2.60K | ± 312.02 | ops/s |
| openTelemetryBoundExponential | 1.11K | ± 32.76 | ops/s |
| openTelemetryExponential | 983.65 | ± 132.26 | ops/s |

### HistogramTextFormatBenchmark

| Benchmark | Score | Error | Units |
|:----------|------:|------:|:------|
| openMetricsWriteToNull | 30.45K | ± 852.77 | ops/s |
| prometheusWriteToNull | 30.10K | ± 570.10 | ops/s |

### TextFormatUtilBenchmark

| Benchmark | Score | Error | Units |
|:----------|------:|------:|:------|
| prometheusWriteToNull | 511.86K | ± 3.39K | ops/s |
| prometheusWriteToByteArray | 505.90K | ± 4.48K | ops/s |
| openMetricsWriteToNull | 499.17K | ± 6.51K | ops/s |
| openMetricsWriteToByteArray | 492.21K | ± 6.35K | ops/s |

## Allocation per operation

JMH GC profiler `gc.alloc.rate.norm`, in bytes per benchmark operation (lower is better).
Delta is PR minus base, shown only for matching benchmark configurations. Values are descriptive, not statistical regression verdicts; — means unavailable or not comparable. Each benchmark defines its own operation.

| Benchmark | PR B/op | Base B/op | Delta B/op |
|:----------|--------:|----------:|-----------:|
| CounterBenchmark.codahaleIncNoLabels | 0.019 | — | — |
| CounterBenchmark.openTelemetryAdd | 0.050 | — | — |
| CounterBenchmark.openTelemetryBoundAdd | 0.030 | — | — |
| CounterBenchmark.openTelemetryBoundInc | 0.025 | — | — |
| CounterBenchmark.openTelemetryInc | 0.041 | — | — |
| CounterBenchmark.openTelemetryIncNoLabels | 0.041 | — | — |
| CounterBenchmark.prometheusAdd | 0.072 | — | — |
| CounterBenchmark.prometheusCachedLabelValuesInc | 0.000 | — | — |
| CounterBenchmark.prometheusCachedLabelValuesIncSingleThread | 0.000 | — | — |
| CounterBenchmark.prometheusInc | 0.057 | — | — |
| CounterBenchmark.prometheusLabelValuesInc | 48.000 | — | — |
| CounterBenchmark.prometheusLabelValuesIncSingleThread | 48.000 | — | — |
| CounterBenchmark.prometheusNoLabelsInc | 0.066 | — | — |
| CounterBenchmark.simpleclientAdd | 0.151 | — | — |
| CounterBenchmark.simpleclientInc | 0.142 | — | — |
| CounterBenchmark.simpleclientNoLabelsInc | 0.147 | — | — |
| HistogramBenchmark.openTelemetryBoundClassic | 0.276 | — | — |
| HistogramBenchmark.openTelemetryBoundExponential | 0.852 | — | — |
| HistogramBenchmark.openTelemetryClassic | 0.209 | — | — |
| HistogramBenchmark.openTelemetryExponential | 0.974 | — | — |
| HistogramBenchmark.prometheusClassic | 0.513 | — | — |
| HistogramBenchmark.prometheusClassicPerThread | 0.676 | — | — |
| HistogramBenchmark.prometheusClassicSingleThread | 0.646 | — | — |
| HistogramBenchmark.prometheusNative | 417713.439 | — | — |
| HistogramBenchmark.simpleclient | 0.210 | — | — |
| HistogramTextFormatBenchmark.openMetricsWriteToNull | 43648.116 | — | — |
| HistogramTextFormatBenchmark.prometheusWriteToNull | 43648.117 | — | — |
| TextFormatUtilBenchmark.openMetricsWriteToByteArray | 18424.001 | — | — |
| TextFormatUtilBenchmark.openMetricsWriteToNull | 18424.001 | — | — |
| TextFormatUtilBenchmark.prometheusWriteToByteArray | 18458.668 | — | — |
| TextFormatUtilBenchmark.prometheusWriteToNull | 18485.335 | — | — |

### Raw Results

```text
Benchmark                                            Mode  Cnt          Score        Error  Units
CounterBenchmark.codahaleIncNoLabels                thrpt   15      48636.934   ± 1445.881  ops/s
CounterBenchmark.openTelemetryAdd                   thrpt   15      18792.343    ± 373.804  ops/s
CounterBenchmark.openTelemetryBoundAdd              thrpt   15      31846.765    ± 728.331  ops/s
CounterBenchmark.openTelemetryBoundInc              thrpt   15      37589.285    ± 801.573  ops/s
CounterBenchmark.openTelemetryInc                   thrpt   15      22597.203    ± 437.646  ops/s
CounterBenchmark.openTelemetryIncNoLabels           thrpt   15      23039.751    ± 442.342  ops/s
CounterBenchmark.prometheusAdd                      thrpt   15      50986.407   ± 1001.621  ops/s
CounterBenchmark.prometheusCachedLabelValuesInc     thrpt   15  549786258.205 ± 10360669.887  ops/s
CounterBenchmark.prometheusCachedLabelValuesIncSingleThread  thrpt   15  334961729.424 ± 217530.933  ops/s
CounterBenchmark.prometheusInc                      thrpt   15      65030.050   ± 1491.307  ops/s
CounterBenchmark.prometheusLabelValuesInc           thrpt   15  115301010.868 ± 1999079.681  ops/s
CounterBenchmark.prometheusLabelValuesIncSingleThread  thrpt   15   57104343.898 ± 2680683.099  ops/s
CounterBenchmark.prometheusNoLabelsInc              thrpt   15      55842.341   ± 1386.839  ops/s
CounterBenchmark.simpleclientAdd                    thrpt   15       6186.790    ± 211.217  ops/s
CounterBenchmark.simpleclientInc                    thrpt   15       6597.167    ± 113.872  ops/s
CounterBenchmark.simpleclientNoLabelsInc            thrpt   15       6344.294    ± 111.327  ops/s
HistogramBenchmark.openTelemetryBoundClassic        thrpt   15       3475.084    ± 643.675  ops/s
HistogramBenchmark.openTelemetryBoundExponential    thrpt   15       1105.446     ± 32.759  ops/s
HistogramBenchmark.openTelemetryClassic             thrpt   15       4694.161   ± 1101.663  ops/s
HistogramBenchmark.openTelemetryExponential         thrpt   15        983.649    ± 132.258  ops/s
HistogramBenchmark.prometheusClassic                thrpt   15       7410.623   ± 1466.384  ops/s
HistogramBenchmark.prometheusClassicPerThread       thrpt   15      11955.144    ± 235.488  ops/s
HistogramBenchmark.prometheusClassicSingleThread    thrpt   15       4515.799     ± 21.409  ops/s
HistogramBenchmark.prometheusNative                 thrpt   15       2601.467    ± 312.023  ops/s
HistogramBenchmark.simpleclient                     thrpt   15       4451.568    ± 107.328  ops/s
HistogramTextFormatBenchmark.openMetricsWriteToNull  thrpt   15      30451.680    ± 852.767  ops/s
HistogramTextFormatBenchmark.prometheusWriteToNull  thrpt   15      30099.504    ± 570.102  ops/s
TextFormatUtilBenchmark.openMetricsWriteToByteArray  thrpt   15     492206.105   ± 6346.589  ops/s
TextFormatUtilBenchmark.openMetricsWriteToNull      thrpt   15     499170.217   ± 6507.818  ops/s
TextFormatUtilBenchmark.prometheusWriteToByteArray  thrpt   15     505897.046   ± 4475.311  ops/s
TextFormatUtilBenchmark.prometheusWriteToNull       thrpt   15     511863.713   ± 3394.094  ops/s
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
