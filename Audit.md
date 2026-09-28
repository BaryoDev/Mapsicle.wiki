## Package 11: Mapsicle.Audit

**See what a mapping did, or what it would change.**

```csharp
using Mapsicle.Audit;

var result = user.MapWithAudit<UserDto>();
UserDto dto = result.GetValueOrThrow();
IEnumerable<string> missed = result.Audit.UnmappedProperties;   // destination members nothing filled

// Map, then compare against what you already have
var detected = request.MapAndDetectChanges(existingDto);
if (detected.HasChanges)
{
    foreach (var change in detected.Changes)
    {
        Console.WriteLine($"{change.PropertyName}: {change.OldValue} to {change.NewValue}");
    }
}

// Compare any two instances of one type
List<PropertyChange> diff = before.Diff(after);
```

`Diff` compares property values with `Equals`, so a collection property counts as changed whenever
the two lists are different instances, even with the same contents ([#91](https://github.com/BaryoDev/Mapsicle/issues/91)).

---
