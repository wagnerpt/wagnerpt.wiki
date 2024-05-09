## C# Nullable warnings
Para remover os warnings que são gerados a partir do .NET 6, sobre a necessidade de haver a declaração de valor para propriedades não anuláveis, basta incluir ou alterar a tag `<Nullable>` no arquivo .csproj deixando-a como disable

``` xml
<Project Sdk="Microsoft.NET.Sdk">
  <PropertyGroup>
    ...
    <Nullable>disable</Nullable>
    ...
 </PropertyGroup>
```

### Referência
https://learn.microsoft.com/en-us/dotnet/csharp/nullable-references
