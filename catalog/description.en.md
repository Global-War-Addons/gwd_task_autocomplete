A completed task closes itself and the reward comes at once, without going back to the quest giver. Everything is off
by default: enable it in the settings, tab "Autocomplete tasks".

- **Which tasks.** Native dynamic tasks (for example, kill a squad) are closed when all the conditions are done. Fetch
  and delivery tasks and storyline tasks are never touched. Tasks of other addons are closed only if their author
  allowed it in the task definition (`remote_ok = true`).
- **Mode.** "All", "all except the list" (default) or "only the list". The list is edited at the top of the addon script.
- **Delay.** How many seconds after "ready" the task closes (2 by default).
- **Commission.** Optional: a percent of the money reward taken back (0% by default).
- **Notification.** A PDA news "Task completed automatically" with the title and the reward.

The reward goes straight to the player: money and items. Effects bound to the quest giver (relations, dialogs) work
as on a normal turn-in, if the task itself defines them.
