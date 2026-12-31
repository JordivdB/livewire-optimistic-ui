---
name: livewire-optimistic-ui
description: "Make Laravel Livewire interfaces feel instant with optimistic UI: update the screen before the server answers, then reconcile or roll back. Use whenever a Livewire or Livewire + Alpine interaction feels slow, laggy or janky, or when building likes, stars, toggles, archive/delete from a list, inboxes, todo lists, inline adds, quantity steppers, modals, drag-and-drop, or keyboard-driven screens in Livewire, even if the user never says 'optimistic'. Also use for bugs such as counts jumping by two, rows flickering or coming back, toggles flipping back, and UI stuck in the wrong state after a failed request. Covers Livewire 4 (wire:show, wire:text, #[Json], async, $wire) and Livewire 3. Complements Laravel Boost's livewire-development skill and works without it. Not for slow queries or non-Livewire frontends."
license: MIT
tags:
  - laravel
  - php
  - livewire
  - alpinejs
  - optimistic-ui
metadata:
  author: JordivdB
  version: "1.0.0"
---

# Livewire optimistic UI

Show the expected result immediately, send the request, then confirm or undo. The first half is one line of code. Most bugs live in the second half: failures, rapid clicks, and Livewire sending your client-side changes to the server.

## Before you start

1. **Find the Livewire version** in `composer.lock`. This file targets v4. For v3, also read [references/livewire-3.md](references/livewire-3.md): `#[Json]` and async do not exist there, and a failed `$wire` call never settles, so `try/catch` rollback silently does nothing.
2. **With Laravel Boost:** if the `livewire-development` skill is available, use it for component formats, creation and general Livewire conventions, and use Boost's `search-docs` tool to check syntax. This skill decides how optimistic behaviour works.
3. **Without Boost:** follow the format of the project's existing components (single-file, multi-file or class-based), put `wire:key` on every looped element, never load Alpine separately (Livewire bundles it), and check syntax at `https://livewire.laravel.com/docs/4.x/`.

## Decide whether to be optimistic

Use it when the action nearly always succeeds, the client can predict the result, and it is easy to undo: likes, toggles, archiving, reordering, adding a row.

Do not use it for payments, irreversible actions, server-computed results, or forms that often fail validation. Rarely used screens such as settings do not repay the extra code. Show progress there instead; v4 puts `data-loading` on the triggering element:

```blade
<button wire:click="save" class="data-loading:opacity-50">Save</button>
```

If the state never needs the server (tabs, open panels, the selected row), it is not optimistic UI. Keep it in Alpine and send no request.

## Choose the smallest pattern

| Situation | Pattern |
|---|---|
| Open or close something | `wire:show` with `$wire.open = true`; no request |
| Counter or label, failure is harmless | `$wire` mutation + `wire:text` |
| Toggle or value that must roll back | Alpine state + `#[Json]` action |
| Remove or archive list rows | Alpine overlay of hidden ids on the Blade list |
| Add a row | Alpine `pending` rows after the Blade list |
| Drag and drop | `wire:sort` already moves the element; on failure call `$wire.$refresh()` to restore server order |

Full, tested components for the toggle, list and add patterns are in [references/patterns.md](references/patterns.md). Read it before writing one of them.

Prefer an overlay over copying server data into Alpine with `@js(...)` and `wire:ignore`. A copy needs the markup rewritten in `x-for` and stops receiving server updates. An overlay stores only what is unconfirmed, so Blade stays the source of truth.

### Quick version: `$wire` with `wire:text` or `wire:show`

```blade
<button x-on:click="$wire.likes++" wire:click="like">Like</button>
<span wire:text="likes">{{ $likes }}</span>
```

```php
public function like(): void
{
    $this->post->likeBy(auth()->user());

    $this->likes = $this->post->likes()->count(); // Recalculate. Do not use $this->likes++.
}
```

## Rules that prevent the common bugs

**1. `$wire` changes are sent to the server.** `$wire.likes++` arrives as a property update before `like()` runs. If PHP also does `$this->likes++`, 10 becomes 12. The same mistake makes `$this->starred = ! $this->starred` flip back. Recalculate from the database, or pass the wanted value: `setStarred(true)`, not `toggleStar()`.

It also means the client controls that value. Never trust it for authorization or prices, and never mutate a `#[Locked]` property, because the next request fails. Unconfirmed state that the server does not need belongs in Alpine.

**2. Nothing rolls back by itself.** After a failed request the optimistic `$wire` value stays on screen and is sent again with the next request. Write the undo.

**3. Undo only the item that failed.** Restoring a saved copy of the whole list brings back rows that other requests removed successfully in the meantime.

**4. Know what a failure looks like in v4.**

| Action | Validation error | `abort(403)` or exception |
|---|---|---|
| Normal | Promise **resolves**; check a return value, or `$wire.$errors` for public properties | Rejects with `status`, and Livewire opens its error modal |
| `#[Json]` | Rejects with `status: 422` and `errors` | Rejects with `status`, no modal |

A network failure rejects with `status: null` in both cases.

**5. `#[Json]` hides exceptions.** It suits rollback because it runs in parallel, skips rendering and rejects on validation errors. But recent v4 releases convert every exception in the method into a rejected promise on an HTTP 200 response: nothing is logged, and `onError` interceptors do not run. Always `catch` in JavaScript, and `report()` unexpected exceptions in PHP.

**6. Normal actions queue per component.** A second click waits for the first request. This is why `wire:loading.remove` is only a partial trick: the second row stays visible until its own request is sent. Use Alpine state for anything users click quickly.

**7. Parallel requests can finish out of order.** `#[Json]`, `#[Async]` and `.async` skip the queue, so do not change public properties in them. For a value the user can change repeatedly, keep one request in flight and then send the latest value, as the toggle pattern does.

**8. In v4, `wire:model.blur` and `.change` delay `$wire` too.** A live preview or counter bound with `wire:text` stays still while typing. Use plain `wire:model` for instant client updates without requests, and `wire:model.live.blur` to update instantly and send on blur (the v3 `.blur` behaviour).

**9. Avoid property names that `$wire` reserves**, such as `on`, `set`, `get`, `call`, `errors`, `dirty`, `id` and `el`. `$wire.on` returns Livewire's helper, not your property.

## Closing a modal optimistically

Only close early if validation rarely fails, and reopen it if it does. Otherwise the error renders inside a hidden modal:

```blade
<form x-on:submit.prevent="
    $wire.open = false
    $wire.save().then(() => { if ($wire.$errors.any()) $wire.open = true })
          .catch(() => { $wire.open = true })
">
```

## When it is too fast

- Holding a shortcut can archive ten items. Ignore repeats with `$event.repeat`, or use `x-on:click.throttle.250ms`. Prefer throttle to debounce: throttle runs the first click immediately, while debounce delays it.
- When something vanishes instantly, users may doubt it worked. Add a short transition, a toast or an undo button.
- Announce failures in an element with `role="alert"`, and move focus sensibly when the focused row disappears.

## Security

Optimistic UI changes only the screen. Every action still needs authorization and validation, and ids passed from JavaScript are untrusted input.

## Verify before calling it done

Local requests are too fast to reveal these bugs. Throttle the network in the browser (Slow 3G) or temporarily add `usleep(500_000)` to the action, then check:

1. The screen changes before the response arrives.
2. A temporary `abort(500)` restores the right state and tells the user.
3. Two quick clicks, on the same item and on two items, end in the right state after a page reload.
4. If one of two overlapping actions fails, only that one is undone.
5. A later, unrelated Livewire request does not bring the old state back.

Then remove the temporary code. For PHP tests, including why `assertOk()` proves nothing for `#[Json]`, see [Testing](references/patterns.md#testing).

## Official documentation

- Instant updates: [`wire:show`](https://livewire.laravel.com/docs/4.x/wire-show), [`wire:text`](https://livewire.laravel.com/docs/4.x/wire-text), [`wire:model`](https://livewire.laravel.com/docs/4.x/wire-model), [`wire:sort`](https://livewire.laravel.com/docs/4.x/wire-sort)
- Actions: [actions](https://livewire.laravel.com/docs/4.x/actions), [`#[Json]`](https://livewire.laravel.com/docs/4.x/attribute-json), [`#[Async]`](https://livewire.laravel.com/docs/4.x/attribute-async)
- Feedback and errors: [loading states](https://livewire.laravel.com/docs/4.x/loading-states), [JavaScript and interceptors](https://livewire.laravel.com/docs/4.x/javascript)
- Moving from v3: [upgrade guide](https://livewire.laravel.com/docs/4.x/upgrading)
- Alpine: [`x-on` modifiers](https://alpinejs.dev/directives/on)
