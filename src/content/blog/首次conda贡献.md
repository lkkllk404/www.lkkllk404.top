---
title: "给conda的PR合并了！"
date: 2026-11-08
description: "第一次给这种规模的开源项目贡献代码><"
---
# 来讲一下事情的大致经过

上上周四，超算队长我有时间的时候让看看超算队服务器上的一个conda的配置问题，研究过程中发现了conda的`hardlink_supported`和`softlink_suppoeted`在我们的机器上都不能正常工作。上周二晚上，确认了`hardlink_supported`的根因之后，我给conda报了一个[issue](https://github.com/conda/conda/issues/16939)，然后完成了CLA签署，打算第二天早上起来开个PR修掉。结果那个issue7小时就修复了，第一次贡献落空 ~~我的工作被抢了呜呜~~。

但毕竟我还有一个软链接的问题要报，吸取了上一次的经验，我决定先把PR做好。然而在配环境的时候发现测试跑不通，检查之后发现这是conda的另一个bug，这次我确实是等到修复和回归测试都差不多之后才去报了[issue](https://github.com/conda/conda/issues/16954)，紧接着提了[PR](https://github.com/conda/conda/pull/16955)。虽然过程中发生了一点小曲折，但最终PR合并了好耶，conda社区相对来说对outsider还是很友好的。

# 部分技术细节

## 服务器的conda的问题

服务器上每次有人要用conda创建环境的时候，conda从来不复用系统缓存，只复用用户缓存。也就是说只要当前用户之前没下载过这个包，conda就会去下载。检查了conda复用缓存的条件之后发现，conda在断某个包的缓存能否复用时首先会比较包的下载源和缓存的下载源是否相同，如果不同就直接认为不能复用。服务器系统缓存的包全是24年从官方源下载的，而现在服务器上所有人用的都是国内镜像，自然无法复用缓存

## `hardlink_supported`

这个函数用来检查能否创建在path创建一个file的硬链接。但它的实现是try create_link()然后如果创建的不是软链接就return True。但这个`create_link`在硬链接不可用时会fall back到复制文件，导致`hardlink_supported`在大部分场景下都返回True

# 许愿

希望明年能成为vllm Reviewer或者获得SGLang CI权限

~~（似乎有点过于大胆了喵）~~

