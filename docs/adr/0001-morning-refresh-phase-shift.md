# ADR 0001: Add a one-second phase shift to morning refreshes

- Status: Accepted
- Date: 2026-11-30

## Context

The picture-selection API uses the tens digit of the request's seconds value to
choose normal picture pools. Requests made at the same seconds value can
therefore repeatedly select the same pool. A whole-minute browser interval
preserves that seconds value, even when the interval changes from five to seven
minutes.

The slideshow should improve selection variety without materially increasing
API usage or changing the API contract.

## Decision

Use a 5-minute-and-1-second automatic refresh interval from 6:00 AM through
11:59 AM Eastern time. Keep the existing 15-minute interval at other times.

The one-second offset advances the request's seconds phase on each refresh,
while keeping morning request volume essentially the same as a five-minute
interval.

## Consequences

- Morning requests sample different seconds-based picture pools over time.
- The morning cadence remains approximately 5 minutes, preserving the intended
  API cost.
- The API's independent random collage and pair selection remains unchanged.
- Browser timer throttling or device sleep can still delay a refresh.
- Off-hours requests retain the existing 15-minute cadence and may preserve a
  seconds phase.
