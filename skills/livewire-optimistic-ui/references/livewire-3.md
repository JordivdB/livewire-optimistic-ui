# Livewire 3

The rules in `SKILL.md` apply, with these differences.

| | Livewire 3 | Livewire 4 |
|---|---|---|
| `#[Json]`, `#[Async]`, `.async`, `data-loading`, `wire:sort` | Not available | Available |
| `$wire.$errors`, `$wire.$intercept` | Not available | Available |
| Actions on one component | Always queued | Queued unless async |
| Failed request (4xx, 5xx, offline) | `$wire` promise **never settles** | Promise rejects |
| Validation error | Promise resolves without a value | Same, except `#[Json]` rejects |
| `wire:model.blur` | `$wire` updates while typing, request on blur | `$wire` updates on blur, no request |

`wire:show` and `wire:text` need a recent 3.x release. If they are missing, use `x-show="$wire.open"` and `x-text="$wire.likes"`.

## Rollback

`try { await $wire.archive(id) } catch {}` looks right but never reaches `catch` or `finally`. Load this helper once, for example in `resources/js/app.js`. It rejects when the request fails:

```js
window.callOrFail = ($wire, method, ...params) => new Promise((resolve, reject) => {
    const wanted = JSON.stringify(params)

    const off = Livewire.hook('commit', ({ component, commit, fail }) => {
        if (component.id !== $wire.$id) return
        if (! commit.calls.some(c => c.method === method && JSON.stringify(c.params) === wanted)) return

        off()
        fail(() => reject(new Error(`Livewire call failed: ${method}`)))
    })

    $wire.$call(method, ...params).then(resolve)
})
```

## Using the v4 patterns

In [patterns.md](patterns.md):

1. Replace `await $wire.method(args)` with `await callOrFail($wire, 'method', args)`.
2. Remove `#[Json]`. Make the action return `true`, and treat any other result as a failure, because validation errors resolve:

   ```js
   if (! await callOrFail($wire, 'archive', id)) throw new Error('Rejected')
   ```

3. Show validation messages with `@error` in Blade, because `$wire.$errors` does not exist.
4. Use the project's class-based or Volt format instead of v4 single-file components.

Actions queue, so a burst of archives is sent one after another. The overlay still hides every row immediately.

A failed request also opens Livewire's error modal. To suppress it, use the `request` hook and leave 419 alone:

```js
document.addEventListener('livewire:init', () => {
    Livewire.hook('request', ({ fail }) => {
        fail(({ status, preventDefault }) => {
            if (status !== 419) preventDefault()
        })
    })
})
```

This hook applies to every component, so only add it if the application shows its own errors everywhere.
