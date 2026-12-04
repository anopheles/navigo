# navigo v1 specification

navigo is a fast, keyboard-driven terminal client for Navidrome and other Subsonic/OpenSubsonic servers, written in Go. It runs on Linux, macOS and Windows; Linux is the primary target for end-to-end testing.

**Main goal: easy to learn.** A new user must be able to search a track, jump to its album, select tracks, queue and play them without reading any docs. Keys are vim all the way, and every one can be rebound.

This spec collects the decisions made on the planning map, [anopheles/navigo#1](https://github.com/anopheles/navigo/issues/1). Each section states what v1 does and links to the ticket holding the reasoning and the alternatives. The words navigo uses are defined in [`GLOSSARY.md`](../GLOSSARY.md), and the hard-to-reverse choices are recorded as ADRs in [`docs/adr/`](adr/). The [last section](#the-walking-skeleton-and-this-spec) lists what the walking skeleton in this repo already does and what is still to build.

## Contents

1. [Scope](#scope)
2. [Architecture](#architecture)
3. [Domain model](#domain-model)
4. [Server API](#server-api)
5. [Login and credentials](#login-and-credentials)
6. [Configuration](#configuration)
7. [Screens and navigation](#screens-and-navigation)
8. [Keys](#keys)
9. [Discoverability](#discoverability)
10. [Search](#search)
11. [Queue and playback](#queue-and-playback)
12. [Offline cache and sync](#offline-cache-and-sync)
13. [ListenBrainz Recommendations](#listenbrainz-recommendations)
14. [Resume](#resume)
15. [Offline, errors and messages](#offline-errors-and-messages)
16. [OS media controls](#os-media-controls)
17. [Colours](#colours)
18. [Cover art](#cover-art)
19. [Testing](#testing)
20. [Licence and dependencies](#licence-and-dependencies)
21. [Filled in while writing this spec](#filled-in-while-writing-this-spec)
22. [The walking skeleton and this spec](#the-walking-skeleton-and-this-spec)

## Scope

**In v1:**
- Browsing: Home, Artists, Albums, Playlists, Search and Help.
- Playback through mpv, with a queue edited like a vim buffer.
- Playlist editing on the server, and starring.
- OS media controls.
- An offline library cache.
- Login with the OS keyring.
- Full key rebinding in YAML.
- **Added after the first release** ([#48](https://github.com/anopheles/navigo/issues/48)): ReplayGain, Resume (the queue comes back at the next start) and colour roles.
- **Recommendations** ([#47](https://github.com/anopheles/navigo/issues/47)): a Mix leans toward the user's ListenBrainz Recommendations once `listenbrainz.user` is set.

**Out of scope:**
- **Beyond-parity features:** lyrics, scrobbling settings and multiple servers. Cover art is built ([#60](https://github.com/anopheles/navigo/issues/60)); artist and playlist images are not.
- **ListenBrainz beyond Recommendations** ([#47](https://github.com/anopheles/navigo/issues/47)): scrobbling to it (Navidrome does), its generated playlists, and Recommendations not in the library.
- **Offline playback** (downloading audio) ([#9](https://github.com/anopheles/navigo/issues/9)).
- **Release packaging** (goreleaser, package managers).
- **A single accent colour:** one colour driving several roles; roles are recoloured one by one or by a named theme ([#52](https://github.com/anopheles/navigo/issues/52)).
- **Free-text filtering within a list:** `/` jumps between matches, and the Search section covers the whole library ([#26](https://github.com/anopheles/navigo/issues/26)).

## Architecture

Decided in [What is navigo's architecture and domain model?](https://github.com/anopheles/navigo/issues/10), with ADRs [0001](adr/0001-single-writer-core-with-effects-as-data.md)–[0004](adr/0004-shuffle-reorders-the-queue.md); [0006](adr/0006-mix-is-picked-from-the-cache.md), [0007](adr/0007-a-mix-around-a-seed-asks-the-server-for-similar-artists.md) and [0009](adr/0009-the-saved-queue-lives-on-the-server.md) came after v1.

**State flow:**
- A **UI-free core** (`internal/app`) holds the session state: library snapshot, queue, register, undo history, player status and offline state.
- `Apply(state, event)` returns the new state and **effects as plain data**, such as `Play`, `SetNeighbours`, `FetchSync`, `Scrobble`, `PublishNowPlaying` and `Notice`.
- The Bubble Tea model is the only caller of `Apply`. A runner executes the effects as commands and sends their results back as events.
- Every input arrives as a message on that one path: key presses, mpv events, MPRIS calls, sync results. Cursors, section paths and the jump list stay in the UI.
- Player effects run strictly in the order the core issued them, even though Bubble Tea runs commands concurrently.

**Package layout:**

```
cmd/navigo/          wiring only
internal/app/        core: session state, queue, register, effects
internal/library/    domain types, snapshot, cache file, sync, search
internal/subsonic/   thin HTTP client (+ subsonictest: the fake server)
internal/listenbrainz/ Recommendations client (+ a fake ListenBrainz)
internal/mpv/        IPC client + process spawn
internal/player/     Player interface, mpv adapter, in-memory fake
internal/mediactl/   MediaControls: MPRIS on Linux, stubs elsewhere
internal/keymap/     engine, notation, binding table
internal/command/    command-line parser + registry
internal/config/     config.yaml, per-OS paths
internal/creds/      password sources and the keyring
internal/ui/         Bubble Tea model, windows, lists, bars, login form
```

**Player:** this hides mpv completely (process, IPC, playlist, entry IDs). Its interface:
- **Calls:** `Play(Span{Prev, Current, Next})`, `SetNeighbours(prev, next)`, `Pause`/`Resume`, `SeekTo`/`SeekBy`, `SetVolume`, `SetReplayGain(mode, preamp)`, `Stop`.
- **Events:** `TrackStarted`, `TrackEnded{Finished|Stopped|Failed}`, `Position`, `Paused`, `Buffering`, `Volume`, `Died`.
- **Adapters:** two, the mpv one and an in-memory fake.

**mpv** ([#4](https://github.com/anopheles/navigo/issues/4), [ADR 0002](adr/0002-navigo-owns-the-queue.md)):
- **Spawn:** navigo starts its own mpv with `--idle=yes --no-terminal --no-video --audio-display=no --no-config --load-scripts=no --ytdl=no`, `--replaygain=<mode>` and `--replaygain-preamp=<dB>`, then `player.mpv_args`, then `--input-ipc-server`.
- **IPC:** a unix socket in a 0700 temp directory, or a unique named pipe on Windows (go-winio). No cgo.
- **Playlist:** mpv holds only the previous, current and next queue entries, so playback is gapless and mpv's own Previous works. navigo owns the queue.
- **Stream URLs:** signed with a fresh salt, sent over IPC only, never on the command line. The minimum mpv is 0.38.

**Logging:** `log/slog` to `navigo.log` in the user cache directory, at warn level, or debug with `--debug` / `NAVIGO_DEBUG=1`. Tokens and stream URLs are never logged, and nothing goes to the terminal while the TUI runs.

**Build:** module `github.com/anopheles/navigo`, Go 1.26, `CGO_ENABLED=0` for linux, darwin and windows on amd64 and arm64.

## Domain model

[#10](https://github.com/anopheles/navigo/issues/10), [#21](https://github.com/anopheles/navigo/issues/21). Terms: **Library**, **Artist**, **Album artist**, **Appears on**, **Queue**, **Queue entry**, **Group** in the glossary.

- IDs are typed strings: `ArtistID`, `AlbumID`, `TrackID`, `PlaylistID`.
- A **Track** carries its artist and album names for display, **each artist the server credits it with** (OpenSubsonic's per-track list), disc and track numbers, and its duration.
- The **Library** is an immutable snapshot (maps by ID plus ordered slices) that a sync replaces in one step. Artists carry the server's sort name.
- **Artists** are everyone credited on a track or as an album artist, Various Artists included. Composers, conductors and other roles are left out.
- The queue holds **queue entries** (`EntryID` + track), so one track can be queued twice and edits and undo stay unambiguous.
- **Shuffle** is a one-shot, undoable reorder of the queue ([ADR 0004](adr/0004-shuffle-reorders-the-queue.md)). **Repeat** is a mode: off, all or one.
- A **Mix** is a one-shot, undoable replacement of the queue with tracks picked from the cache, from the whole library or around a **Seed** ([ADR 0006](adr/0006-mix-is-picked-from-the-cache.md)). Around a seed, the server's **similar artists** count too when it can be reached ([ADR 0007](adr/0007-a-mix-around-a-seed-asks-the-server-for-similar-artists.md)). It is not a mode: the picked tracks are ordinary queue entries. When set up, a Mix leans toward the user's **Recommendations** from ListenBrainz ([ADR 0008](adr/0008-listenbrainz-is-a-second-optional-service.md)).

## Server API

[Which Subsonic/OpenSubsonic API surface does navigo v1 need?](https://github.com/anopheles/navigo/issues/2), plus timeouts from [#23](https://github.com/anopheles/navigo/issues/23).

- **Client:** navigo's own thin JSON client (`f=json`, `v=1.16.1`). Token+salt auth with a **fresh salt per request** and per stream URL, and never `p=`.
- **Endpoints:**
  - session and library: `ping`, `getOpenSubsonicExtensions`, `getArtists`, `getArtist`, `getArtistInfo2` (similar artists for a Mix around a seed: `count=20`, without `includeNotPresent`, so only library artists come back), `getAlbumList2`, `getAlbum`, `getPlaylists`, `getPlaylist`, `search3`;
  - playback: `stream`, `getCoverArt`, `scrobble`;
  - the saved queue: `getPlayQueue`, `savePlayQueue`, or `getPlayQueueByIndex`, `savePlayQueueByIndex` when the server offers `indexBasedQueue` ([Resume](#resume));
  - stars, ratings and change detection: `star`/`unstar`, `setRating` (one call per track), `getStarred2`, `getScanStatus`, `getIndexes`;
  - playlist edits: `createPlaylist` (also with `playlistId`, to reorder: it replaces the tracks), `updatePlaylist` (also with `name`, to rename), `deletePlaylist`.
- **Extensions:** `formPost` (calls go as POST once offered, keeping tokens out of URLs), `indexBasedQueue` (the saved queue's current entry is an index, not a track ID) and `transcodeOffset` (seeking in transcoded streams). Optional features are gated on `getOpenSubsonicExtensions`.
- **Limits:** Navidrome caps list endpoints at 500. An empty-query `search3` lists the whole library with offsets; that's the sync path, with a `getAlbumList2`+`getAlbum` fallback.
- **Scrobbles:** `stream` doesn't count a play. navigo sends `scrobble submission=false` when a track starts and `submission=true` after half the track or 4 minutes listened, whichever comes first, once per queue-entry play. Seeks don't count toward that.
- **Timeouts:** 10 s for API calls, 60 s per sync page, 2 s for a Mix's similar-artist lookups, 3 s for the saved queue ([Resume](#resume)).
- **Errors:** a failed response is `subsonic-response.status="failed"` with a code: 40 wrong credentials, 41 token auth unsupported (clear message, no fallback to a plain password), 70 not found.

## Login and credentials

[How does navigo log in and store server credentials?](https://github.com/anopheles/navigo/issues/15)

**Login form:**
- It's full-screen, and opens on first run, when the saved credentials are rejected, and on `:login`.
- It asks for server URL, username and password, checks them with `ping`, shows errors in place, and saves only on success.
- Errors are in words, not Go's error chain ([#145](https://github.com/anopheles/navigo/issues/145)): `nothing answers at host:port · is the server running?`, `can't find the host music.example · check the URL`, `the server didn't answer in time · …`, `that URL isn't a Subsonic server · check its path`; the full error goes to the log. Credentials the server rejects say where they came from: `… in ~/.config/navigo/config.yaml`, or `… the password saved for it`.
- Every line wraps inside the box, at most 60 columns of text and never wider than the screen, and paths start with `~`. The footer says `<Esc> back` under `:login` and `<Esc> quit` on first run; while the keyring question is open it shows its answers, `y save it there  n only for this session`. Below the fields the form says the password goes to the system's keyring. The URL's placeholder reads `e.g. https://music.example.com`, so it can't be mistaken for a value without colour.
- A URL without a scheme tries `https://`, then `http://`.

**Password sources**, in order:
1. `server.password_command`: its first line of output;
2. `server.password` in the config;
3. the OS keyring (go-keyring), under service `navigo` and key `user@url`.

The form saves to the keyring. If the keyring isn't available, it offers (y/n) to write the password into `config.yaml` instead.

**At runtime** the password is kept in memory only and a fresh token is made for each request. No token is ever written to disk.

**Rules:**
- `:logout` deletes the keyring entry and the stored [Recommendations](#listenbrainz-recommendations), and returns to the form. Logging in as another user or server starts a fresh session.
- If `config.yaml` holds a password and group or others can read it, navigo warns but still runs (Unix only). navigo creates the file with mode 0600.
- No API-key login in v1 (Navidrome 0.63 doesn't offer it). One `server:` block only.

## Configuration

One YAML file, `navigo/config.yaml` under the user config directory (`$XDG_CONFIG_HOME` or `~/.config` on Linux, `~/Library/Application Support` on macOS, `%AppData%` on Windows). `--config` points elsewhere. Every key is optional.

```yaml
server:
  url: https://music.example.com
  user: ann
  password_command: pass show navidrome   # or password: …, or nothing (keyring)

listenbrainz:        # Recommendations for a Mix; off without user
  user: ann
  url: https://api.listenbrainz.org       # the default; or a self-hosted ListenBrainz

player:
  mpv_path: /opt/mpv/bin/mpv               # when mpv isn't on PATH
  mpv_args: [--audio-device=pulse/hdmi]    # extra mpv options; must start with --
  replaygain: track                        # off | track | album
  replaygain_preamp: 0                     # dB, -15 to 15
  radio: false                             # start with the radio on

hints: true          # the hint line; :hints on|off for the session
powerline: false     # Nerd Font arrows between the now-playing bar's blocks
resume: true         # bring the queue back at the next start (false = off)
sync_queue: false    # also keep the queue on the server, so other devices start from it

cover_art: true      # the playing album's cover: true, false, blocks or kitty

theme: catppuccin-mocha   # a named palette for the roles (optional)
colors:              # recolour a role on top of it; '#rrggbb' or an ANSI name or 0-15
  playing: green     # or cover: the colour of the playing album's cover
  key: yellow
  error: red
  selection: gray

keys:
  leader: '\'        # expanded at load
  timeout: 1000      # ms before an ambiguous prefix runs its shorter binding
  hints: true        # prefix menus after a pure prefix
  hint-delay: 500    # ms before a prefix menu appears
  defaults: true     # false = start every mode and scope empty
  normal:
    global:
      '<C-d>': half-page-down
      '<leader>x': 'seek +60'
    queue:
      'D': queue-clear
      'J': ~           # delete: fall through to the wider scope
    albums:
      'd': nop         # dead key
  visual:
    global: {}
  cmdline:             # Command-line, Search and Prompt share it
    '<C-k>': kill-to-end
  search:              # the library search prompt, before cmdline; single keys
    '<Tab>': add-next
    '<C-k>': ~         # back to cmdline's <C-k>
```

**The `keys:` block** ([How is rebinding expressed in the YAML config?](https://github.com/anopheles/navigo/issues/7)):
- It's nested as mode → scope → key sequence → command line, with vim key notation.
- `~` deletes a binding, `nop` makes a dead key, and `defaults: false` wipes all defaults.
- A binding in `normal` whose command is a motion also applies in Visual mode and after an operator.
- **Validation:** a YAML syntax error is fatal. A bad binding is skipped, and all problems are listed in a popup as `config.yaml:LINE:COL: message`. navigo refuses to start if the final table offers no way to quit, and `navigo check-config` validates and exits non-zero.
- **Session changes:** `:nmap`/`:vmap`/`:cmap` (with `--in <scope>`) and the `unmap` forms last for the session only. `:reload-config` rebuilds the table and discards them.
- Only the y/n keys of a Confirmation can't be rebound.

**The new keys** ([#53](https://github.com/anopheles/navigo/issues/53)):
- `player.replaygain` is `off`, `track` (the default) or `album`; `player.replaygain_preamp` is in dB, from -15 to 15, default 0. [Queue and playback](#queue-and-playback).
- `player.radio` (`true` or `false`, the default) starts each session with the [Radio](#queue-and-playback) on; `:reload-config` applies a change in the file.
- `resume` is on unless set to `false`. [Resume](#resume).
- `theme` names a palette for the roles; `colors` then recolours single roles on top of it. [Colours](#colours).
- `colors` takes the roles `playing`, `key`, `error` and `selection`. [Colours](#colours).
- **Validation:** a bad value (an unknown mode, a preamp that isn't a number or is out of range, a colour that can't be read) is skipped, keeps its default and is listed in the same popup as bad bindings, as `config.yaml:LINE:COL: message`. Unknown top-level keys are still ignored, but an unknown role inside `colors` is reported. `navigo check-config` covers all of it.
- **`:reload-config`** applies all three again: ReplayGain returns to the configured mode and preamp (dropping a `:replaygain` override), colours change at once, and `resume: false` stops saving, deletes this device's saved queue and stops reading and writing the server's, which stays as it is.

**`listenbrainz`** ([How does the user turn it on?](https://github.com/anopheles/navigo/issues/82)):
- `user` turns [Recommendations](#listenbrainz-recommendations) on; without it they're off. There's no `enabled` key and no `:` command that sets it. `url` defaults to `https://api.listenbrainz.org`.
- **Validation:** an empty `user` or a `url` that isn't `http(s)` is skipped, listed in the same popup, and leaves Recommendations off. Whether the user exists is only found out by the first fetch; `navigo check-config` stays offline.
- **`:reload-config`:** turning them on, or changing `user` or `url`, fetches at once (past the 24 h wait); turning them off stops a Mix leaning toward them at once and deletes the stored list.

## Screens and navigation

[What screens, layout and navigation model does navigo have?](https://github.com/anopheles/navigo/issues/8), [#13](https://github.com/anopheles/navigo/issues/13), [#21](https://github.com/anopheles/navigo/issues/21).

**Layout** (top to bottom):
- **Two windows** side by side. The **library window** (3/5 of the width) shows one list at a time, drilled into with `l`/`<CR>` and out with `h`; in Artists, Albums and Playlists it shows columns (see Sections) instead. The **queue window** (2/5) always shows the queue; its title gives the count and total length, `Queue (12) · 48:10` ([#61](https://github.com/anopheles/navigo/issues/61)). While rows are off screen, its bottom edge counts them, `↑ 4 · ↓ 10 more`, so that tracks added below the view still show.
- **The hint line.**
- **The progress rule**: a faint rule under the windows that fills as the track plays.
- **The now-playing bar** (1 line, never focused), laid out like a Neovim status line: the mode (`NORMAL`, `VISUAL`, `COMMAND`, `SEARCH`, or `PROMPT` while a name or a filter is typed) on a block of colour, ■/▶/⏸, then title — artist · album; on the right the indicators and the repeat and volume flags, the position in the queue (`2/6`, or `6 in queue` with nothing playing) and elapsed/total time. `powerline: true` joins its blocks with a Nerd Font's arrows. When the bar is narrow, the indicators and flags take short forms, the least important first (`repeat all` → `rep all`, `offline · next try in 8s` → `offline`, `⟳ syncing` → `⟳`, a problem with mpv → its first part, `mpv not found`), then the least important go; a problem with mpv takes the track's room rather than go, and is cut only when nothing else fits ([#148](https://github.com/anopheles/navigo/issues/148)).
- **The status line**, which shows messages, the `:` line and pending keys.

**Windows:**
- **Switching:** `<C-w>w` (and `<Tab>`) moves to the other window; `<C-w>h` (`window-left`) moves to the library window and `<C-w>l` (`window-right`) to the queue window, whichever has the focus, and in the window they name do nothing and say nothing ([#175](https://github.com/anopheles/navigo/issues/175)). None of them enters the jump list. To move between windows as between tmux panes, bind `<C-h>` and `<C-l>` to them; they aren't defaults, because tmux navigators take those keys and some terminals send `<C-h>` as Backspace.
- **Closing the other window:** `<C-w>o` (`window-only`) keeps the window with the focus, as Vim's does, and closes the other: from the library it closes the queue window, from the queue the library window ([#176](https://github.com/anopheles/navigo/issues/176), [#187](https://github.com/anopheles/navigo/issues/187)). It says how to open it again, `queue closed · <Tab> opens it` or `library closed · <Tab> opens it`, and the focus stays. The window left takes the whole width as on a narrow terminal: the library with all the columns of Artists, Albums and Playlists, the queue with the card at its head. Anything that goes to the closed window opens it again: for the queue `<Tab>`, `<C-w>w`, `<C-w>l`, `'q`, `:queue`, `gp`, `<C-q>` in the search prompt and the jump list; for the library `<Tab>`, `<C-w>w`, `<C-w>h`, the sections' jumps, search and the jump list. It is not a toggle: pressed again, `<C-w>o` repeats how to open the other window. Closing lasts for the session only, also on a narrow terminal, so widening the terminal keeps the window closed.
- **Both windows again:** `<C-w>=` (`window-both`) opens the closed window and keeps the focus where it is; with both shown it does nothing and says nothing. On a narrow terminal it ends the closing and says `too narrow for both windows`, so widening shows both.
- **Vim's Ctrl spellings:** `<C-w><C-w>`, `<C-w><C-h>`, `<C-w><C-l>` and `<C-w><C-o>` do what `<C-w>w`, `<C-w>h`, `<C-w>l` and `<C-w>o` do. Help lists them; the `?` key menu and the table below show the plain ones only.
- **Narrow terminals:** below 100 columns only one window is shown at a time, and `<C-w>w`/`<Tab>` swaps them, as `<C-w>h`/`<C-w>l` choose which.
- Window widths are fixed.

**Popups** (a Confirmation, track info, the key menu, `:messages`, the playlist popup) appear over both windows. They take the `popup` scope, and `q`/`<Esc>` close them. Search (`s`, `:search`) closes one first, as its prompt takes `q` and `<Esc>`.

**Track info** (`i`, `:info`; `i` closes it again, as do `q` and `<Esc>`) shows a track's artists, album, year, track and disc, length, file and plays, rating and star. The file is two lines: `Format  FLAC · 24-bit / 96 kHz · 2304 kbps`, from the server's suffix, bit depth, sample rate and bit rate, leaving out what it doesn't report; and `Path`, the file's path under the music folder, wrapped after a `/` so all of it shows. Navidrome makes the path up from the tags (`Artist/Album/01 - Title.flac`) unless "Report Real Path" is on for navigo's player in its Players settings, or `ND_SUBSONIC_DEFAULTREPORTREALPATH` is set; navigo shows what the server sends and can't tell the two apart. Both come with the library sync and are cached, so they show offline.

**Sections:** Home, Artists, Albums, Playlists, Search, Help. Every Home list shows its count in the title (`Home › Most played (2)`), and the Mix row says what `<CR>` does there, `Mix · plays tracks picked for you, in place of the queue`. Off a track, `ga`, `gr` and `*` act on what plays, as `gm` and `i` do, and a starred track that plays shows `★` in the now-playing bar ([#156](https://github.com/anopheles/navigo/issues/156)). There is no Tracks section. Each section remembers its drill-down path and cursor. A mark for the section you are in (`'h` in Home) goes to the section's own list, so `'h'h` is Home's top. A list longer than its window shows the cursor's row and the total on its bottom edge, `╰─ 33/510 ─`. When the queue takes the focus (`<Tab>`, `<C-w>l`, `'q`) and another track plays than when it last had it, its cursor goes to that track; otherwise it stays where it was left ([#154](https://github.com/anopheles/navigo/issues/154)).
- **Home:** Mix, which runs a whole-library Mix (`:mix library`) rather than opening a list, then the album lists in this order: Recently added, Most played, Recently played; then Played this session; then Random albums; then Forgotten favourites and Never played; then Starred albums; then Starred tracks; then, while [Recommendations](#listenbrainz-recommendations) are on, Recommended.
- **Forgotten favourites** and **Never played**: two lists for finding your own music again, chosen from the cache (so offline too) each time one opens, at most 50, and kept as chosen while open; `:sort` and `:filter` work as on Home's other track and album lists.
  - **Forgotten favourites:** tracks starred or rated 4★ or more and not played in 6 months, or never played, picked as a Mix picks (starred and 5★ ones more often; at most 3 per artist and 2 per album, never one artist twice in a row). Empty: `nothing forgotten · favourites unplayed for 6 months show up here`.
  - **Never played:** albums none of whose tracks has played, whose own play count is 0, and that aren't in the server's Most or Recently played, at random, at most 2 per album artist; the server's lists win over the cache's counts, which can lag ([#156](https://github.com/anopheles/navigo/issues/156)). Empty: `you've played something from every album`.
- **Played this session** ([#99](https://github.com/anopheles/navigo/issues/99)), also `:played`: the tracks that started playing since navigo started, the most recent first, each once (a track that plays again moves back to the top), at most 500, titled `Played this session (12)`. A track counts when it starts, skipped or not, offline too. It is kept in memory only: a new start begins it empty. The list follows playback while open, its cursor staying on its track as rows are added above. Rows, keys, `:sort` and `:filter` are as on Recommended. Empty: `nothing played yet this session · <CR> on a track plays it`.
- **Starred tracks** ([#95](https://github.com/anopheles/navigo/issues/95)): the starred tracks the library has, from the cache (so offline too), most recently starred first, titled `Starred tracks (42)`. The cache keeps when each artist, album and track was starred (`getStarred2`'s `starred`; a star made in navigo takes the time the server accepted it; cache version 4). A starred track the library lacks is left out until a sync. The list is the tracks starred when it opened: one unstarred there keeps its row, without its `★`, until the list opens again, and one starred elsewhere shows up then. Rows, keys, `:sort` and `:filter` are as on Recommended, and `:sort` takes `starred` too (`:sort starred` is oldest first; `:sort` alone puts newest first back). Empty: `nothing starred yet · * stars the track under the cursor`.
- **Artists:** every artist with at least one track, sorted by the server's sort name. Drilled into (below 60 columns), each row shows the artist's own album count, or "appears on N" for artists with no albums of their own; in columns, the name only.
- **An artist's page:** their own albums, then a `── Appears on ──` heading (skipped by the cursor) and the albums where they only have tracks. `{`/`}` jump between the two groups. Opening an Appears on album puts the cursor on that artist's first track. `:sort` and `:filter` take the same fields as Albums and work on each group on its own, under its heading; a group filtered empty loses its rows, and the heading goes when Appears on is empty.
- **Columns** ([#111](https://github.com/anopheles/navigo/issues/111)): Artists, Albums and Playlists show their path side by side, as Artists | Albums | Tracks, Albums | Tracks and Playlists | Tracks, in the library window beside the queue. As many as fit show, each at least 28 cells wide and always at least two: two from 100 cells, all three from 147. Those shown slide along the path to keep the focus and the preview right of it (Artists | Albums, then Albums | Tracks), and the window's title gives the whole path. Below 100 cells there is one window, so the columns take the whole width, all of them, and the queue is one `<Tab>` away, as on any narrow terminal. They replace the drill-down there; below 60 columns those sections drill down as before.
  - **Keys:** the same as the drill-down's, as the columns are its path. The focus is the deepest list opened: `j`/`k` move in it, `l`/`<CR>` open the row under the cursor (the focus moves one column right), `h` goes back (one column left). The columns right of the focus are previews of what is under its cursor, which follow it and have no cursor; a column left with `h` becomes a preview again and forgets its cursor, so `l` opens it at its top. Visual mode, `{`/`}`, `<C-o>`/`<C-i>`, `ga`/`gr` and each section's remembered path work as before; Visual stays in the focused column.
  - **Widths and titles:** Artists : Albums : Tracks take 3 : 4 : 5 of the width, and two columns 4 : 5. Each column's first row names it (`Artists`, the artist, the album), with its sort or filter, and the window's title is the path, as in the drill-down; across the whole width, it is the section and the focused column's sort or filter instead (`Artists (year ↓)   <Tab> queue`).
  - **Rows:** artists show their name only; an artist's albums their name and year (Appears on included); the Albums section's albums their name and artist, and the year from 40 cells; playlists their name and `N tracks`; tracks below 39 cells their number, title and length, and from 39 cells the full row. Marks show in every column, previews included. An empty preview says `empty`, and an empty list once opened says why, as Empty lists below do.
  - **`:sort` and `:filter`** belong to the column: set on an artist's albums, they stay as the cursor moves to other artists, in the preview and in the list `l` opens, until `:sort` or `:filter` alone clears them. They last for the session.
  - **Mouse:** a click on a row in any column moves that column's cursor there and focuses it, closing the columns opened right of it or opening a preview; a second click within 400 ms does what `<CR>` does. The wheel focuses the column under it and scrolls it.
  - The queue's cover card shows when the queue does.
- **Marks in library lists** ([#93](https://github.com/anopheles/navigo/issues/93)): a track already in the queue shows `•` in its row's gutter (after the cursor's `▎`), and the track that plays shows `▶` instead ([#147](https://github.com/anopheles/navigo/issues/147)), and an album with any queued track shows it before its name. A starred row keeps its `★`, and a rated track shows `★3` after its title. Artists and the queue window carry no marks, and rows under 40 cells keep the `•` and drop the rating. Every mark is a glyph, so none needs colour.
- **Empty lists** ([#103](https://github.com/anopheles/navigo/issues/103)): a list with no rows says why in one line and what to do: no playlists (`:playlist-new`), an empty playlist (`:playlist-add`), nothing starred (the star key), nothing played, an empty library (`:sync`), a `:filter` that matches nothing (`:filter` alone shows all), and a search with no hits. Offline, the line says what waits for the server instead.
- **Adding to a playlist** ([#94](https://github.com/anopheles/navigo/issues/94)): `gl` (or `:playlist-add` alone) opens a popup titled with what goes in (`add Blue Hour to…`, `add 12 tracks to…`): the selection, or the track, album or playlist under the cursor, or the queue row. It is refused before it opens, with the usual message, offline, before the first sync, on an artist row or with nothing under the cursor. Its rows are `new playlist…`, then the playlists added to this session (by any means, including a playlist made with tracks), the most recent first, then the rest as the Playlists section has them, each with `N tracks`; the cursor starts on the first playlist, so `gl<CR>` adds to the one used last. `<CR>` adds to the end of it. `/` filters the rows as the `:` line matches commands (name prefix, word starts, then scattered letters); `<CR>` keeps the filter and `<Esc>` puts it back. While filtering, the top row reads `new playlist "morning"`. Picking it asks for a name on the bottom line (`new playlist: `, filled with the filter), refuses a name another playlist has, and makes the playlist as `:playlist-new` does. `q`/`<Esc>` close the popup and keep a selection; adding or making the playlist ends it. The session's order is kept in memory only.
- **Help:** generated from the bindings in effect, and searchable with `/`. It opens on a two-line legend, which the key menu shows too: how keys are written (`<CR> Enter · <C-x> Ctrl+x · <S-Tab> Shift+Tab · 'b ' then b`) and what the marks in lists mean (`• in the queue · ▶ playing · ★ starred`); the cursor skips it, and a filter hides it. Descriptions say what a key does first and the vim term after (`Copy rows (yank): yy copies this row…`), without registers or motions ([#155](https://github.com/anopheles/navigo/issues/155)). It describes `gm`'s chain (row, what plays, whole library) once. `q`, `h` and `<Esc>` (and `<Left>`, `<BS>`) close it back to the exact place it was opened from, a filter going first, and Help never enters the jump list ([#146](https://github.com/anopheles/navigo/issues/146)). The title shows the filter (`Help /seek`). The hint line shows the cursor row's whole description, and `i` shows it wrapped in a popup. A command without a key shows its name once, in full (`:queue-clear`). Popups are 100 columns wide, or four fifths of a wider screen; the `?` key menu grows to two thirds of a tall screen.

**Marks** jump to a section: `'h` Home, `'q` the queue window, `'a` Artists, `'b` Albums, `'p` Playlists, `'s` Search, `'?` Help. They are ordinary bindings to `:home`, `:artists`, …. Search also has `s`, one key, since it is the most used.

**Jump list** (`<C-o>`/`<C-i>`):
- **Recorded:** marks, section commands, `ga`/`gr`/`gp`, `gg`/`G`, and `/` with `n`/`N`.
- **Not recorded:** `j`/`k`, `<C-d>`/`<C-u>` and `l`/`h`.
- `<C-i>` works where the terminal tells it apart from Tab, and `:forward` works everywhere.

**Startup:** opens on Home, focus in the library window, with the queue empty or, when [Resume](#resume) has one saved, restored and paused. The mouse is limited to four things: a click or drag on the progress rule seeks there; the wheel over the rule or the now-playing bar changes the volume by 5 points a notch; a click on a list row moves the cursor there (and the focus to its window), and a second click on it within 400 ms does what `<CR>` does; and the wheel over a list scrolls it 3 rows a notch. In columns, a click or the wheel acts on the column under it (see Columns under Sections).

**Window title:** always `navigo`, so a window manager can find navigo's window by title where every terminal window shares one app or class (macOS, Windows). Under tmux it reaches the terminal only with tmux's `set-titles on`.

## Keys

[What is navigo's vim keymap grammar and default key table?](https://github.com/anopheles/navigo/issues/6), amended by [#13](https://github.com/anopheles/navigo/issues/13).

**Modes:**
- **Normal.**
- **Visual:** `V`/`v`, whole rows. `:` applies a command to the selection.
- **Command-line** (`:`), **Search** (`/`, `f`) and **Prompt** (text asked for by a popup). These three share one line-editing table: `<C-w>`, `<C-u>`, `<C-a>`/`<C-e>`, history on `<Up>`/`<Down>` and `<C-p>`/`<C-n>` (in the library search prompt the arrows move through the results, so there the history is on `<C-p>`/`<C-n>` only), `<C-g>`/`<C-t>` (`match-next`/`match-prev`: the next and previous match while `/` is typed), `<Esc>` cancels and `<CR>` accepts.

**Grammar:** `[count] operator [count] motion | [count] operator operator | [count] command`.
- **Operators:** `d` (remove) and `y` (yank) only. There is one unnamed register shared by every view. `"x` is parsed and rejected.
- **Not in v1:** text objects, macros, dot-repeat.
- **Counts:** a count multiplies motions and scalable commands (`3.` seeks 30 s; `3a` adds three times) and is ignored elsewhere.
- **Pure prefixes** wait with no time limit. **Ambiguous prefixes** run their shorter binding after `keys.timeout`. Unknown sequences are dropped, and pending keys show at the right of the status line.

**Commands:** every key runs a **command** typeable at `:` (`:play-pause`, `:seek +10`). A binding is a key sequence → command line, never keys → keys. Each command has a name, a short label (hint line), a description (key menu and help), and its motion/operator flags.

**Scopes**, narrow to wide; the narrowest match wins:
- `popup`, above everything else.
- `sections`, `home`, `artists`, `albums`, `playlists` → `containers` → `global`.
- `album-tracks`, `playlist-tracks` → `tracks` → `global`.
- `queue` → `global`.
- `help` → `global`.
- `search` on top of each search row kind's chain.

**Default table:**

| Area | Keys |
|---|---|
| Motions | `j` `k` `<Down>` `<Up>` · `gg` `G` `[count]G` · `<C-d>` `<C-u>` `<C-f>` `<C-b>` `<PageDown>` `<PageUp>` · `<Home>` `<End>` first/last row · `<C-e>` `<C-y>` · `H` `M` `L` · `zz` `zt` `zb` · `{` `}` (groups: a run of one album in the queue and in track lists, a disc on an album of several, an artist's Appears on, a search group; exclusive with an operator, so `d}` removes the rest of this album, [#140](https://github.com/anopheles/navigo/issues/140)) · `[count]%` · scroll wheel |
| Navigation | `l` `<CR>` `<Right>` into · `h` `<Left>` `<BS>` out (and `<Esc>` when there is nothing to cancel, [#142](https://github.com/anopheles/navigo/issues/142)) · `ga` album · `gr` artist · `gp` playing entry in the queue · `<C-o>` `<C-i>` jump list · marks `'h` `'q` `'a` `'b` `'p` `'s` `'?` |
| Find | `/` forward (backward: `:find-back`, no key), its matches shown as it is typed · `f` jump to a row on screen by its jump label (a motion: `Vf`, `df`) · `<Tab>` `<C-g>` next match and `<S-Tab>` `<C-t>` the one before, while typing · `n` `N` · `:noh` / `<Esc>` clear highlights |
| Playback | `<Space>` play/pause · `>` `<` next/previous · `.` `,` seek ±10 s · `=` `+` `-` volume ±5 · `S` shuffle · `gm` mix around the row under the cursor (`[count]gm` for that many tracks) · `gM` `gN` add a mix to the end or after the current track (`[count]` for that many) · `R` repeat off → all → one · `gR` radio on/off · `g+` `g-` more/less like this on the radio · `X` stop, keeping the place: `stopped at 0:42`, and `<Space>` plays on from there · `[count]>` `[count]<` skip that many · `<CR>` on the queue row that plays pauses or resumes it rather than start it over ([#151](https://github.com/anopheles/navigo/issues/151)) |
| Add and play | `<CR>` play now · `a` play next (several in a row play in the order added, after the current track; a new current track starts afresh, [#152](https://github.com/anopheles/navigo/issues/152)) · `A` add to end · `P` play this now (on a track, or on an album or playlist row for all its tracks; an artist row says to open it, [#141](https://github.com/anopheles/navigo/issues/141)) · `gl` add to a playlist · `i` info · `*` star/unstar · `gc` the playing cover, large · `yy` `y{motion}` yank |
| Queue | `dd` `x` `<Del>` `d{motion}` remove · `yy` · `p` `P` paste after/before · `J` `K` move · `u` `<C-r>` undo/redo (from either window) |
| Playlist tracks | as the queue, but edits go to the server: every removal asks y/n first; `u`/`<C-r>` explain that `P` puts the last removal back |
| Playlist list | `dd` deletes the playlist after y/n |
| Windows | `<C-w>h` `<C-w>l` `<C-w>w` `<Tab>` · `<C-w>o` `<C-w>=` |
| Help and quit | `?` key menu · `<F1>` `:help` · `<Esc>` cancels the selection, a find's highlights or an error, else goes back · `<C-c>` cancels as `<Esc>` does and closes a popup, and pressed twice in a row quits ([#139](https://github.com/anopheles/navigo/issues/139)) · `q` closes a popup only · `:q` `:qa` `:wq` `:x` `:exit` `ZZ` `ZQ` quit |

`r` is deliberately unbound, `\` is the leader and has no default bindings, and `<C-Space>` is never a default (because of a Windows console bug).

**`:`-only commands:**
- library and playlists: `:sort <field> [desc]` and `:filter genre <text>|year <year>[-<year>]` (each alone undoes it) on Albums, Artists, an artist's page, Playlists (`name`, `tracks`, `length`; no `:filter`), Home's lists, search results (group by group, before each group's cap; a group without the field keeps its order, and Artists and Playlists go while filtered), an album's tracks, a playlist's tracks (a view: the playlist keeps its order, and `d`, `J`/`K` and `p`/`P` are refused until the view is undone) and the queue (`:sort` reorders it, the playing track first, and `u` undoes it; `:filter` hides rows, titled `Queue (12 of 51) · genre rock`, and `J`/`K` are refused while filtered); track lists other than an album's take `album` too; `:playlist-add [<name>]` (alone, or `gl`, it opens the playlist popup), `:playlist-new`, `:playlist-rename <name>` (the playlist under the cursor or the one open; a name another playlist has is refused, [#63](https://github.com/anopheles/navigo/issues/63)), `:sync`;
- session: `:login`, `:logout`, `:reconnect`, `:hints on|off`;
- playback: `:mix library` mixes from the whole library whatever is under the cursor (Tab completes `library`; Home's Mix row runs it, and binding `gm` to it gives the old `gm`); `:mix-add-end` and `:mix-add-next` take `library` the same way. All three also take a track count (`:mix-add-next library 5`, in either order, a whole number of at least 1), and so can a binding; a count pressed on the key replaces a binding's number; `:replaygain [off|track|album]` changes the ReplayGain mode for the session (no argument cycles through them) and has no default key;
- rating ([#64](https://github.com/anopheles/navigo/issues/64)): `:rate 1`–`5` rates the track under the cursor, the selection's tracks, or with nothing under the cursor what plays; `:rate 0` clears it. Albums and artists can't be rated, a rating is refused offline like a star, and the cache takes it once the server agrees, so Mix sees it at once. The `i` popup shows a track's rating as `★★★★☆` or `not rated`;
- the rest: `:messages`, `:info`, `:map`, `:reload-config`, `:played` (Home's Played this session list).

The `:` line has Tab completion for command names and arguments.

## Discoverability

[How does a new user discover navigo without reading docs?](https://github.com/anopheles/navigo/issues/13). Every aid is drawn from the live binding table, so they all follow rebinding.

- **Hint line:** the keys that matter for the row under the cursor and the mode, such as `<CR> play  A add to queue  a play next  V select  ga album  <C-o> go back  's search  <Tab> other window  '? help`. In Visual mode it shows counts ("A add 3 tracks to queue"). It's on by default. `gm mix` shows only on rows that can be a seed. On tracks it names `<CR>` `play from here` (it replaces the queue) and offers `P play this now`, which keeps it; in the queue it offers `x remove`; and it ends with `:q quit` whenever there is room ([#149](https://github.com/anopheles/navigo/issues/149)).
- **Empty-queue message:** the empty queue window says what to press first, including `Or let navigo pick:  gm mix from the whole library`.
- **Prefix menus:** these appear after a pure prefix (`g`, `'`, `<C-w>`, `d`, leader) has waited 500 ms.
- **Key menu (`?`):** a popup with the keys for what's under the cursor, grouped as Play, Queue, Select, Go and Help, after a **Here** group of the keys bound for this row's scope alone (such as `<CR>`, `A`, `a`, `P` on tracks, or `x`, `J`, `K` in the queue), which then don't repeat under their usual group. It lists `gp`, `gc`, `g+` and `g-` too. Pressing a key runs it. `/` filters it as you type, as in Help: every word must be in a row's key, label, command or description, a group's heading shows only over the rows it still has, and the legend hides. `<Esc>` at the prompt puts the old filter back and `<CR>` keeps it; then `q` or `<Esc>` clear the filter before closing the menu, and the title shows it (`Keys here /seek`). The filter starts empty each time the menu opens. When nothing matches it says `nothing here matches "foo" · <F1> searches all keys`, and `<F1>` opens Help filtered the same way. Prefix menus have no filter. The Play group names what `gm` would mix from: `mix from <name>`, or on a row that can't be a seed `mix from <what plays>` or `mix from the whole library`; `gM` and `gN` show as `add mix from <name>` and `add mix next from <name>`, and a binding with a count or `library` as `add mix next 5 from <name>` or `add mix next 5 from the whole library`. It scrolls past 24 rows, or two thirds of a tall screen.
- **The `:` line teaches keys:** typing fuzzy-matches command names and descriptions, listing each match's key. Matches that apply here come first, then whole words, then scattered letters. Running a command that has a key shows `tip: next time press A`. A name it doesn't know gets the likeliest one, `not a command: shufle · did you mean shuffle?`; `:wq`, `:x` and `:exit` quit like `:q`, `:w` says `navigo saves as it goes · :q quits`, and a bare number (`:12`) goes to that row, as in vim ([#150](https://github.com/anopheles/navigo/issues/150)).
- **Every queue change says what it did** and how to undo it: "3 tracks added to the end of the queue (12 in queue) · u undoes".
- **What can't run says why, the same way everywhere** ([#153](https://github.com/anopheles/navigo/issues/153)): every queue key on an empty queue (`>`, `<`, `<Space>`, `S`) says `the queue is empty`, and `<` on the first track `start of the queue`; `A`, `a`, `P` and `V` on an empty list say `this list is empty` (nothing while the library is still loading). A command that takes no arguments refuses them (`repeat takes no arguments`), `:seek` refuses a time past the end of the track (`seek: 1:39:00 is past the end of this track (2:22)`) and a percentage over 100 (`give 0% to 100%`), and with `player.mpv_path` set and nothing there, the indicator says `mpv not found at <path> · check player.mpv_path` instead of how to install mpv.
- **`/` shows its matches as it is typed**, as Neovim's `incsearch` does ([#179](https://github.com/anopheles/navigo/issues/179)): every match in the focused list is lit, and the cursor goes to the one `<CR>` will find (the list scrolls and the side preview follows), its match marked more strongly. The prompt shows the count at its right end, `[2/12]`. `<Tab>`/`<C-g>` go to the next match and `<S-Tab>`/`<C-t>` to the one before, wrapping; `<CR>` stays on the match shown, and the jump list records where the find started; `<Esc>`, or deleting the text, puts the cursor and the scroll back. The message after a find and after each `n`/`N` keeps the count: `/blue [1/3] · went on from the top`. Each key checks every row again (about 5µs a row). Always on: it changes nothing until `<CR>`.
- **`f` jumps to a row on screen** by a jump label, as flash.nvim does ([#181](https://github.com/anopheles/navigo/issues/181)): the prompt reads `f `, and from the first character every row on screen in the focused window that matches the text as `/` matches it (lit the same way), other than the cursor's, gets a jump label in its first column, the nearest rows first, from `asdfghjkl qwertyuiop zxcvbnm`. A letter that could continue a match is never a label, so typing on narrows; with more matching rows than letters, only the nearest get one. Typing a label goes there; `<CR>` goes to the nearest, `<Esc>` cancels, and it never jumps on its own. The prompt's right end says `3 rows` or `no match` (it stays open), and the hint line `type a label to jump  <CR> nearest  <Esc> cancel`. It is the motion `label-jump`: in Normal mode it enters the jump list, in Visual mode it extends the selection, and after an operator (`df`, `yf`) it takes the rows from the cursor to the label's, both included. It leaves `/`'s pattern alone, ignores a count, and works in every list but not in popups; from the key menu it closes the menu first. Help lists it, and the key menu under Go.
- **A `/` that finds nothing** says so as it is typed, `no match · <CR> searches the whole library`, and `<CR>` does that with the same text. An `n` or `N` that finds nothing offers the same `<CR>`.

## Search

[How are search results laid out and navigated?](https://github.com/anopheles/navigo/issues/26)

**What it searches:** only the cache, ignoring case and accents. It never calls `search3`.

**Layout:**
- Results come in **fixed groups, in this order: Artists, Albums, Playlists, Tracks.** Each is under a heading the cursor skips, and `{`/`}` jump between groups.
- The cursor starts on the **best match**.
- **Caps:** 10 artists, 20 albums, 10 playlists and 200 tracks, each capped group ending in a `… N more` row that `<CR>` expands.
- **No match:** `nothing in the library matches "xyz"`, plus "still syncing, results may be incomplete" during the first sync.

**Matching:**
- Every query word must match the start of a word: "blu ho" finds Blue Hour.
- **Typos are forgiven when nothing else matches:** if the query finds nothing as typed, a query word of four letters or more may be up to two edits off the start of a word (a letter added, dropped or changed, or two neighbours swapped), so "blind gaer fly" finds Fly by Blind Guardian. Shorter words must be typed right. Only then, because two edits on a short word find much else too ("blue" would find "Alles"). Navidrome's `search3` forgives no typos, so this is navigo's own.
- **"&" is "and"**, in names and queries alike: "amen and attack" finds Amen & Attack.
- **Tracks** match on title + artist + album, **albums** on name + album artist, **playlists** and **artists** on name.
- **Rank:** exact name, then name starting with the query, then all words in the name, then words spread over artist or album. With typos the tiers are the same, fewest typos first within each. Ties go to play count, then alphabetical order.

**Typing:**
- Results update **live** from the first character. `<CR>` moves into them; `<Esc>` restores the previous view.
- `s` (or `'s`) reopens the prompt with the last query filled in and selected. Search history is saved.
- **Acting from the prompt** ([#127](https://github.com/anopheles/navigo/issues/127)): `<Tab>` adds the row under the cursor to the end of the queue, `<S-Tab>` plays it next, `<C-g>` plays it now (`play-this`), `<Down>`/`<Up>` and `<C-j>`/`<C-k>` move the cursor (history stays on `<C-p>`/`<C-n>` there, [#143](https://github.com/anopheles/navigo/issues/143)), `<C-z>`/`<C-r>` undo and redo, and `<C-q>` closes the prompt as `<Esc>` does and moves to the queue window (`queue`). They act as `A`, `a`, `P`, `j`, `k`, `u` and `<C-r>` do, so an artist row gets a note. After an add, the prompt stays open with the query selected, so typing starts the next search, and the query goes in the history once. The result shows at the right end of the prompt line for 3 seconds. Only this prompt has these keys: `/`, Help's filter, the key menu's filter and the playlist picker don't. Rebind them under `keys: search:`.
- **`--search-on-focus`:** for a navigo shown and hidden with a key, search opens the same way whenever the terminal window gains focus (focus reporting, mode 1004), but only from Normal mode with no popup or pending key, so nothing half done is lost. If this prompt is already open, its query is selected again.

**Rows** behave as they do elsewhere:
- **Tracks:** `<CR>` plays the track within its album, `a`/`A` add just the track, and `ga`/`gr` go to its album or artist.
- **Albums:** `<CR>`/`l` open the album, and `a`/`A` add all of it.
- **Artists:** `<CR>`/`l` open the artist page.
- **Playlists** ([#59](https://github.com/anopheles/navigo/issues/59)): a row shows the name and, at the right, `N tracks`. `<CR>`/`l` open the playlist's tracks, and `a`/`A` add all of them. `*` says playlists can't be starred, and a playlist's own keys (`dd`, `J`, `K`) work in the Playlists section, not here. A playlist takes part in the best match like any other result, and a created, renamed or deleted playlist is found (or no longer found) at once.
- **Visual mode** can span groups. `a`/`A` add selected albums, playlists and tracks, and skip artist rows with a note.

## Queue and playback

[#8](https://github.com/anopheles/navigo/issues/8), [#10](https://github.com/anopheles/navigo/issues/10), [ADR 0002](adr/0002-navigo-owns-the-queue.md), [ADR 0004](adr/0004-shuffle-reorders-the-queue.md).

**Building the queue:**
- **`<CR>` on a track** replaces the queue with its context (the whole album or playlist) and plays from that track. `u` brings the old queue back, with no confirmation, since the queue is the client's.
- **`a`** adds after the current track ("play next"); **`A`** adds to the end. Neither starts playback.
- **`P`** (`play-this`) adds after the current track and plays the first added, keeping the rest of the queue, where `<CR>` replaces it. On a queue or playlist's tracks, `P` still pastes.
- **`<CR>` in the queue** plays that row.

**Playing:**
- After every `TrackStarted`, the core sends the player the new neighbours, so the next track is already loaded in mpv and plays gaplessly.
- **Shuffle** (`S`) reorders the queue once, as one undoable step. **Repeat** (`R`) cycles off → all → one.
- **`:seek`** ([#62](https://github.com/anopheles/navigo/issues/62)) moves by seconds (`+10`, `-10`) or by a time (`+1:30`, `-0:30`), and goes to a time (`1:30`, `1:02:03`) or a point of the track (`50%`): a sign moves, no sign goes to. A bare number is refused (`seek: "90" is ambiguous · +90 moves by it, 1:30 goes to it`), since `90` and `1:30` would look alike but do different things; a binding with one is reported by `navigo check-config`. A count multiplies only the relative forms.

**Mix** (`gm`, `:mix [count]`) replaces the queue with 50 tracks, or as many as a count says, and plays the first; `u` brings the old queue back. It mixes around the row under the cursor (see Around a seed), else around what plays, else from the whole library. `:mix library` and Home's Mix row always mix from the whole library. It works offline, from the cache.
- **Before the first sync:** a Mix asked for while the first sync runs waits for it, says so (`mixing from <name> once the library has synced` for a seed), and runs once the library is there, unless the queue or what plays changed since. Home's Mix row shows the sync's progress meanwhile. If the sync fails or the server can't be reached, the Mix is dropped; asking again says why (`nothing to mix · the library couldn't sync`, with `:sync` to try again). Starring, rating and playlist edits before the first sync say why they can't run instead of doing nothing.
- **Weights:** a track's chance is 1 × starred (×3) × rating (1★ left out, 2★ ×0.5, 3★ or unrated ×1, 4★ ×1.5, 5★ ×2) × staleness (played within 7 days ×0.1, rising in a straight line to ×1 at 90 days; never played ×1) × Recommendation (×3; see [ListenBrainz Recommendations](#listenbrainz-recommendations)). Play count doesn't count, so the mix doesn't lean to all-time favourites.
- **Variety:** at most 3 tracks per artist and 2 per album, and never one artist twice in a row. Artists whose names differ only by case are one artist here and in closeness; Browse still lists them apart.
- **Too few:** when the rules run out, it takes what's left and says "mixed 23 of 50 tracks"; with nothing to pick it says why and leaves the queue alone. It never pads with unrelated tracks.
- The weights, size and limits are fixed; there are no settings for them.

**Around a seed** ([Which tracks does a Mix around a seed pick?](https://github.com/anopheles/navigo/issues/69), [How is a Mix around a seed asked for and shown?](https://github.com/anopheles/navigo/issues/70), [ADR 0007](adr/0007-a-mix-around-a-seed-asks-the-server-for-similar-artists.md)):
- **Seed:** the artist, album, playlist or track under the cursor, in any list, the queue or search. A track row is always a track seed, even in an album's tracks. On a row that can't be a seed (a section, one of Home's album lists, Help), what plays is the seed. `gm` is not bound in Visual mode.
- **Closeness:** a track's closeness to the seed is the sum of: in the seed +3; a seed artist +2 × √(that artist's share of the seed's tracks); a similar artist +2.5 × rank (1 for the server's first, falling evenly to 0.5 for its last; a track by several counts the best rank); a genre +1 × the share of the seed with that genre. When similar artists came back, genre only adds to a track that already has another signal; with none, genre alone makes a track a candidate. A track with closeness 0 is not a candidate.
- **Pick weight:** closeness² × the Weights above, Recommendation included ([#84](https://github.com/anopheles/navigo/issues/84)). A 1★ track is left out even if it's in the seed, and a Recommendation never makes a track a candidate on its own.
- **From the seed:** a track in the seed, or crediting an artist who makes up at least half of it. These fill at most a third of the Mix (16 of 50), skip the 3-per-artist limit, and skip the 2-per-album limit only when the seed is an album. Never one artist twice in a row applies to everyone.
- **Opening track:** a track seed plays first whatever its rating or staleness. Other seeds open with a weighted pick from the seed's own tracks.
- **Similar artists:** on every Mix, `getArtistInfo2` for the top 3 seed artists by share (one for an artist seed), in parallel, matched by ID and by name without case. navigo stores none of them. While they load, the status line says `mixing from <name>…`, the queue stays as it is and keys keep working; if the queue or what plays changes first, the Mix is dropped, and a second `gm` replaces the pending one.
- **Without them:** offline, the lookup is skipped and the Mix is instant. Past the 2 s limit, on a Subsonic error or with an empty list, the Mix is picked from the cache alone with no extra message; the time limit doesn't count as going offline (Navidrome is slow the first time it looks an artist up), but a connection failure does, as for any request.
- **Messages:** `<name>` is what the row shows (artist, album title, playlist name or track title): `mixed 50 tracks from <name>`, `mixed 4 tracks from <name> · all that fit, of 50 asked for`, or `nothing to mix from <name>` with the queue left alone. A whole-library Mix says `mixed 50 tracks`.

**Mix-add** (`gM` `:mix-add-end`, `gN` `:mix-add-next`; [ADR 0011](adr/0011-a-mix-add-joins-the-queue.md)) adds 10 tracks, or as many as a count says, to the end of the queue or after the current track, as `A` and `a` do. Neither starts or changes playback, and `u` takes the whole batch away. They are plain queue entries, with no `~`.
- **Seed:** as for `gm`: the row under the cursor, else what plays, else the whole library, and `library` as an argument always means the whole library. Neither key is bound in Visual mode; typed on a selection, a Mix command uses the row under the cursor and not the selection, since a seed is one item.
- **Picking:** as a Mix picks, around a seed or from the whole library, without an opening track. A track in the queue, one played this session and a seed track itself are left out; an album's, artist's or playlist's own tracks can still be picked. Radio steering doesn't count.
- **Joins:** never one artist twice in a row holds against the track before the batch, unless only that artist is left. `gN` puts the batch in as one block, in picked order, and ends it on another artist than the old next track when a track can move there without breaking the batch's own variety; this never shortens the batch.
- **While waiting:** waiting on similar artists or the first sync shows the same messages as a Mix, and a change to the queue or what plays doesn't drop it. A newer `gm`, `gM` or `gN` replaces it. `gN` means after what plays when the tracks arrive.
- **Messages:** `added 10 tracks from <name>`, `added 4 of 10 tracks from <name>`, `nothing to add from <name>` with the queue left alone. From the whole library: `added 10 tracks`, or `nothing to add · no track left to pick`.

**Radio** (`gR`, `:radio [on|off]`, `player.radio`; [ADR 0010](adr/0010-the-radio-tops-up-the-queue-and-steering-is-session-only.md)): keeps the queue going with tracks like what played, instead of stopping at its end.
- **Topping up:** while it is on, a track starting within the last 3 rows of the queue has the radio add 10 tracks to the end, so what comes is in view and can be edited. They are picked as a Mix around a seed is (closeness, weights and variety, similar artists for the seed's top 3 artists online, the cache alone offline), around the last 5 tracks played and the tracks asked more of, without an opening track. Never one artist twice in a row holds across the end of the queue too, unless only that artist is close.
- **Never again:** a track played this session (see Played this session), one in the queue, or one turned down is never added.
- **Marked:** a radio track shows `~` in the queue's gutter. Its additions (and the removals below) are not undo steps; undoing an edit made before them brings back the queue as it was then, and the radio tops it up again.
- **Steering** for the session, on the queue row under the cursor in the queue window, else what plays: `g+` (`:radio-more`) leans toward its artists (their tracks ×2) and keeps the track in the seed (the last 5 asked); `g-` (`:radio-less`) leaves its artists off the radio, drops their upcoming radio tracks, and skips the track if it plays. Messages: `more like <artist> on the radio`, `no more <artist> on the radio`. With the radio off they say `the radio is off · :radio turns it on`. These are the one exception to the Mix's fixed weights, and last only for the session.
- **Repeat:** repeat all and the radio exclude each other (the queue never runs out under repeat all): turning one on turns the other off. Repeat one is left alone. Repeat all only pauses the radio, `repeat all · radio paused until repeat is off`: when repeat comes back to off, so does the radio, `repeat off · radio back on`, unless the radio was set by hand meanwhile ([#152](https://github.com/anopheles/navigo/issues/152)).
- **Messages:** `radio on · it keeps the queue going from what plays`, `radio off`; a top-up is logged quietly in `:messages` (`the radio added 10 tracks`); with nothing close left to add it says `the radio has nothing close left to add`, and playback ends with the queue as before.
- The now-playing bar shows `radio` while it is on.

**Undo:** `u`/`<C-r>` walk one queue history from either window, and take a count (`3u`). Each says what it did: `undone: 6 tracks out · 12 tracks in the queue`. Right after a change `u` can't undo (a star, a rating, a stop, the volume, a seek, repeat, the radio, ReplayGain, a playlist edit), the first `u` says `u undoes changes to the queue only · u again undoes the last one` and changes nothing ([#151](https://github.com/anopheles/navigo/issues/151)). Playlist edits on the server can't be undone.

**ReplayGain** ([How should ReplayGain behave in navigo?](https://github.com/anopheles/navigo/issues/50)): mpv does the work, from the gain tags in the stream (they survive transcoding), so it needs nothing from the server and navigo ignores the server's `replayGain` fields.
- **Modes:** `off`, `track` and `album`; there is no `auto`, because the queue is mixed after any edit, shuffle or Mix. `album` falls back to `track` per file. The default is `track`.
- **Clipping and fallback** are mpv's defaults (the gain is capped at `1/peak` where a peak is known; untagged tracks play at their own level) and are not settings.
- **Set** with `player.replaygain` and `player.replaygain_preamp`, or `:replaygain` for the session. A change is heard after about a second, once mpv's buffer drains, and the message confirms it at once.
- **Volume** is separate: ReplayGain never changes it, and it can lift a track above unity.
- **Shown** as a faint `RG track`, `RG album` or `RG off` in the now-playing bar while `:replaygain` has changed it from the configured mode (the configured one needs no reminder, [#148](https://github.com/anopheles/navigo/issues/148)), and the `i` popup shows the track and album gain the playing file is tagged with (mpv cannot report the gain it applies), or "no replaygain tags".
- **mpv 0.38** is still the minimum.

## Offline cache and sync

[How does the offline library cache work?](https://github.com/anopheles/navigo/issues/9)

**Cache-first:** every list and search reads the in-memory library snapshot, online or offline. The server is contacted only for sync, playback (`stream`, `scrobble`), writes (stars, playlist edits) and Home's album lists. Those come from `getAlbumList2` (50 albums) each time one opens, so Recently played is current; offline, a list shows the last answer of the session, or says it needs the server.

**What it holds:** library metadata only (the covers are separate files, see [Cover art](#cover-art)): artists, albums, tracks (with their artist lists), playlists with their tracks, stars, play counts, when each track was last played and the user's ratings. No audio, no cover art, and no client state (the [saved queue](#resume) has its own file).

**Store:**
- One versioned `encoding/gob` file per server and user, in `navigo/` under the user cache directory, written atomically.
- It's disposable: a version mismatch or a corrupt file means a full sync.
- A submission scrobble the server accepts updates the track's play count and last played in the cache, so a Mix made before the next sync doesn't pick what just played; the next sync brings the server's numbers.

**Sync:**
- **At startup:** load the snapshot and render at once, then check in the background whether the server rescanned (`getScanStatus.lastScan` / `getIndexes.lastModified`). If it did, run a full sync. Playlists and stars are always refreshed.
- **`:sync`** forces a full sync.
- No timer, no incremental diffing.
- The new snapshot replaces the old one in one step, and cursors stay on the same item by ID.
- **First run:** sections show sync progress, and search and playback wait for the sync.

## ListenBrainz Recommendations

[Map: a Mix that leans toward ListenBrainz Recommendations](https://github.com/anopheles/navigo/issues/47), [ADR 0008](adr/0008-listenbrainz-is-a-second-optional-service.md). Term: **Recommendation**.

**What:** ListenBrainz suggests up to 1,000 recordings for a user, regenerated about once a day. navigo reads them from ListenBrainz itself, without a token, since Navidrome can neither pass them on nor tell navigo the user name. They're off unless `listenbrainz.user` is set ([Configuration](#configuration)).

**Fetching** ([When does navigo fetch Recommendations, and where does it keep them?](https://github.com/anopheles/navigo/issues/81)):
- At the startup sync check (which also runs after coming back online) when the stored list is over 24 h old or missing, and always on `:sync`. No timer and no indicator.
- `GET <url>/1/cf/recommendation/user/<user>/recording?count=1000`. When `last_updated` equals the stored one, that's all; otherwise one `POST <url>/1/metadata/recording/` names them all (`inc=artist`). At most 2 requests, with the 10 s API timeout.
- **Decoded leniently:** the endpoint is experimental, so only `mbids[].recording_mbid` is required; `score` and the rest are ignored.

**Stored:** in its own versioned `encoding/gob` file per server and user beside the cache, written atomically and disposable like it. It holds the `url` and `user` it was fetched for, `last_updated`, when it was fetched, and each Recommendation's MBID, title and artists, not track IDs. A file for another `url` or `user` is ignored and fetched again. `:logout`, or turning Recommendations off, deletes it.

**Matching** ([Which tracks does a Recommendation lift, and by how much?](https://github.com/anopheles/navigo/issues/80)):
- In memory, each time the library snapshot or the list is replaced.
- A track matches when one of its artists (display or credited) equals one of the Recommendation's (its credit or each artist) **and** its title equals the Recommendation's. Both are folded: lowercase, accents dropped, `&` read as "and", other runs of non-word characters as one space. Titles also match with bracketed parts and a trailing ` - …` stripped from either side.
- A title alone never matches, and MusicBrainz IDs aren't used.
- Every copy of a song (album, compilation, live album) matches and gets the full ×3.

**In a Mix:**
- ×3 in the [Weights](#queue-and-playback), for a whole-library Mix and around a seed; ListenBrainz's score doesn't count. A 1★ track stays out, and staleness and variety apply as usual.
- A Mix never waits for a fetch. It uses the stored list however old, offline too; during the first fetch it has none.
- A Mix's messages and rows don't change. The `i` popup shows `recommended by ListenBrainz` on a track that matches.

**On Home:** a **Recommended** row after Starred tracks, only while Recommendations are on, opens a list of tracks from the cache, titled `Recommended (534)`:
- One row per Recommendation in the library, played or not, in ListenBrainz's order; of several copies of a song, the first in the library. `:sort` and `:filter` work as on Home's other lists.
- Rows look like a playlist's tracks. `<CR>` plays the list from that row, as with a playlist; `a`/`A`, `gm`, `i`, `*`, `ga`/`gr` work as on any track.
- A new list or a sync updates it in place, the cursor staying on its track. Offline it works from the stored list.
- **Empty:** `no Recommendations yet · navigo asks ListenBrainz at startup and on :sync`, `ListenBrainz has no Recommendations for ann yet` (204), or `none of your 1,000 Recommendations are in the library`.

**Failures** (never offline, which is about the server only):
- **Unreachable, timeout, 5xx or a reply that can't be read:** keep the stored list and try again at the next startup or `:sync`. `:messages` only: `couldn't reach ListenBrainz · keeping the Recommendations from 22 Oct`, or `· no Recommendations yet`.
- **429:** wait `X-RateLimit-Reset-In` seconds and retry once, then as above.
- **404:** error `ListenBrainz has no user "ann" · check listenbrainz.user in config.yaml`; the stored list is dropped.
- **204** (not generated yet): no Recommendations; info `no Recommendations from ListenBrainz for ann yet · they can take a day or two after your first listens`.
- Recommendations missing from the metadata reply are dropped quietly.
- **A new list** says in `:messages` only: `507 of 1,000 Recommendations are in the library`.

## Resume

[Should navigo restore the last session, and what exactly?](https://github.com/anopheles/navigo/issues/51), which reverses the choice in [#9](https://github.com/anopheles/navigo/issues/9) to start with an empty queue. Terms: **Saved queue**, **Resume**.

- **What is saved:** the queue entries (track IDs in order), the current entry, the position in seconds, the volume and the repeat mode. Not the cursor, section, register or undo history; the restored queue starts a fresh undo history.
- **What is shared between devices** ([ADR 0009](adr/0009-the-saved-queue-lives-on-the-server.md)): the queue, the current entry and the position, kept on the server as its play queue (`savePlayQueue`, `getPlayQueue`). The volume and repeat mode stay on the device, since the speakers differ, and are never sent. The server records `navigo` as the client that changed the queue.
- **Where:** each device keeps its own small versioned file per server and user in the state directory, not in the disposable cache, written atomically with mode 0600. A version mismatch or a corrupt file is dropped. The file holds everything above and is the fallback when the server's queue can't be used.
- **When it is written:** on a change to the queue, current entry, volume or repeat (debounced to about 1 s), and on quit; the position every 10 s while playing, and on pause and quit. Each write goes to the file and to the server. A queue the server already holds is not sent again, so a change of volume or repeat alone costs no request, and neither does restoring the server's own queue.
- **Restore:** at startup, once the login has answered, the queue loads **paused at the saved position**: `restored 12 tracks · <Space> plays from 2:14`. Nothing starts on its own; the first play seeks to the position.
- **Which queue wins at startup:** the server's. navigo asks for it for up to 3 s. If the server answers with a queue, that queue is restored, with the volume and repeat from this device's file. In every other case the file is used: the server is unreachable, slow, errors, doesn't have the calls, or holds an empty queue. A device with no file restores the server's queue and leaves its volume and repeat alone.
- **A running session is never changed by another device.** navigo reads the server's queue once, at startup. There is no polling and no live channel: a queue another device saves later shows up at the next start.
- **Edits that never reached the server lose.** Changes made while the server could not be reached stay in the file only. At the next start, if the server then holds a queue, that queue wins and the edits are gone. Two devices running at once overwrite each other: the last write wins.
- **A failed write to the server is quiet.** It is logged, shows no message, and never marks navigo as offline. While navigo is offline nothing is sent. The next change sends the queue again.
- **Missing tracks:** entries that are not in the loaded library are dropped once, at startup, with a count (`restored 11 of 12 tracks`). With nothing left, navigo starts empty and says nothing. The later background sync does not check again. The dropped entries are also gone from the server's queue after the next write.
- **The same track twice:** with `indexBasedQueue` the server stores the current entry as an index, so the copy that was playing comes back. A server without it stores a track ID, and a track that is in the queue twice restores as the first of its copies.
- **Long queues:** the IDs of a long queue would not fit in a GET URL. the save goes out as a POST form once its query passes about 4,000 characters, or always when the server offers `formPost`.
- **Settings:** on unless `resume: false`, which turns off both the file and the server's queue, reading and writing. The server's queue is **opt in**: it is used only with `sync_queue: true`, and without it navigo never reads or writes the play queue. `:reload-config` applies `sync_queue` at once for writes; the server's queue is still read only at startup. Emptying the queue empties the saved one and clears the server's. `:logout` deletes this device's file and leaves the server's queue, which the other devices still want; another user or server has its own file and its own queue.
- **Offline** needs nothing extra: the cached library resolves the entries, the file is used, and `<Space>` gives the usual "the queue is ready" message. A start where the login can't reach the server doesn't ask for the server's queue.
- **What reaches the server (with `sync_queue`):** nothing until this session has read the server's queue once, so a laptop that started offline, or whose first read failed, can't overwrite the queue another device left; turning `sync_queue` on, or `resume` on while it is on, with `:reload-config` counts as asking to replace it. Without `sync_queue` the saved queue is read at once at startup, with no wait for the login. With it, the start waits for the login to answer, but no longer than 3 s: after that, or when the login fails in a way that is neither an unreachable server nor rejected credentials, the queue is restored from this device's file and the session does not sync. The same happens when the server's queue can't be read (it errors, times out or lacks the calls). The restore then says so, `restored 11 tracks (not synced this session)`, and a notice `queue not synced this session · couldn't get the server's queue` is kept in `:messages`. A start that is offline already says so and adds nothing. A restore that dropped tracks the cache lacked (`restored 11 of 12 tracks`), or found none of them, leaves the server's queue whole until the queue is edited. While a track plays, a change of position alone is sent once it has moved a minute; pausing, stopping and quitting send the exact position. A quit waits for the server no longer than the 3 s limit, however many writes are out.
- **Two navigo instances on one device:** the last one to write wins, in the file and on the server.

## Offline, errors and messages

[How does navigo lose and regain the server, and what do play and writes do meanwhile?](https://github.com/anopheles/navigo/issues/23), [How are errors shown, and what happens when mpv is missing, too old or dies?](https://github.com/anopheles/navigo/issues/24). Terms: **Offline**, **Message**, **Indicator**, **Popup**.

**What offline means:**
- navigo is offline when a request can't reach the server: connection refused, DNS, timeout, TLS, HTTP 5xx, or a reply that isn't from a Subsonic server. **One failure is enough.**
- A Subsonic error from the server is not offline. Rejected credentials open the login form.
- ListenBrainz failing is never offline ([ListenBrainz Recommendations](#listenbrainz-recommendations)).

**Startup:** with a cache, navigo opens from it as usual, shows `offline`, and checks the credentials once the server is back. Without one, the sections say "can't reach `<url>` · retrying", and `:login` is offered.

**While offline:**
- Lists and search work.
- **Queue changes still work**, but playback doesn't start: "offline · the queue is ready · `<Space>` plays it once the server is back".
- **Writes are refused.** Their keys stay in the hints and explain why when pressed. Saving the queue to the server is not one of them: it is skipped without a word, and the file keeps the queue ([Resume](#resume)).
- A sync cut off by going offline is thrown away; the old snapshot stays.
- **Playback never starts on its own on reconnect.**

**Playback failures:**
- **A stream that fails to load** triggers a ping. If the server is gone, navigo goes offline and stops on that track; mpv is never allowed to run through the queue. If the server answers, the file is broken: skip it with a message, and stop after 3 failures in a row.
- **No audio output** ([#77](https://github.com/anopheles/navigo/issues/77)): when mpv can't open the audio output (`audio output initialization failed`, as when the system's sound server hangs), no file is to blame, so nothing is skipped. Playback stops on that track with `couldn't play <title> · no audio output · check the system's sound` and `<Space> tries again`, and the indicator `no audio output` stays until a track really plays.
- **mpv not answering:** a player call unanswered after 5 s shows the indicator `mpv isn't responding · no audio output?` until it answers.
- **A 10 s buffering stall** also triggers a ping.
- The current track usually plays on from mpv's buffer.

**Recovery:**
- Retries back off at 2, 4, 8 … up to 60 s, and run immediately on play, a write, `:sync` or `:reconnect`.
- A successful try checks the credentials, says "back online", and runs the startup sync check.
- The now-playing bar shows `offline · next try in 8s`.

**Three tiers:**
- **Messages** (status line): info clears after 8 s, errors stay until replaced or `<Esc>`, and the newest always wins. An error a command returned (`not a command: nope`) also goes once the next command works; the server's and mpv's stay. A key or keys that run nothing where the cursor is say so as info, with where they would run or a vim user's answer: `x is remove in the queue ('q)`, `q does nothing here · :q quits`, `Y does nothing here · ? lists the keys here`; keys ended by `<Esc>` or `<C-c>` say nothing. `:sync` ends with `library synced · 12 albums, 140 tracks` ([#144](https://github.com/anopheles/navigo/issues/144)). `:messages` shows the last 100 with their times. Going offline and coming back each get one info message.
- **Indicators** (now-playing bar): lasting states, joined with " · " in the order mpv problems, offline, syncing, ReplayGain. The least important are cut first on narrow terminals.
- **Popups:** only when the user must act (bad bindings at startup, the can't-quit check). Never for the server or mpv.

**mpv:**
- **Checked at startup.** If it's missing or older than 0.38, browsing still works. The indicator says `mpv not found · install mpv 0.38 or newer to play` (or "too old"), and play keys repeat it with the OS's install hint. `player.mpv_path` covers an mpv outside the PATH.
- **If it dies,** `<Space>` restarts it and resumes the current track where it stopped; nothing restarts on its own. After 3 deaths within a minute, navigo points to the log and stops offering the restart for a minute (or until `:reconnect`).

**Unexpected errors:**
- An error navigo can't put in plain words ends with `· details in <path to navigo.log>`.
- A panic restores the terminal, prints one line naming the log, and writes the stack trace there. The log's first line mentions `--debug`.

## OS media controls

[How do we do OS media controls from Go without cgo?](https://github.com/anopheles/navigo/issues/5)

All of it sits behind one `MediaControls` interface, with a build-tagged file per OS and no cgo anywhere.
- **Linux:** navigo implements MPRIS itself with godbus/dbus v5. It owns `org.mpris.MediaPlayer2.navigo` at `/org/mpris/MediaPlayer2`, with the `MediaPlayer2` and `MediaPlayer2.Player` interfaces. The adapter caches the core's `PublishNowPlaying` effect to answer property reads, and turns D-Bus calls into events.
- **macOS and Windows:** mpv's built-in Now Playing and SMTC integration (mpv 0.39+) does the work. navigo sets `force-media-title` per file and keeps the neighbouring entries in mpv's playlist, so the OS's Next/Previous work. Each file also gets the album's cover as `cover-art-files`, an external image track that mpv's Now Playing shows in place of its own icon, with no window opening; embedded art doesn't reach it, so the file has to come from the [cover cache](#cover-art), and a file not cached yet means no artwork for that load. On mpv 0.38, playback works and a one-time notice explains the missing controls. Windows may show "Unknown app".

## Colours

[Which colours does navigo use by default?](https://github.com/anopheles/navigo/issues/25)

**Palette** (the default): only the terminal's 16 colours and text attributes (reverse, bold, faint, underline), so navigo follows the user's terminal theme on light and dark backgrounds. Each colour means one thing: **magenta = playing, cyan = a key, red = an error.**

| Element | Look |
|---|---|
| Cursor row, focused window / other window | reverse / a `▎` in the row's first column; with the accent fades (below), a tint of the accent instead, at least a fifth of it in the focused window and a tenth in the other, and more until it has a contrast of 1.6 (focused) or 1.25 (other) against the background; the focused one also keeps a `▎` in the accent, made readable on the background (4.5), so it shows without telling colours apart ([#147](https://github.com/anopheles/navigo/issues/147)) |
| Playing row, progress fill | bold magenta (the row fades across when the accent fades are on); the progress bar moves in half cells (`━` for a whole, `╸` for a half), and when `playing` is a `#rrggbb` colour the fill fades up to it from a darker shade of it |
| Keys (hint line, key menu, empty-queue message, prefix menus) | bold cyan |
| Error messages | red |
| Find matches | yellow background, underlined; while `/` is typed, the match `<CR>` will go to bright yellow and bold |
| Jump labels | the `key` role, reverse and bold |
| Labels, empty states, unfilled progress | faint |
| Rows of tracks, albums and artists | the title plain; the artist, number, year, duration and counts faint; a starred name's ★ gold on a true-colour terminal; a queue track that has played faint all through. A row the cursor, a selection or the playing mark styles, or that a find marks, stays whole |
| Window frames: focused / other | a rounded border in the terminal's text colour / a faint one, with the title in the top edge: reverse bold / bold |
| Visual selection | blue background, underlined; with the accent fades (below) and no `selection` set, a tint of the accent's 75° hue instead |
| Hint line | no background |
| Now-playing bar | the mode on the role that goes with it (`playing` for Normal, `selection` for Visual, `key` for the `:` line and Search) in black or white, whichever reads, the play state and queue position on a band just off the background, the time on the mode's colour; the track and flags with no background. Every part keeps a contrast of 4.5 (see Contrast below) |
| Login and popup borders | faint; the focused login field's label cyan |

**Recolouring** ([What can a user change about navigo's look?](https://github.com/anopheles/navigo/issues/52), reversing the "no colour settings" choice above): the `colors` block recolours four **roles**: `playing`, `key`, `error` and `selection`. A value is one of the 16 colours by name (`red`, `bright-red`, `gray`), by number from 0 to 15, or `#rrggbb`.
- **The other elements** are attributes (reverse, bold, faint, underline) and follow whatever colours are set.
- **Themes** (added after the first decision against presets): `theme:` picks a named palette for the four roles, and a role in `colors:` replaces the theme's colour for it. The themes are `catppuccin-latte`, `catppuccin-frappe`, `catppuccin-macchiato`, `catppuccin-mocha`, `gruvbox-dark`, `gruvbox-light`, `nord`, `dracula`, `solarized-dark`, `solarized-light`, `tokyo-night`, `tokyo-night-storm`, `tokyo-night-day`, `one-dark`, `one-light`, `rose-pine`, `rose-pine-moon`, `rose-pine-dawn`, `everforest-dark`, `kanagawa`, `monokai`. Names are not case-sensitive, and an unknown one is reported with this list. A theme gives only the four role colours, as `#rrggbb`; the text and background are the terminal's, so a theme looks right in a terminal that uses the same one, and the selection colour is a background chosen to read against that theme's text. With no `theme:`, the roles are the terminal's own palette, which follows whatever theme the terminal has.
- **No single accent:** one accent colour would merge "playing" with "focus" and, for red, with "error".
- **Accent fades:** when `playing` is a `#rrggbb` colour (a theme, `colors:`, or the default below) on a terminal with 24-bit colour and colours on, the playing colour also fades towards blue (two hues turned by 35° and 75°), and that single accent drives: the focused window's frame (the middle colour) and its title (the whole fade, instead of reverse), the playing row, the card's title, the now-playing bar's title, and the progress rule. The focused window's cursor row becomes a tint of the accent (see the table) over the terminal's own background (asked for with OSC 11; black until the terminal answers), with the `▎` mark, instead of reverse; the playing row keeps its fade under the cursor, so it suits light and dark terminals. Unless a theme or `colors:` sets `selection`, the Visual selection becomes a third of the accent's last hue (turned 75°) over the same background, without underline: it follows the cover like the rest of the accent, and its hue keeps it apart from the cursor moving through it. With `playing` one of the 16 colours, on fewer colours, or with `NO_COLOR`, none of this is drawn and the reverse cursor and plain frame stay: nothing depends on the fades.
- **Playing from the cover:** with no `theme:` and no `playing:` (or `playing: cover`), a terminal that reports 24-bit colour (`COLORTERM=truecolor`) takes the playing colour from the playing album's cover: its dominant vivid colour (hues vote in twelve bins, by saturation squared, so a small bright patch beats a large dull field), evened out to a mid-tone (saturation 0.5 to 0.9, lightness 0.52 to 0.66) that reads on light and dark backgrounds. The accent, the progress bar and the playing row follow it, and change with the album. Until a cover is in, for a cover with no colour, and when nothing plays, the colour is `#c25bd8`, a mid-tone magenta. Every other terminal, and `NO_COLOR`, keeps the terminal's own magenta. Setting `playing:` to a colour, or a `theme:`, replaces both; `cover_art: false` leaves the magenta.
- **Low colour depth:** a hex colour snaps to the nearest colour of a 256- or 16-colour terminal.
- **Safeguard:** the Visual selection stays underlined whatever colour it has (except the accent's tint, which navigo mixes itself and only draws with colours on), so a `selection` close to the text colour can't hide it, and it shows with colours off. navigo can't know the terminal's text colour, so it cannot check for that.

- **Contrast** ([the status line was hard to read](https://github.com/anopheles/navigo/tree/prototype/bar-contrast)): the now-playing bar keeps a WCAG 2 contrast of at least 4.5 between each part's text and what is behind it, for any colour a role has (a theme, `colors:`, one of the 16, or a cover's). The colours are kept and the text adapts: the mode and the time are black or white, whichever reads better on the role; where the role is text (the play state, the queue position, the title, each colour of its fade), its OKLCH lightness moves away from what is behind it, hue kept, until it reads. This needs exact values: navigo asks the terminal for its background (OSC 11) and its 16 colours (OSC 4) at start, and measures a `#rrggbb` colour, or one of the 16 the terminal reported, on a terminal with 24-bit colour. Elsewhere the bar draws only the terminal's own colours: the play state and queue position on bright black, and on it and on the role the one of black, white, gray and bright white that reads best, by the colours the terminal reported, else xterm's. Tried as a prototype first (`prototype/bar-contrast`: 179 of 185 inputs below 4.5 before, none after).

**Without colour:** no meaning depends on colour alone, so navigo works fully with colours off. Any non-empty `NO_COLOR` turns colours off.

## Cover art

[Cover art in the now-playing bar](https://github.com/anopheles/navigo/issues/60). Tried first as a prototype on the real screen with a real server (`prototype/cover-art`).

- **Where:** while a track plays, a **card** heads the queue window: the album's cover on the left (12×6 cells), then the title, artist and album, the year and genre, and the track that plays next (none under repeat one or at the end of the queue), and a faint rule under it. It shows when the terminal is at least 100 columns by 28 rows and the queue window is open (alone too), and takes seven rows from the queue; the now-playing bar keeps everything else. Below that size, with nothing playing, or with cover art off, the queue has its whole window. (It was first a six-row card in place of the now-playing bar; it moved to the queue so that nothing playing leaves no empty rows under the windows.) `gc` (the `cover` command) shows the cover large in a popup, at any size that fits; `q` closes it.
- **What is drawn:** with kitty graphics where the terminal has them (kitty, Ghostty, WezTerm; under tmux only with `allow-passthrough on`), by unicode placeholders, which scroll and redraw like text. Otherwise with block characters, two by two pixels a cell, written for navigo: a clear pixel is the terminal's own background, so a cover with transparency works on light, translucent and pictured terminals, and a half-clear pixel is blended against the terminal's background (asked for with OSC 11; without an answer it is drawn from half opaque). A cover that isn't square is centred on a transparent square.
- **When it is off:** `cover_art: false`, `NO_COLOR`, or a terminal with fewer than 256 colours. Only `cover_art: false` also stops the fetching for the player, as the OS's media controls don't depend on what the terminal can draw. `cover_art: blocks` forces the blocks, such as over a slow SSH link; `cover_art: kitty` forces kitty graphics. A bad value is reported like any other.
- **Fetching:** `getCoverArt` for the album's ID (the song's, if the track has no album), when a track starts, in the background. One fetch serves every track of the album. The server may ignore the `size` it is asked for (Navidrome does), so covers are decoded (WebP, PNG, JPEG) and scaled by navigo to 384 pixels.
- **For the player:** the covers of the whole span (previous, current, next) are fetched in the background as it goes to the player, even when the card is hidden, so that mpv can hand them to the OS's media controls. This races the `loadfile` and loses on a cold cache: the first play of a never-played album has no artwork there, while its neighbours and every later play do. It shares the states below with the screen, so a cover the server lacks is asked for once a session, and a failed fetch is tried again after 30 s at the earliest.
- **Cache:** the files the server sent, in `cache/covers/` under the cache directory, named by a hash of the ID and trimmed to 100 MB by least recent use at start. IDs are trusted not to change under a cover, so a file is never refreshed.
- **States:** a faint placeholder while it loads; blank cells (the text stays) if the server has no cover or the fetch failed, with no message. A failed fetch is tried again after 30 s, when the cover is next wanted.
- **Kitty images** are kept in the terminal at the sizes drawn, the eight most recently used; the oldest is freed beyond that.
- **Not built:** artist and playlist images, kitty graphics other than unicode placeholders, sixel, the cover in the library and queue windows.

## Testing

[How is navigo tested end to end?](https://github.com/anopheles/navigo/issues/14), [ADR 0003](adr/0003-fake-the-server-at-http.md).

- **Unit tests:**
  - the core, by the effects it returns;
  - the keymap engine and command parser, as pure functions;
  - the mpv IPC client, against a fake socket;
  - the subsonic client, against the `httptest` fake server;
  - the ListenBrainz client, against an `httptest` fake ListenBrainz with hand-written fixtures (a list, an unchanged `last_updated`, 204, 404, 429 then success, 5xx, metadata missing MBIDs), and Recommendation matching as a pure function. There's no e2e scenario: a synthetic ListenBrainz user can't be recorded, and CI doesn't call the live API;
  - the config values and errors for ReplayGain, Resume and colours, the saved queue's round trip (including a corrupt file, missing tracks, offline start and `:logout`) and its sync between two devices (a second device restoring the first one's queue paused at its position, the server being unreachable, slow, erroring, lacking the calls or empty, volume and repeat staying local, `:logout` and `resume: false` leaving the server's queue, a failed write staying quiet), colour parsing and its degrade at each depth, and the Player call order for `SetReplayGain` on the fake.
- **The fake server** (`internal/subsonic/subsonictest`) replays JSON recorded from a throwaway Navidrome serving a **synthetic fixture library**; never the live one, since the repo is public. It checks token+salt auth and fails a test on a plain password, a reused salt or an unrecorded request. The exception is the play queue calls, which it answers from one queue per user, so tests can run two devices against it, and which it can fail on demand. Those answers are not recorded from Navidrome. Re-record with `tools/fixtures.sh up && tools/fixtures.sh record`.
- **Layer A (in-process UI):** the real Bubble Tea model, core and runner, with the real client against the fake server and the fake Player. Most checks are targeted assertions; a few golden frames cover the layouts (120×40, plus 80×40 for narrow), refreshed with `-update`.
- **Layer B (e2e):** `go test -tags e2e ./e2e` builds the binary and drives it in a pty through a terminal emulator, against a real Navidrome and real mpv (`--ao=null`), with its own HOME and XDG dirs. It runs against the live server from `.env.e2e` locally, and against the docker Navidrome with the fixture library through `tools/e2e/run.sh` in CI. It skips without credentials. There are three scenarios: the new-user path, transport, and cold start from the cache. Keymap edge cases stay in layer A.
- **CI:**
  - **check** (gofmt, vet including the e2e tag, tests, licence allowlist) runs in `golang:1.26` with Debian's mpv, because Ubuntu 24.04's mpv 0.37 is too old;
  - **e2e** runs the layer B script;
  - **build** cross-compiles the six targets.

  `tools/ci/local.sh` runs the same gate locally from a cached image.

## Licence and dependencies

[What licence does navigo use?](https://github.com/anopheles/navigo/issues/12), [ADR 0005](adr/0005-mit-licence-permissive-deps-only.md).

- **Licence:** navigo is **MIT**.
- **Linked modules** must be MIT, BSD-2-Clause, BSD-3-Clause, Apache-2.0, ISC or MPL-2.0; CI checks this with `go-licenses`. Spawned programs (mpv) are exempt.
- **No GPL-derived code:** GPL clients may only be observed, never used as source.
- **Before adding any module**, check its latest released version and use that.
- **Main modules:**
  - **UI:** Bubble Tea v2, Lip Gloss v2, Bubbles v2 (`textinput` only), `charmbracelet/x`.
  - **System:** godbus/dbus v5 (MPRIS), go-winio (Windows pipes), go-keyring.
  - **Config:** go.yaml.in/yaml/v3.
  - **Search:** golang.org/x/text (folding accents, also for matching Recommendations).
  - **Cover art:** golang.org/x/image/webp (BSD-3-Clause), to decode what the server sends.
  - **Tests only:** `x/xpty` and `x/vt`.

## Filled in while writing this spec

Small gaps no ticket settled, filled in here so the spec is complete; revisit them freely.

- **Where history lives.** The `:` and search histories are saved in a `navigo/` directory: `$XDG_STATE_HOME` (or `~/.local/state`) on Linux, and the user cache directory on macOS and Windows. Go has no per-OS state directory.
- **`/` in Help and the key menu** filters the rows as you type rather than finding the next match, since both are references to narrow down; `<Esc>` puts the old filter back. In the key menu `/` is the menu's own key, so it can't start a find there. The key menu leaves motions out, so they scroll it.
- **The wheel in columns** focuses the column under it before it scrolls, since a preview has no cursor to carry along. A column's sort and filter are kept for the session only, like `:map`.
- **The scroll wheel.** The motions row lists it, and the wheel scrolls the list under it as well as setting the volume (Startup).
- **Where `:sort` and `:filter` work.** On every list of music, so they behave the same everywhere: flat lists, and grouped ones (an artist's page, search results) group by group. Where rows are edited by position, the view stays a view: a playlist keeps its order on the server and refuses edits by position while sorted or filtered, and the queue's `:filter` only hides rows (what plays is unchanged, and the playing row stays, dimmed). The queue's `:sort` is the exception: there the order shown is the order played, so it reorders the queue, what plays first, as `S` does, and `u` undoes it. Only Help (which has `/`) and the menus (Library, Home) don't sort.
- **MPRIS's Shuffle.** navigo's shuffle reorders the queue once (ADR 0004), so the Shuffle property is always false and can't be set; `S` shuffles.
- **The star key.** No ticket gave starring a key; `*` stars the row or the selection, or unstars them when all are starred (`:star`).
- **Two settings called "hints".** Top-level `hints` turns the **hint line** on or off ([#13](https://github.com/anopheles/navigo/issues/13)). `keys.hints` and `keys.hint-delay` control **prefix menus** ([#7](https://github.com/anopheles/navigo/issues/7)). They stay as decided, but renaming the second to `keys.prefix-menus` would avoid the confusion.

## The walking skeleton and this spec

The skeleton in this repo ([#16](https://github.com/anopheles/navigo/issues/16)–[#20](https://github.com/anopheles/navigo/issues/20)) logs in, lists albums, opens one and plays a track through mpv with vim keys, tested in layers A and B. Already built to this spec:
- **Server and fixtures:** the subsonic client, the fixture library and the fake server.
- **Playback:** the mpv IPC client and Player (window of three, sequenced effects).
- **Core:** queue, undo/redo, play now / add / play next, transport, scrobbling.
- **Library:** the snapshot, the gob cache file, startup and `:sync` sync with progress, and lists read from the cache ([#31](https://github.com/anopheles/navigo/issues/31)).
- **Input:** the keymap engine (counts, prefixes, scopes, notation) and the command registry.
- **Session:** the login form, keyring and config saving.
- **Screen:** the two windows and narrow layout, the hint line, the empty-queue message, the now-playing bar and the `:` line.
- **Offline:** detection, backoff with the countdown indicator, `:reconnect`, the 10/60 s timeouts, the stream-failure and buffering-stall pings, the 3-skip cap, and starting from the cache when the server is unreachable ([#32](https://github.com/anopheles/navigo/issues/32)).
- **Artists:** the Artists section and artist pages with the Appears on group, `{`/`}`, `ga`/`gr` (with a chooser for several artists), `'a`/`:artists`, and sections that keep their path ([#34](https://github.com/anopheles/navigo/issues/34)).
- **Search:** `'s`/`:search`, live results from the cache in Artists/Albums/Playlists/Tracks groups with caps and `… N more`, word-start matching without case or accents, ranking, the selected last query, and the saved history ([#38](https://github.com/anopheles/navigo/issues/38)).
- **Visual mode and queue editing:** `V`/`v` with the selection highlighted and counts in the hint line, `:` on the selection, spanning Search groups with artist rows skipped; the `d`/`y` operators with motions, counts and doubling; the one register shared by every view; `p`/`P`, `x`, `J`/`K`, each an undoable step that keeps the player's neighbours right; `"x` rejected ([#35](https://github.com/anopheles/navigo/issues/35)).
- **The `:` line:** fuzzy matching of names and descriptions with each match's key, what applies here first; `<Tab>`/`<S-Tab>` completion of names and arguments (`:search` from its history); `tip: next time press …`; and the history, saved in the state directory ([#41](https://github.com/anopheles/navigo/issues/41)).
- **Playlists:** the Playlists list and playlist tracks with `'p`; removals (`dd`, `x`, `d{motion}`, Visual `d`) after a y/n Confirmation, into the register; `p`/`P` and `J`/`K` on the server; `dd` on the list; `:playlist-add`, `:playlist-new`; no undo; edits refused offline ([#37](https://github.com/anopheles/navigo/issues/37)).
- **Playback extras:** `=`/`+`/`-` volume (kept for mpv started later), `S` shuffle keeping the current track first, `R` repeat off/all/one driving what plays next and shown in the now-playing bar, the `i`/`:info` popup, and `*` stars, refused offline ([#39](https://github.com/anopheles/navigo/issues/39)).
- **Help and menus:** the Help section (`'?`, `<F1>`, `:help`) built from the bindings in effect, by scope, with Visual mode and the commands no key runs, and `/` filtering it; the `?` key menu grouped Play, Queue, Select, Go, Help, where a listed key runs, motions scroll, `/` filters it, and `<F1>` goes to Help; prefix menus after 500 ms, including after an operator ([#40](https://github.com/anopheles/navigo/issues/40)).
- **Rebinding:** the `keys:` block with its options, `~` and `nop`, validation with every problem in a popup as `config.yaml:LINE:COL: message`, the can't-quit refusal, `navigo check-config`, the table-driven `:` line (`cmdline:`), `:nmap`/`:vmap`/`:cmap` and the `unmap` forms, `:map`, `:reload-config`, and `:queue-clear` from the example ([#42](https://github.com/anopheles/navigo/issues/42)).
- **Home:** startup on Home, its five album lists from the server with the last answer kept for offline, `'h` and `:home` ([#33](https://github.com/anopheles/navigo/issues/33)).
- **Motions, find and jumps:** `<C-f>`/`<C-b>`, `<C-e>`/`<C-y>`, `H`/`M`/`L`, `zz`/`zt`/`zb`, `[count]%`; `/` and `:find-back` (smart-case, highlights, wrapping `n`/`N`, `:noh`/`<Esc>`), and a `/` that finds nothing offering `<CR>` to search the library; matches shown as `/` is typed, with `<Tab>`/`<S-Tab>` and the count ([#179](https://github.com/anopheles/navigo/issues/179)); `f` and its jump labels ([#181](https://github.com/anopheles/navigo/issues/181)); the jump list (`<C-o>`, `<C-i>`, `:forward`) recording marks, section commands, `ga`/`gr`/`gp`, `gg`/`G` and finds; `gp` ([#36](https://github.com/anopheles/navigo/issues/36)).
- **The remaining `:` commands:** `:logout` (stops playback, deletes the keyring entry, says when the config still holds a password), `:sort` and `:filter` with the view in the list's title and the cursor kept on its item, `:hints on|off`. The cache keeps genres and track years for `:filter` (cache version 2) ([#44](https://github.com/anopheles/navigo/issues/44)).
- **mpv's health:** the startup check (`mpv --version`, honouring `player.mpv_path`) with the indicator and the OS's install hint on play keys; `<Space>` after mpv died resumes the track where it stopped; 3 deaths in a minute stop restarts for a minute or until `:reconnect`, pointing to the log ([#30](https://github.com/anopheles/navigo/issues/30)).
- **Colours:** the 16-colour palette and attributes of the table above, the faint rule above the now-playing bar, and colours off for any non-empty `NO_COLOR`; the Visual selection and find matches are also underlined so they show without colour ([#28](https://github.com/anopheles/navigo/issues/28)).
- **OS media controls:** the core's `PublishNowPlaying`; MPRIS on Linux (`org.mpris.MediaPlayer2.navigo`, or `.instance<pid>` for a second navigo) with play, pause, next, previous, stop, seek, position, volume and loop status; `force-media-title` on every file for mpv's own controls on macOS and Windows, and a one-time notice there for mpv 0.38 ([#43](https://github.com/anopheles/navigo/issues/43)).
- **Messages:** the three tiers (status-line messages with expiry and `:messages`, indicator slots, popups), the log path on unexpected errors, and crash handling ([#29](https://github.com/anopheles/navigo/issues/29)).
- **Tests:** layer A, and the three layer B scenarios (the new-user path from search to playing, transport, cold start from the cache) on the fixture library and live ([#45](https://github.com/anopheles/navigo/issues/45)).

Still to build for v1: nothing; every item above is built. Added since, and still to build: ReplayGain, Resume and colour roles ([#54](https://github.com/anopheles/navigo/issues/54)).
