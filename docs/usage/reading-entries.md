# Reading entries

There are three ways to read: `get()` fetches one entry by id, `getMany()` fetches several at once, and `read()` returns a filtered, sorted, paginated page. Both are tenant-isolated on every query, and both read a field from its indexed slot when it has one and from the JSON payload otherwise, so a field without a slot still comes back. If you have a query of your own and want to filter its rows by StarDust fields, see [Filtering a query of your own](#filtering-a-query-of-your-own).

## Reading one entry with get()

```php
$entry = $engine->get(tenantId: 42, entryId: $someEntryId);

$entry?->id;
$entry?->fields;     // field name => value
$entry?->createdAt;
```

`get()` returns `null` when the entry does not exist for this tenant, or has been soft-deleted. An entry that belongs to another tenant is indistinguishable from one that does not exist.

## Reading several entries with getMany()

```php
$entries = $engine->getMany(tenantId: 42, entryIds: [$firstId, $secondId, $thirdId]);
// array<int, Entry>, keyed by entry id, in the order the ids were given

$name = $entries[$secondId]->fields['name'] ?? null;
```

Use it when you already hold a list of ids, such as the entries a relation field points at. It sends one statement however long the list is, where a loop of `get()` calls sends one for each id.

Each entry is the one `get()` returns. An id that does not exist, belongs to another tenant or has been soft-deleted is left out of the result, so look entries up by id and expect some to be missing. A repeated id comes back once. The ids may belong to different models, and a model that is being deleted contributes nothing.

A call takes at most 1000 ids, counted on the list as you pass it, repeats included. A longer list raises `TooManyEntryIdsException` before any statement is sent. An element that is not an integer raises `InvalidArgumentException`, so cast ids that arrive as strings first. An empty list returns an empty array without touching the database.

A custom search driver does not have to change. One that does not implement `StarDust\Search\BatchPointReadInterface` is asked for each distinct id with its own `get()`, and only the cost differs. See [Custom search drivers](/extending/custom-search-drivers).

## Querying with read()

`read()` takes an `EntryQuery` and returns an `EntryPage`:

```php
use StarDust\Filter\Ast\LeafNode;
use StarDust\Read\EntryQuery;

$page = $engine->read(new EntryQuery(
    tenantId:     42,
    modelId:      $modelId,
    filter:       LeafNode::local('name', 'eq', 'Acme'),
    selectFields: ['name', 'employees'],
    pageSize:     100,
));

$page->rows;        // list<Entry>
$page->nextCursor;  // Cursor|null; null means this was the last page
$page->pageSize;    // the requested page size
```

| `EntryQuery` argument | Meaning |
| :-- | :-- |
| `filter` | A filter tree, or omit it to match every entry in the model. |
| `selectFields` | The field names to populate on each row. Omit it for every registered field. |
| `pageSize` | Rows per page, from 1 to 1 000. The default is 100. |
| `cursor` | The `nextCursor` of the previous page. |
| `sort` | A `SortSpec`. See [Sorting](#sorting). |

Filters are trees. Leaves carry an operator, a field and a value, and `AndNode`, `OrNode` and `NotNode` compose them:

```php
use StarDust\Filter\Ast\AndNode;
use StarDust\Filter\Ast\NotNode;
use StarDust\Filter\Ast\OrNode;

$filter = new AndNode([
    new OrNode([
        LeafNode::local('region', 'eq', 'eu'),
        LeafNode::local('region', 'eq', 'us'),
    ]),
    new NotNode(LeafNode::local('status', 'eq', 'archived')),
]);
```

A tree made only of ANDs runs as indexed joins. A tree containing OR or NOT switches to a different execution shape automatically, with no change on your side. The operators are listed in [The QueryFilter wire format](/usage/query-filter#operators), and [Searching](/usage/searching) covers building filters from JSON.

**A filter on a field that is unknown, not filterable or not yet indexed is rejected before any SQL runs**, with a typed exception. See [Filterable vs. indexed](/concepts/filterable-vs-indexed).

### What a filter costs

The page you get back is always at most `pageSize` entries, but how much work the database does to find it depends on the filter. An equality on an integer, numeric or datetime field finds its page by walking that field's index in entry order, so it examines about one page of rows however many entries match. An equality on a text field does the same on a page created since text fields began to be indexed through a computed key (see the <Term id="slot">slot</Term> entry), and on an older page it may have to examine every matching entry.

Join an equality to other conditions with `and` and the work stays in proportion to what that one equality matches. The read starts from the first equality on an integer, numeric or datetime field, in the order you wrote the filter, and uses a text equality only when the filter has none of those. So write the most selective one first. In a test on 200 000 entries, an equality matching 50 008 of them written before one matching 10 made the read examine 150 025 rows, and with the two swapped it examined 31.

A range such as `gt` or `between`, a text prefix, an `in` list, or anything containing `or` or `not` may have to examine every matching entry to produce one page, so its cost grows with the size of the match set. On a page with computed keys, a text prefix or range bound narrows the index for its first 16 Latin letters, or about 8 CJK characters. On a column where every value starts with the same longer text, such as the URLs of one site, a longer bound cannot narrow the index and the read may examine every entry of the tenant. Pages created earlier index the first 766 characters of each value instead, and are not altered.

## Cursor pagination

Pages are walked with an opaque <Term id="cursor">cursor</Term>. Pass each page's `nextCursor` back in to get the next page, and stop when it is `null`:

```php
$cursor = null;
do {
    $page = $engine->read(new EntryQuery(
        tenantId:     42,
        modelId:      $modelId,
        filter:       $filter,
        selectFields: ['name', 'employees'],
        pageSize:     100,
        cursor:       $cursor,
    ));

    foreach ($page->rows as $entry) {
        // ... use $entry
    }

    $cursor = $page->nextCursor;
} while ($cursor !== null);
```

Two rules matter here:

- **Treat the cursor as opaque.** Pass it back unchanged and never inspect or build one.
- **A cursor marks a position, not a query.** Send the same filter, `selectFields` and page size with every page. A changed sort is refused outright, but a missing or altered filter is *not*: the pages after the first silently come back unfiltered, or filtered differently. Keep the query object and vary only the cursor.

### Why there are no page numbers or totals

There is deliberately no offset and no total count. Both would force the database to read the entire matching set, so a query that is quick today would slow down purely because the tenant grew. Each read costs two bounded queries no matter how large the tenant is: one finds the ids for a single page, and one fetches the rows for just those ids.

The trade-offs for your UI:

- Infinite scroll and a Next button work naturally.
- A Back button means holding on to the cursors you have already used.
- "Page 7 of 214", jumping to an arbitrary page and "showing 1 to 20 of 4 310" cannot be served.

If you need totals or page numbers, a custom [search driver](/extending/custom-search-drivers) backed by an external index can supply them.

## Sorting

Reads come back in insertion order (entry id ascending) unless you say otherwise. Pass a `SortSpec` to change that:

```php
use StarDust\Read\EntryQuery;
use StarDust\Read\NullPlacement;
use StarDust\Read\SortDirection;
use StarDust\Read\SortSpec;

// Newest first: the common case, and the cheapest.
$page = $engine->read(new EntryQuery(
    tenantId: 42,
    modelId:  $modelId,
    sort:     SortSpec::byId(SortDirection::Desc),
));

SortSpec::byCreatedAt(SortDirection::Desc);
SortSpec::byField('title');                        // ascending
SortSpec::byField('price', SortDirection::Desc);

// Entries with no value for the field come first when ascending and last
// when descending. NullPlacement puts them at the other end.
SortSpec::byField('price', SortDirection::Asc, NullPlacement::Last);
```

Sorting composes with filters and with cursor pagination. Keep passing `nextCursor` back, together with the same filter and sort. You can sort by **one key only**. Sorting by two fields at once is not supported.

### Sort targets

You can sort by entry id, by creation time, or by one of your own fields. A field must be filterable **and** have a live slot, the same requirement filtering has. Sorting on anything else raises `FieldNotSortableException`, and on an unregistered name `UnknownFieldException`. `describeModel()` tells you which fields qualify right now through `ModelDescription::indexedFields()`.

Entries with no value for the sort field are never dropped from the page. They sort first when ascending and last when descending, unless you pass a `NullPlacement` to put them at the other end. Among themselves they follow entry id in the direction of the sort.

### What a field sort costs

Sorting by entry id or by creation time walks an existing index and costs nothing extra at any page depth. **Sorting by one of your own fields makes the database order the whole matching set on every page.** It is still bounded, and still two queries, but it is measurably more expensive on large models. Prefer the built-in orderings when either will do.

### Sorts and cursors

A cursor belongs to the ordering that produced it. Change the sort key, its direction or its null placement and the old cursor is refused with `InvalidCursorException`, so start again from the first page. That is a guard, not a limitation to work around: reusing the cursor would silently walk a different sequence.

On MariaDB, a field sort orders supplementary-plane characters, mostly emoji and well outside everyday text, at the opposite end from MySQL. Every other comparison, and ordinary text in any language, sorts identically on both engines.

## Filtering a query of your own

`entryIdSubquery()` is for an application that keeps its own table with a column holding an entry id, such as a `products` table whose rows each point at a StarDust entry. It compiles a filter to SQL that selects the ids of the matching entries, and your own query places that SQL inside `WHERE ... IN (...)`. Your query then decides the order, the page size and the other columns, and StarDust only answers which entries match.

```php
use StarDust\Filter\Ast\AndNode;
use StarDust\Filter\Ast\LeafNode;

$fragment = $engine->entryIdSubquery(
    tenantId: 42,
    modelId:  $modelId,
    filter:   new AndNode([
        LeafNode::local('status', 'eq', 'active'),
        LeafNode::local('employees', 'gt', 100),
    ]),
);

// $fragment->sql       selects entry_data.id, with positional placeholders
// $fragment->bindings  the values for those placeholders, in order
$stmt = $pdo->prepare(
    'SELECT products.sku FROM products'
    . ' WHERE products.entry_id IN (' . $fragment->sql . ')'
    . ' ORDER BY products.id LIMIT 20'
);
$stmt->execute($fragment->bindings);
```

The placeholders are positional, so when your own query has placeholders too, the values go in the order the question marks appear in the finished statement. A filter that arrives as JSON goes through the decoder first, as described in [Accepting filters as JSON](/usage/searching#accepting-filters-as-json). Passing `null` as the filter matches every entry of the model that has not been deleted.

The filter goes through the same pre-flight as `search()`. A filter on an unknown field raises `UnknownFieldException`, and a filter on a field that is not filterable or not indexed yet raises `FieldNotFilterableException`, in both cases before any SQL is built. A tenant id that is not a positive integer raises `InvalidTenantIdException`. The fragment only ever matches entries of the tenant and model you named, and never a soft-deleted entry.

Four things to know before you use it.

- The fragment names StarDust's own tables, with the table prefix applied if you set one, so the query that holds it has to run against the same database.
- It has no order and no limit, so what it costs depends on your query and on how many entries match. The bounded read described above does not apply to it.
- Compile one for each query. The fragment begins with a check against the schema version it was compiled at, so once the registry changes, for example when a field is added or a page is provisioned, a fragment you kept matches nothing. You get an empty result instead of values read from a slot that now belongs to another field.
- It always reads the built-in slot pages, so a custom search driver set in `Config` is not consulted. A model that is being deleted matches nothing.

### Choosing a plan

The fourth argument is a `StarDust\Search\Mysql\SubqueryPlan`, which tells MySQL how to run the subquery inside your query.

```php
use StarDust\Search\Mysql\SubqueryPlan;

$fragment = $engine->entryIdSubquery(
    tenantId: 42,
    modelId:  $modelId,
    filter:   LeafNode::local('employees', 'gt', 100),
    plan:     SubqueryPlan::HostDrives,
);
```

`SubqueryPlan::Optimizer` is the default and adds nothing, so MySQL chooses. For a selective filter that is the fast plan, because it starts from the field's index. For a filter that matches most entries it reads and sorts every match before your `LIMIT` applies.

`SubqueryPlan::HostDrives` adds the hint `/*+ NO_SEMIJOIN() */`, so your query reads its own rows in its own order and checks each one against the subquery. A query that walks an index in its `ORDER BY` then stops at its `LIMIT`. In one measurement on MySQL 8.0 with 20,000 entries and one host row for each, a range matching 90% of them under `ORDER BY id LIMIT 20` took 53 ms with the default and 0.2 ms with `HostDrives`. The cost is a few milliseconds more for a selective filter, and a slower query when yours has to read all its rows anyway, so choose it for a broad filter in a query with an indexed order and a `LIMIT`.

The hint is MySQL syntax. MariaDB 10.11 reads it as a comment and plans the subquery exactly as under `Optimizer`, so on MariaDB the choice makes no difference.

## The schema-version cache

Every read needs the model's schema: which fields exist and which have a live slot. To avoid loading it on every call, the read path keeps an in-process cache and checks a single schema-version counter to know whether it is still fresh. The check is cheap and designed to be sub-millisecond.

What that means for you:

- **Schema changes are picked up automatically.** When you or a daemon change the schema, the counter moves and the next read refreshes its cache. You never restart your application for it. A refresh is logged as a `cache_miss` event, which is expected after a schema change and no cause for alarm.
- **The cache is per process.** Each PHP-FPM worker or CLI process holds its own and refreshes independently.
- **A long-running process needs no special handling.** A daemon or a queue worker sees schema changes on its next read like any other process.

## The first read in a process

A `StarDust` object that has not read a model yet loads the model's schema first, and keeps it for as long as the object lives. In a long-running process that happens once. In a process that starts for every request, such as PHP-FPM building a `StarDust` object per request, each request pays for it on its first read of each model, because nothing in the engine keeps the schema between processes.

On that first read, a point read sends two statements, the entry and one for the model's fields, slots and pages. A batch read of ids sends the same two, with one more of the second kind for each further model among the ids. A filtered read sends four, which are the schema version check, that same statement for the model, and the two queries that find and fetch the page. A filter with an equality on an integer, numeric or datetime field, or with any text condition, also reads the table definitions of the model's pages from `information_schema`, one query for their indexes and, for a text condition on a page indexed through a computed key, one for the key columns.
