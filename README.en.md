## <img src="https://github.com/user-attachments/assets/92954a5d-7157-40ed-9309-b9d75bf2bd32" width="30" height="30" align="center"> Search Engine Result Hider

### Introduction:

[中文](README.md) | [English](README.en.md)

Implements complex-rule search result blocking on browsers that only support script installation.

Compatible with uBlacklist rules and subscriptions, supports URL matching, regex matching, title matching, result snippet matching, highlighting target results, whitelist matching, `@if` additional judgment conditions, blocking on search pages such as images/videos, and adding custom engines.

### Supported:

Bing, Google, Google Scholar, DuckDuckGo(&lite), Yandex, Brave, Ecosia, Startpage, Yahoo(&Japan), 360 Search, Sogou, Toutiao Search, Quark(&Shenma), GitHub Search, GreasyFork Search

### Installation:

Open and install using a browser that supports Tampermonkey/Greasemonkey scripts.

Release Version: [Github AutoUpdate](https://raw.githubusercontent.com/Carteahere/Search-Engine-Result-Hider/main/Search-Engine-Result-Hider_autoupdate.user.js) | [GreasyFork](https://greasyfork.org/en/scripts/552394) | [ScriptCat](https://scriptcat.org/zh-CN/script-show-page/8237)

Lite Version: [Lite](https://raw.githubusercontent.com/Carteahere/Search-Engine-Result-Hider/main/Other/Lite.user.js) (Removing WebDAV sync/rule subscription/engine subscription, etc., no networking function)

## Features

### Script Features:

- Basic/advanced syntax matching results
- Matched rule statistics and debug output
- Import/export rules
- Rule syntax self-check
- One-click blocking
- WebDAV sync
- Rule/engine subscription
- Script manager menu  
  ┣ Open panel  
  ┣ Custom engine  
  ┣ Highlight colors  
  ┗ Blocking statistics

**Partial setting instructions:**

| Setting | Default State | Description |
| --- | --- | --- |
| Collapse Mode | Disabled | When enabled, blocked results show only the title. |
| Show Source | Enabled | When disabled, matched rules are not shown on blocked results. |
| Remove Redirects | Enabled | When disabled, redirects are no longer automatically removed from search engine result URLs. |
| Highlight Whitelist | Disabled | When enabled, highlighting rules also have a whitelist effect. |

**Floating Ball:**

| Mode | Click | Long Press |
| --- | --- | --- |
| Open Panel (Default) | Open main panel | - |
| Open Statistics | Current blocked count statistics | Open main panel |
| Show/Hide Results | Show/hide blocked results | Open main panel |
| Custom Engine | Open custom engine panel | Open main panel |

### Other:

1. Rule priority: Local whitelist > Local blacklist > Subscription whitelist > Subscription blacklist
2. ⬆️/⬇️ function: jump to the previous/next comment line, on the first line or the first comment line ⬆️ jumps to the last line, comment lines cannot be repeated, otherwise the content under the same comment line will be merged during synchronization.
3. To avoid cross-page data conflicts, do not open the panel to edit rules in multiple tabs at the same time, pause sync when opening the panel.
4. Personally maintained blocking rules [rules.txt](https://raw.githubusercontent.com/Carteahere/Search-Engine-Result-Hider/main/Other/rules.txt)

## Docs

For specific usage instructions on WebDAV sync, rule/engine subscription, one-click blocking, see [Information](Infomation.en.md)

For the tutorial on adding custom engines, see [Custom-Engine](Custom-Engine.en.md)

For specific rule syntax instructions, see [Rule-Explanation](Rule-Explanation.en.md)

For debug mode and rule self-check error reference, see [Debug](Debug.en.md)

### Simple Rule Examples:

<details><summary>Expand to view details</summary>

| Rule | Example | Description |
| --- | --- | --- |
| URL | `*://*.example.com/*` | Block `example.com` |
| URL | `*://*.例子.com/*` | Equivalent to blocking `*://*.xn--fsqu00a.com` |
| regex | `/example\.(com\|net)/i` | Block `example.com` and `example.net` |
| title | `title/.*example.*/i` | Block results whose title contains `example` |
| snippet | `text/.*example.*/i` | Block results whose page description content(snippet) contains `example` |
| highlight | `@1*://*.example.com/*` | Add a highlighted border to `example.com` |
| whitelist | `@*://*.example.com/*` | Allow `example.com` |
| `@if` additional condition | `*://*.example.com/* @if(title *= "keyword")` | Block `example.com` results whose title contains `keyword` |
| multiple `@if` additional conditions | `*://*.example.com/* @if((title *= "a" \| title *= "b") & !(url *= "c"))` | Block `example.com` results whose title contains `a` or `b` and whose URL does not contain `c` |

</details>

### Screenshots:

<img width="400" height="250" alt="01" src="https://github.com/user-attachments/assets/a8297817-1856-434e-a329-b98adbfbad91" />
<br/>
<img width="250" height="105" alt="02" src="https://github.com/user-attachments/assets/ec447bb6-0d80-4f1d-9dd7-5edd16a699fe" />
