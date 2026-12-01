# Building Forms with `$core->site->form()`

`$core->site->form()` renders a **complete, ready-to-submit `<form>`** from a typed
array of field definitions. It is the workhorse for the simple, horizontal
"label on the left, control on the right" forms the platform uses everywhere — edit and
add screens, per-section settings, small confirmations, download/action buttons. You
describe *what* fields exist; the builder emits the markup, lays it out on the Bootstrap
grid, and auto-connects the assets each field needs (select2, WYSIWYG, CodeMirror, file
upload). Its twin [`$core->site->modalform()`](#modal-windows-modalform) renders the same
field array as the inside of a modal window.

It is by far the most common way to build a form in AlterCPA, in Lite and Pro alike. This
guide catalogs the patterns.

> Both builders and their templates are the same in AlterCPA Lite and Pro. Updating an older
> hack? Start with [Upgrading old forms](#upgrading-old-forms).

## What `form()` is — and is not

- It is a **pure UI renderer** over an array. It has **no connection to the database** and
  no knowledge of any table. The field `name`s are just the POST keys *you* choose; you read
  them back from `$core->post` and map them to storage **by hand**. It is used constantly for
  CRUD, but the binding between a field and a column is entirely your code — there is no ORM,
  no schema binding, no auto-save. The same form can write to one table, many tables, a config
  blob, a file, or nothing at all.
- It queues the whole `<form>…</form>` block for output (it calls `$core->tpl->output()`
  itself), in call order with the rest of the page. You do **not** queue a body template
  yourself — `form()` *is* the body.
- It **escapes nothing** — see [Values are printed as given](#values-are-printed-as-given).
- Use it for **simple forms**. When you need multiple columns, a table inside the form,
  field-by-field live save, or a bespoke layout, hand-lay a grid template instead — see
  [Multi-column forms](hack-tpl-patterns.md#10-multi-column-forms). Both share the same class
  vocabulary, so you can start with `form()` and graduate later without a visual break.

---

## The signature

```php
$core->site->form( $name, $action, $title, $fields, $button = false );
```

| Arg | Meaning |
|-----|---------|
| `$name` | Short slug of letters, digits, `-` and `_` (`edit`, `news`, `gang`, `set`). Becomes the `<form id>`/`name`, the field id prefix `form_<name>_<field>` and the **template part name**, so it must be unique among the forms and template parts of the page (not `header`, `footer` or your own `body`). It is *not* the URL. |
| `$action` | The POST target, built with `$core->u( … )`. Almost always encodes an `action=<verb>` that the surrounding module dispatches on (see the page pattern below). |
| `$title` | The box header title (a `lang` string). Pass `false` to omit the header — do that when `pt()` already set the page `<h1>`, or the form is embedded. |
| `$fields` | Array of field-definition arrays (the body of the form). Detailed below. |
| `$button` | Submit button(s). `false` → a single **Save** button (caption `$core->lang['save']`); a string → a single submit with that caption; an array → your own [button list](#buttons-the-submit-row). |

For a language key that may be missing, copy the array first — `$lang = $core->lang;` then
`$lang['x'] ?? false`. `$core->lang` is a magic getter: `??`, `isset()` or `empty()` straight
on `$core->lang['x']` can report an existing key as missing.

---

## The page pattern: one function, both directions

The idiom is a single module function that **both processes the submission and renders the
form**. The router switches on `$core->app->action`; a matching case reads `$core->post`,
does whatever persistence you want, and redirects; when no action matches, the form is drawn.
Add and edit share the function, split by an id.

```php
function hack_widget_edit( $core, $id = false ) {

	$id = (int) $id;

	// --- Handle the submission -------------------------------------------
	switch ( $core->app->action ) {

		case 'edit':
		// Map POST -> whatever storage you like. This mapping is entirely manual;
		// form() knows nothing about DB_WIDGET or these column names.
		$data = [
			'widget_name'	=> $core->text->line( $core->post['name'] ?? '' ),
			'widget_url'	=> $core->text->url( $core->post['url'] ?? '' ) ?: '',
			'widget_count'	=> (int) ( $core->post['count'] ?? 0 ),
			'widget_status'	=> empty( $core->post['status'] ) ? 0 : 1,
			'widget_descr'	=> $core->text->mcode( $core->post['descr'] ?? '' ),
		];
		if ( $id )	$ok = $core->db->edit( DB_WIDGET, $data, [ 'widget_id' => $id ] );
		else		$ok = $core->db->add( DB_WIDGET, $data );
		$core->go( $core->u( 'widgets', 'message=' . ( $ok ? 'ok' : 'error' ) ) );

	}

	// --- Flash messages from the redirect --------------------------------
	switch ( $core->app->message ) {
		case 'ok':		$core->site->info( 'ok', 'done_basic' ); break;
		case 'error':	$core->site->info( 'error', 'error_basic' ); break;
	}

	// --- Build the form --------------------------------------------------
	if ( $id ) {
		$title = $core->lang['widget_edit'];
		$url   = $core->u( "widgets/$id", 'action=edit' );
		$d     = $core->db->row( "SELECT * FROM ".DB_WIDGET." WHERE widget_id = '$id' LIMIT 1" );
	} else {
		$title = $core->lang['widget_add'];
		$url   = $core->u( 'widgets', 'action=edit' );
		$d     = [ 'widget_status' => 1 ];   // sensible defaults for a new row
	}

	$field = [
		[ 'type' => 'text',     'name' => 'name',   'head' => $core->lang['name'],   'value' => $d['widget_name']  ?? '', 'req' => true ],
		[ 'type' => 'text',     'name' => 'url',    'head' => $core->lang['url'],    'value' => htmlspecialchars( $d['widget_url'] ?? '' ) ],
		[ 'type' => 'number',   'name' => 'count',  'head' => $core->lang['count'],  'value' => $d['widget_count'] ?? 0, 'min' => 0 ],
		[ 'type' => 'checkbox', 'name' => 'status', 'head' => $core->lang['active'], 'checked' => $d['widget_status'] ?? false ],
		[ 'type' => 'mces',     'name' => 'descr',  'head' => $core->lang['descr'],  'value' => htmlspecialchars( $d['widget_descr'] ?? '' ) ],
	];

	// --- Render ----------------------------------------------------------
	$core->site->bc( $core->lang['widgets'], $core->u( 'widgets' ) );
	$core->site->pt( $title );
	$core->site->header();
	$core->site->form( 'edit', $url, false, $field );   // title=false: pt() set the heading
	$core->site->footer();
	$core->stop();

}
```

What to carry away:

- **`$action` is a verb.** The form posts back to the same page with `action=edit`; the
  `switch` at the top catches it. Adding and editing reuse one verb, split by `$id`. Cases
  usually have **no `break`** — each ends in `$core->go()` (which redirects and exits), so
  fall-through never happens.
- **The POST→storage map is yours.** Read every value through the right `$core->text`
  sanitizer (`line`, `url`, `mcode`, `email`, casts, `empty() ? 0 : 1`) — never store
  `$core->post` raw, and expect a key to be absent. See [Text processing](hack-text.md).
- **Redirect, then flash** (Post/Redirect/Get). On success *and* failure call `$core->go()`
  with a `message=…` query; the reload turns it into a `$core->site->info()` banner, so a
  refresh never re-submits.
- **Prefill with `?? ''`.** In add mode `$d` is a small defaults array, so every field falls
  back cleanly.
- **Standard chrome.** `bc()` / `pt()` / `header()` … `footer()` / `stop()` wrap the form;
  `form()` is the only body call. For a form loaded into a window without that chrome use
  [`modalform()`](#modal-windows-modalform). See [Site elements](hack-site.md).

### Render and handle can be two functions

In hacks the two halves are often **separate functions wired to separate routing hooks** —
one builds `$field` + calls `form()`, another reads `$core->post` and redirects. Typically
`hack_<name>_form_admin` (render) and `hack_<name>_save_admin`
(handle) are called by dispatcher functions, which `start.php` connects via
`$core->handle('footer', …)` and `$core->handle('actions', …)`. The dispatchers check
`$core->app->div` and call the named function; the save one checks `$core->app->action` too.
Mind the [asset limit of the `footer` hook](#assets-are-automatic). See [Modules](hack-mod.md).

---

## The field array

`$fields` is an ordered list. Each entry is an associative array whose `type` selects the
control; the remaining keys configure it. Entries render top-to-bottom, so array order *is*
visual order.

```php
[ 'type' => 'text', 'name' => 'name', 'head' => $core->lang['name'], 'value' => $d['name'] ?? '', 'req' => true ]
```

Entries dropped **before** rendering:

- A **falsy entry** (`false`, `null`, `[]`) or one without a `type` — handy for conditional
  fields: `$upd ? [ 'type' => 'head', … ] : null`.
- An entry with a truthy **`skip`**. Use it to hide a field by condition while keeping the
  array readable: `'skip' => empty( $d['image'] )`.

### Field types

Grouped by how often real code uses them. A type that is not listed here (there is no
`color`) renders nothing.
The input types take `name`, `head`, `value` and `descr`, plus the keys in the last column;
any other key is ignored.

**Layout / static (no input):**

| `type` | Renders | Keys |
|--------|---------|------|
| `head` | `<h4>` section heading — segments a long form | `value` = heading text |
| `line` | `<p>` help/intro paragraph | `value` = text (often `$core->text->lines(...)`) |
| `hidden` | `<input type=hidden>` | `name`, `value` |

**Text family:**

| `type` | Renders | Keys |
|--------|---------|------|
| `text` | Single-line text input | `req`, `ro`, `ph`, `length` |
| `email` | `<input type=email>` | `req`, `ro`, `ph`, `length` |
| `pass` | `<input type=password>` | `req`, `ro`, `ph`, `length` |
| `number` | `<input type=number>` | `req`, `ro`, `ph`, `min`, `max`, `step` |
| `textarea` | Multi-line textarea | `req`, `ro`, `ph`, `length`, `rows` |

**Choice / boolean:**

| `type` | Renders | Keys |
|--------|---------|------|
| `checkbox` / `vcheckbox` | One checkbox + bold caption (`vcheckbox` is an exact alias) | `checked` (truthy = pre-checked), `value` (submitted value), `req` |
| `select` | Dropdown | `options`, `value`, `s2` (searchable), `req` |
| `mselect` | Multi-select (select2) | `options`, `value` (array or CSV), `raw`, `req` |
| `radio` | Stacked radios | `options`, `value`, `req` |
| `radioline` | Inline radios | `options`, `value`, `req` |

**Dates:**

| `type` | Renders | Keys |
|--------|---------|------|
| `date` | `<input type=date>` (native browser picker); `value` is `Y-m-d` | `req`, `ro`, `ph` |
| `datetime` | `<input type=datetime-local>`; `value` is `Y-m-d\TH:i` | `req`, `ro`, `ph` |

**Files & rich editors:**

| `type` | Renders | Keys |
|--------|---------|------|
| `file` | File upload (auto-sets `multipart/form-data`); no `value` | `req` |
| `mces` | Simple WYSIWYG (Summernote) | — |
| `mcea` | Advanced WYSIWYG (Summernote) | — |
| `code` | CodeMirror editor (auto-sizes to content) | `lang`, `mime` (editor mode) |
| `button` | An **action link** styled as a button (`<a>`, GET — not a submit) | `value` (href URL), `text` (caption), `confirm` (JS prompt) |

### What the keys do

| Key | Effect |
|-----|--------|
| `name` | The `name="…"` attribute — the POST key you read back. `action` and `message` are reserved: such a POST field overrides the router's value from the URL (`message` only in Lite). |
| `head` | Label to the left of the control; for a checkbox, the caption beside the box. |
| `value` | Current value (pre-fill). |
| `descr` | Grey help note under the control. |
| `req` | HTML5 `required` (browser-side validation, no visual asterisk). On a `select` it refuses only a first option keyed `''`, not `0`. |
| `ro` | `readonly`. |
| `ph` | `placeholder`. |
| `length` | `maxlength`. |
| `rows` | Height of a `textarea`. |
| `min`, `max`, `step` | Number bounds. `0` is a bound like any other: `'min' => 0` refuses negatives. The browser accepts whole steps only unless told otherwise — give decimals `'step' => 0.01`. |
| `skip` | Omit this entry. |

### Values are printed as given

The builder escapes nothing: `$title`, `value`, `head`, `descr`, `ph` and option labels go
into the markup verbatim. Text that came in through `$core->text->line()` already holds its
quotes as entities and carries no tags — pass it as it is (escaping it again shows the
entities). Everything else — URLs, source code, editor HTML, request data, answers of
external services — goes through `htmlspecialchars()`.

Request values (`$core->get`, `post`, `server` and the like) arrive **`addslashes()`-escaped**,
ready for SQL only, and `line()` keeps the backslashes. Apply `stripslashes()` before
redisplaying one and before storing it any other way — the settings array, a config block, a
file, an array you encode into a column (encode that one with `xxend()`: the database writes do
not escape). Never strip a value that goes straight into a query.

---

## Choices in depth: `select`, `radio`, `radioline`, `mselect`

All four take their choices from **`options`**, a `value => label` map, and the current
selection from **`value`**. Without an array in `options` the control has no choices.

```php
[ 'type' => 'select', 'name' => 'status', 'head' => $core->lang['status'],
  'options' => $core->lang['widget_status'],   // e.g. [ 0 => 'Off', 1 => 'On' ]
  'value'   => $d['widget_status'] ?? 0 ],
```

Single choice compares loosely (`==`), so integer keys match string values from the database
or POST. Hence:

- with no `value`, an option keyed `0` or `''` comes up selected;
- cast a boolean to `(int)` — `true` matches every non-empty key;
- with string keys never pass the integer `0`: on PHP 7 it equals every non-numeric string.

`options` most often comes straight from a `lang` array or a helper (`$core->set->names(...)`,
`$core->currency->codes`, `$core->lang['country']`). A common touch is a leading
**em-dash "none" option**: `[ '' => '&mdash;' ] + $list` or `[ 0 => '&mdash;' ] + $list`.

Add **`'s2' => true`** to turn a long `select` into a searchable select2 box:

```php
[ 'type' => 'select', 's2' => 1, 'name' => 'flow', 'head' => $core->lang['flow'],
  'options' => $flows, 'value' => $d['flow'] ?? 0 ],
```

**`mselect`** is the multi-value variant (always select2). Its `value` is an array **or** a
comma-separated string (DB columns are usually stored as CSV, so a string is the common
case). `0` is a choice like any other, so pass `''` or `[]` for "nothing selected"; with
string keys keep the integer `0` out of the array, which on PHP 7 matches them all. It
submits as `name[]` (do not add the brackets yourself) and posts **no key at all** when
nothing is selected.

```php
[ 'type' => 'mselect', 'name' => 'country', 'head' => $core->lang['geo'],
  'options' => $core->lang['country'],               // value => label
  'value'   => $offer['offer_country'] ?? '' ],      // "RU,UA,KZ" or [ 'RU', 'UA' ]
```

Add **`'raw' => 1`** for free-tag entry — a toggle button swaps the list for a text box, so
the user can type comma-separated values not in `options`. After the toggle the browser posts
one **string** under `name` instead of an array, so accept both:

```php
$list = $core->post['country'] ?? '';
if (is_array( $list )) $list = implode( ',', $list );
$country = $core->text->line( $list );     // for SQL; any other storage: stripslashes( $country )
// for lists of ids, $core->text->intline() takes both shapes
```

---

## Checkboxes and checkbox groups

A single checkbox: `checked` (any truthy value) pre-checks it; read it back with a truthiness
test — an unticked box posts nothing.

```php
// build:  'checked' => $d['widget_status'] ?? false
// save:   'widget_status' => empty( $core->post['status'] ) ? 0 : 1
```

`value` is what a ticked box posts. Keep it non-empty: for `0`, `'0'` or `''` the attribute
is left out and the box posts `on`.

A **group** that submits into one array: give every box the same `name="key[]"` and a distinct
`value`. A flag matrix built entirely in a loop:

```php
$lang  = $core->lang;
$field = [[ 'type' => 'line', 'value' => $lang['myhack_edit'] ]];
foreach ( $group as $g => $title ) {
	if (empty( $lang["myhack_$g"] )) continue;                // skip an empty section
	$field[] = [ 'type' => 'head', 'value' => $title ];       // section divider
	foreach ( $lang["myhack_$g"] as $k => $v ) {
		$active = in_array( $k, $cc );
		$field[] = [ 'type' => 'checkbox', 'name' => 'basic[]', // shared name[]
		             'head' => $v, 'value' => $k, 'checked' => $active ];
	}
}

// read back for the settings array: line() keeps a key like offer/* whole (link() does not)
$list = [];
$basic = $core->post['basic'] ?? [];
if (is_array( $basic )) foreach ( $basic as $k ) $list[] = stripslashes( $core->text->line( $k ) );
```

For an **indexed** group (one value per id), use `name="key[$id]"` — e.g. a per-variant price
grid, `'name' => "prcs[$vi]"`, read back as `$core->post['prcs'][$vi] ?? ''`.

---

## Hidden fields, read-only display fields

Two idioms recur across Pro:

- **Referer capture** — carry the page the user came from through the POST so the handler can
  return there:
  `[ 'type' => 'hidden', 'name' => 'r', 'value' => htmlspecialchars( stripslashes( $core->server['HTTP_REFERER'] ?? '' ) ) ]`.
- **Read-only display** — a `text` field with `'ro' => 1` used purely to *show* a value the
  user copies (a postback URL, an API token, a generated link). It is not really input; it just
  reuses the form row layout:
  `[ 'type' => 'text', 'ro' => 1, 'head' => $core->lang['url'], 'value' => htmlspecialchars( $url ) ]`.

---

## File uploads

Add a `file` field and the builder switches the whole `<form>` to
`enctype="multipart/form-data"` automatically. Read the upload from `$core->files`, not
`$core->post`:

```php
[ 'type' => 'file', 'name' => 'image', 'head' => $core->lang['image'], 'descr' => 'JPEG 400x250px' ],
// handler:
if ( ! empty( $core->files['image']['name'] ) ) {
	$ext = $core->media->ext( $core->files['image']['name'] );
	$core->media->upload( 'news', $core->files['image'], "$id.$ext" );
}
```

A common companion is a "remove image" checkbox that only appears when an image exists —
`'skip' => empty( $d['image'] )`. See [Media library](hack-media.md).

---

## Rich editors

- **`mces` / `mcea`** — Summernote WYSIWYG, simple and advanced toolbars. Just `name`/`value`.
  Save with `$core->text->mcode()`.
- **`code`** — a CodeMirror editor that **auto-sizes to its content**. `lang` is a
  comma-separated list of mode files to load, `mime` is the mode the editor runs. Without
  `mime` the whole `lang` string is taken as the mode, so with more than one language `mime`
  is required. Shipped modes: `clike`, `css`, `htmlembedded`, `htmlmixed`, `http`,
  `javascript`, `markdown`, `php`, `shell`, `sql`, `xml`.

  **Dependencies are not loaded for you** — list them in `lang` too. `php` needs `clike`; PHP
  holding HTML also needs `xml,javascript,css,htmlmixed` and `'mime' => 'application/x-httpd-php'`.
  `htmlmixed` needs `xml,javascript,css`; `htmlembedded` needs `htmlmixed` and those three;
  `markdown` needs `xml`.

  ```php
  [ 'type' => 'code', 'name' => 'add_pre', 'head' => $core->lang['php_before'],
    'lang' => 'clike,php', 'mime' => 'text/x-php', 'value' => htmlspecialchars( $d['add_pre'] ?? '' ) ],
  ```

  Real forms put **many** code fields on one screen — Pro's integration editor has up to
  sixteen. A bare `[ 'type' => 'code', 'name' => 'code' ]` (no `lang`) is an editor without
  highlighting. Save with `$core->text->code()`.

Each form initialises only its own editors: a `simplemce` or `codemirror` textarea you write
by hand elsewhere on the page needs its own init script.

> Note: full-page code editors (a single large source file) are usually **not** built with
> `form()` — they hand-roll a CodeMirror page from a dedicated template. Use the `code` field
> for code that is *one input among several* in an ordinary form.

---

## Buttons (the submit row)

The 5th argument controls the submit row in the box footer. A single button spans the whole
width of the form.

```php
$core->site->form( 'edit', $url, $title, $field );                        // one "Save" button (default)
$core->site->form( 'edit', $url, $title, $field, $core->lang['create'] );  // one button, custom caption
```

A custom caption is common for non-"save" actions — `download`, `import`, `create`, `join`, `do`.

An **array** makes your own buttons. Each entry takes `type` (`submit`/`button`; the default
`button` does not submit), `name` and `value` (the caption). No `value` attribute is printed,
so a click posts the button's name with an empty value — give each button its **own name**:

```php
$core->site->form( 'edit', $url, $title, $field, [
	[ 'type' => 'submit', 'name' => 'save', 'value' => $core->lang['save'] ],
	[ 'type' => 'submit', 'name' => 'drop', 'value' => $core->lang['del'] ],
] );

// handler:
if (isset( $core->post['drop'] )) $core->db->del( DB_WIDGET, [ 'widget_id' => $id ] );
```

Do not confuse this with the **`button` field type** (a GET action *link* inside the form body,
with `value` = href, `text` = caption, `confirm` = JS prompt; `confirm` lands in a
single-quoted JS string inside an HTML attribute, so backslash its apostrophes — `&#39;` breaks
it too — and write double quotes as `&quot;`). It exists but is virtually never
used — a "form that is really just a button" is normally a normal form with a single `line`
field and a custom submit caption — here, one that triggers a file download:

```php
$core->site->form( 'export', $core->u( $core->app->pp, 'action=download' ),
	$core->lang['myhack_export_h'],
	[[ 'type' => 'line', 'value' => $core->lang['myhack_export_t'] ]],
	$core->lang['download'] );
```

---

## Assets are automatic

You never connect editor/picker assets for a `form()` — the builder detects the field types it
rendered and pulls in exactly what is needed:

| Field present | Auto-connected |
|---------------|----------------|
| `file` | `enctype="multipart/form-data"` on the `<form>` |
| `select` with `s2`, or `mselect` | `$core->site->set( 'select2' )` |
| `mces` / `mcea` | `$core->site->set( 'summernote' )` |
| `code` | `$core->site->set( 'codemirror' )` + a mode file per `lang` token |

(`date`/`datetime` render as native HTML5 inputs — no JS picker.)

- **Not from a `footer` handler.** The footer script is collected before that hook fires, so
  select2 is never initialised: call `$core->site->set( 'select2' )` earlier, e.g. in a
  `header` handler.
- **Your own pages** can use the same sets. `set( 'codemirror' )` brings the library and its
  styles only: after it add `$core->site->js( 'mode/<lang>/<lang>' )` for each language and
  dependency (PHP: `mode/clike/clike`, then `mode/php/php`) and call
  `CodeMirror.fromTextArea()` yourself. Connecting a set twice is harmless.

---

## Modal windows: `modalform()`

```php
$core->site->modalform( $name, $action, $title, $fields, $button = false );
```

Arguments, field types, keys, options and buttons are those of `form()`. It prints only the
**inside** of a Bootstrap modal, for an AJAX request to load:

```
<form id="<name>" name="<name>" action="…" method="post">   multipart when there is a file field
	<div class="modal-header">   close button; <h4 class="modal-title"> when $title is given
	<div class="modal-body">     fields stacked: label (only with head), control, note
	<div class="modal-footer">   buttons
</form>
<script>…</script>             starts this form's select2, editors and CodeMirror, if it has any
```

There is no `.modal` envelope — the page that opens the window (the **host page**) owns it.
There is no site header either, so **no libraries are connected**: the host page loads them,
the printed script only starts them.

| The window has | The host page calls before `footer()` |
|----------------|---------------------------------------|
| `select` with `s2`, `mselect` | `set( 'select2' )` — it also drives the `raw` toggle |
| `mces` / `mcea` | `set( 'summernote' )` |
| `code` | `set( 'codemirror' )`, then `js( 'mode/<lang>/<lang>' )` for each language and dependency |
| anything else | nothing — the header already brings jQuery |

### The host page

One module serves the page, the window and the submission:

```php
function hack_widget_list( $core ) {

	switch ( $core->app->action ) {

		// The window: print the fragment and stop, no header() or footer()
		case 'form':
		$field = [
			[ 'type' => 'text',    'name' => 'name',  'head' => $core->lang['name'], 'req' => true ],
			[ 'type' => 'mselect', 'name' => 'geo',   'head' => $core->lang['geo'], 'options' => $core->lang['country'] ],
			[ 'type' => 'mces',    'name' => 'descr', 'head' => $core->lang['descr'] ],
			[ 'type' => 'code',    'name' => 'code',  'head' => $core->lang['code'], 'lang' => 'clike,php', 'mime' => 'text/x-php' ],
		];
		$core->site->modalform( 'widgetadd', $core->u( 'widgets', 'action=add' ), $core->lang['add'], $field );
		$core->stop();

		// The submission: an ordinary POST from the window
		case 'add':
		$geo = $core->post['geo'] ?? [];
		$ok = $core->db->add( DB_WIDGET, [
			'widget_name'	=> $core->text->line( $core->post['name'] ?? '' ),
			'widget_geo'	=> $core->text->line( is_array( $geo ) ? implode( ',', $geo ) : $geo ),
			'widget_descr'	=> $core->text->mcode( $core->post['descr'] ?? '' ),
			'widget_code'	=> $core->text->code( $core->post['code'] ?? '' ),
		]);
		$core->go( $core->u( 'widgets', 'message=' . ( $ok ? 'ok' : 'error' ) ) );

	}

	switch ( $core->app->message ) {
		case 'ok':		$core->site->info( 'ok', 'done_basic' ); break;
		case 'error':	$core->site->info( 'error', 'error_basic' ); break;
	}

	// Libraries for the field types of the window
	$core->site->set( 'select2' );
	$core->site->set( 'summernote' );
	$core->site->set( 'codemirror' );
	$core->site->js( 'mode/clike/clike' );
	$core->site->js( 'mode/php/php' );

	$core->site->pt( $core->lang['widgets'] );	// without bc() / pt() the heading is the site name
	$core->site->header();
	$core->hack->widget->tpl( 'body', 'widgets' );
	$core->tpl->vars( 'body', [
		'add'	=> $core->lang['add'],
		'u_add'	=> $core->u( 'widgets', 'action=form' ),
	]);
	$core->tpl->output( 'body' );
	$core->site->footer();
	$core->stop();

}
```

`tpl/widgets.tpl` — the opener, the envelope with a progress bar, and the loader:

```html
<p><a href="#" class="{tpl:btn-main}" data-url="{u_add}" onclick="return widgetbox( this );">{add}</a></p>

<div class="modal fade" id="widgetbox" style="display: none;"><div class="modal-dialog modal-lg"><div class="modal-content" id="widgetboxbody">
<div class="modal-body"><div class="progress active margin"><div class="progress-bar progress-bar-primary progress-bar-striped" style="width: 100%"></div></div></div>
</div></div></div>

<script type="text/javascript">
	const widgetwait = $("#widgetboxbody").html();
	let widgetjob = false;
	function widgetbox( link ) {
		if ( widgetjob ) widgetjob.abort();		// a late answer must not replace a newer one
		$("#widgetboxbody").html( widgetwait );
		$("#widgetbox").modal("show");
		widgetjob = $.ajax({
			url: $(link).data("url"), dataType: "text",
			success: function( data ) { $("#widgetboxbody").html( data ); },
			error: function( xhr, state ) { if ( state != "abort" ) $("#widgetbox").modal("hide"); }
		});
		return false;
	}
</script>
```

An edit button in a table row calls the same function with its own `data-url`.

- **Unique name.** Every id in the window is built from `$name`: it must differ from the form
  names and element ids of the host page, the envelope's ids included.
- **No nesting.** Keep the envelope outside any `<form>` — the browser drops a nested one.
- **Insert with jQuery `.html()`**, which runs the printed script; `innerHTML` does not.
- **Submit and redirect.** The form posts as an ordinary request to `$action`; the handler
  redirects back with a `message`.
- **Size** belongs to the envelope: `modal-sm`, default or `modal-lg`.
- **Skins.** Brilliant, Bootstrap 3 and DiffDash load no modal script (Brilliant ships
  `bootstrap.min.js` but never loads it), so `.modal()` is undefined on them (Pro's classic
  mode is the exception). A page that must work there has to load a modal script of its own.

---

## Dynamic and conditional field building

Because `$fields` is a plain array, build it however the data dictates. The techniques, in
increasing order of power:

- **`skip`** — drop one entry by condition: `'skip' => empty( $d['image'] )`.
- **Falsy entry** — `$isAdmin ? [ 'type' => 'checkbox', … ] : false` (the builder drops `false`/`null`).
- **`continue`** — decide whether to *append* at all inside a loop.
- **Append in a loop** — `$field[] = [ … ]` per row of data (checkbox groups, price grids).
- **Whole-form branches** — `if ( $vars ) { …per-variant fields… } else { …flat fields… }`.
- **Merge extra fields** — `$field = array_merge( $field, $worker->form() ?: [] )` to let a
  sub-component contribute its own fields (ad-network workers, user meta).
- **Filter hook** — let other code mutate the array before render:
  `if ( $core->cando('users_one_form') ) $field = $core->filter( 'users_one_form', $field, $u );`.
  That user-editor list already ends in a headed section (in Lite the second factor's), so a
  group appended to it starts with its own `head`.

```php
$field = [ [ 'type' => 'line', 'value' => $core->lang['intro'] ] ];
$field[] = [ 'type' => 'head', 'value' => $core->lang['basics'] ];
$field[] = [ 'type' => 'text', 'name' => 'name', 'head' => $core->lang['name'], 'value' => $d['name'] ?? '', 'req' => true ];
foreach ( $channels as $k => $label )                       // one checkbox per channel
	$field[] = [ 'type' => 'checkbox', 'name' => 'ch[]', 'head' => $label, 'value' => $k, 'checked' => in_array( $k, $on ) ];
$field[] = [ 'type' => 'checkbox', 'name' => 'noimage', 'head' => $core->lang['del_image'], 'skip' => empty( $d['image'] ) ];
```

`head` and `line` entries are your section structure — `head` is a bold `<h4>` divider, `line`
an explanatory paragraph. Use them to group a long form into readable blocks.

---

## Multiple forms on one page

Nothing stops you calling `form()` several times between one `header()` / `footer()`. Pro's
utility and offer-site pages render five or more independent forms in a row, each guarded by a
data condition; each is its own box:

```php
$core->site->header();
if ( $domains ) $core->site->form( 'a', $urlA, $core->lang['a_h'], $fieldA );
if ( $urls )    $core->site->form( 'b', $urlB, $core->lang['b_h'], $fieldB );
                $core->site->form( 'c', $urlC, $core->lang['c_h'], $fieldC );
$core->site->footer();
$core->stop();
```

Each form needs a **distinct `$name`** (two calls with one name print their merged fields
twice), and each posts to its own `action` verb handled by the same module.

---

## Reading the POST back (the CRUD side)

`form()` gives you inputs; turning them into stored data is ordinary handler code. The recurring
shape:

- **Read + sanitize** through `$core->text` — `line` (plain), `url` (URL, `false` if invalid),
  `email`, `mcode` (WYSIWYG), `code` (source), `codeline`/`intline` (lists of slugs/ids),
  `decimal` (money), plus `(int)` casts and `empty( $core->post['x'] ) ? 0 : 1` for
  checkboxes. Files come from `$core->files`.
- **Validate before saving where it matters** — e.g. check an IP is public, an e-mail is unique,
  a required field is non-empty; on failure `$core->go( …'message=error' )` *before* writing.
- **Persist however you like** — `$core->db->add/edit/del`, a library method, a config blob,
  a file. There is no prescribed target; the form does not care. Outside plain SQL values,
  `stripslashes()` first — see [Values are printed as given](#values-are-printed-as-given).
- **Redirect with a `message=`**, then map it to a flash on reload (`$core->site->info`).

For nested resources, build the action URL with the array form of `$core->u`:
`$core->u( [ 'offer', $id, 'vars', $subid ], 'action=edit' )`.

---

## Generated (schema-driven) forms

The Settings subsystem builds `form()` field arrays **from a config schema** rather than by hand
— it maps each option's declared widget type to a field entry (`decimal`→`number`+`step`,
`info`→read-only `text`, etc.) and calls `form()` once
with the whole list. Note that config schemas use a **second, separate type vocabulary** for
*storage/sanitisation* (`bool`, `int`, `decimal`, `link`, `email`, `code`, `ints`, `codes`, …)
applied when reading the POST back — do not confuse it with the form field types here. A
hack's Settings page does not need that schema: it calls `form()` (or draws its own template)
and keeps the values in the hack's one settings array; see
[Configuration page](hack-config.md).

(`$core->site->config()` is a different method — it renders the settings *index* grid of cards,
not an input form.)

---

## Overriding the form templates

`form()` draws with the `form` template, `modalform()` with `form-modal`. A hack replaces
either by shipping `tpl/form.tpl` / `tpl/form-modal.tpl` and listing the name in `start.php`
(`'tpl' => [ 'form' ]`); a skin's file in `skin/<skin>/tpl/` wins over a hack's. The
replacement draws **every** such form of the platform, and receives:

| In the template | Holds |
|-----------------|-------|
| `{name}` `{action}` `{title}` | The call's arguments. |
| `{encoding}` | The `enctype` attribute, when there is a `file` field. |
| `{wide}` | Set when there is exactly one button. |
| Blocks `mce`, `codemirror`, `select2` | Present when the form has such fields: put the init script inside, addressed to `#{name}`. `form` needs none for select2 (the asset set starts it), `form-modal` does. |
| Block `field` | One per entry: `name`, `head`, `descr`, `value`, `ph`, `length`, `rows`, `min`, `max`, `step`, `req`, `ro`; plus `mime` (`code`), `checked` (`checkbox`), `s2` (`select`), `raw` (`mselect`), `text` and `confirm` (`button`). |
| Block named by type, inside `field` | `text`, `select`, … (`vcheckbox` arrives as `checkbox`) — picks the markup. Read the settings as `{field.value}`. |
| Block `option`, inside a list type | `value`, `name`, `checked`: `{field.select.option.value}`, likewise for `mselect`, `radio`, `radioline`. |
| Block `button` | `{button.type}`, `{button.name}`, `{button.value}`. |

The scripts also rely on this markup:

- **select2** — class `select2` on a `select` with `s2` and on `mselect`, which also takes
  `multiple` and `name="{field.name}[]"`.
- **`raw` toggle** — wrap that select (id `form_{name}_{field.name}`) and a button with
  `onclick="return reset2s('form_{name}_{field.name}')"` (without `return` it submits the form)
  in an element with id `form_{name}_{field.name}_group`.
  After it put a text input with class `hidden`, id `form_{name}_{field.name}_dummy`,
  `data-name="{field.name}"`, `value="{field.value}"` and no `name`.
- **Editors** — textareas with class `simplemce`, `advancemce` or `codemirror`, the classes your
  init scripts address; the code one carries `data-lang="{field.mime}"`, its mode.

```html
<!-- BEGIN field -->
	<!-- BEGIN select -->
	<select name="{field.name}">
	<!-- BEGIN option -->
		<option value="{field.select.option.value}"<!-- IFSET field.select.option.checked --> selected="selected"<!-- ENDIF -->>{field.select.option.name}</option>
	<!-- END option -->
	</select>
	<!-- END select -->
<!-- END field -->
```

`IFSET` treats `0` as empty, so print `min`, `max` and `step` without it.

---

## Rendered markup, for reference

`form()` generates a Bootstrap **horizontal** form (`form form-horizontal`), label in a
`col-sm-2` column, control in `col-sm-10`. Facts worth knowing:

- The `<form>` carries `id`/`name` = your `$name`, with an `<a name>` anchor of the same name
  before it. A control's id is `form_<name>_<field>`; `hidden` has none, and radios or boxes
  sharing a name share the id.
- The box header (`<h3>` with `$title`) only appears when `$title` is truthy.
- `descr` renders as `<p class="help-block">` under the control (a checkbox keeps it inside
  its label); `req` becomes `required="required"`; `ro` becomes `readonly="readonly"`.
- The submit row sits in a right-aligned `box-footer`.

If you need anything the generator does not express — columns, a table inside the form, inline
live-save, a custom footer — drop to a hand-written template
([Multi-column forms](hack-tpl-patterns.md#10-multi-column-forms)); the class vocabulary is the same.

---

## Upgrading old forms

Check hacks and skins written for the older builder:

1. **Option lists.** Only `options` as a map plus `value` works. Two shapes are gone: a
   ready-made `name`/`value`/`select` list passed in `value` (`select` and `radio` now come up
   empty, `mselect` raises warnings), and `radioline` options as a list of `name`/`value`
   pairs (captions read `Array`).

   ```php
   // radioline pairs: turn the list into a map, `value` stays
   'options' => array_column( $pairs, 'name', 'value' )

   // a ready list in `value`: split it into the map and the selection
   $options = $picked = [];
   foreach ( $list as $o ) {
   	$options[$o['value']] = $o['name'];
   	if (!empty( $o['select'] )) $picked[] = $o['value'];
   }
   $field[] = [ 'type' => 'select', 'name' => 'way', 'options' => $options, 'value' => end( $picked ) ];
   // for mselect pass the whole selection: 'value' => $picked
   ```

2. **Pro's global `select()` helper**, which built such lists, no longer exists — calling it
   is a fatal error.
3. **Keys that now take effect.** `min => 0` and `max => 0` reach the page. `req` now works on
   `pass`, `textarea`, `checkbox`, the list types, `file` and the dates; `ro` on `pass` and the
   dates; `ph` on `textarea`; `length` on `email` and `textarea`. Remove what you did not mean.
4. **A `0` in an `mselect` value** that is not an array — `'0,5'`, or an integer such as a
   `?? 0` default — used to be dropped; now it selects option key `0`.
5. **Editor scripts** of a form no longer touch textareas outside it.
6. **An own `tpl/form.tpl`** written on the old variables (`{field.text.name}`) renders broken
   fields: rewrite it on the [current ones](#overriding-the-form-templates) or delete it.

---

## See also

- [Site elements](hack-site.md) — `$core->site` header/footer, flash `info()`, page flow.
- [Template Patterns cookbook](hack-tpl-patterns.md) — hand-laid grid forms, toolbars, modals.
- [Templates and styling](hack-tpl.md) — the template engine and overriding system templates.
- [Text processing](hack-text.md) — sanitizers for reading `$core->post` back safely.
- [Media library](hack-media.md) — handling `file` uploads.
- [Configuration page](hack-config.md) — the hack's own Settings page.
- [Modules](hack-mod.md) — where the router / `action` dispatch and hack routing hooks live.
