# Klikor connectors

Connectors add a service to [Klikor](https://klikor.io), the app that turns your iPhone or Android into a button deck for your Windows PC.
A connector is one small JSON file with no code in it. It declares the web requests it may make and the addresses it may contact, and Klikor makes every request itself. Before you install one, Klikor shows you every address it can reach.

Full guide: https://klikor.io/connectors

## Use one

1. Download a `.klikor-connector.json` file from the `connectors` folder.
2. In the Klikor desktop app, open Connectors (Build section) and choose Install from file.
3. Check the addresses it can reach, choose Install, fill in its settings and turn on Enable.
4. In the button editor, choose the "Connector (community)" action type.

Connectors need Klikor Pro.

## Ready-made connectors

| Connector | What it does | Setup guide |
|---|---|---|
| [Elgato Key Light](connectors/elgato-key-light.klikor-connector.json) | Turn an Elgato Key Light on or off and show its brightness and color temperature. | [guide](https://klikor.io/elgato-key-light-stream-deck) |
| [GitHub Actions](connectors/github-actions.klikor-connector.json) | Run a GitHub Actions workflow and show the status of its latest run. | [guide](https://klikor.io/github-actions-stream-deck) |
| [GitHub Status](connectors/github-status.klikor-connector.json) | Shows the current GitHub service status on a button tile. |  |
| [Gotify](connectors/gotify.klikor-connector.json) | Send a push notification to your own Gotify server from a button press. | [guide](https://klikor.io/gotify-stream-deck) |
| [Home Assistant (REST)](connectors/home-assistant-rest.klikor-connector.json) | Toggle one Home Assistant entity and show its state, using a long-lived access token. | [guide](https://klikor.io/home-assistant-button-panel) |
| [Mastodon](connectors/mastodon.klikor-connector.json) | Post a status to your Mastodon account from a button press. | [guide](https://klikor.io/mastodon-stream-deck) |
| [Klipper (Moonraker)](connectors/moonraker.klikor-connector.json) | Pause, resume or cancel a print on a Klipper printer through Moonraker and show progress. | [guide](https://klikor.io/klipper-stream-deck) |
| [ntfy Notifications](connectors/ntfy.klikor-connector.json) | Send a push notification to your phone through ntfy from a button press. | [guide](https://klikor.io/ntfy-stream-deck) |
| [OctoPrint](connectors/octoprint.klikor-connector.json) | Pause, resume, start or cancel a print on OctoPrint and show the job progress. | [guide](https://klikor.io/octoprint-stream-deck) |
| [Weather (Open-Meteo)](connectors/open-meteo-weather.klikor-connector.json) | Shows current temperature, humidity and wind for your location on button tiles. | [guide](https://klikor.io/weather-stream-deck) |
| [Plex Media Server](connectors/plex.klikor-connector.json) | Scan all Plex libraries and show how many streams are playing and what is on. | [guide](https://klikor.io/plex-stream-deck) |
| [Pushbullet](connectors/pushbullet.klikor-connector.json) | Send a note to your devices through Pushbullet from a button press. | [guide](https://klikor.io/pushbullet-stream-deck) |
| [Pushover](connectors/pushover.klikor-connector.json) | Send a push notification through Pushover from a button press. | [guide](https://klikor.io/pushover-stream-deck) |
| [Shelly Switch](connectors/shelly.klikor-connector.json) | Turn a Shelly Gen 2 or newer plug or relay on, off or toggle it, and show power use. | [guide](https://klikor.io/shelly-stream-deck) |
| [Slack Status](connectors/slack-status.klikor-connector.json) | Set or clear your Slack status and pause notifications from a button press. | [guide](https://klikor.io/slack-status-stream-deck) |
| [Tasmota Device](connectors/tasmota.klikor-connector.json) | Turn a Tasmota device on, off or toggle it, and show its power state. | [guide](https://klikor.io/tasmota-stream-deck) |
| [Todoist](connectors/todoist.klikor-connector.json) | Add a task to Todoist from a button press. | [guide](https://klikor.io/todoist-stream-deck) |
| [WLED Lights](connectors/wled.klikor-connector.json) | Turn WLED lights on, off or toggle them, load a preset, and show their state. | [guide](https://klikor.io/wled-stream-deck) |

## Build your own

Start from [`my-connector.klikor-connector.json`](my-connector.klikor-connector.json): it is a working example of every part of a connector. Edit it, then install it in Klikor; the installer checks the whole file and lists every problem before it installs anything.

## Contributing

Pull requests with new connectors are welcome. A connector is accepted when:

- it installs in Klikor without errors;
- every host it declares belongs to the service it is for;
- it has `setup` steps whenever it has settings;
- its text is plain and accurate: nothing vulgar or abusive, no requests for money, donations or tips, no payment or referral links, no advertising, and no impersonation of another company or author.

To publish a connector for others, free or paid, you can also list it on [Klikor Market](https://marketplace.klikor.io). Market listings are reviewed before they go live.

## Format reference

Top level:

| Key | Rule |
|---|---|
| `klikorConnector` | The number `1` (required) |
| `id` | `^[a-z][a-z0-9-]{2,28}$` |
| `name` | 1 to 60 characters |
| `version` | `x.y.z` |
| `author` | 1 to 60 characters |
| `description` | 0 to 300 characters |
| `setup` | optional; 1 to 10 plain-text steps of 1 to 300 characters each. Shown to the user before install and on the connector card. Text only: no links, markup or images |
| `hosts` | 1 to 8 entries. Each is a literal lowercase hostname (no wildcard, port, IP literal or `localhost`) or `"config:<key>"` naming a config field of type `host` |
| `config` | 0 to 12 fields |
| `actions` | 1 to 50 actions |
| `state` | optional polling definition |

Config field: `key` (`^[a-z][a-zA-Z0-9_]{0,31}$`), `label` (1 to 60), `type`
(`text`, `secret` or `host`), optional `required`, `placeholder` (up to 120),
`help` (up to 200).

Action: `id` (`^[a-z][a-z0-9_]{0,39}$`), `name` (1 to 60), optional
`description` (up to 200), `request`, optional `params` (up to 8).

Param: `key`, `label`, `type` (`text`, `number` or `select`), `options` (1 to 30
strings of up to 60 characters; required for `select` only), optional `default`.

Request: `method` (GET, POST, PUT, PATCH or DELETE), `url` (up to 2000
characters), optional `headers` (up to 12; names match `^[A-Za-z0-9-]{1,64}$`),
optional `body` (object or string, up to 8 KB, not allowed with GET).
These headers are refused: host, content-length, transfer-encoding, connection,
upgrade, proxy-authorization, cookie.

State: `state.poll` has 1 to 5 entries of `id`, `intervalSec` (integer 5 to
3600), a GET `request` with no body, and `map` (1 to 40 entries of
`stateKey: path`). A path is up to 8 segments separated by `.`; each segment is
a name or a non-negative index, for example `data.items.0.name`.
Polled values become button state under `{c_<id with - as _>.state.<stateKey>}`.
Values are strings (cut to 200 characters), numbers, booleans or null; objects
and arrays become null.

Templates: only `{config.<key>}` and `{param.<key>}` are recognised
(`param` only inside actions). Any other `{...}` token makes the file invalid,
and every referenced key must be declared. Substituted values are not expanded
a second time.

URLs must be one of:

- `https://<host>/...` where `<host>` is a literal host listed in `hosts`, or
- `http://{config.<k>}...` or `https://{config.<k>}...` where `<k>` is a `host`
  config field listed as `"config:<k>"` in `hosts`.

The host part may not contain userinfo or any other template. Plain `http://`
to a literal host is invalid. A `secret` field may be used in headers and
bodies only, never in the URL.


## Safety rules that protect users

- Connector content is never evaluated as code.
- A connector can only contact the hosts it declares. The user sees that list
  and must approve it before the connector is installed.
- Hosts the user types in (`host` fields) may be on the local network; fixed
  hosts may not resolve to private addresses. Loopback, link-local and
  unspecified addresses are always blocked.
- Redirects are not followed. Requests time out after 10 seconds and responses
  are limited to 256 KB. No cookies, no proxy.
- Actions are limited to 5 executions per second per connector.
- Secret values are stored locally and are never returned to the interface,
  logged, or sent anywhere except in the request the connector declares.
- A connector installed with changed hosts is disabled until re-approved.
- Connectors can be recalled through a revocation list; a recalled connector
  stops polling and executing.
- Connectors are a Pro feature.

## License

The connector files and this guide are released under the MIT License (see LICENSE). Klikor itself is not open source.
