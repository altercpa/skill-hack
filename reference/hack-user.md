# User and Request State

Two Core subsystems describe *who* is making the current request and *what* they asked
for: `$core->user` (the current user) and `$core->app` (the parsed request /
routing). Both are loaded lazily on first access — see [The Core](hack-core.md).

## The Current User — `$core->user`

The `User` class is constructed once, runs authentication (session
cookie, login form, password recovery, AlterCPA SSO, then the second factor of an account
that has it on), and exposes the result as read-only properties.

| Property | Meaning |
|----------|---------|
| `id` | User ID (`0` for a guest). |
| `name` / `email` | Display name and login e-mail. |
| `level` | Privilege scale (`0` = ordinary user; **any non-zero value = staff/admin**; `1` is the full administrator the admin routes/menus check for). |
| `auth` | `true` when the visitor is signed in, the second factor included. |
| `need2fa` / `bad2fa` | The sign-in is accepted but the second factor's code is still owed / the code offered in this request was refused. |
| `e2fa` | The account has the second factor on (column `user_e2fa`). |
| `ban` / `inactive` / `warn` | Account state flags. |
| `vip` | VIP flag. |
| `gang` | Team (gang) ID, `0` if none. |
| `tz` | User timezone, or `false`. |
| `paid` | Paid-until timestamp. |
| `reg` | Registration timestamp. |
| `api` | The user's API key (used to authenticate API calls). |
| `ip` | Remote IP of the request. |
| `meta` | Decoded user meta array (`$core->user->meta['lang']`). |

The table above lists the properties present in **both** products. AlterCPA **Pro**
adds many more — most importantly `work` (account role/state that drives Pro's routing),
the balance fields `cash` / `bonus` / `withdraw` / `purse`, the referrer `ref`, and
company/team fields (`comp`, `team`, `teamlead`, `oacl`, …). A hack that targets Lite
must not rely on the Pro-only fields; check the live user object of your target
product before using anything beyond the shared set.

```php
// Admin-only guard at the top of a module
if ( ! $core->user->level ) $core->go( $core->u( '' ) );

// Greet the current user
$name = $core->user->auth ? $core->user->name : $core->lang['guest'];
```

### Signed in means `auth`

`auth` is the only test of a signed-in visitor. One whose password (or session cookie,
recovery link, SSO) is accepted and who still owes the code has the object **filled** —
`id`, `level`, `api`, `meta`, Pro's `work` and the rest — with `auth = false` and
`need2fa = true`; `$core->app->auth()` and `gauth()` answer for that account too. The
sign-in gate stops them, so what runs past it (`actions`, `modules`) never meets one. Code
that runs before the gate or never passes it — a `startup`, `skin_header` or `showsite-*`
handler, an API function, a script of your own that boots the engine — tests `auth` before it
trusts any of these. `auth` is `true` for banned and inactive accounts, which the gate turns away
separately, so such code tests `ban` and `inactive` too.

### Methods

| Method | Purpose |
|--------|---------|
| `get( $id, $field = false )` | Load any user's row (cached). |
| `getbyname( $email, $field = false )` | Load a user by e-mail. |
| `set( $id, $data )` | Update DB columns for a user and drop caches. |
| `edit( $data )` | Update the *current* user; keys auto-prefixed `user_`. |
| `meta( $id, $data )` | Merge values into a user's meta block. |
| `reset( $id )` | Drop a user's cached row. |
| `pass( $text, $sid = 1 )` | Hash a password (HMAC-SHA256 with `SALTKEY*`). |
| `checkpass( $input, $check, $sid = 1 )` | Verify a password / token. |
| `avatar( $id, $min = false, $uri = false )` | URL of the user's avatar. |
| `secret( $user = 0, $len = 10 )` | Deterministic secret token for the user. Length `10`, the default, gives the second factor's own secret: never show or send it — a token of your own takes another `$len`. |
| `load( $userdata )` | Become the user of a `get()` row: `auth = true`, no code asked. Outside API requests it also writes the sign-in to the session; with the factor on, later requests ask for the code unless the session has passed it. It also lets in a visitor who owes the code, a refresh by `get( $core->user->id )` included: before the gate, call it only for a user your own credential vouches for, such as an API key. |
| `check2fa( $id, $code )` | Test a user's second-factor code. It does not look at `e2fa` — test that first. Each refused code is a failed sign-in, and past the limit a right code is refused too, so wrong codes close the password sign-in as wrong passwords do. |

```php
// Update the current user, store a hack flag in meta
$core->user->edit( [ 'tz' => 'Europe/Moscow' ] );
$core->user->meta( $core->user->id, [ 'xproxy_seen' => time() ] );

// Look up another user's e-mail
$mail = $core->user->get( $wm, 'user_mail' );
```

`get()`/`getbyname()` return the raw DB row (columns prefixed `user_`) plus a decoded
`meta` key; the values are **not** re-escaped if you feed them back into SQL. A missing user
gives `[]`, and `get()` of an ID not above zero gives `false`; with `$field` both give `false`
in Lite and Core, `null` in Pro. Test `empty( $row['user_id'] )`, never the row itself: a Pro
install may answer a non-empty array for a missing user, which its `load()` takes for a
signed-in user with ID `0`.

## Routing State — `$core->app`

The `Application` class parses `REQUEST_URI` into the parts a module
needs. The URL `/<div>/<item>/<subdiv>/<subitem>` maps to:

| Property | Meaning |
|----------|---------|
| `div` | First path segment — the module. |
| `item` / `id` | Second segment, symbolic and `(int)`. |
| `subdiv` | Third segment. |
| `subitem` / `subid` | Fourth segment, symbolic and `(int)`. |
| `action` | `action=` from POST/GET (referer-checked for CSRF). |
| `message` | `message=` flash code from POST/GET. |
| `page` | `page=` number, minimum `1`. |
| `path` / `pp` | Raw segment array / cleaned path string. |
| `api_app` / `api_func` / `api_fmt` / `api_id` | API request parts when `div == 'api'`. |

```php
// Dispatch inside a module entry function
if ( $core->app->div == 'proxy' && $core->app->id ) {
	$id = $core->app->id;                       // /proxy/123
	if ( $core->app->action == 'delete' ) {     // /proxy/123?action=delete
		// ... delete, then redirect with a flash message ...
	}
}
```

> When an `action` is present but the request's `Referer` does **not** match the site
> host, the platform's CSRF guard not only unsets `action` — it **discards
> the entire `$core->post` array**. So a cross-site POST reaches your code with no
> `action` *and* no POST body. Trigger state-changing operations through `action=`
> (a form post or a same-site link), never through arbitrary GET params.

### Viewing scope — `auth()`

`$core->app->auth()` resolves the webmaster/gang scope for statistics pages (who the
admin is viewing, team access, "all items" mode) and returns an array with
`wm`, `user`, `gang`, `all`, `can` (`wm` is `null` when there is no webmaster scope).
Use it on stats/report pages.

`$core->app->gauth()` is a companion boolean helper for the current user's own team: `true`
for its admins, and for every member when the team shares its statistics — use it to gate
team statistics.
