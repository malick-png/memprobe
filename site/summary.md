# Measurement summary

Pooled across every committed run. Latencies from shared
virtual machines: treat the spread as real uncertainty.

| architecture   |   runs |   fastest ns |   slowest ns |   ratio | first knee   | worst run-to-run spread   |
|:---------------|-------:|-------------:|-------------:|--------:|:-------------|:--------------------------|
| arm64-apple    |      3 |         0.99 |        136.6 |   137.6 | 7.3 MiB      | 17.1x                     |
| arm64-linux    |      3 |         1.18 |        136.1 |   115.5 | 9.2 MiB      | 2.9x                      |
| x86_64-linux   |      3 |         1.24 |        138.6 |   111.7 | 28.4 KiB     | 3.5x                      |
