## <img src="https://github.com/user-attachments/assets/92954a5d-7157-40ed-9309-b9d75bf2bd32" width="30" height="30" align="center"> 搜索引擎结果屏蔽器

### 简介

[中文](README.md) | [English](README.en.md)

在仅支持安装脚本的浏览器上实现复杂规则屏蔽搜索结果功能  
兼容 uBlacklist 基础规则和订阅，支持 URL 匹配、正则匹配、标题匹配、结果摘要(snippet)匹配、高亮目标结果、白名单匹配、`@if` 附加判断条件、图片/视频等搜索页屏蔽，以及添加**自定义引擎**

**当前适配：**  
Bing、Google、Google Scholar、DuckDuckGo(&lite)、Yandex、Brave、Ecosia、Startpage、Yahoo(&Japan)、360搜索、搜狗、头条搜索、夸克(&神马)、GitHub搜索、GreasyFork搜索

**脚本安装：**  
使用支持 Tampermonkey / Greasemonkey 脚本的浏览器打开安装  
正式版 [Github自动更新](https://raw.githubusercontent.com/Carteahere/Search-Engine-Result-Hider/main/Search-Engine-Result-Hider_autoupdate.user.js) | [GreasyFork](https://greasyfork.org/zh-CN/scripts/552394) | [脚本猫](https://scriptcat.org/zh-CN/script-show-page/8237)  
精简版 [Lite](https://raw.githubusercontent.com/Carteahere/Search-Engine-Result-Hider/main/Other/Lite.user.js)（移除WebDAV同步/规则订阅/引擎订阅等，无联网功能）

### 当前功能：

- 基础/高级语法匹配结果
- 统计命中规则和调试输出
- 导入/导出规则
- 规则语法自检
- 一键屏蔽
- Webdav同步
- 规则订阅
- 脚本管理器菜单  
  ┣ 打开面板  
  ┣ 自定义引擎  
  ┗ 自定义高亮颜色

**部分设置说明：**

1. 折叠模式：默认关闭，开启后被屏蔽结果只显示标题
2. 来源显示：默认开启，关闭后不在被屏蔽结果上显示命中规则
3. 去除重定向：默认开启，关闭后不再对搜索引擎的结果URL自动去除重定向
4. 高亮白名单：默认关闭，开启后开启后高亮规则附带白名单效果
5. 功能切换：悬浮球默认点击打开面板；切换为 `显隐结果` 时点击显示/隐藏被屏蔽结果、长按打开面板，被屏蔽结果的一键屏蔽按钮再次点击则取消屏蔽

### 其他：

1. 规则优先级：本地白名单 > 本地黑名单 > 订阅白名单 > 订阅黑名单
2. ⬆️/⬇️功能：跳转到上一个/下一个注释行，在第一行或第一个注释行时⬆️会跳到最后一行，注释行不可重复否则同步时会合并同注释行下内容
3. 为避免跨页数据冲突，请勿在多个标签页同时打开面板编辑规则，打开面板时暂停同步

## 文档

WebDAV同步、规则/引擎订阅、一键屏蔽等见 [功能说明](Infomation.md)

添加自定义引擎见 [自定义引擎](Custom-Engine.md)

具体规则语法说明见 [规则说明](Rule-Explanation.md)

调试模式、规则自检报错对照见 [调试说明](Debug.md)

### 规则简单示例：

| 规则 | 示例 | 说明 |
| --- | --- | --- |
| URL | `*://*.example.com/*` | 屏蔽 `example.com` |
| URL | `*://*.例子.com/*` | 等效屏蔽 `*://*.xn--fsqu00a.com` |
| 正则 | `/example\.(com\|net)/i` | 屏蔽 `example.com` 和 `example.net` |
| 标题 | `title/.*example.*/i` | 屏蔽标题含 `example` 的结果 |
| 摘要 | `text/.*example.*/i` | 屏蔽网页描述内容(snippet)含 `example` 的结果 |
| 高亮 | `@1*://*.example.com/*` | 给 `example.com` 加上高亮边框 |
| 白名单 | `@*://*.example.com/*` | 放行 `example.com` |
| `@if`附加条件 | `*://*.example.com/* @if(title *= "示例")` | 屏蔽 `example.com` 的标题中含`示例`的结果 |
| 多`@if`附加条件 | `*://*.example.com/* @if((title *= "a" \| title *= "b") & !(url *= "c"))` | 屏蔽标题含 `a` 或 `b` 且 URL 不含 `c` 的 `example.com` 的结果 |

### 截图

<img width="400" height="250" alt="01" src="https://github.com/user-attachments/assets/a8297817-1856-434e-a329-b98adbfbad91" />
<br/>
<img width="250" height="105" alt="02" src="https://github.com/user-attachments/assets/ec447bb6-0d80-4f1d-9dd7-5edd16a699fe" />

