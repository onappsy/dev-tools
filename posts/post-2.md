---
layout: default
title: Practical C# snippets for everyday development
description: Three examples of readable C# for API and backend workflows.
permalink: /posts/practical-csharp-snippets/
---
# Practical C# snippets for everyday development

These examples target modern .NET. Use them in ASP.NET Core endpoints, integration code, and background jobs.

## Validate a command at its boundary

```csharp
ArgumentException.ThrowIfNullOrWhiteSpace(request.CustomerId);
ArgumentOutOfRangeException.ThrowIfNegativeOrZero(request.Quantity);
```

For an HTTP API, map expected validation failures to a client-friendly response. Keep the same business invariants enforced where the command is processed.

## Pass cancellation through to outbound calls

```csharp
using HttpResponseMessage response = await httpClient.GetAsync(path, cancellationToken);
response.EnsureSuccessStatusCode();
string json = await response.Content.ReadAsStringAsync(cancellationToken);
```

In ASP.NET Core, pass the request's cancellation token to downstream calls. Configure HTTP timeouts on the client according to the integration's latency budget.

## Bound concurrent work for a batch

```csharp
var options = new ParallelOptions
{
    MaxDegreeOfParallelism = 5,
    CancellationToken = cancellationToken
};

await Parallel.ForEachAsync(orderIds, options, async (id, token) =>
{
    await processor.ProcessAsync(id, token);
});
```

Choose the limit based on database capacity or service quotas. If each operation needs a database context, give each parallel operation its own context. The limit applies to this batch in one process.
