# 一、介绍

> 本篇是JS Spider教程，Java Spider教程去[这里](https://github.com/kknifer7/CatVodSpider-PC/wiki/Java-Spider%E7%BC%96%E5%86%99)：

本篇wiki主要整理网络中流传的CatVodSpider的编写方式、数据格式，需要阅读者有JavaScript编程基础。

相较于其他Spider，编写JS Spider的优势在于：

- 跨平台，能用一套代码写出PC端和移动端都能使用的Spider；

- 代码量少，无需打包，编写门槛低，适合初学者；

- FreeBox支持对于JS Spider的热更新调试（使用方式后文会介绍），编写者无需自行搭建环境来开发和测试。

一句话总结：猫影视/TVBox的自定义JS Spider是通过加载一段JS脚本，调用脚本中导出的函数获取Spider对象，再调用Spider对象下的数据获取方法来实现的。

根据本教程编写的JS脚本可以直接导入FreeBox使用，**仅供大家进行技术学习和研究，作者不认可、不支持任何侵犯版权、传播不健康信息或其他违反法律法规的行为，请大家在编写或执行爬虫程序之前，务必确保自己拥有目标数据的版权，或已获得了目标网站或App的官方授权。**

# 二、环境准备

用文本编辑器即可，任意IDE或者记事本都行；

*对于这类小脚本，交给AI来编写也是一个很好的选择。*

# 三、编写模板

这里提供一个脚本编写模板，你可以从这个模板开始编写JS Spider：

```javascript
/**
 * TVBox JS Spider 模板
 *
 * 必须实现: init, home, category, detail, play, search
 * 可选实现（目前FreeBox暂不支持这些调用，可以直接返回null）: homeVod, live, sniffer, isVideo, proxy, action, destroy
 */
import { load, _ } from './lib/cat.js';

let siteKey = '';
let siteType = 0;

const MOBILE_UA = 'Mozilla/5.0 (X11; U; Linux x86_64; en-gb) AppleWebKit/534.35 (KHTML, like Gecko) Chrome/11.0.696.65 Safari/534.35 Puffin/2.9174AP';

/**
* 封装request方法用于发送请求
**/
async function request(reqUrl, agentSp) {
    let res = await req(reqUrl, {
        method: 'get',
        headers: {
            'User-Agent': MOBILE_UA
        },
    });
    return res.content;
}

async function init(cfg) {
    siteKey = cfg.skey;
    siteType = cfg.stype;
}

async function home(filter) {
    return JSON.stringify({
        class: [
            { type_id: '1', type_name: '电影' },
            { type_id: '2', type_name: '电视剧' },
            { type_id: '3', type_name: '综艺' },
            { type_id: '4', type_name: '动漫' },
            { type_id: '5', type_name: '短剧' },
            { type_id: '6', type_name: '纪录片' },
        ],
        list: [
            { vod_id: '1', vod_name: '电影 - 星际穿越', vod_pic: 'https://dummyimage.com/400x560/1a1a2e/ffffff&text=星际穿越', vod_remarks: '更新至4K' },
            { vod_id: '2', vod_name: '电视剧 - 时光之轮', vod_pic: 'https://dummyimage.com/400x560/1a1a2e/ffffff&text=时光之轮', vod_remarks: '共24集' },
            { vod_id: '3', vod_name: '综艺 - 欢乐大本营', vod_pic: 'https://dummyimage.com/400x560/1a1a2e/ffffff&text=欢乐大本营', vod_remarks: '更新至2025-01期' },
            { vod_id: '4', vod_name: '动漫 - 星辰大海', vod_pic: 'https://dummyimage.com/400x560/1a1a2e/ffffff&text=星辰大海', vod_remarks: '更新至第3季' },
            { vod_id: '5', vod_name: '短剧 - 我在异世界', vod_pic: 'https://dummyimage.com/400x560/1a1a2e/ffffff&text=异世界', vod_remarks: '全30集' },
            { vod_id: '6', vod_name: '纪录片 - 蓝色星球', vod_pic: 'https://dummyimage.com/400x560/1a1a2e/ffffff&text=蓝色星球', vod_remarks: '完结' },
        ],
    });
}

async function category(tid, pg, filter, extend) {
    if (!pg || pg <= 0) pg = 1;
    return JSON.stringify({
        page: pg,
        pagecount: 10,
        limit: 1,
        total: 10,
        list: [
            { vod_id: tid + '_' + pg, vod_name: '分类' + tid + ' - 第' + pg + '页', vod_pic: 'https://dummyimage.com/400x560/1a1a2e/ffffff&text=分类' + tid, vod_remarks: '第' + pg + '页' },
        ],
    });
}

async function detail(id) {
    const PLAY_URL = 'http://devimages.apple.com/iphone/samples/bipbop/gear1/prog_index.m3u8';
    return JSON.stringify({
        list: [{
            vod_id: id,
            vod_name: '星际穿越',
            vod_pic: 'https://dummyimage.com/400x560/1a1a2e/ffffff&text=星际穿越',
            vod_tag: '科幻,冒险,剧情',
            vod_actor: '马修·麦康纳,安妮·海瑟薇',
            vod_director: '克里斯托弗·诺兰',
            vod_content: '前NASA宇航员库珀穿越虫洞的星际旅行。',
            vod_year: '2014',
            vod_area: '美国',
            vod_play_from: '线路A$$$线路B',
            vod_play_url: '预告片$' + PLAY_URL + '#第1集$' + PLAY_URL + '#第2集$' + PLAY_URL + '$$$预告片$' + PLAY_URL + '#第1集$' + PLAY_URL,
        }],
    });
}

async function play(flag, id, flags) {
    return JSON.stringify({
        parse: 0,
        url: id,
        jx: 0,
    });
}

async function search(wd, quick, pg) {
    return JSON.stringify({
        page: 1,
        pagecount: 1,
        limit: 1,
        total: 1,
        list: [{
            vod_id: 'search_1',
            vod_name: '搜索: ' + wd,
            vod_pic: 'https://dummyimage.com/400x560/1a1a2e/ffffff&text=搜索',
            vod_remarks: '搜索结果',
        }],
    });
}

// ===== 可选方法 =====

async function homeVod() {
    return JSON.stringify({
        list: [
            { vod_id: '1', vod_name: '电影 - 星际穿越', vod_pic: 'https://dummyimage.com/400x560/1a1a2e/ffffff&text=星际穿越', vod_remarks: '更新至4K' },
        ],
    });
}

async function live(url) {
    return JSON.stringify({ url: url });
}

async function sniffer() {
    return false;
}

async function isVideo(url) {
    return url.includes('.mp4') || url.includes('.m3u8');
}

export function __jsEvalReturn() {
    return {
        init: init,
        home: home,
        homeVod: homeVod,
        category: category,
        detail: detail,
        play: play,
        search: search,
        live: live,
        sniffer: sniffer,
        isVideo: isVideo,
    };
}
```

如果不清楚Spider该返回什么样的数据格式，可以参考[这里](https://github.com/kknifer7/CatVodSpider-PC/wiki/Java-Spider%E7%BC%96%E5%86%99#1-homecontent)

# 四、工具库支持

要编写Spider，你需要借助播放器壳为你提供的JS工具库。

## 1. 工具库

目前主流的播放器壳（包括FreeBox）都会提供`./lib/cat.js`，这个库已经封装好了编写一般Spider所需的所有依赖，你的Spider脚本中只需要导入这一个文件即可。

`./lib/cat.js`中包含如下模块：

| 模块名    | 模块对应的库名 | 说明                                       | 文档地址                                           |
|:---------:|:--------------:|:------------------------------------------:|:--------------------------------------------------:|
| `_`       | lodash         | 各种工具函数（常用）                       | https://www.lodashjs.com/                          |
| `cheerio` | cheerio        | HTML 解析/操作（常用）                     | https://cheerio.nodejs.cn/docs/intro               |
| `load`    | cheerio.load() | HTML 解析（常用）                          | https://cheerio.nodejs.cn/docs/basics/loading#load |
| `Crypto`  | crypto-js      | 加密/哈希                                  | https://github.com/brix/crypto-js                  |
| `dayjs`   | dayjs          | 日期处理                                   | https://day.js.org/zh-CN/                          |
| `Uri`     | -              | URL编解码                                  |                                                    |
| `jinja2`  | nunjucks       | 模板引擎                                   | https://nunjucks.bootcss.com/                      |
| `jp`      | JSONPath       | JSONPath快捷查询，用于从json中快速提取数据 | https://github.com/dchester/jsonpath               |
| `jpo`     | JSONPath       | JSONPath完整功能，用于复杂json查询         | https://github.com/dchester/jsonpath               |
| Node.js   | Node.js        | Node.js中部分基础内置模块的实现            | -                                                  |

*后续FreeBox会考虑提供额外的JS工具库，包括可能允许Spider开发者从远端拉取依赖，有任何建议都可以向作者提出。*

## 2. 全局函数

播放器壳还会提供一些全局函数供你调用，列表格如下，使用时你可以按需查阅：

| 函数名         | 参数                                                                                                                                      | 返回值            | 功能描述                        | 示例                                                                |
| -------------- | ----------------------------------------------------------------------------------------------------------------------------------------- | ----------------- | ------------------------------- | ------------------------------------------------------------------- |
| **`req`**      | `url: String`<br>`options: Object`                                                                                                        | `Object`          | 发送同步 HTTP 请求              | `req("http://api.com", {method: "GET"})`                            |
| **`_http`**    | `url: String`<br>`options: Object`                                                                                                        | `Object` / `null` | 发送异步 HTTP 请求（支持回调）  | `_http("http://api.com", {complete: (res) => {...}})`               |
| **`s2t`**      | `text: String`                                                                                                                            | `String`          | 简体转繁体中文                  | `s2t("视频")` → `"視頻"`                                            |
| **`t2s`**      | `text: String`                                                                                                                            | `String`          | 繁体转简体中文                  | `t2s("視頻")` → `"视频"`                                            |
| **`getPort`**  | 无                                                                                                                                        | `Integer`         | 获取播放器壳的HTTP服务端口      | `getPort()` → `4567`                                                |
| **`getProxy`** | `local: Boolean`                                                                                                                          | `String`          | 获取播放器壳的完整Proxy服务地址 | `getProxy(true)` → `"http://localhost:4567/proxy?do=js"`            |
| **`js2Proxy`** | `dynamic: Boolean`<br>`siteType: Integer`<br>`siteKey: String`<br>`url: String`<br>`headers: Object`                                      | `String`          | 生成Proxy URL                   | `js2Proxy(false, 1, "site1", "http://video.mp4", {Referer: "xxx"})` |
| **`joinUrl`**  | `parent: String`<br>`child: String`                                                                                                       | `String`          | 拼接相对 URL 为绝对 URL         | `joinUrl("http://a.com/", "/b")` → `"http://a.com/b"`               |
| **`md5X`**     | `text: String`                                                                                                                            | `String`          | MD5 哈希                        | `md5X("hello")` → `"5d41402abc4b2a76b9719d911017c592"`              |
| **`aesX`**     | `mode: String`<br>`encrypt: Boolean`<br>`input: String`<br>`inBase64: Boolean`<br>`key: String`<br>`iv: String`<br>`outBase64: Boolean`   | `String`          | AES 加解密                      | `aesX("CBC", true, "text", false, "key", "iv", true)`               |
| **`rsaX`**     | `mode: String`<br>`pub: Boolean`<br>`encrypt: Boolean`<br>`input: String`<br>`inBase64: Boolean`<br>`key: String`<br>`outBase64: Boolean` | `String`          | RSA 加解密                      | `rsaX("ECB", true, true, "text", false, "pubKey", true)`            |

# 五、热更新调试

如果你正在使用 [FreeBox](https://github.com/kknifer7/FreeBox) ，可以继续阅读这一部分，否则你可以跳过这部分。

FreeBox专门提供针对脚本类Spider的热更新调试功能，从软件主界面下方的工具箱按钮进入：

![](https://files.seeusercontent.com/2026/07/24/Ett2/20260724110743577.png)

以下图片中的数据均为模拟出来的假数据，用于功能演示：

![](https://files.seeusercontent.com/2026/07/24/xx2R/20260724112930492.png)

![](https://files.seeusercontent.com/2026/07/24/sG7z/20260724112958305.png)

![](https://files.seeusercontent.com/2026/07/24/vsY7/20260724113346279.png)

加载好Spider后，FreeBox会监听你的文件变化，自动重载你的Spider脚本

# 六、编写源配置

写好JS脚本后，编写如下json文件供播放器壳导入使用：

```json
{
  "spider": "https://gh-proxy.org/https://github.com/qist/tvbox/blob/master/jar/custom_spider.jar;md5;41c87635d7592069884a5dafa12acabe",
  "sites": [
    {
      "key": "test0",
      "name": "(js)测试0",
      "api": "assets://你的本地JS路径/xxx.js",
      "playerType": 0,
      "type": 3
    },
    {
      "key": "test1",
      "name": "(js)测试1",
      "api": "http://xxx/xxx.js",
      "playerType": 0,
      "type": 3
    }
  ]
}
```

大部分属性的编写方式和 [Java Spider](https://github.com/kknifer7/CatVodSpider-PC/wiki/Java-Spider%E7%BC%96%E5%86%99#%E5%9B%9B%E6%89%93%E5%8C%85%E5%92%8C%E9%85%8D%E7%BD%AE) 类似，其中要注意的是：

- `spider`属性是给Java Spider使用的，我们编写的是JS，所以该属性不重要，不过仍需给一个可用的jar包地址（不可以空着）

- 对于每个site下的`api`属性，你需要给出JS文件的链接，链接格式支持：

  - `file:///`开头的本地文件路径

  - `assets://`开头的本地文件路径

  - `http://`、`https://`开头的网络地址
