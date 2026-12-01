## <img src="https://github.com/user-attachments/assets/92954a5d-7157-40ed-9309-b9d75bf2bd32" width="30" height="30" align="center"> Search Engine Result Hider

### Introduction

[中文](README.md) | [English](README.en.md)

Implements complex-rule search result blocking on browsers that only support script installation.  
Compatible with uBlacklist basic rules and subscriptions, supports URL matching, regex matching, title matching, result snippet matching, highlighting target results, whitelist matching, `@if` additional judgment conditions, blocking on search pages such as images/videos, and adding **custom engines**.

**Currently supported:**  
Bing, Google, Google Scholar, DuckDuckGo(&lite), Yandex, Brave, Ecosia, Startpage, Yahoo(&Japan), 360 Search, Sogou, Toutiao Search, Quark(&Shenma), GitHub Search, GreasyFork Search

**Install:**  
Open and install using a browser that supports Tampermonkey / Greasemonkey scripts.  
Release Version [Github-AutoUpdate](https://raw.githubusercontent.com/Carteahere/Search-Engine-Result-Hider/main/Search-Engine-Result-Hider_autoupdate.user.js) | [GreasyFork](https://greasyfork.org/en/scripts/552394) | [ScriptCat](https://scriptcat.org/zh-CN/script-show-page/8237).  
Lite Version [Lite](https://raw.githubusercontent.com/Carteahere/Search-Engine-Result-Hider/main/Other/Lite.user.js) (Removing WebDAV sync / rule subscription / engine subscription, etc., no networking function).

### Current Features:

- Basic/advanced syntax matching results.
- Matched rule statistics and debug output.
- Import/export rules.
- Rule syntax self-check.
- One-click blocking.
- WebDAV sync.
- Rule subscription.
- Script manager menu  
  ┣ Open panel  
  ┣ Custom engine  
  ┗ Custom highlight colors

**Partial setting instructions:**

1. Collapse Mode: Disabled by default, when enabled, blocked results show titles only.
2. Show Source: Enabled by default, when disabled, the matched rules are not shown on blocked results.
3. Remove Redirects: Enabled by default, when disabled, redirects are no longer automatically removed from search engine result URLs.
4. Highlight Whitelist: Disabled by default, when enabled, highlighting rules carry a whitelist effect.
5. Bubble Action: The floating ball opens the panel on tap by default; when switched to `Show/Hide Results`, tapping shows/hides blocked results, long-pressing opens the panel, clicking the one-click block button of a blocked result again cancels blocking.

### Other:

1. Rule priority: Local whitelist > Local blacklist > Subscription whitelist > Subscription blacklist.
2. ⬆️/⬇️ functions: jump to the previous/next comment line, on the first line or the first comment line, ⬆️ jumps to the last line, comment lines cannot be repeated, otherwise the content under the same comment line will be merged during synchronization.
3. To avoid cross-page data conflicts, do not open the panel to edit rules in multiple tabs at the same time, pause sync when opening the panel.

## Docs

WebDAV sync, rule/engine subscriptions, one-click blocking, etc. see [Information](Infomation.en.md).

For adding custom engines, see [Custom-Engine](Custom-Engine.en.md).

For specific rule syntax instructions, see [Rule-Explanation](Rule-Explanation.en.md).

For debug mode and rule self-check error reference, see [Debug](Debug.en.md).

### Simple Rule Examples:

| Rule | Example | Description |
| --- | --- | --- |
| URL | `*://*.example.com/*` | Block `example.com`. |
| URL | `*://*.例子.com/*` | Equivalent to blocking `*://*.xn--fsqu00a.com`. |
| regex | `/example\.(com\|net)/i` | Block `example.com` and `example.net`. |
| title | `title/.*example.*/i` | Block results whose title contains `example`. |
| snippet | `text/.*example.*/i` | Block results whose page description content (snippet) contains `example`. |
| highlight | `@1*://*.example.com/*` | Add a highlighted border to `example.com`. |
| whitelist | `@*://*.example.com/*` | Allow `example.com`. |
| `@if` condition | `*://*.example.com/* @if(title *= "example")` | Block `example.com` results whose title contains `example`. |
| multiple `@if` conditions | `*://*.example.com/* @if((title *= "a" \| title *= "b") & !(url *= "c"))` | Block `example.com` results whose title contains `a` or `b` and whose URL does not contain `c`. |

### Screenshots

<img width="400" height="250" alt="01" src="https://github.com/user-attachments/assets/a8297817-1856-434e-a329-b98adbfbad91" />
<br/>
<img width="250" height="85" alt="02" src="https://github.com/user-attachments/assets/b5eb4eac-9bc5-44a4-a0eb-a38076c35e4d" />
