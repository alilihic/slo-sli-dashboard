groups:
  - name: slo-availability
    interval: 30s
    rules:
      # ── SLI: Availability (successful requests / total requests) ──
      - record: sli:availability:ratio_rate5m
        expr: |
          sum(rate(http_requests_total{status!~"5.."}[5m]))
          /
          sum(rate(http_requests_total[5m]))

      - record: sli:availability:ratio_rate30m
        expr: |
          sum(rate(http_requests_total{status!~"5.."}[30m]))
          /
          sum(rate(http_requests_total[30m]))

      - record: sli:availability:ratio_rate1h
        expr: |
          sum(rate(http_requests_total{status!~"5.."}[1h]))
          /
          sum(rate(http_requests_total[1h]))

      # ── SLO: 99.9% availability ───────────────────────────────────
      - record: slo:availability:target
        expr: "0.999"

      # ── Error Budget: remaining ───────────────────────────────────
      - record: slo:error_budget:remaining_ratio
        expr: |
          (sli:availability:ratio_rate1h - slo:availability:target)
          /
          (1 - slo:availability:target)

  - name: slo-latency
    interval: 30s
    rules:
      # ── SLI: p99 latency ──────────────────────────────────────────
      - record: sli:latency:p99_rate5m
        expr: |
          histogram_quantile(0.99, sum(rate(http_request_duration_seconds_bucket[5m])) by (le))

      - record: sli:latency:p95_rate5m
        expr: |
          histogram_quantile(0.95, sum(rate(http_request_duration_seconds_bucket[5m])) by (le))

      - record: sli:latency:p50_rate5m
        expr: |
          histogram_quantile(0.50, sum(rate(http_request_duration_seconds_bucket[5m])) by (le))

  - name: slo-alerts
    rules:
      # ── Alert: Fast burn rate (1h window) ────────────────────────
      - alert: SLOErrorBudgetFastBurn
        expr: |
          (
            1 - sli:availability:ratio_rate5m
          ) > (14.4 * (1 - 0.999))
        for: 2m
        labels:
          severity: critical
          slo: availability
        annotations:
          summary: "SLO: Fast error budget burn detected"
          description: "Error rate is burning through the availability error budget 14.4x faster than sustainable. Current availability: {{ $value | humanizePercentage }}"

      # ── Alert: Slow burn rate (6h window) ─────────────────────────
      - alert: SLOErrorBudgetSlowBurn
        expr: |
          (
            1 - sli:availability:ratio_rate1h
          ) > (3 * (1 - 0.999))
        for: 15m
        labels:
          severity: warning
          slo: availability
        annotations:
          summary: "SLO: Slow error budget burn"
          description: "Error rate is burning through the availability error budget 3x faster than sustainable."

      # ── Alert: p99 latency SLO breach ─────────────────────────────
      - alert: SLOLatencyP99Breach
        expr: sli:latency:p99_rate5m > 0.5
        for: 5m
        labels:
          severity: warning
          slo: latency
        annotations:
          summary: "SLO: p99 latency exceeds 500ms"
          description: "p99 request latency is {{ $value | humanizeDuration }}, exceeding the 500ms SLO target."

      # ── Alert: Availability SLO breach ────────────────────────────
      - alert: SLOAvailabilityBreach
        expr: sli:availability:ratio_rate5m < 0.999
        for: 5m
        labels:
          severity: critical
          slo: availability
        annotations:
          summary: "SLO: Availability below 99.9%"
          description: "Current availability is {{ $value | humanizePercentage }}, below the 99.9% SLO target."
