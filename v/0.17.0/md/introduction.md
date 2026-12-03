# Introduction

RustCMS is a Rust framework for admin panels, back-offices and headless CMS
backends. You describe your data in Rust; RustCMS serves an authorized admin
panel and a JSON API for it, compiled into one binary. It takes its ideas from
**Laravel** (applications, service providers, an artisan-like console,
migrations, testing helpers) and **Filament** (resources that describe forms,
tables and actions, rendered as a complete admin panel).

![The posts table of a RustCMS admin panel](https://irisvn.github.io/RustCMS/v/0.17.0/img/introduction/posts-list.webp)

*RBlog, a blog built on RustCMS: the posts table.*

## A resource in a few lines

A resource names a SeaORM entity and declares which columns the panel shows and
how:

```rust [src/admin/resources/post_resource.rs]
fn meta() -> ResourceMeta {
    ResourceMeta::new("Post")
        .title("title")
        .icon("file-text")
        .group("Content")
        .soft_deletes()
        .exportable()
        // Categories edit their posts in their form (a relationship repeater):
        // every write of a post locks its category first.
        .lock_parent("category_id", "categories")
}

fn fields() -> Vec<Field> {
    vec![
        Field::column(post::Column::Title).required().searchable().sortable().max_length(200),
        Field::column(post::Column::Body),
        Field::column(post::Column::CategoryId).belongs_to("categories").filterable(),
        Field::column(post::Column::AuthorId).guarded().readable(|_| true),
        Field::column(post::Column::Published).filterable().sortable(),
        Field::column(post::Column::PublishedAt).sortable().filterable(),
        Field::column(post::Column::Cover).media().accept(&["image/*"]).collection("post-covers"),
        // Rich text that may hold the elements declared in the admin provider.
        Field::column(post::Column::Content)
            .rich_text()
            .nodes(["app.kbd", "app.note_ref"])
            .collection("post-content"),
        Field::column(post::Column::Attributes).key_value().max_items(20).max_length(200),
    ]
}
```

From these declarations RustCMS builds the list (search, filters, sorting,
export), validation, and the permissions `posts.view_any`, `posts.create`, … .
The layout of the form (tabs, the cover picker, the rich-text and key/value
editors) is declared in `form()`:

```rust [src/admin/resources/post_resource.rs]
fn form() -> Form {
    Form::new().schema(components![Tabs::make().schema(components![
        Tab::make("Content").schema(components![
            TextInput::make("title").placeholder("A catchy title"),
            Textarea::make("body"),
            FileUpload::make("cover"),
            RichEditor::make("content"),
        ]),
        Tab::make("Publishing").columns(2).schema(components![
            SelectInput::make("category_id"),
            Toggle::make("published"),
            // Only for published posts: hidden (and not saved) while unpublished.
            DateTimePicker::make("published_at").shown_when(when("published").is_true()),
            // Linked from the form too, not only on the post's page.
            BelongsToManySelect::make("tags"),
        ]),
        Tab::make("Attributes").schema(components![
            KeyValue::make("attributes").help("Extra details shown with the post, e.g. reading_time = 5 min"),
        ]),
    ])])
}
```

Only declared fields the user may read appear in the record data the panel
receives (the record's key is sent beside them), and the panel's own forms
only accept declared fields the user may write. Rules can depend on the user:

```rust
Field::column(post::Column::Published).updatable(|ctx| ctx.can("posts.publish"))
```

![The post form](https://irisvn.github.io/RustCMS/v/0.17.0/img/introduction/post-form.webp)

*RBlog: a post form with publishing sections, a cover-image picker and rich text.*

No Node, PHP or separate frontend is deployed: the panel is built into the
binary. Start with [Installation](https://irisvn.github.io/RustCMS/v/0.17.0/getting-started/installation.html).

## What you get

- **Admin panel**: [resources](https://irisvn.github.io/RustCMS/v/0.17.0/admin/resources.html) with lists (search, filters,
  sorting, [row and bulk actions](https://irisvn.github.io/RustCMS/v/0.17.0/admin/actions.html), count columns) and forms
  (sections, tabs, relationships, file uploads, rich text, key/value inputs,
  number bounds, inputs [shown under conditions](https://irisvn.github.io/RustCMS/v/0.17.0/admin/forms.html#showing-inputs-under-conditions),
  [repeaters](https://irisvn.github.io/RustCMS/v/0.17.0/admin/forms.html#repeaters) of JSON rows or of a relation's records);
  view pages with [infolists](https://irisvn.github.io/RustCMS/v/0.17.0/admin/infolists.html) and computed values; soft deletes;
  has-many and belongs-to-many [relationships](https://irisvn.github.io/RustCMS/v/0.17.0/admin/relationships.html);
  [custom field widgets](https://irisvn.github.io/RustCMS/v/0.17.0/admin/custom-fields.html);
  [dashboard widgets](https://irisvn.github.io/RustCMS/v/0.17.0/admin/dashboard.html);
  [CSV import and export](https://irisvn.github.io/RustCMS/v/0.17.0/admin/import-export.html); a
  [media library](https://irisvn.github.io/RustCMS/v/0.17.0/admin/media.html); [settings](https://irisvn.github.io/RustCMS/v/0.17.0/admin/settings.html) edited in the
  panel; users, roles and account pages, with a Roles page you can organize
  ([Users & roles](https://irisvn.github.io/RustCMS/v/0.17.0/admin/users-roles.html)); English and Vietnamese
  ([Languages](https://irisvn.github.io/RustCMS/v/0.17.0/admin/i18n.html)).
- **Your own screens in the panel**: [custom pages and slots](https://irisvn.github.io/RustCMS/v/0.17.0/admin/customizing.html)
  from HTML templates, a theme and runtime branding,
  [React pages](https://irisvn.github.io/RustCMS/v/0.17.0/admin/react-pages.html), [JSON routes on the admin session](https://irisvn.github.io/RustCMS/v/0.17.0/admin/admin-routes.html),
  and [realtime](https://irisvn.github.io/RustCMS/v/0.17.0/admin/realtime.html) event streams and WebSockets.
- **Security by default**: everything is denied until a permission grants it.
  The panel's resource operations (lists, forms, relationships, exports,
  actions) enforce resource and record authorization,
  [scopes](https://irisvn.github.io/RustCMS/v/0.17.0/admin/authorization.html) (tenancy, ownership) and the field
  restrictions you configure, on the server. Custom action handlers and your
  own API handlers write with your code: they must enforce their own field
  and business rules. Admin sessions with CSRF and origin checks; API tokens
  and JWT with immediate revocation; rate limits
  ([Authentication](https://irisvn.github.io/RustCMS/v/0.17.0/security/authentication.html)).
- **Application layer**: typed [configuration](https://irisvn.github.io/RustCMS/v/0.17.0/getting-started/configuration.html),
  [service providers and a container](https://irisvn.github.io/RustCMS/v/0.17.0/architecture/providers.html), an HTTP stack
  with limits on body size and time, JSON APIs where every route declares its
  access ([Routing](https://irisvn.github.io/RustCMS/v/0.17.0/basics/routing.html)), validation and pagination; SQLite,
  PostgreSQL and MySQL; [file storage](https://irisvn.github.io/RustCMS/v/0.17.0/digging-deeper/storage.html) on disk or
  S3-compatible; [several instances](https://irisvn.github.io/RustCMS/v/0.17.0/digging-deeper/instances.html) with Redis.
- **Background work and records**: [queues and jobs](https://irisvn.github.io/RustCMS/v/0.17.0/digging-deeper/queues.html)
  and [schedules](https://irisvn.github.io/RustCMS/v/0.17.0/digging-deeper/scheduling.html), each with its page under
  System; [mail](https://irisvn.github.io/RustCMS/v/0.17.0/digging-deeper/mail.html); an
  [audit log](https://irisvn.github.io/RustCMS/v/0.17.0/digging-deeper/audit-log.html) of the changes made through the
  panel (on by default per resource; writes from your API, jobs and services
  are recorded when your code records them); and
  [encrypted columns](https://irisvn.github.io/RustCMS/v/0.17.0/digging-deeper/encryption.html) for your secrets.
- **Tooling**: `rustcms new`, generators (`make:model`, `make:resource`,
  `make:api`, `make:page`, …), `rustcms serve --watch`
  ([rebuilds on changes](https://irisvn.github.io/RustCMS/v/0.17.0/getting-started/installation.html#rebuilding-on-changes)), migrations, and a [testing kit](https://irisvn.github.io/RustCMS/v/0.17.0/basics/testing.html)
  that runs every database test on SQLite, and on PostgreSQL and MySQL when
  `RUSTCMS_TEST_PG` / `RUSTCMS_TEST_MYSQL` name a server.

![The dashboard of the admin panel](https://irisvn.github.io/RustCMS/v/0.17.0/img/introduction/dashboard.webp)

*The demo application: a dashboard with a stat, a chart and the latest posts.*

## Coming from Laravel and Filament

| Laravel / Filament | RustCMS |
|---|---|
| `laravel new` | `rustcms new` |
| `php artisan …` | `rustcms …` (or `cargo run -- …`, or your app's binary) |
| `config/*.php` + `.env` | `config/*.toml` + `.env` |
| Service providers, container | `ServiceProvider` (`register` / `boot`), `AppBuilder::bind`, `Inject<T>` |
| Routes, controllers, form requests, API resources | `ApiRoutes` + handlers, `Validated<T>`, JSON structs |
| Eloquent models, migrations | SeaORM entities, migrations (`make:model`, `make:migration`) |
| Gates, policies, Spatie permissions | `Gate`, `Policy`, roles and permissions per guard |
| Filament resources, forms, tables, actions | `Resource`, `Form`, `Table`, `Action` |
| Filament relation managers | `Relation::has_many`, `Relation::belongs_to_many` (and `BelongsToManySelect`) |
| Filament `->visible(fn …)`, `Repeater`, infolists | `.shown_when(when(…))`, `Repeater::make(…)` (`.relationship(…)`), `infolist()` |
| `php artisan serve` with a file watcher | `rustcms serve --watch` |
| Filament custom pages | `make:page`: an HTML template, a script or a React component |
| Scheduler (`schedule:run`) | `AppBuilder::schedule`, run by `serve` |
| `Illuminate\Testing` | `rustcms-testing` (`TestApp`, `db_test!`, factories) |

## Status

RustCMS is pre-1.0: APIs may change between minor versions; the
[upgrade guide](https://irisvn.github.io/RustCMS/v/0.17.0/upgrade.html) lists what to change. See
[Limitations](https://irisvn.github.io/RustCMS/v/0.17.0/reference/limitations.html) for what is not supported yet.

## Related pages

- [Installation](https://irisvn.github.io/RustCMS/v/0.17.0/getting-started/installation.html)
- [Directory structure](https://irisvn.github.io/RustCMS/v/0.17.0/getting-started/directory-structure.html)
- [Resources](https://irisvn.github.io/RustCMS/v/0.17.0/admin/resources.html)
- [Authorization](https://irisvn.github.io/RustCMS/v/0.17.0/admin/authorization.html)
