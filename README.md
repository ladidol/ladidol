![Hi, I’m XiaoXiao · @ladidol](assets/lakeside.svg)

我是小小，用 **Java** 和 **Go** 写后端。开发工具用着不顺手，就翻翻源码，试着修一修。

## 写了两次的博客后端

2022 年，刚学完 Java 基础，我用 JDBC 和网络编程写了个[聊天室](https://github.com/ladidol/CharRoom)。那年年底，我又给[个人博客](https://github.com/ladidol/hexo-blog-satoken)加上了聊天功能。

2026 年，我给这个博客写了第二套后端。新的 **Go + SQLite** 版和原来的 **Spring Boot + Sa-Token** 版共用 Vue 读者端和管理端。用 Go 版在本机写博客，备份也简单。停掉服务，复制整个数据目录，文章、图片和评论就都在里面了。

[试跑 Go 版](https://github.com/ladidol/hexo-blog-satoken/blob/master/blog-go/README.md) · [看 Java 实现](https://github.com/ladidol/hexo-blog-satoken/tree/master/blog-springboot) · [博客聊天模块的测试](https://github.com/ladidol/hexo-blog-satoken/commit/1514a2acd714211105aad586bc8deaae0769cb83)

## 我给 [OpenIDEA](https://github.com/l0ng-ai/openidea) 提过的改动

- **依赖更新了，接口路径怎么还是旧的？** Maven 或 Gradle 同步后，[让 Endpoints 和编辑器一起刷新路径](https://github.com/l0ng-ai/openidea/pull/11335)。
- **第一次打开 Endpoints，能不能少等一会儿？** 把[路由扫描挪到项目索引完成后的空闲时间](https://github.com/l0ng-ai/openidea/pull/11396)，打开面板时就能复用结果。
- **明明有 `origin`，为什么还要我再加一次？** 部分克隆时，`git remote -v` 的输出可能带有 `[blob:none]`。[修好解析逻辑](https://github.com/l0ng-ai/openidea/pull/10219)后，IDE 就能认出已有的远端。

## 还在交作业

2022 年，我在刷题仓库提的第一个 PR 叫[「小小来交作业了」](https://github.com/FANGDEI/leetcode/pull/1)。到了 2026 年，提交信息变成了[「打卡第二天：康复训练」](https://github.com/FANGDEI/leetcode/commit/711d0a3d3df317aed86ad993d19a4de08c495caa)。这五年每年都交过作业，用过 [Java](https://github.com/FANGDEI/leetcode/tree/master/java-ladidol)、[Go](https://github.com/FANGDEI/leetcode/tree/master/golang-ladidol) 和 [Python](https://github.com/FANGDEI/leetcode/tree/master/python-ladidol)。

我还交过一份跨界作业，给京张铁路遗址公园写了份[城市设计提案](https://github.com/open-city-ai/haidian/blob/main/submissions/ladidol/never-off-jingzhang/proposal.md)。写后端常想的「断网了怎么办」，放到公园里就成了「手机没信号时，游客怎么找路、避雨和求助？」
