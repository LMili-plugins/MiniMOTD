# MiniMOTD — LMili 适配版

- 原仓：https://github.com/jpenilla/MiniMOTD （克隆时版本
  `2.2.6-SNAPSHOT`，本适配版定为 `2.2.6-lmili.1`）
- 协议：MIT，保留原仓 `license.txt` 与署名
- LMili 插件 id：`lmili.minimotd`
- 只适配 Paper 平台模块（`platform/paper`）；bukkit/bungee/velocity/
  fabric/neoforge/sponge 模块未动，CI 只构建 paper jar。

## 改动

- 新增 `platform/paper/src/main/resources/lmili.json`（进 jar 根）：id
  `lmili.minimotd`，通用插件声明
  `mainClass: xyz.jpenilla.minimotd.paper.MiniMOTDPaper`，trust `LOCAL`。
  注意 paper 模块同时生成 `plugin.yml`（主类是 `MiniMOTDStub`，给非 Paper
  的兜底提示）和 `paper-plugin.yml`（主类 `MiniMOTDPaper`）；LMili 按
  paper-plugin 路径加载，mainClass 声明的是真实 Paper 主类。
- 描述文件由 resource-factory 在构建时生成（上游已设
  `foliaSupported = true`）；该插件没有 mili-supported 选项，因此在
  `platform/paper/build.gradle.kts` 的 `processResources` 后追加
  `mili-supported: true` 到生成的 `plugin.yml` 与 `paper-plugin.yml`。
- 调度：插件本体是 ping 事件驱动，无 Bukkit 调度。唯一异步点是更新检查
  的 `CompletableFuture.runAsync`（common pool 自建线程），已改走平台
  `AsyncScheduler.runNow`（Folia/LMili 均提供）。未引入 lmili-api 依赖。
- 版本号 `2.2.6-SNAPSHOT` 改为 `2.2.6-lmili.1`（`gradle.properties`）。
- 新增 CI `.github/workflows/build-release.yml`（删上游 workflow）：
  `bash gradlew --no-daemon :minimotd-paper:shadowJar -x test`，发
  `platform/paper/build/libs/minimotd-paper-*.jar`。

## 已知限制（未改，如实记录）

- 内嵌 bStats 自带线程池，未改。
- `processResources` 追加 `mili-supported` 是构建期文本追加，若上游
  resource-factory 改变生成路径需复查（CI 构建后应抽查 jar 内两个 yml）。

## 验证

- 本地未跑构建（按流程用 CI 试错）：只做了静态核查——`lmili.json` 位置与
  内容、`mainClass` 为真实主类、workflow YAML 语法、调度调用点 grep 复核。
- CI：`.github/workflows/build-release.yml`，JDK 25，push `main` 与
  `workflow_dispatch` 均用 softprops 发 release jar
  （tag 为 dispatch 输入或 `build-<run_number>`）。
- 未做 LMili 实机运行验证。
