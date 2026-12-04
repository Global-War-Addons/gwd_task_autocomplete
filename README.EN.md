Русский: [README.md](README.md)

# gwd_task_autocomplete — Autocomplete Tasks

A GlobalWar addon: a completed task closes itself and the reward comes at once, without going back to the quest giver.
Everything is off by default. Settings — the tab "Autocomplete tasks".

## Options

| Option | Default | What it does |
|---|---|---|
| Enable autocomplete | off | The main switch |
| Mode (1–3) | 2 | 1 — all tasks, 2 — all except the list, 3 — only the list |
| Commission, % | 0 | A percent of the money reward taken back (up to 50%). Taken only from an explicit `reward_money` of a native task and from tasks of addons; a reward given in `on_complete` (`reward_random_money` etc.) is not counted, and the news shows no "Reward" line for such a task |
| Delay, s | 2 | Seconds after "ready" before the task is closed |
| Native task poll, s | 5 | How often native tasks are checked |
| Notification | on | PDA news "Task completed automatically" |

## Which tasks are closed

- **Native** (`misc\task_manager.ltx`, dynamic): at the `stage_complete` stage. Fetch tasks (`fetch_descr` /
  `fetch_func`), delivery tasks and storyline tasks are never touched.
- **Tasks of addons** (`addons.register_task`): only with `remote_ok = true` in the task table. The flag means "this task
  needs nothing from the NPC at turn-in" (`on_turn_in` and `take_fetched` get `npc = nil`). Tasks without the flag
  (including all quests of `gwd_quests`) are not closed — "return the item to the same NPC" quests would break. Tasks
  with `turn_in = false` are closed by the base itself; tasks with `turn_in_refuse(_text)` are not touched.

The list for modes 2 and 3 is the `LIST` table at the top of `gwd_task_autocomplete_main.script`: a task id or
`"@<addon id>"`.

## For task authors

If your task can be turned in without an NPC, add `remote_ok = true` to the task table:

```lua
addons.register_task({
  id = "my_task",
  remote_ok = true, -- no NPC needed at turn-in: the addon may close the task itself
  -- ...
})
```

Right now no addon sets this flag, so tasks of addons are not closed by default. The base gives the `reward` to the
player directly.

## Base requirements

The reward of native tasks without an NPC needs a fix in `task_objects.script` (`CGeneralTask:give_reward`): it used to
vanish silently without an interlocutor. A normal turn-in through a dialog works as before.

## Install

Put the `gamedata` folder into the game root, or install the package from the launcher.
