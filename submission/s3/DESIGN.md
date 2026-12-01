# Parcel vision service at 100× load

## 1. Application and load

The service classifies parcel-camera crops at a sorting station. I model a 100 requests/s peak, 4× peak-to-average burstiness, and a 250 ms p95 SLO. The peak is an explicit design assumption and must be replaced by production traffic data.

## 2. Architecture and bottlenecks

An HTTP ingress authenticates and rate-limits requests, an image-preprocessing tier performs decode/resize, and a GPU inference tier batches requests. The GPU forward pass is the primary bottleneck; queue depth is therefore a better scale signal than CPU utilisation.

## 3. Sizing and Little's Law

The YAML computes replicas as ceil(λ/(Xρ)) and in-flight work as L=λW. The inference tier uses the measured GPU throughput and cold start when S1 is available; the checked fallback values are clearly marked as fixture values, not personal GPU evidence.

## 4. Failure handling

Readiness excludes cold workers from service. Queue depth and p95 wait detect overload; scale out and shed low-priority traffic. GPU OOM is detected from container restarts and exporter metrics; reduce batch size and quarantine the replica. A model-load or object-store failure is detected by readiness and load-error counters; retry with backoff and keep the previous model active.

## 5. Cost and trade-offs

Dedicated GPUs reduce interference but cost more than time slicing. A bounded queue protects the SLO; rejecting excess low-priority requests is preferable to unbounded latency. Replace fixture evidence with measured S1 numbers before production approval.
