# CFET2 App

## Cfet2NoEvent

资源可使用 `[Cfet2Status, Cfet2NoEvent]` 或 `[Cfet2Config, Cfet2NoEvent]`。消费 `SubscribeResource` 结果时先检查 `Status`，`Skipped` 的 `InitialValue` 为 null，Token 可安全释放。与 `Cfet2Event` 同时标记会在注册时失败。


CFET2 的宿主应用与交互式命令行。它初始化 `CFET2Host`、挂载 Thing 和通信模块，并提供资源浏览与调用 CLI。

## 功能

- 基于 .NET 10 的控制台宿主程序。
- 提供 `get`、`set`、`invoke`、`list`、`goto`、`exit` 等命令及交互式补全。
- 使用 Autofac 装配应用；NLog 负责 CFET 日志，`appsettings.json` 的 `Logging` 节配置 ASP.NET Core 服务日志。
- 包含 `ExampleThing`，可作为 Thing 开发和动态加载的参考。
- 默认加载 HTTP 和 WebSocket。事件发布或 HTTP 事件订阅选择 `Mqtt` 时，应用加载 MQTT 模块并连接 Broker。

## 快速开始

命令行构建需要 .NET 10 SDK。仅运行已发布程序时，目标机器需要 ASP.NET Core Runtime 10。

### 首次发布和启动

从仓库根目录执行以下命令：

```powershell
dotnet publish CFET2APP/CFET2APP.csproj -c Release -o artifacts/app
cd artifacts/app
dotnet CFET2APP.dll --no-cli
```

新发布目录包含 `GlobalConfig.json`、`CustomView/CustomViewConfig.json`、`appsettings.json` 和空的 `thingConfig/`。默认 HTTP 监听 `127.0.0.1:8002`，WebSocket 监听 `127.0.0.1:8003`。在另一终端运行以下命令，响应中 WebSocket 的 `State` 应为 `Started`：

```powershell
(Invoke-RestMethod http://127.0.0.1:8002/WebSocketCM/status -Headers @{ Accept = 'application/json' }).CFET2CORE_SAMPLE_VAL.State
```

再次执行 `dotnet publish` 到同一目录时，只补齐缺失的配置文件，已有的三个配置文件和 `thingConfig/` 中的设备配置均会保留。升级正在运行的宿主时，先停止进程，发布后从同一目录重启。

### 依赖与本地验证

独立检出本仓库即可从 NuGet.org 还原 Core `3.3.1`、HTTP `1.1.4`、WebSocket `1.2.3`、MQTT `1.1.4` 和 MessagePack `3.1.12`。ExampleThing 同样引用 Core `3.3.1`。CFET2App 以应用程序形式构建和交付。

```powershell
dotnet restore CFET2APP.sln
dotnet build CFET2APP.sln -c Release --no-restore
$env:CFET_MQTT_INTEGRATION = '1'
$env:CFET_MOSQUITTO_EXE = '<本机 mosquitto.exe 的完整路径>'
dotnet test CFET2APP.Tests/CFET2APP.Tests.csproj -c Release --no-build
```

未设置集成测试开关或缺少 Broker 时，相关用例明确跳过，不能算作集成验证通过。

### 开发启动

1. 使用 Visual Studio 2026 打开 `CFET2APP.sln`。
2. 将 `CFET2APP` 设为启动项目。
3. 确认启动工作目录中已准备 `GlobalConfig.json`、`CustomView/CustomViewConfig.json`、`thingConfig` 和按需提供的 `thingDll`。CustomView 最小配置为 `{"RegularMatches":{}}`，空 `thingConfig` 目录也应保留。
4. 使用 F5 启动并调试。

### 无交互启动

在包含运行配置的目录执行 `CFET2APP.exe --no-cli`，即可启动通信模块和 Thing 并持续运行，不进入交互式 CLI，适合容器和后台宿主。该分支持续等待，退出由外部进程管理负责。

### 运行已编译程序

从包含运行配置的输出目录直接启动 `CFET2APP.exe`；例如：

```powershell
cd .\CFET2APP\bin\Debug\net10.0
.\CFET2APP.exe
```

程序按进程工作目录读取配置。手动复制发布目录时，请连同配置文件和 `thingConfig/` 一起复制，并将服务的工作目录设为发布目录。


启动后输入 `help` 或具体命令的 `--help` 查看帮助；交互提示符为 `Cfet2>`。

## 配置与扩展

### 运行配置

启动时需要在**进程工作目录**提供 `GlobalConfig.json`。最小配置包含三个必填字段：

```json
{
  "IP": "http://127.0.0.1",
  "Port": "8002",
  "Accept": "Json"
}
```

`IP` 和 `Port` 组成 HTTP 监听地址，`Accept` 指定 APP 请求远端 HTTP 资源时偏好的响应格式。省略其余字段时，默认通过 WS 发布和订阅事件，WS 请求 JSON 编码和级别 `0`，监听端口为 HTTP 端口加 `1`。修改配置后重启应用。所有字段的用途、允许值和缺省值见 [GlobalConfig.json 配置表](CFET2APP/Config/README.md#字段说明)。

### 已实现的观察与发布配置

- AutoObserveList / AutoDenyList 支持 Path 或 Regex 规则；前者在全部 Thing.Start 成功后建立常驻观察，后者禁止自动轮询，两者都不屏蔽主动事件。常驻观察与资源订阅、独立句柄共享任务，最后一个观察需求释放后才停止。
- 数组、精确 `List<T>`、`Dictionary<TKey, TValue>` 支持独立快照内容比较，元素及字典值递归受支持；字典键限标量。所有含参数 getter（包括默认参数和 params）都不轮询。
- 自动观察和 `Thing.PublishResourceIfChanged` 共用数值变化阈值，容器仍按内容比较。直接 `Publish` 或 `PublishResource` 会按调用发布。 [观测与变化发布字段](CFET2APP/Config/README.md#资源观测与变化发布)

### WebSocket 并发配置

启动前还可设置以下环境变量，只有正整数生效，其余值保留模块默认值：

| 环境变量 | 对应选项 | 模块默认值 |
| --- | --- | --- |
| `CFET2_WEBSOCKET_MAX_CONCURRENT_FAN_OUT_EVENTS` | `MaxConcurrentFanOutEvents` | `Math.Max(1, Environment.ProcessorCount)` |
| `CFET2_WEBSOCKET_MAX_FAN_OUT_CONCURRENCY` | `MaxFanOutConcurrency` | `Math.Max(1, Environment.ProcessorCount * 2)` |

APP 默认挂载 `/WebSocketCM` 诊断 Thing，例如 `get /WebSocketCM/status`、`get /WebSocketCM/remoteClients`。总览包含 Pending/Active/Failed 订阅计数；模块的 `Started` 状态仅表示生命周期已启动，不代表所有远程订阅已成功。

### 日志

运行目录中的 `appsettings.json` 会由 HTTP 和 WebSocket 服务创建的 ASP.NET Core `WebApplication` 自动加载。其中 `Logging:LogLevel` 控制 Microsoft / ASP.NET Core 日志筛选，级别必须使用完整枚举名称，例如 `Information`、`Warning`、`Error`；

```json
{
  "Logging": {
    "LogLevel": {
      "Default": "Information",
      "Microsoft.Hosting.Lifetime": "Information"
    }
  }
}
```

CFET 自身日志则在启动时由 `NlogProvider.Config()` 以代码配置：文件日志写入启动目录的 `Log_yyyy-MM-dd.txt`，记录 `Debug` 及以上级别；控制台输出 `Warn` 及以上级别。`appsettings.json` 中的 `NLog` 节当前没有被该 Provider 读取，修改它不会改变 CFET 文件日志规则。日志清理由 `GlobalConfig.json` 中的 `LogRetentionDays` 控制。

### 挂载 Thing

应用在 `Cfet2ProgramAddThingsPartial.cs` 的 `AddThings()` 中挂载 Thing。`TryAddThing(...)` 会注入 Hub 并调用 `Thing.TryInit(...)`，随后启动流程统一调用 `Thing.Start()`。

#### 代码挂载

适合随应用编译、引用关系固定的 Thing。先让 `CFET2APP` 引用 Thing 项目或 NuGet 包，再在 `AddThings()` 中创建并挂载实例：

```csharp
using YourNamespace;

var deviceThing = new DeviceThing();
MyHub.TryAddThing(deviceThing, "/", "DeviceThing", "./DeviceConfig.json");
```

Thing 的最终资源路径为 `mountPath + name`；上例为 `/DeviceThing`，而 `mountPath` 为 `/device`、`name` 为 `meter` 时为 `/device/meter`。第四个参数会传给 `TryInit(...)`；需要配置文件的 Thing 可自行读取该路径。仓库中的 `CustomViewThing` 是当前启用的代码挂载示例。

#### `thingConfig` 动态挂载

适合在不修改宿主代码的情况下挂载独立编译的 Thing。`DynamicThingsLoader` 会递归扫描运行目录下的 `./thingConfig`，每个包含 `Config.json` 的目录都会被识别为一个 Thing。目录相对于 `thingConfig` 的位置决定挂载路径：

```text
thingConfig/
  device/
    meter/
      Config.json
      MeterConfig.json
      dll/                  # 可选：该 Thing 的依赖 DLL
```

```json
{
  "Type": "YourNamespace.MeterThing",
  "InitObj": "MeterConfig.json"
}
```

上述配置会把 `YourNamespace.MeterThing` 挂载到 `/device/meter`。`Type` 必须是完整命名空间和类名，`InitObj` 会传给 `TryInit(...)`。当前实现会将该 Thing 的配置目录作为配置文件根目录，因此 Thing 可通过 `getConfigFilePath("MeterConfig.json")` 读取同目录配置。

动态加载的 Thing DLL 必须能被运行程序加载：可放入运行目录下的 `./thingDll`（当前仅扫描第一层），或放入对应 Thing 配置目录的 `dll` 子目录。Thing 类型必须是可由 Autofac 创建的非抽象类，其依赖也必须可解析。当前动态加载示例位于 `CFET2APP/bin/Debug/net10.0/thingConfig/ExampleThing`，挂载路径为 `/ExampleThing`。

#### 升级已部署的 Thing

1. 重新编译 Thing，停止正在使用它的 CFET2App 进程。
2. 将新 DLL 覆盖到运行目录中与 `CFET2APP.dll` 同级的旧 DLL，并同步本次变更的插件依赖。如果在 `thingDll/` 或设备配置的 `dll/` 中也保留了插件副本，一并更新。加载器首次安装时会从这些目录复制 DLL，目标已存在时会沿用运行目录的副本。
3. 从原运行目录重启宿主，读取该 Thing 的资源，确认新版本行为。原有挂载路径和设备配置可继续使用。

- [如何做一个 CFET Thing](HowToMakeCfetThings.md) 提供 Thing 开发参考。
## 文档

- [新命令行交互功能](<Doc/newcfet2app 新命令行交互功能.md>)
- [升级内容](<Doc/newcet2app 升级内容.md>)
- [历史 README](<Expired/README.NET6编译说明.md>)

## 测试范围与记录（2026-10-23）

`CFET2APP.Tests` 包含宿主配置测试和 `StandardHostIntegration` 真实标准宿主测试；后者使用独立 Mosquitto、临时配置和经动态加载器挂载的 `CFET2APP.TestFixtures/StandardHostDevice`。测试项目显式构建 APP 和测试设备；无需同级通信模块源码。

从本仓库目录仅检查宿主配置可运行：

```powershell
dotnet test CFET2APP.Tests/CFET2APP.Tests.csproj -c Release --filter 'TestCategory=HostConfiguration'
```

真实网络测试按上文设置 `CFET_MQTT_INTEGRATION=1` 和 `CFET_MOSQUITTO_EXE` 后运行完整测试项目；可用 `--filter 'TestCategory=StandardHostIntegration'` 单独选择标准宿主集成。测试自行管理独立 Broker，无需预先启动共享 Broker。

旧 MQTT 文档中的标准宿主结果属于迁移前记录。当前测试入口已经迁入本仓库，后续验收应分别记录 APP 和模块测试的通过、失败、跳过以及所用包版本；本次文档同步未重跑测试，不新增通过数量。

## 许可证

本项目采用 [MIT 许可证](LICENSE)。

## 如何引用

如果您在研究中使用了 [CFET2 App](https://github.com/jtext-103/NewCFET2APP)，请在论文中注明组件名称、版本和仓库地址，并引用以下介绍 CFET 框架的论文。

Wei Zheng, Yuxing Wang, Ming Zhang, Zhou Yang, Yuan Pan. Designing CODAC system for tokamaks using web technology. *Fusion Engineering and Design*, 146 (2019), 2379–2383. [DOI: 10.1016/j.fusengdes.2019.03.195](https://doi.org/10.1016/j.fusengdes.2019.03.195)
