# Livewire Optimistic UI

[![skills.sh](https://skills.sh/b/JordivdB/livewire-optimistic-ui)](https://skills.sh/JordivdB/livewire-optimistic-ui)

An agent skill for building Laravel Livewire interfaces that respond instantly, and that recover correctly when a request fails.

It covers Livewire 4 (`wire:show`, `wire:text`, `#[Json]`, async actions, `$wire`) and has a separate reference for Livewire 3.

## Install

With the [skills](https://skills.sh) CLI:

```bash
npx skills add JordivdB/livewire-optimistic-ui
```

With [Laravel Boost](https://github.com/laravel/boost):

```bash
php artisan boost:add-skill JordivdB/livewire-optimistic-ui
```

## With or without Laravel Boost

Boost's `livewire-development` skill covers Livewire in general. This skill covers one topic in depth: when to be optimistic, which pattern to use, and how to roll back. They have different names, so they can be installed together. Without Boost, the skill includes the Livewire basics it needs.

## Contents

- `SKILL.md`: when to use optimistic UI, choosing a pattern, the rules that prevent common bugs, and a verification checklist
- `references/patterns.md`: complete toggle, archive and add-row components, plus testing
- `references/livewire-3.md`: differences and a rollback helper for Livewire 3

The behaviour described was checked in a browser against Livewire 4.4.14 and 3.8.15.

## Credits

Inspired by [Optimistic UI Tricks for Livewire and Alpine](https://tighten.com/insights/optimistic-ui-tips-livewire-alpine/) by Tony Messias and Omar Rida at Tighten. The text and code here are original. This project is not affiliated with Tighten, Laravel or Livewire.

## License

MIT
