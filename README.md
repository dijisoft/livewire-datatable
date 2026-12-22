# livewire-datatable

A customisable datatable for Laravel Livewire: search, filters, sorting, pagination, bulk actions, expandable rows and inline editing, driven by one PHP class per table.

## Requirements

| | |
|---|---|
| PHP | 8.1 or newer |
| Livewire | 4.x |
| `maatwebsite/excel` | 3.1 (exports) |

| Package version | Livewire |
|---|---|
| 3.x | 2 |
| 4.x | 3 |
| 5.x | 4 |

The views are written for the DashLite / Bootstrap 5 markup (`nk-tb-*` classes). Publish them to adapt the markup to another theme.

## Installation

```bash
composer require dijisoft/livewire-datatable
```

The service provider is auto-discovered. Optional publishing:

```bash
php artisan vendor:publish --tag=livewire-datatable-config    # date formats, currency
php artisan vendor:publish --tag=livewire-datatable-views     # the Blade views
php artisan vendor:publish --tag=livewire-datatable-provider  # a provider to customise in the app
```

Config (`livewire-datatable.php`): `date_format` (`d/m/Y`), `datetime_format` (`d/m/Y H:i`), `currency`.

## A first table

```php
namespace App\Http\Livewire;

use App\Models\User;
use Dijisoft\LivewireDatatable\LivewireDatatable;
use Dijisoft\LivewireDatatable\Views\Column;
use Dijisoft\LivewireDatatable\Views\Filter;
use Illuminate\Database\Eloquent\Builder;

class UsersTable extends LivewireDatatable
{
    public $title = 'Users';
    public $defaultSorting = 'id|desc';
    public int $perPage = 25;

    public function query(): Builder
    {
        return User::query();
    }

    public function makeColumns(): array
    {
        return [
            Column::make('Id', 'id')->sortable(),
            Column::make('Name', 'name')->searchable()->sortable(),
            Column::make('E-mail', 'email')->searchable(),
            Column::make('Status', 'active')
                ->format(fn ($value) => $value ? 'Active' : 'Inactive'),
        ];
    }

    public function filters(): array
    {
        return [
            'active' => Filter::make('Status')->select([1 => 'Active', 0 => 'Inactive']),
            'created_at' => Filter::make('Created')->daterange(),
        ];
    }
}
```

```blade
<livewire:users-table />
```

## Columns

`Column::make($label, $column)` then, as needed:

| Method | Effect |
|---|---|
| `sortable($callback = null)` | sortable, optionally with a custom order callback |
| `searchable()` | included in the search box (`like %term%` on the column) |
| `searchable(['name', 'company.name'])` | searches these fields instead; `relation.field` searches a relation |
| `searchable(fn ($query, $search) => ...)` | custom search condition |
| `searchableIf($condition, $params = null)` | searchable only when the condition holds |
| `format(fn ($value, $row) => ...)` | formats the cell. Parameters are matched by name (`$value`, `$row`, `$column`). The result is output as HTML: escape what comes from users |
| `asHtml()` | outputs the value unescaped |
| `view($view, $props = [], $fieldMap = [])` | renders the cell with a Blade view |
| `addClass()`, `addHeaderClass()`, `addColumnClass()`, `addClassCallback()` | CSS classes |
| `hideIf()`, `showIf()`, `hideXs()`, `showXs()` | visibility |
| `editable($field)` | inline editing (see `WithLiveEdit`) |
| `clickable(false)` | the cell does not trigger the row click |

`Column::blank()` gives an empty column. `BooleanColumn`, `DateColumn`, `DateTimeColumn` and `ActionsColumn` are ready-made column types.

## Filters

`filters()` returns `Filter` objects keyed by column. The key is also the query-string key and the column the default condition applies to (`where($key, $value)`, or `whereBetween` on the start and end of the days for a date range).

```php
'type' => Filter::make('Type')->select($options),      // also ->dropdown($options), ->btn($options)
'created_at' => Filter::make('Created')->daterange(),
'owner' => Filter::make('Owner')->select($owners)
    ->callback(fn ($query, $value) => $query->whereRelation('owner', 'id', $value)),
```

Filters and sorts are kept in the URL (`?filters[type]=...`).

## Search

The search box appears when at least one column is searchable. `$searchFilterDebounce` (default `200` ms) delays the request while typing. With the debounce set to `null`, `$searchFilterDefer = true` holds the term until the next request and `$searchFilterLazy = true` sends it when the field loses focus; with none of the three, every keystroke sends a request.

## Pagination

| Property | Default | |
|---|---|---|
| `$perPage` | `10` | rows per page |
| `$perPageAccepted` | `[5, 10, 25, 50, 100]` | choices offered to the user |
| `$perPageAll` | `false` | adds an "all" choice |
| `$paginationEnabled`, `$showPagination` | `true` | |
| `$pageName` (protected) | `'page'` | change it when one page holds several tables |

The current page is Livewire's own paginator state: it survives every request, is written to the URL (`?page=3`) and is read from it on load. The rows-per-page choice is remembered in the session, per page of the app and per table. `resetPage()`, `gotoPage()`, `nextPage()` and `previousPage()` act on the table's `$pageName` by default.

Override `paginationView()` to use another pagination view.

## Bulk actions

The keys are methods of the table, the values their labels:

```php
public array $bulkActions = ['exportSelected' => 'Export (CSV)'];

public function exportSelected()
{
    $ids = $this->selectedKeys();          // or $this->selectedRowsQuery()
    // ...
}
```

`$primaryKey` (default `id`) is the column the checkboxes hold.

## Expandable rows

Set `public string $expandedRowView = 'tables.user-details';` (or call `expandRows($view)`); the view is rendered under a row when its caret is clicked.

## Loading and refreshing

- `public $loader = true;` renders the table empty and loads it when it receives the `readyToLoad` event (useful for tables in tabs).
- The `refreshDatatable` event re-renders the table: `$this->dispatch('refreshDatatable')->to('users-table');`
- `public $refresh = 5000;` polls every five seconds (a number is milliseconds; `'keep-alive'` and `'visible'` map to the Livewire poll modifiers).

## Hooks and options

`onMount()`, `onBoot()`, `getTableRowClass($row)`, `getTableRowUrl($row)`, `rowView()`, `getLayoutData()`.

`$hide` removes parts of the table: `'search'`, `'filters'`, `'filter-pills'`, `'btn-filters'`, `'sorting-pills'`, `'bulk-actions'`, `'create-btn'`, `'import-actions'`, `'pagination'`, `'per-page'`.

## Upgrading

### Livewire 4 (5.0)

This release requires Livewire 4; stay on 4.x for Livewire 3. No change is needed in the tables. What changed in the package:

- The lazy search filter uses `wire:model.live.blur`: on Livewire 4 `wire:model.blur` only syncs the browser state and sends no request.
- The views no longer use a bare `@continue(...)`. Livewire 4 writes a morph marker that closes a block before every `@continue` and `@break`, so a bare `@continue(...)` in a loop leaves a closing marker without its opening one and the DOM morph pairs the filters with the wrong elements. They are written `@if (...) @continue @endif`, which Livewire 4 balances. **If you published the views**, make the same change in your copies of `includes/filters.blade.php` and `includes/filter-pills.blade.php`.
- The views and Blade components are registered in the console too, so `php artisan view:cache` and tests that render a table work without registering them in the app. Remove such a workaround from your app.

### Pagination (this release)

Until now the page was kept in an undeclared `$page` property, which Livewire 2 stored between requests but Livewire 3 and 4 do not: the table went back to page 1 on the next request, "next" always opened page 2, and the page was not in the URL. The table now uses Livewire's paginator state. If a table of yours relied on the old internals:

| Before | Now |
|---|---|
| `$this->page` | `$this->getPage($this->pageName())` |
| `$this->page = 1` | `$this->resetPage()` |
| `setPage($page)` | `gotoPage($page)` (Livewire's `setPage()` takes the page name as second argument) |
| `resolvePage()`, `initializeWithPagination()`, `getQueryString()`, `getPublicPropertiesDefinedBySubClass()` | removed: Livewire does this |

Two fixes come with it:

- The rows-per-page choice is remembered again after a reload. Its session key was built from the Livewire 2 request payload, so it was written under one key and read under another.
- Filters that are sent again unchanged, as the browser's back button does, no longer reset the page.

## License

MIT
