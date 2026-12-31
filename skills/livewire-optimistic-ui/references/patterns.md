# Livewire 4 patterns

Complete single-file components. For class-based components, move the PHP to the class and keep the Blade as is. Adapt model names, authorization and styling to the project.

- [Toggle with rollback](#toggle-with-rollback)
- [Archive from a list](#archive-from-a-list)
- [Add a row](#add-a-row)
- [Error modal](#error-modal)
- [Testing](#testing)

## Toggle with rollback

`value` is what the user sees and `saved` is what the server confirmed. Clicks during a request only change `value`; the loop then sends the latest value. Requests cannot arrive out of order, and an on-off-on burst costs one request.

<!-- example: star-post -->
```blade
<?php

use App\Models\Post;
use Livewire\Attributes\Json;
use Livewire\Component;

new class extends Component {
    public Post $post;

    #[Json]
    public function setStarred(bool $starred): void
    {
        $this->authorize('update', $this->post);

        try {
            $this->post->update(['starred' => $starred]);
        } catch (\Throwable $e) {
            report($e); // #[Json] would otherwise hide it.

            throw $e;
        }
    }
};
?>

<div
    x-data="{
        value: @js($post->starred),
        saved: @js($post->starred),
        saving: false,
        error: null,
        async toggle() {
            this.value = ! this.value
            this.error = null

            if (this.saving) return
            this.saving = true

            try {
                while (this.value !== this.saved) {
                    const wanted = this.value
                    await $wire.setStarred(wanted)
                    this.saved = wanted
                }
            } catch (e) {
                this.value = this.saved
                this.error = 'Could not save. Please try again.'
            } finally {
                this.saving = false
            }
        },
    }"
>
    <button type="button" x-on:click="toggle()" x-bind:aria-pressed="value.toString()">
        <span x-text="value ? 'Starred' : 'Star'">{{ $post->starred ? 'Starred' : 'Star' }}</span>
    </button>

    <p role="alert" x-text="error"></p>
</div>
```

The same loop works for steppers and selects: replace `! this.value` with the new value.

## Archive from a list

Blade renders the list. Alpine holds only the ids that are hidden while unconfirmed, plus the selection, which never needs the server. Alpine state survives Livewire re-renders, so no `wire:ignore` is needed.

<!-- example: submission-inbox -->
```blade
<?php

use App\Models\Submission;
use Livewire\Attributes\Computed;
use Livewire\Attributes\Json;
use Livewire\Component;

new class extends Component {
    #[Computed]
    public function submissions()
    {
        return Submission::whereNull('archived_at')->orderBy('id')->get();
    }

    #[Json]
    public function archive(int $id): void
    {
        $submission = Submission::findOrFail($id);

        $this->authorize('update', $submission);

        try {
            $submission->update(['archived_at' => now()]);
        } catch (\Throwable $e) {
            report($e); // #[Json] would otherwise hide it.

            throw $e;
        }
    }
};
?>

<div
    x-data="{
        hidden: {},
        selected: @js($this->submissions->first()?->id),
        error: null,
        visibleIds() {
            return [...this.$refs.list.querySelectorAll('[data-id]')]
                .map(el => Number(el.dataset.id))
                .filter(id => ! this.hidden[id])
        },
        async archive(id) {
            if (! id || this.hidden[id]) return

            const ids = this.visibleIds()
            const index = ids.indexOf(id)

            if (this.selected === id) {
                this.selected = ids[index + 1] ?? ids[index - 1] ?? null
            }

            this.hidden[id] = true
            this.error = null

            try {
                await $wire.archive(id)
            } catch (e) {
                delete this.hidden[id]
                this.error = 'Could not archive that submission.'
            }
        },
    }"
    x-on:keydown.e.window="$event.repeat || $event.target.closest('input, textarea, select, [contenteditable]') || archive(selected)"
>
    <p role="alert" x-text="error"></p>

    <ul x-ref="list">
        @foreach ($this->submissions as $submission)
            <li
                wire:key="submission-{{ $submission->id }}"
                data-id="{{ $submission->id }}"
                x-show="! hidden[{{ $submission->id }}]"
            >
                <button
                    type="button"
                    x-on:click="selected = {{ $submission->id }}"
                    x-bind:aria-current="(selected === {{ $submission->id }}).toString()"
                >{{ $submission->title }}</button>

                <button type="button" x-on:click="archive({{ $submission->id }})">Archive</button>
            </li>
        @endforeach
    </ul>
</div>
```

- Pick the next selection **before** hiding the row. Afterwards the row has no position in the list.
- After a failure the row returns, but the selection stays where the user is now.
- Hidden ids are harmless while the row is gone. If a row can come back (undo, filters), refresh first and then clear its id: `await $wire.$refresh(); delete this.hidden[id]`.
- For undo, wait for the archive request to finish before sending the restore request. Both run in parallel and could otherwise arrive in the wrong order.
- For paginated lists, call `$wire.$refresh()` after success to fill the gap.

## Add a row

This uses a **normal** action on purpose. Normal actions run in order and return the re-rendered list, and the promise resolves after the DOM update, so the temporary row is replaced by the real one without a visible gap.

A validation error resolves the promise without a return value, so the action returns `true` on success. Blade shows the message through `@error`. `$wire.$errors` would be empty here, because it only keeps errors for public properties and `title` is a method parameter.

<!-- example: todo-list -->
```blade
<?php

use App\Models\Todo;
use Livewire\Attributes\Computed;
use Livewire\Component;

new class extends Component {
    #[Computed]
    public function todos()
    {
        return Todo::whereBelongsTo(auth()->user())->orderBy('id')->get();
    }

    public function add(string $title): bool
    {
        validator(['title' => $title], ['title' => 'required|string|min:2|max:255'])->validate();

        auth()->user()->todos()->create(['title' => $title]);

        unset($this->todos);

        return true;
    }
};
?>

<div
    x-data="{
        title: '',
        pending: [],
        nextKey: 0,
        error: null,
        async add() {
            const title = this.title.trim()
            if (! title) return

            const key = `pending-${this.nextKey++}`
            this.pending.push({ key, title })
            this.title = ''
            this.error = null

            let added = false

            try {
                added = await $wire.add(title)
            } catch (e) {
                this.error = 'Could not add this item.'
            }

            this.pending = this.pending.filter(item => item.key !== key)

            if (! added) this.title ||= title
        },
    }"
>
    <form x-on:submit.prevent="add()">
        <input type="text" x-model="title" aria-label="New todo">
        <button type="submit">Add</button>
    </form>

    <p role="alert">
        <span x-text="error"></span>
        @error('title') <span>{{ $message }}</span> @enderror
    </p>

    <ul>
        @foreach ($this->todos as $todo)
            <li wire:key="todo-{{ $todo->id }}">{{ $todo->title }}</li>
        @endforeach

        <template x-for="item in pending" :key="item.key">
            <li x-text="item.title" style="opacity: .6"></li>
        </template>
    </ul>
</div>
```

Pending rows have no database id, so give them no edit or delete buttons.

## Error modal

When a **normal** action fails with a 4xx or 5xx, Livewire opens its error modal as well as rejecting the promise. If your code already shows the error, suppress the modal for that action:

```blade
<script>
    this.$intercept('add', ({ onError }) => {
        onError(({ response, preventDefault }) => {
            if (response.status !== 419) preventDefault()
        })
    })
</script>
```

Leave 419 alone, so users still get the prompt to refresh an expired page. In class-based components, wrap the script in `@script` and `@endscript`.

## Testing

PHP tests cover the server: the result, authorization and validation. They cannot see optimistic behaviour, so test instant updates and rollback in a browser test with a delayed action.

A `#[Json]` method always answers HTTP 200. `assertOk()` therefore passes even when the method throws, and `assertForbidden()` and `assertHasErrors()` do not work. Assert on the database and on `returnsMeta`:

```php
$component = Livewire::actingAs($stranger)
    ->test('submission-inbox')
    ->call('archive', $submission->id);

expect($component->effects['returnsMeta'][0]['status'] ?? null)->not->toBeNull()
    ->and($submission->fresh()->archived_at)->toBeNull();
```

Do not expect 403 here. A denied `$this->authorize()` and a failed `findOrFail()` both report status 500 inside `#[Json]`, because their exceptions are not HTTP exceptions. If JavaScript must tell "forbidden" apart, use `abort_unless(auth()->user()->can('update', $submission), 403)`.

Validation errors are in `$component->effects['returnsMeta'][0]['errors']`. For a successful return value, use `assertReturned()`.
