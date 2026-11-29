---
description: Use the admin interface to create sessions, monitor and manage participants, customize researcher chat, test apps with simulated responses, and back up the database.
---

# The admin interface

The admin interface lets you create and manage sessions, monitor participant progress, and intervene during experiments.

## Accessing the admin

The admin is available at `/admin/` on your server. During development:

```
http://127.0.0.1:8000/admin/
```

### Authentication

uproot lets you sign in with a secret login link or a password. The default setup in [`main.py`](../getting-started/project-structure.md#the-mainpy-file) supports both:

```python
upd.ADMINS["admin"] = upd.auto_login()
```

When `UPROOT_ADMIN_PASSWORD` is unset or empty and `admin` is the only admin account, uproot prints an auto-login URL when the server starts:

```
Auto login:
     http://127.0.0.1:8000/admin/login/#aBcDeFgHiJkL...
```

The link authenticates you as `admin` using a cryptographically random secret token. You can use it locally or in production. Keep the link and server logs private, and use HTTPS for [public deployments](deployment.md).

#### Password login

For password login, set `UPROOT_ADMIN_PASSWORD`, an **environment variable** (a named startup setting). Use your hosting provider’s secret settings or a `.env` file in the project directory:

```dotenv
UPROOT_ADMIN_PASSWORD='replace-with-a-long-random-password'
```

Replace the example value with a long, unique password. uproot rejects passwords shorter than five characters at startup. Keep `.env` out of Git and restrict access to it. uproot loads it automatically using [python-dotenv](https://bbc2.github.io/python-dotenv/#getting-started); existing environment variables take precedence.

Restart the server, then sign in at `/admin/` as `admin`. A non-empty password replaces the login link; `main.py` stays unchanged.

#### Multiple admin accounts

Adding or renaming accounts disables the printed login link. Give each account its own password by replacing the single-account assignment in `main.py`:

```python
import os

upd.ADMINS["admin"] = os.environ["UPROOT_ADMIN_PASSWORD"]
upd.ADMINS["researcher"] = os.environ["UPROOT_RESEARCHER_PASSWORD"]
```

[`os.environ`](https://docs.python.org/3/library/os.html#os.environ) reads environment variables. Set both variables to different, long passwords as above. A missing variable stops startup with a `KeyError`; set it and restart. Use the first assignment alone to require password login for a single account.

## Dashboard

The dashboard (`/admin/dashboard/`) shows an overview of active sessions and rooms. From here you can navigate to any session or room.

## Creating sessions

Navigate to **Sessions** → **New session** to create a session:

1. **Config:** Select which experiment config to run.
2. **Number of players:** How many player slots to create.
3. **Settings (JSON):** Optional JSON object for session settings (accessible via `session.settings`); apps can replace this JSON editor with a [custom settings form](../advanced/settings-forms.md).
4. **Custom session name:** Optional (auto-generated if omitted).
5. **Custom player names:** Optional (auto-generated if omitted).
6. **Simulate responses:** If enabled, the app’s `simulate.js` file runs on every player page load (see [App testing](#app-testing) below).

After creation, each player gets a unique URL:

```
https://your-server.com/p/{session_name}/{player_name}/
```

## Session management

The session detail page (`/admin/session/{sname}/`) is your control center during an experiment.

### Player monitor

The session page shows all players with their current status:

- **current page:** which page each player is on;
- **last seen:** when the player’s browser last reported in;
- **progress:** how far through the experiment each player is.

Filter a column by typing in the box below its name. Plain text finds cells that contain it, including in numeric columns. Start with an operator for other matches:

| Example | Meaning |
|---------|---------|
| `=abc`, `=3` | Exact text match, or numeric equality in numeric columns |
| `!=abc`, `!=3` | Not equal |
| `!abc` | Does not contain `abc` |
| `>3`, `>=3`, `<3`, `<=3` | Numeric comparison in `id`, `round`, or `member_id`; in `progress`, compares the current page number (the `25` in `25/26`) |

Text matches ignore case. Numeric equality also respects the column type: `=1.0` matches `1`, and progress `=25` matches `25/26`; text label `001` stays distinct from `1`. Operators must start at the first character. There is no AND/OR syntax. Unfinished filters and invalid numeric comparisons leave that column unfiltered; ordering comparisons on text columns do nothing. Missing values match negations but not other comparisons. Select-all selects the rows that pass the filters.

### Player actions

Select one or more players and use these actions:

| Action | What it does |
|--------|-------------|
| **Advance** | Move selected players forward one page |
| **Revert** | Move selected players back one page, but not into an earlier round or app (see below) |
| **Move to end** | Skip selected players to the end of the experiment |
| **Reload** | Force a page reload in selected players’ browsers |
| **Send message** | Display a message on selected players’ screens |
| **Mark as dropout** | Flag selected players as dropouts |
| **Redirect** | Send selected players to an external URL |
| **Set fields** | Set arbitrary field values on selected players |
| **Group/ungroup** | Manually create or dissolve groups |
| **Run `new_player`** | Initialize selected players who have not started yet, running the [`new_player`](../building/data.md#new_player) callback of every app. Players who are already initialized are not affected |

!!! note "Reverting stops at the start of rounds and apps"
    **Revert** cannot take players back into an earlier round of [`Rounds` or `Repeat`](../building/operators.md#rounds), into an earlier app, or out of the end of the experiment. uproot does not count `player.round` back down or switch `player.app` back, so anything players entered after such a revert would be saved under the wrong round or app. If any selected player would cross such a boundary, uproot shows “The action failed” and moves none of the selected players. The server log names the player and the boundary.

### Session controls

| Control | What it does |
|---------|-------------|
| **Toggle active** | Pause/resume the session (inactive sessions reject new page loads) |
| **Toggle testing** | Mark the session as a test run (useful for filtering data later) |
| **Update description** | Add a note about the session |
| **Update settings** | Modify session settings (JSON) |
| **Run `new_session`** | Re-run the `new_session` callback |

### Data browser

Click **View data** on the session page to browse all stored data in a table view. Each player’s fields are shown with their current values, timestamps, and the code location that set each value. You can filter the table by app, by [block](../building/operators.md#blocks), and by round.

Each column also has a filter box below its name. It works like the [player monitor](#player-monitor) filters, with one difference: any column holding a Python number (`int`, `float`, `Decimal`, or a NumPy counterpart) is numeric, so `>3` or `=1.0` work there. In a numeric column, `inf` counts as a number (`>3` matches it), while `nan`, unset fields, and values that are not numbers count as missing for `=`, `!=`, and comparisons. Unset fields also count as missing for text searches.

### Downloading data

Click **Download data** on the session page to download the session’s complete data as a single ZIP archive. See [Exporting data](export.md) for what is inside and how to analyze it.

### Page times

Download a CSV of page visit times showing when each player entered and left each page (available under *Other data* on the **Download data** page). Useful for measuring response times.

### Digest

If your app defines `digest(session)`, the digest view shows its output. A list of rows is a common return value. Pair it with `AdminDigest.html` in the app directory: that file must contain **only** a `main` block (do not extend `Base.html`). Lists and other non-dict values are available as `data`:

```html+jinja
{% block main %}
<p>{{ data | length }} groups so far.</p>
{% endblock main %}
```

If `digest()` returns a dictionary, its keys become template variables instead. For example, `return {"groups": rows}` makes the rows available as `groups`.

[:material-github: See the prisoners_dilemma_repeated example for a digest implementation](https://github.com/mrpg/uproot-examples/tree/main/prisoners_dilemma_repeated)

### Pipeline

If your app defines `pipeline(session, data)`, the admin can run it from the session page. Return a list of dictionaries to get a downloadable table (one row per dict):

```python
def pipeline(session, data=None):
    rows = []
    for group in session.groups(app=__name__):
        p1, p2 = group.players
        p1_data = p1.within(app=__name__)
        p2_data = p2.within(app=__name__)
        rows.append(dict(
            group=group.name,
            p1=p1.name,
            p1_cooperate=p1_data.get("cooperate"),
            p2=p2.name,
            p2_cooperate=p2_data.get("cooperate"),
        ))
    return rows
```

[`player.within()`](../building/results.md#using-playerwithin) selects values recorded in this app. Using `.get()` keeps the pipeline usable before every participant has submitted a decision.

Each key becomes a column, in the order you write the keys: above, `group` comes first and `p2_cooperate` last. Rows may have different keys. A key that first appears in a later row adds a column at the end, and in the CSV download, rows without that key leave its cell empty. In the JSONL download, each line keeps the keys in the order of its own dictionary.

uproot always calls `pipeline(session=session, data=data)`. The admin (or [REST API](../reference/admin-api.md)) can post JSON that is passed through as `data`; without a JSON body, `data` is `None`. The admin provides a built-in JSON input for this. To show app-specific instructions or status above the pipeline buttons, add `AdminPipeline.html` with a `main` block only.

[:material-github: See pipeline in the prisoners_dilemma_fancy example](https://github.com/mrpg/uproot-examples/tree/main/prisoners_dilemma_fancy) · [prediction_market example](https://github.com/mrpg/uproot-examples/tree/main/prediction_market)

## Managing rooms

Navigate to **Rooms** to see all rooms, separated into open and closed sections. See [Rooms](rooms.md) for details on room configuration.

From a room’s admin page you can:

- see which participants are waiting in the room (with live label tracking);
- create a session with pre-assigned player slots;
- edit room settings (config, labels, capacity) when no session is associated.

When a session is associated, the room’s admin page shows:

- **room status:** open/closed, capacity, and join mode (free join or restricted);
- **close room**/**Reopen room:** stop or resume accepting new participants without affecting the running session (see [Closing and reopening a room](rooms.md#closing-and-reopening-a-room));
- **disassociate:** unlink the session, so the room can be reused.

## Admin chat

The admin chat lets experimenters communicate directly with individual participants during a running session. Open it from the session detail page by clicking the chat icon next to a player.

Features:

- **Per-player channels:** Each participant gets a private conversation with the experimenter.
- **Enable/disable replies:** Control whether the participant can write back or only receive messages.
- **Participant-side widget:** A floating chat button appears on the participant’s screen when the admin sends a message.
- **Real-time updates:** Messages appear instantly on both sides via WebSocket.

Participants see a small button in the bottom-left corner. Messages from the experimenter appear in a pop-up chat window. Whether the participant can reply is controlled by the toggle in the admin view.

!!! note
    Admin chat channels are created automatically the first time the admin sends a message to a participant. No setup is required in your app code.

### Changing how the experimenter appears

By default, the chat button and the title of the chat window say “Chat with Research Coordinator.” Your messages appear under the name “Research Coordinator.” Your lab may use another name, such as “Lab assistants.” To change both, add these lines to `main.py` before the final `if __name__ == "__main__":` block:

```python
upd.TEMPLATE_DEFAULTS["buddy_label"] = "Chat with the lab assistants"
upd.TEMPLATE_DEFAULTS["buddy_sender"] = "Lab assistants"
```

`buddy_label` replaces the text on the chat button and the title of the chat window. `buddy_sender` replaces the name on your messages, both for participants and in the admin chat. Both are part of [`upd.TEMPLATE_DEFAULTS`](../building/pages.md#changing-a-switch-for-the-whole-project).

!!! warning "Set both"
    The two switches are independent. If you set only `buddy_sender`, the button still says “Chat with Research Coordinator.”

Set `buddy_sender` in `main.py`, not with `{% set %}` in a template. The admin chat reads only the value from `main.py`, so participants would see a different name from the one you see.

`buddy_label` and `buddy_sender` show the same text to all participants, whatever their language. If your study runs in several languages, leave both unset and [translate](../building/pages.md#translations) uproot’s phrases “Research Coordinator” and “Chat with Research Coordinator” instead. The name on messages is translated in the browser, so keep [`disable_terms`](../building/pages.md#base-template-switches) at `False`.

To replace the image on the chat button, put a file in the [`_static/` folder at your project root](../building/pages.md#project-wide-static-files) and give its name:

```python
upd.TEMPLATE_DEFAULTS["buddy_image"] = "lab-logo.png"
```

Give the file name relative to `_static/`, without the `_static/` prefix. uproot looks in the current app’s `_static/` directory first, then in the project’s `_static/` directory. Set `buddy_image` back to `None` to use the built-in image.

uproot shows the image at its original size, so use a small one. The built-in image is 80 × 80 pixels. uproot does not check that the file exists: if the name is wrong, participants see a broken image.

## App testing

uproot supports automated page interactions via a `simulate.js` file in each app. When a session is created with the **Simulate responses** option enabled, `simulate.js` runs on every player page load.

This lets you verify that your experiment works end-to-end without manually clicking through as a participant.

The fastest way to run a simulated session is from the command line: [`uproot start`](../reference/cli.md#uproot-start) with the `--simulate` flag starts the server with a room whose session has simulation enabled.

```console
uv run uproot start myconfig --simulate
```

Open the printed room link and watch the app play itself.

### Writing simulate.js

When you create a new project with `uproot setup`, a template `simulate.js` is generated automatically. Register a handler with `uproot.simulate.on()` and use the simulation helpers to fill fields and submit:

```javascript
uproot.simulate.on("my_app/Decision", (sim) => {
    sim.choose("choice", sim.random(["A", "B"])).submit();
});
```

The page key passed to `uproot.simulate.on()` is `"app_name/PageClassName"`.

| Helper | What it does |
|--------|----------------|
| `sim.fill(name, value)` or `sim.fill({age: 30, name: "Ada"})` | Set one or several input values |
| `sim.choose(name, value)` | Select a radio button or dropdown option |
| `sim.check(name)` / `sim.uncheck(name)` | Toggle a checkbox |
| `sim.oneOf(name, values)` | Choose a random value from an array |
| `sim.chooseAnyRadio()` | Pick a random radio button on the page |
| `sim.random(array)` | Return a random element |
| `sim.integer(min, max)` | Return a random integer in `[min, max]` |
| `sim.submit()` | Submit the page |
| `sim.value(name)` | Read the current value |
| `sim.element(name)` / `sim.field(name)` | Find a DOM element |

The setters (`fill`, `choose`, `check`, `uncheck`, `select`, `oneOf`, and `chooseAnyRadio`) and `submit` return `sim`, so you can chain them. Lookup helpers such as `value`, `element`, and `field` return the requested value or DOM element instead. Pages with no fields can just call `sim.submit()`.

!!! warning
    Simulation is session-level and permanent. Once a session is created with simulation enabled, it cannot be disabled for that session. Create a new session without the option to run without simulation.

[:material-github: See simulate.js in the prisoners_dilemma example](https://github.com/mrpg/uproot-examples/tree/main/prisoners_dilemma)

## Server status

The status page (`/admin/status/`) shows:

- database size;
- installed package versions;
- environment variables;
- active authentication sessions.

### Announcements

The status page also has a button that checks whether the uproot developers have posted important announcements, such as security fixes, for your version. Check regularly while you run studies. Once the server has been running for a minute, the dashboard and status page remind you if you have never checked or your last check was over a week ago. Click “Dismiss nudge” on the status page to silence the reminder for ten years.

uproot never contacts uproot.science on its own—only when you click this button, click “Submit praise” in the footer, or run [`uproot announcements`](../reference/cli.md#uproot-announcements). Participants’ browsers never contact it at all (see [Why uproot?](../why-uproot.md#your-participants-talk-only-to-your-server)).

If your server must never make outside connections, for example in an isolated lab network, switch these features off in `main.py`:

```python
upd.UPSTREAM = False
```

The server then never contacts uproot.science, and the announcement and praise buttons and reminders disappear from the admin interface. You then need to check for announcements some other way, for instance by visiting [uproot.science](https://uproot.science/) now and then.

## Database dump

Download a complete database dump from `/admin/dump/`. This is equivalent to running `uproot dump` from the CLI.

## Summary

| Page | URL | Purpose |
|------|-----|---------|
| Dashboard | `/admin/dashboard/` | Overview of sessions and rooms |
| Sessions | `/admin/sessions/` | List all sessions |
| New session | `/admin/sessions/new/` | Create a session |
| Session detail | `/admin/session/{sname}/` | Monitor and control a session |
| Admin chat | `/admin/session/{sname}/chat/` | Chat with individual participants |
| Data browser | `/admin/session/{sname}/viewdata/`{ .text-nowrap } | Browse session data |
| Data download | `/admin/session/{sname}/data/` | Download session data as a ZIP archive |
| Rooms | `/admin/rooms/` | List all rooms |
| Status | `/admin/status/` | Server information |
