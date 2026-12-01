# S1 optimisation log

The required order is profile, change one factor, benchmark, and compare prediction agreement and loss. This repository currently has no student GPU raw runs, so I am not inventing throughput, latency, or cold-start values. The remaining S1 work is to run the baseline plus three tagged GPU benchmarks and export the best valid tag to `results/s1.json`.

Planned comparisons: data-loader/host preparation, inference batch size, and inference execution mode. A deliberately neutral change will be retained and explained using its measured result.
