# PiKaOs Plugin — World

Spatial workspace plugin for [PiKaOs](https://github.com/hellOoSaksit/PiKaOs): a World / Room view where
agents and tasks are arranged in a navigable space (lobby, rooms, sessions, build mode).

- `frontend/` — React screens (World, Room, lobby, build, chat, sessions) + per-plugin i18n. Plugin id:
  **`world`**. Frontend-only today (no backend module).

## Install

This is a PiKaOs **plugin**, not a standalone app — it is dropped into a PiKaOs Core install (its code lives
outside Core in the external plugin root, never inside Core's source). Enable it from the PiKaOs Modules /
install page. See PiKaOs Core docs for the plugin lifecycle.
