# Power Query steps

In Power BI Desktop: **Home > Transform data**. For each block below, choose **New Source > Blank Query**, open **Advanced Editor**, replace everything with the block, and rename the query to the heading.

## DataFolder

Change the path to your own `data` folder. Keep the final backslash.

```m
"C:\path\to\IT_Department_Dashboard\data\" meta [IsParameterQuery = true, Type = "Text", IsParameterQueryRequired = true]
```

## Fact

IDs are stored as `277.0`, so they are read as decimals first and then converted to whole numbers. Negative values are kept: they are credits and reversals.

```m
let
    Source = Csv.Document(File.Contents(DataFolder & "Fact.csv"), [Delimiter = ",", Encoding = 65001, QuoteStyle = QuoteStyle.Csv]),
    Headers = Table.PromoteHeaders(Source, [PromoteAllScalars = true]),
    IdColumns = {"Department", "Cost Element ID", "Country/Region ID", "Business Area ID", "IT Sub Area ID", "Scenario ID"},
    Decimals = Table.TransformColumnTypes(Headers, List.Transform(IdColumns & {"Value"}, each {_, type number}), "en-US"),
    WholeIds = Table.TransformColumnTypes(Decimals, List.Transform(IdColumns, each {_, Int64.Type})),
    Dates = Table.TransformColumnTypes(WholeIds, {{"Date", type date}}, "en-US")
in
    Dates
```

## Calendar

Replaces `Date.csv`, which has only the first day of each month. Power BI's date table needs every day. It covers 2014 only, because every fact row is in 2014.

```m
let
    Days = List.Dates(#date(2014, 1, 1), 365, #duration(1, 0, 0, 0)),
    AsTable = Table.FromList(Days, Splitter.SplitByNothing(), {"Date"}),
    Typed = Table.TransformColumnTypes(AsTable, {{"Date", type date}}),
    Year = Table.AddColumn(Typed, "Year", each Date.Year([Date]), Int64.Type),
    MonthNo = Table.AddColumn(Year, "Month No", each Date.Month([Date]), Int64.Type),
    Month = Table.AddColumn(MonthNo, "Month", each Date.ToText([Date], [Format = "MMM", Culture = "en-US"]), type text),
    Quarter = Table.AddColumn(Month, "Quarter", each "Q" & Text.From(Date.QuarterOfYear([Date])), type text)
in
    Quarter
```

## Department

```m
let
    Source = Csv.Document(File.Contents(DataFolder & "Department.csv"), [Delimiter = ",", Encoding = 65001, QuoteStyle = QuoteStyle.Csv]),
    Headers = Table.PromoteHeaders(Source, [PromoteAllScalars = true]),
    Typed = Table.TransformColumnTypes(Headers, {{"VP", type text}, {"Department", Int64.Type}}, "en-US")
in
    Typed
```

## Cost Element

```m
let
    Source = Csv.Document(File.Contents(DataFolder & "Cost_Element.csv"), [Delimiter = ",", Encoding = 65001, QuoteStyle = QuoteStyle.Csv]),
    Headers = Table.PromoteHeaders(Source, [PromoteAllScalars = true]),
    Decimals = Table.TransformColumnTypes(Headers, {{"Cost Element ID", type number}, {"Cost element name", type text}, {"Cost Element Group", type text}, {"Cost Element Sub Group", type text}}, "en-US"),
    WholeIds = Table.TransformColumnTypes(Decimals, {{"Cost Element ID", Int64.Type}}),
    Renamed = Table.RenameColumns(WholeIds, {{"Cost element name", "Cost Element"}})
in
    Renamed
```

## Country Region

```m
let
    Source = Csv.Document(File.Contents(DataFolder & "Country_Region.csv"), [Delimiter = ",", Encoding = 65001, QuoteStyle = QuoteStyle.Csv]),
    Headers = Table.PromoteHeaders(Source, [PromoteAllScalars = true]),
    Decimals = Table.TransformColumnTypes(Headers, {{"Country/Region ID", type number}, {"Sales Region", type text}, {"Country/Region", type text}}, "en-US"),
    WholeIds = Table.TransformColumnTypes(Decimals, {{"Country/Region ID", Int64.Type}})
in
    WholeIds
```

## Business Area

```m
let
    Source = Csv.Document(File.Contents(DataFolder & "Business_Area.csv"), [Delimiter = ",", Encoding = 65001, QuoteStyle = QuoteStyle.Csv]),
    Headers = Table.PromoteHeaders(Source, [PromoteAllScalars = true]),
    Decimals = Table.TransformColumnTypes(Headers, {{"Business Area ID", type number}, {"Business Area", type text}}, "en-US"),
    WholeIds = Table.TransformColumnTypes(Decimals, {{"Business Area ID", Int64.Type}})
in
    WholeIds
```

## IT Area

```m
let
    Source = Csv.Document(File.Contents(DataFolder & "IT_Area.csv"), [Delimiter = ",", Encoding = 65001, QuoteStyle = QuoteStyle.Csv]),
    Headers = Table.PromoteHeaders(Source, [PromoteAllScalars = true]),
    Decimals = Table.TransformColumnTypes(Headers, {{"IT Sub Area ID", type number}, {"IT Area", type text}, {"IT Sub Area", type text}}, "en-US"),
    WholeIds = Table.TransformColumnTypes(Decimals, {{"IT Sub Area ID", Int64.Type}})
in
    WholeIds
```

## Scenario

```m
let
    Source = Csv.Document(File.Contents(DataFolder & "Scenario.csv"), [Delimiter = ",", Encoding = 65001, QuoteStyle = QuoteStyle.Csv]),
    Headers = Table.PromoteHeaders(Source, [PromoteAllScalars = true]),
    Decimals = Table.TransformColumnTypes(Headers, {{"Scenario ID", type number}, {"Scenario", type text}, {"ScenarioDescription", type text}}, "en-US"),
    WholeIds = Table.TransformColumnTypes(Decimals, {{"Scenario ID", Int64.Type}})
in
    WholeIds
```

Choose **Close & Apply**. `Fact` should have 166,216 rows.

## Model view

Delete any relationships Power BI guessed, then create these. All are one-to-many, single direction, active.

| One side | Many side |
|---|---|
| Calendar[Date] | Fact[Date] |
| Department[Department] | Fact[Department] |
| Cost Element[Cost Element ID] | Fact[Cost Element ID] |
| Country Region[Country/Region ID] | Fact[Country/Region ID] |
| Business Area[Business Area ID] | Fact[Business Area ID] |
| IT Area[IT Sub Area ID] | Fact[IT Sub Area ID] |
| Scenario[Scenario ID] | Fact[Scenario ID] |

Then:

1. Mark `Calendar` as the date table, using `Date`.
2. Select `Calendar[Month]` and set **Sort by column** to `Month No`.
3. Hide all ID columns, `Fact[Department]`, `Fact[Date]` and `Fact[Value]`.
