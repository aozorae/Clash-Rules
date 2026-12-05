# Clash-Rules

供 MiSub / subconverter 使用的个人 INI 分流模板。节点按名称自动分为新加坡、美国两组；YouTube、Google、Telegram、AI 分别选择出口；国内默认直连。

## 直接使用

将下面的 **INI 原始文件地址** 填入 MiSub 的远程模板 / 自定义规则配置 URL：

```text
https://raw.githubusercontent.com/aozorae/Clash-Rules/main/Clash.ini
```

1. 在 MiSub 中将这个 URL 设为所需订阅组的远程配置模板；使用全局配置时，让订阅组跟随全局。
2. 在 MiSub 导出 Clash / Mihomo 格式的订阅链接。
3. 将 **MiSub 生成的订阅链接** 导入客户端，已有相同订阅时更新即可，并使用「规则 / Rule」模式。

INI 是订阅转换模板，不是完整 Clash YAML，不能把上述 INI 链接直接当作 Clash 订阅导入。仓库也不提供节点；节点来自你在 MiSub 中配置的订阅或自建节点。

## 默认分流

| 策略组 | 首次导入的默认选择 | 可以手动切换到 |
| --- | --- | --- |
| YouTube | 美国节点 | 新加坡节点、节点选择 |
| Google | 美国节点 | 新加坡节点、节点选择 |
| Telegram | 美国节点 | 新加坡节点、节点选择 |
| AI | 新加坡节点 | 美国节点、节点选择 |
| 国内直连 | DIRECT | 节点选择 |
| 漏网之鱼 | 节点选择 | 美国节点、新加坡节点、DIRECT |
| 节点选择 | 美国节点 | 新加坡节点、任意实际节点 |
| 美国节点 | 美国自动 | 任意识别为美国的节点 |
| 新加坡节点 | 新加坡自动 | 任意识别为新加坡的节点 |

美国自动、新加坡自动分别只检测本地区节点，每 300 秒检测一次，延迟容忍度为 50 ms。可在地区组中直接点选某个节点，以固定出口。

例如：保持 `YouTube → 美国节点 → 美国自动`，把 `AI → 新加坡节点`，再在 `新加坡节点` 中选择某条 `DataWeave` 节点，即可让视频与 AI 使用不同线路。`节点选择` 还保留全部节点供手动选择，包括未识别出地区的节点。

表内默认值指新配置第一次使用时的候选顺序。客户端若保存了之前的策略选择，更新订阅后可能继续沿用，请以客户端实际选择为准。

## 地区如何识别

匹配对象是**导出后的节点名称**，并不查询节点 IP 的实际地理位置。

| 地区 | 支持的节点名关键字 / 标记 | 示例 |
| --- | --- | --- |
| 新加坡 | DataWeave、DataWave、Singapore、新加坡、狮城、獅城、🇸🇬、SG | `DataWeave-01`、`SG01`、`sg-备用` |
| 美国 | RackNerd、Rack Nerd、RN、US、USA、United States、美国、美國、🇺🇸 | `RN-01`、`RackNerd 圣何塞`、`US01` |

英文大小写均可。RN、US、SG 等短标记要求旁边没有其他英文字母，避免把 `business`、`RND`、`design`、`USSR`、`SGBANK` 等名称错误归组；紧接数字可以，如 `SG01`、`US02`、`RN1`。

如果 `DataWeave` / `RN` 只写在 MiSub 的订阅名称里，而实际节点名只有 `节点1`、`节点2`，请在 MiSub 的节点处理 / 重命名中把订阅名加到节点名前，或直接命名为 `SG DataWeave-01`、`US RN-01`。模板不会自动读取订阅备注。

如果同一个节点名同时含美国和新加坡关键字，该节点可能同时进入两组；请给节点一个明确的地区名称。厂商名按此模板的个人约定映射，厂商在其他地区的机器需相应修改匹配规则。

当前 MiSub 会删除没有匹配节点的地区组，并清理其他组对它的引用；服务组保留另一个地区和「节点选择」作为后备。其他订阅转换器对空组的处理可能不同，建议至少提供一个可用节点并检查导出结果。

## 分流规则和来源

规则依次匹配，命中即使用对应策略：

1. 局域网直连。
2. AI 服务进入 AI 组。
3. YouTube 进入 YouTube 组，包含 `googlevideo.com` 视频流。
4. Telegram 进入 Telegram 组，包含常见域名及 IP 段。
5. 其他 Google 服务进入 Google 组。
6. 国内域名及中国 IP 进入国内直连组。
7. 未命中的流量进入漏网之鱼，默认通过节点选择走代理。

**AI 和 YouTube 位于 Google 总规则之前**，避免 Gemini 被普通 Google 规则抢先匹配，或 YouTube 视频进入 Google 组。

| 用途 | 上游 / 文件 |
| --- | --- |
| 局域网 | [ACL4SSR LocalAreaNetwork.list](https://github.com/ACL4SSR/ACL4SSR/blob/master/Clash/LocalAreaNetwork.list) |
| YouTube | [ACL4SSR YouTube.list](https://github.com/ACL4SSR/ACL4SSR/blob/master/Clash/Ruleset/YouTube.list) |
| Google | [ACL4SSR Google.list](https://github.com/ACL4SSR/ACL4SSR/blob/master/Clash/Ruleset/Google.list) |
| Telegram | [ACL4SSR Telegram.list](https://github.com/ACL4SSR/ACL4SSR/blob/master/Clash/Ruleset/Telegram.list) |
| AI | [ACL4SSR OpenAi.list](https://github.com/ACL4SSR/ACL4SSR/blob/master/Clash/Ruleset/OpenAi.list)、[CM ai.list](https://github.com/cmliu/ACL4SSR/blob/main/Clash/ai.list)、[CM Copilot.list](https://github.com/cmliu/ACL4SSR/blob/main/Clash/Copilot.list) |
| AI 补充 | [rules/AI-extra.list](rules/AI-extra.list)：ChatGPT、Claude、Gemini、Perplexity、GitHub Copilot 等 |
| 国内 | [ACL4SSR ChinaDomain.list](https://github.com/ACL4SSR/ACL4SSR/blob/master/Clash/ChinaDomain.list) + `GEOIP,CN` |

AI 上游列表还包含 Bing 及若干登录、验证、支付、遥测共享域名，因此部分非 AI 页面对这些公共服务的请求也会使用 AI 组。国内 AI 不做单独分类，遵循国内域名 / 中国 IP 与兜底规则。分流取决于域名、IP 数据和客户端实际看到的连接，规则不能保证所有站点始终准确归类。

## 修改与更新

- 修改 `Clash.ini`：改变组名、节点匹配、默认候选顺序或规则顺序。
- 修改 `rules/AI-extra.list`：添加你需要的 AI 域名。行格式如 `DOMAIN-SUFFIX,example.com`，不附加策略名称。
- 修改模板后，在客户端更新 MiSub 订阅。MiSub、GitHub / CDN 与客户端可能有缓存，修改不一定立即生效。
- 当前 MiSub 可将远程列表转换为客户端 rule-providers，由客户端按间隔拉取；其他转换器可能在生成订阅时把规则展开。部分上游 Raw 地址也会被 MiSub固定到其维护的规则版本，具体以导出 YAML 为准。

无需单独部署服务或配置 GitHub Actions。客户端的规则模式、订阅更新以及规则集更新共同决定实际生效时间。

## 兼容与验证

使用常规 ACL4SSR / subconverter INI 语法，面向 MiSub 输出的 Clash / Mihomo 订阅。模板自身不设置端口、TUN、DNS 或节点协议参数，由 MiSub 和客户端配置决定。

此配置按 MiSub 当前解析器与渲染器验证地区归组、默认顺序、空地区处理和策略引用。实际线路连通性、服务可用地区及延迟以你的节点和客户端为准。

## 许可与致谢

本仓库原创模板和文档使用 MIT 许可证。外部规则仍归原作者并遵循各自许可；本仓库通过 URL 引用它们。感谢 [ACL4SSR](https://github.com/ACL4SSR/ACL4SSR)、[CMLiussss](https://github.com/cmliu/ACL4SSR)、[MiSub](https://github.com/imzyb/MiSub) 与相关规则维护者。
