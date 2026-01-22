---
weight: 207
title: "Why Map Keys Are Unordered"
slug: /unordered
---

When a map grows, keys are evacuated. Keys that were in the same bucket may split; some keys move to bucket+2^B. Iteration visits buckets in order, and keys within a bucket in order. After evacuation, key positions change dramatically. Some keys move far away, some stay. Therefore iteration order cannot match the original order.

Even for a hard-coded map, if you never insert or delete, you might expect a fixed iteration order. That is true in principle, but Go avoids it to prevent beginners from relying on it. In some cases, that assumption could cause serious bugs.

Go goes further: iteration does not start from bucket 0. Each iteration starts at a random bucket and at a random cell within that bucket. So even for a fixed map, iteration is unlikely to produce a stable sequence of key/value pairs.

Note: "map iteration order is random" has been part of Go since 1.0.
