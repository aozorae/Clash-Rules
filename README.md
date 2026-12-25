# Clash-Rules

供 MiSub / subconverter 使用的个人 INI 分流模板。所有代理分流默认跟随全节点自动测速，选择测试延迟最低的可用节点；保留全节点手动切换、新加坡和美国地区分组，以及 YouTube、Google、Telegram、AI 独立出口选择。国内默认直连。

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
| YouTube | 节点选择 → 自动选择 | 自动选择、手动切换、美国节点、新加坡节点 |
| Google | 节点选择 → 自动选择 | 自动选择、手动切换、美国节点、新加坡节点 |
| Telegram | 节点选择 → 自动选择 | 自动选择、手动切换、美国节点、新加坡节点 |
| AI | 节点选择 → 自动选择 | 自动选择、手动切换、新加坡节点、美国节点 |
| 国内直连 | DIRECT | 节点选择 |
| 漏网之鱼 | 节点选择 → 自动选择 | 自动选择、手动切换、美国节点、新加坡节点、DIRECT |
| 节点选择 | 自动选择 | 手动切换、美国节点、新加坡节点 |
| 自动选择 | 全部节点中测试延迟最低的可用节点 | 自动决定 |
| 手动切换 | 节点列表中的第一项 | 任意实际节点 |
| 美国节点 | 美国自动 | 任意识别为美国的节点 |
| 新加坡节点 | 新加坡自动 | 任意识别为新加坡的节点 |

「自动选择」覆盖全部节点，包括没有识别出地区的节点；「美国自动」「新加坡自动」分别只检测本地区节点。三个自动组均使用 `url-test`，检测间隔为 300 秒，延迟容忍度为 0 ms，按最近的测试结果选择低延迟的可用节点。测试地址是 `https://www.gstatic.com/generate_204`，衡量的是到这个地址的响应延迟，并非下载带宽；自动切换主要影响后续连接。

默认路径为 `各代理分流 → 节点选择 → 自动选择`。希望所有跟随默认设置的服务统一固定出口时，将「节点选择」设为「手动切换」，再在「手动切换」里点选具体节点；切回「自动选择」即可恢复自动测速选择。

也可以只调整某个服务，例如 `YouTube → 美国节点`、`AI → 新加坡节点`，其余服务继续自动选择。服务也能直接选择「自动选择」或「手动切换」，此时不再跟随「节点选择」这个总开关。地区组中仍可固定该地区的某个实际节点。

表内默认值指新配置第一次使用时的候选顺序。**从旧版本更新时，客户端可能保留原来的美国 / 新加坡选择。** 要启用新的统一自动模式，请将 YouTube、Google、Telegram、AI、漏网之鱼设为「节点选择」，再将「节点选择」设为「自动选择」；国内直连保持 DIRECT。

## 地区如何识别

匹配对象是**导出后的节点名称**，并不查询节点 IP 的实际地理位置。

| 地区 | 支持的节点名关键字 / 标记 | 示例 |
| --- | --- | --- |
| 新加坡 | DataWeave、DataWave、Singapore、新加坡、狮城、獅城、🇸🇬、SG | `DataWeave-01`、`SG01`、`sg-备用` |
| 美国 | RackNerd、Rack Nerd、RN、US、USA、United States、美国、美國、🇺🇸 | `RN-01`、`RackNerd 圣何塞`、`US01` |

英文大小写均可。RN、US、SG 等短标记要求旁边没有其他英文字母，避免把 `business`、`RND`、`design`、`USSR`、`SGBANK` 等名称错误归组；紧接数字可以，如 `SG01`、`US02`、`RN1`。

如果 `DataWeave` / `RN` 只写在 MiSub 的订阅名称里，而实际节点名只有 `节点1`、`节点2`，请在 MiSub 的节点处理 / 重命名中把订阅名加到节点名前，或直接命名为 `SG DataWeave-01`、`US RN-01`。模板不会自动读取订阅备注。

如果同一个节点名同时含美国和新加坡关键字，该节点可能同时进入两组；请给节点一个明确的地区名称。厂商名按此模板的个人约定映射，厂商在其他地区的机器需相应修改匹配规则。

当前 MiSub 会删除没有匹配节点的地区组，并清理其他组对它的引用；全节点的「自动选择」和「手动切换」仍可使用其余节点。其他订阅转换器对空组的处理可能不同，建议至少提供一个可用节点并检查导出结果。

## 分流规则和来源

优先精确匹配两个域名。`file.azora.top` 固定直连（`DIRECT`），`getway.20262066.xyz` 使用「节点选择」组。其他流量按以下顺序匹配：

1. 局域网直连。
2. AI 服务进入 AI 组。
3. YouTube 进入 YouTube 组，包含 `googlevideo.com` 视频流。
4. Telegram 进入 Telegram 组，包含常见域名及 IP 段。
5. 其他 Google 服务进入 Google 组。
6. 国内域名及中国 IP 进入国内直连组。
7. 未命中的流量进入漏网之鱼，默认通过节点选择进入全节点自动选择。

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
