### 1.1 One-click Block

Floating ball: In other modes, or in `Show/Hide Results` mode when blocked results are hidden, click the block button of an **unblocked result**.

| Type | Block Domain ON | Block Domain OFF |
| --- | --- | --- |
| Confirm ON | The dialog offers Exact/Domain/Whitelist, blocking by Domain by default. | The dialog offers Exact/Domain/Whitelist, blocking by Exact by default. |
| Confirm OFF | Blocks `*://*.example.com/*`. | Blocks `*://m.example.com/*`. |

Floating ball: In `Show/Hide Results` mode when blocked results are shown, click the block button of a **blocked result**.

| Type | Local Rule | Subscription Rule |
| --- | --- | --- |
| Confirm ON | The dialog offers Delete Rule/Add Whitelist. | The dialog prompts to add Whitelist. |
| Confirm OFF | Deletes the corresponding local rule. | The dialog prompts to add Whitelist. |

### 2.1 WebDAV

After configuring the account information in the `WebDAV` panel, the script performs three-snapshot merge sync in the background, the sync performs a three-way merge of "last sync snapshot + local + cloud", and when the cloud file or directory does not exist, it creates the directory and file before uploading the local rules.

#### 2.1.1 Account and Security

- The address must be `https` and a complete directory must be filled in, e.g. Nutstore `https://dav.jianguoyun.com/dav/your_folder/`.
- Tampermonkey has no secure storage API, passwords can only be obfuscated locally, for security you must use a **separate application password**.
- The password must be re-entered after modifying the address or username.
- Requests carry `X-OC-Mtime` so that Nextcloud and others can record the correct file modification time.

#### 2.1.2 Sync Time Logic

- Syncs once every 1h by default, and also syncs once 5s after local rules or settings are modified.
- Auto-sync is paused while any script panel is open.
- A failed sync retries after increasing waits of 2, 4, 8... minutes, at most a 32-minute delay, then waits 1h.
- Background sync and subscription fetching share a cross-tab lock, avoiding conflicts when multiple tabs write at the same time.

#### 2.1.3 Sync Rule Logic

- Manual upload/download forcibly overwrites the cloud/local file, after modifying the file name, a manual upload is required once.
- When the same rule is changed to different contents on both sides, or the same rule is moved in order on both sides, the local side takes precedence.
- Trailing comments are ignored when determining whether rules are the same, e.g. `*://*.example.com/* #comment` is treated as `*://*.example.com/*`.
- When the cloud returns `ETag` or `Last-Modified`, writes carry `If-Match`/`If-Unmodified-Since` conditions.

#### 2.1.4 Sync Configuration

After enabling `Sync Configuration` in the WebDAV panel, the following contents are synced in addition to rules.

- Script settings, highlight colors, language, etc., excluding the floating ball position/size and the rules themselves, are written to the `# ScriptConfig:` line at the beginning of the file.
- Custom engine selectors are written to the `# Selectors:` line at the beginning of the file.
- The subscription list only syncs `URL` and enabled state, the content fetched by subscriptions is not synced.

#### 2.1.5 Automatic Backup

- On upload, the valid content already in the cloud is written to `<filename>.bak`, e.g. `rules.txt.bak`, backed up once per hour.
- After the date changes, the next-day backup is generated, writing the content of the previous day's last sync to `<filename>.daily.bak`, e.g. `rules.txt.daily.bak`.
- A backup failure does not block sync.

#### 2.1.6 Time Calibration

- When `Time Calibration` is enabled, sync first visits the time sources `timeapi.io` and `cloudflare.com/cdn-cgi/trace` to obtain a precise timestamp as the sync basis, whichever of the two addresses succeeds first is used.
- When `Time Calibration` is disabled or both addresses fail, the `Date` timestamp of the WebDAV response header is used instead.
- When the cloud timestamp is more than 5 minutes ahead of the trusted time, it is ignored, avoiding abnormal sync judgment caused by device time errors.

### 3.1 Subscriptions

After filling in a rule or engine subscription address in `Subscriptions`, save and import, then the rules are appended after local rules for use.

Rule priority: Local whitelist > Local blacklist > Subscription whitelist > Subscription blacklist.

Engine priority: Custom engine > Subscription engine > Built-in engine.

#### 3.1.1 Rule Subscription

- Updates once every 12h, supports `UTF-8` plain text, one rule per line, e.g. [rules.txt](https://raw.githubusercontent.com/Carteahere/Search-Engine-Result-Hider/main/Other/rules.txt).
- Supports importing uBlacklist rule subscriptions.
- Supports multi-line folded styles such as `>-` and `|`, where `name`/`title`, `rules`, `blacklist`, `whitelist` can be written.
- Automatically filters unsupported uBO syntax, such as `#@#`.
- Supports `YAML frontmatter`, automatically recognizes `name`/`title` and displays the corresponding rule subscription name.

#### 3.1.2 Engine Subscription

- Updates the search engine list once every 12h, has `Built-in Engines` ([Selectors.js](https://raw.githubusercontent.com/Carteahere/Search-Engine-Result-Hider/main/Other/Selectors.js)) built in by default, and can be disabled individually.
- Custom engine subscriptions share the subscription list with rule subscriptions, file formats `js`/`json`, refer to [Custom Engine](Custom-Engine.en.md).
- Supports `YAML frontmatter`, automatically recognizes `name`/`title` and displays the corresponding engine subscription name.

### 4.1 Permissions

- Both subscriptions and WebDAV require the cross-origin request permission `GM_xmlhttpRequest`.
- If a permission request popup appears on the first request, select `Always allow all` or `Always allow this domain`.
- The Lite version has no WebDAV or subscription features and does not make any network requests.
