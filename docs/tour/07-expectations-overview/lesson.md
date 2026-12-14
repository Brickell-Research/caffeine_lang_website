An **expectation** is the instantiation or "complete providing for" the combined requirements of its measurement and its measurement's SLO parameters. It declares a `Guarantees ...` clause that carries the threshold, window, and (optionally) a reference to the measurement plus its parameter values via `with: {...}`. An optional `Assumes:` section declares dependencies.

The expectation _must_ specify the totality of all `Requires` from the chain it inherits, may not override any field from an inherited extendable, and may not introduce parameters that the measurement doesn't declare.

**Basic Syntax:**

```
"<expectation_name>":
  Guarantees <threshold>% over <window> window as measured by "<MeasurementName>" with: {
    <all_required_values>
  }
```

For expectations with no backing measurement (e.g. third-party SLAs), omit the `as measured by ... with: ...` tail:

```
"<expectation_name>":
  Guarantees 99.95% over 30d window
```

To declare dependencies between expectations:

```
"<expectation_name>":
  Assumes:
    hard dependency on "org.team.service.upstream_slo"
    soft dependency on "org.team.service.cache_slo"
  Guarantees 99.9% over 30d window as measured by "M" with: {}
```

To get alerted, add `Escalates` lines after `Guarantees`. A bare `Escalates to` routes every alert to one or more notification handles:

```
"<expectation_name>":
  Guarantees 99.9% over 30d window as measured by "M" with: {}
  Escalates to "@slack-payments-oncall", "@pagerduty-payments"
```

This generates two kinds of alerts:
- **burn**: Datadog's recommended fast and slow burn rate alerts for the SLO's window, which fire when the error budget is being spent too quickly.
- **silence**: a no-data alert that fires after 60 minutes without data, so a renamed metric or dropped tag can't leave the SLO silently green.

Name a kind to route it on its own line, and add a `when` condition to set your own threshold:

```
"<expectation_name>":
  Guarantees 99.9% over 30d window as measured by "M" with: {}
  Escalates burn when above 14.4x for 1h to "@pagerduty-payments"
  Escalates burn when above 3x for 24h to "@slack-payments-oncall"
  Escalates silence when longer than 30m to "@slack-payments-oncall"
  Escalates silence when longer than 4h to "@pagerduty-payments"
```

- `Escalates burn to ...` and `Escalates silence to ...` use the defaults above.
- A kind that no line routes generates no alert.
- Expectations whose data comes from the same query get one shared no-data alert per silence duration, notifying all their handles.

The compiler checks that the thresholds make sense:
- A burn rate must be above 1x and within Datadog's limit for the SLO target.
- A burn window must be a whole number of hours from 1h to 48h.
- An alert can't wait for more than the whole error budget to be spent: the rate times the window must not exceed the SLO window.
- A silence duration must be at least 10 minutes.

Escalation requires a measured expectation. `Escalates to` is available from Caffeine 6.4.0; alert kinds and `when` conditions from 7.0.0.

**File Location:**

Expectation files follow a meaningful path structure:
- Path: `expectations/ORG/TEAM/SERVICE.caffeine`
- Example: `expectations/acme/payments/checkout.caffeine`

This path becomes part of the expectation's identity and is used in cross-file references. Furthermore SLO parameters may surface some of this information. As an example, Caffeine will append tags which can then be used to filter and partition `SLOs` within the vendor's UI:

```
# for the above filepath
tags = [
  "org: Acme",
  "team: payments",
  "service: checkout"
]
```

**Validation:**

The compiler validates expectations at compile time:
- All required parameters must be provided
- Values must match the types declared in the measurement
- Expectation references must point to valid targets
- Circular dependencies are rejected
- Expectation names must be unique within a file

> Try removing the `service_name: "hello-world"` line and notice the compilation error.
