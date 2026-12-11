# Measurement summary

Pooled across every committed run. Latencies from shared
virtual machines: treat the spread as real uncertainty.

| architecture   |   runs |   fastest ns |   slowest ns |   ratio | first knee   | worst run-to-run spread   |
|:---------------|-------:|-------------:|-------------:|--------:|:-------------|:--------------------------|
| arm64-apple    |      5 |         1.01 |        141.8 |   140.8 | 7.3 MiB      | 17.1x                     |
| arm64-linux    |      5 |         1.18 |        135.7 |   115.2 | 11.5 MiB     | 2.9x                      |
| x86_64-linux   |      5 |         1.09 |        143.8 |   132.2 | 28.4 KiB     | 4.7x                      |
