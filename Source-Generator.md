## Compile-time mapping, and how it compares to Mapperly

`Mapsicle.SourceGen` generates a mapper at build time for pairs you declare. It is opt in per pair,
and everything you do not declare keeps mapping through the runtime engine exactly as before.

```csharp
[assembly: MapsicleGenerate(typeof(Order), typeof(OrderDto))]

// unchanged at the call site, now bound at compile time
var dto = order.MapTo<OrderDto>();
```

That is the whole setup. One line per pair, anywhere in the assembly.

### Or let it find them

Declaring pairs one at a time gets tedious once there are more than a handful, so there is a second
door:

```csharp
[assembly: MapsicleGenerateAll]
```

One line for the whole assembly. The generator walks your call sites for `.MapTo<TDest>()` and emits
a mapper for every pair whose source type it can read there. Nothing else changes, and the call sites
are the ones you already wrote.

It finds what the compiler can already see, which means it cannot help with the case the runtime
engine exists for:

```csharp
var dto = order.MapTo<OrderDto>();            // found: the receiver is an Order
var dto = ((object)order).MapTo<OrderDto>();  // not found: the type is not known until it runs
```

An unresolvable call site is not a gap to close. The type genuinely is not known until the call
happens, so it keeps mapping through the engine as before.

The two doors work together and a pair named both ways is emitted once. Naming a pair explicitly is
still the only way to reach one that has no call site to read: something resolved from configuration,
loaded from a plugin, or only ever mapped through `object`.

A pair scanning finds but cannot emit reports `MSG002` at information level rather than `MSG001` at
warning level. The difference is deliberate: you asked for a declared pair by name, so a silent
refusal there would be a broken promise, whereas turning one attribute on should not fill your build
log with notices about members you never mentioned.

A working repository that maps one e-commerce order aggregate through Mapsicle, AutoMapper and
Mapperly side by side, with a CRUD API over SQLite and the benchmarks below:
**[github.com/arnelirobles/mapsicle_samples](https://github.com/arnelirobles/mapsicle_samples)**

### How to actually get the fast path

Five things, and the build tells you when you have missed one.

**1. Declare the pairs that are hot.** One line each, anywhere in the assembly. You do not need to
declare everything: an undeclared pair still maps, it just pays the engine.

```csharp
[assembly: MapsicleGenerate(typeof(Order), typeof(OrderDto))]
```

**2. Declare it in the assembly that calls it.** The generated extension is `internal` to the
assembly holding the attribute, so declaring `Order` into `OrderDto` in your domain project does not
bind a call site in your API project. Put the attribute in both.

This one fails silently and only costs you part of the win. The module initializer registers the
generated delegate process-wide, so a call site in another assembly still runs generated code; it
just reaches it through the dictionary lookup instead of the compiler. That is 316.1 ns against
287.7, not the 519.5 an undeclared pair pays.

**3. Call it on a typed variable, not `object`.** The binding is the compiler choosing a more specific
extension, so it needs to see the type.

```csharp
var dto = order.MapTo<OrderDto>();              // 288 ns, bound at compile time
var dto = ((object)order).MapTo<OrderDto>();    // 310 ns, back to a dictionary lookup
```

Mapping a **collection** of a declared pair is the exception worth knowing. `orders.MapTo<OrderDto>()`
on a `List<Order>` binds to the collection overload, not to the per element extension, so it does not
get the compile-time binding. It does still run the generated mapper: the compiled list loop stands
aside for a declared pair and invokes the generated delegate per item, because inlining what the
expression builder would have produced would quietly ignore the generated mapper. That is the slower
loop and the faster mapper. Declaring the pair is still worth it; it just wins less on collections
than on single objects.

**4. Type collection members as `List<T>` or `T[]`.** The emitted loop indexes the source, which is
where most of the margin over Mapperly comes from. A member declared `IEnumerable<T>` cannot be
indexed, so the pair is refused and stays on the engine.

**5. Read the build output for `MSG001`.** That warning is the generator telling you a pair you asked
for fell back:

```
warning MSG001: Cannot generate a mapper from 'Shop.WithEnumerable' to 'Shop.WithEnumerableDto':
'Items' converts System.Collections.Generic.IEnumerable<Shop.Item> into
System.Collections.Generic.List<Shop.ItemDto>, which the engine performs and this generator
has no emitted rule for. The pair still maps through the runtime engine.
```

With `TreatWarningsAsErrors` on, `MSG001` is an error and the build fails. If you would rather keep
the fallback than fix the pair, exempt it:

```xml
<PropertyGroup>
  <WarningsNotAsErrors>$(WarningsNotAsErrors);MSG001</WarningsNotAsErrors>
</PropertyGroup>
```

Nothing is broken when you see it. It is the difference between 1.00x and 1.80x on that pair, and it
names the member responsible.

**On netstandard2.0 or .NET Framework, set the language version.** Generated code needs C# 9, and
those targets default to 7.3. Below C# 9 the generator emits nothing and reports `MSG003` once, and
every pair maps through the engine:

```xml
<PropertyGroup>
  <LangVersion>9.0</LangVersion>
</PropertyGroup>
```

With that set, a netstandard2.0 project generates like any other. The target has no
`ModuleInitializerAttribute`, so the generated file declares an internal one, unless your project
already has its own.

**To check it worked**, turn on the emitted files and read them:

```xml
<PropertyGroup>
  <EmitCompilerGeneratedFiles>true</EmitCompilerGeneratedFiles>
  <CompilerGeneratedFilesOutputPath>generated</CompilerGeneratedFilesOutputPath>
</PropertyGroup>

<!-- Required. The files land inside the project directory, so the SDK globs them back in as
     ordinary source and every generated type ends up defined twice. -->
<ItemGroup>
  <Compile Remove="generated/**" />
</ItemGroup>
```

A declared pair appears as a `MapTo` extension in your source type's namespace. If it is not there,
the pair was refused and `MSG001` says why.

### The numbers

`Order` into `OrderDto`: nine types, three levels of nesting, two collections, a widening, an enum
into a string, an enum into a different enum, a `DateTime` into a `DateTimeOffset` and two flattened
paths. Measured on an Apple M1, .NET 8, Release, against the same projection written out by hand,
which is the only baseline worth having.

| whole graph | mean | vs hand written | allocated |
| :---------- | ---: | --------------: | --------: |
| hand written | 288.5 ns | 1.00 | 1.41 KB |
| **Mapsicle, declared pair** | **287.7 ns** | **1.00** | **1.41 KB (1.00)** |
| Mapperly 4.1.1 | 312.8 ns | 1.08 | 1.50 KB (1.07) |
| Mapster 7.4.0 | 313.7 ns | 1.09 | 1.38 KB (0.98) |
| Mapsicle, declared, reached through an untyped call | 316.1 ns | 1.10 | 1.41 KB (1.00) |
| Mapsicle, undeclared, through the engine | 519.5 ns | 1.80 | 1.41 KB (1.00) |
| AutoMapper 15.1.3 | 715.8 ns | 2.48 | 1.48 KB (1.06) |

Generated code is level with hand written: 0.8 ns apart on a 288 ns call, well inside the run-to-run
spread, and the same 1.41 KB. Declaring the pair is what moves it from 1.80 to 1.00.

The untyped row is the same generated method reached a different way. `((object)order).MapTo<OrderDto>()`
pays a `GetType`, a dictionary probe for the delegate, a second probe to decide on depth tracking and
a cast before it runs. That 28 ns is what the compile-time binding removes.

Cold start is the larger and less obvious win:

| first map of a pair | |
| :------------------ | -----: |
| declared             | 2,480 ns |
| undeclared           | 367,138 ns |

That 148x is the `Expression.Compile` a declared pair never pays. It is what short-lived processes
hit.

It is also the mechanism behind the AOT rows above: a declared pair runs emitted C# and never reaches
`Expression.Compile`, so there is no runtime IL generation on that path. The `native-aot` CI job
publishes `tests/Mapsicle.Aot.Smoke` with NativeAOT and runs it: a declared pair maps through `MapTo`
typed and untyped, as a list and as an array.

Everything else refuses under NativeAOT with `NotSupportedException` naming the pair: an undeclared
pair, `Map` onto an existing object, `MapperFactory`, and mapping from a dictionary. Before 2.2.1 those
returned null or an empty object with no error, because the trimmer removes the metadata the runtime
builder reads. Values and strings on both sides (`5` into a `long`) still convert.

### What you write, side by side

Mapperly needs a partial class, an attribute, and a declared method per mapping, and the call site
becomes the class you declared:

```csharp
[Mapper]
public partial class OrderMapper
{
    public partial OrderDto Map(Order source);
}

var mapper = new OrderMapper();
var dto = mapper.Map(order);
```

Mapsicle needs a declaration and no call-site change:

```csharp
[assembly: MapsicleGenerate(typeof(Order), typeof(OrderDto))]

var dto = order.MapTo<OrderDto>();
var dtos = orders.MapTo<OrderDto>();
```

The difference that matters is not the line count. Mapperly's method **is** the mapping, so a pair it
cannot generate does not exist and code calling it does not compile. Mapsicle's declaration is a
request: a refused pair reports `MSG001` and still maps through the engine, and a type you never
declared still maps with no declaration at all.

|  | setup | a pair you forget | a member it cannot emit |
| :--- | :--- | :--- | :--- |
| **Mapsicle** | none, or one line to bind it | nothing to forget | `MSG001` warning, engine handles it, build continues unless warnings are errors |
| **Mapperly** | a partial method per mapping | `RMG020` warning | compile error |
| **AutoMapper** | a `CreateMap` per pair in the graph | member is silently empty at run time | silently empty |

### What comes out, side by side

Both emit a method per type with direct calls, and they are nearly identical. The divergence is the
collection loop, and it is the whole of the 12 percent above.

Mapperly widens the parameter to an interface:

```csharp
private List<OrderLineDto> MapToListOfOrderLineDto(
    IReadOnlyCollection<OrderLine> source)      // widened from List<T>
{
    var target = new List<OrderLineDto>(source.Count);
    foreach (var item in source)                // boxes List<T>'s struct enumerator
        target.Add(MapToOrderLineDto(item));
    return target;
}
```

Mapsicle keeps the concrete type and indexes it:

```csharp
internal static List<OrderLineDto> P0_List4(List<OrderLine>? source)
{
    if (source is null) return new List<OrderLineDto>();

    var target = new List<OrderLineDto>(source.Count);
    for (var i = 0; i < source.Count; i++)
    {
        var item = source[i];
        target.Add(P0_Object5(item)!);
    }
    return target;
}
```

`foreach` over `IReadOnlyCollection<T>` calls `IEnumerable<T>.GetEnumerator()`, which boxes
`List<T>`'s struct enumerator on the heap and then dispatches every `MoveNext` and `Current` through
an interface. Measured in isolation on four collections holding five items, that costs **38.5 ns and
120 bytes** against the indexed form. The whole-graph gap between Mapperly and hand written is 33.4 ns
and about 90 bytes. It is the same thing, and it is the only column where Mapperly sits above the
baseline.

None of that is a criticism of Mapperly, which is an excellent library and was 12 percent from the
speed limit before anyone went looking for the reason.

### Where the two behave differently

|  | Mapsicle | Mapperly 4.1.1 |
| :--- | :--- | :--- |
| enum into a different enum | matched by **name** | matched by **value**, and will return a number the destination declares no member for |
| a reference cycle | engine stops at a depth ceiling and returns | follows it until the stack ends, aborting the process |
| a pair it cannot handle | maps through the engine | does not exist |
| a source member nothing maps | silent | `RMG020` |

### What the generator emits

Numeric widening, enum into a string, enum into a different enum by name, `DateTime` into
`DateTimeOffset`, nullable lifting, nested objects, `List<T>` and array collections, and flattened
paths up to four levels deep.

A generated mapper is planned from the declared types. Where the source, a member or a collection
element is declared as a type that can be derived from and holds an instance of a derived type, that
one instance goes to the engine, which maps by the runtime type as it does without the generator. A
sealed type has no such check. Under NativeAOT the engine cannot build a pair at run time, so declare
the derived pair as well, or the call throws `NotSupportedException` naming it.

These are refused on purpose, and each is a refusal rather than a gap. A refused pair reports
`MSG001`, keeps mapping through the engine, and the call site does not change:

- **A cyclic graph.** Generated code has no depth ceiling and the engine has one, so emitting a mapper
  that follows a cycle would produce a lane that aborts the process where the other returns.
- **A destination member with a non-public setter.** Reflection can write one and generated code
  cannot, so emitting the pair would silently return less than the engine does.
- **Anything into a string that is not an enum.** The engine formats through
  `CultureInfo.InvariantCulture`, and re-deriving that in the emitter is how two implementations of
  one rule start disagreeing.
- **A public field on either side, or a getter-only collection.** The engine copies fields and fills
  setterless collections in place; generated code can do neither, so emitting the pair would return
  less than the engine does.
- **A `required` destination member nothing maps to.** Reflection may leave one unset and an object
  initializer may not, so emitting it would fail your build inside a file you cannot edit.
- **A source or destination the emitter cannot express**: a cyclic graph, a generic type, a
  non-public type, or a destination with no public parameterless constructor.

Two things to know before using it on your own code. The generated extension is **internal to the
assembly that declares the pair**, so declaring it in one project does nothing for another. And if
you turn on `EmitCompilerGeneratedFiles`, exclude the output folder from compilation: it lands inside
the project directory, the SDK globs it back in, and every generated type is defined twice.

### Why both lanes are proven to agree

The generator is a second implementation of the conversion rules, which is the one thing
[CONTRIBUTING.md](https://github.com/BaryoDev/Mapsicle/blob/main/CONTRIBUTING.md) says must exist once. That exception is paid for with a
conformance suite: one table of cases run through the runtime engine and the generated code,
asserting identical output member by member.

It also asserts every declared pair was actually generated, which is the assertion the suite is worth
having for. A refused pair falls back to the runtime engine, which is the lane the comparison uses,
so both sides agree and every test passes. Making the generator's name matching case sensitive, so it
matched nothing, left the entire suite green until that check existed. The same trap caught widening,
nesting, collections and flattening: all four had passing tests before any of them was emitted.

The band is gated too, by two instruments:

```bash
dotnet run -c Release --project tests/Mapsicle.Benchmarks -- --band
```

CI checks allocation exactly, because generated code allocating more than hand written is how the
collection regression shows up and bytes are deterministic where a shared runner's clock is not.
Reintroducing the interface loop above fails it with the cause named. The 1.00 plus or minus 0.05
band is checked under `--band` on an idle machine, because the `claims` job runs on `ubuntu-latest`
where this repository has measured a 99.9 percent interval of plus or minus 43 percent of the mean,
and a five percent bound on a forty percent instrument fails for reasons that have nothing to do with
the emitter.

---
