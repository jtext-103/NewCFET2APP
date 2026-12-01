# CFET2App GlobalConfig.json 配置

`GlobalConfig.example.json` 是源码示例，不会自动覆盖运行目录中的 `GlobalConfig.json`。在应用工作目录准备配置；已有配置只补充所需字段。标准启动还使用 `CustomView/CustomViewConfig.json` 和 `thingConfig/`；空设备目录也应保留。CustomView 的最小配置是 `{"RegularMatches":{}}`。

```powershell
# 从应用工作目录执行；已有配置不覆盖。
if (-not (Test-Path -LiteralPath './GlobalConfig.json')) {
    Copy-Item -LiteralPath '<源码目录>/CFET2APP/Config/GlobalConfig.example.json' -Destination './GlobalConfig.json'
}
dotnet '<构建目录>/CFET2APP.dll'
```

应用在启动时读取配置，修改后重启生效。`IP`、`Port` 和 `Accept` 必填，其余字段可按需配置。字段名按表中大小写书写。明确要求 JSON 整数的字段使用 `1` 这样的数字。未通过校验的字段会中止启动，表中注明回退的字段会使用缺省值。 [配置文件示例](GlobalConfig.example.json)

## 字段说明

### HTTP 与日志

| 字段 | 用途和可填值 | 省略时 |
| --- | --- | --- |
| `IP` | HTTP 监听地址的协议和主机，例如 `"http://127.0.0.1"`。 | 必填 |
| `Port` | HTTP 监听端口，例如 `"8000"`。 | 必填 |
| `Accept` | APP 请求远端 HTTP 资源时偏好的响应格式。填 `"Json"` 或 `"MessagePack"`，值不区分大小写。 | 必填 |
| `LogRetentionDays` | CFET 日志文件的保留天数，填非负整数。`0` 关闭自动清理。空值或非法值回退。 | `7` 天 |

### 事件传输与 WebSocket

| 字段 | 用途和可填值 | 省略时 |
| --- | --- | --- |
| `EventPublishTransports` | 本地事件的发布渠道，填含 `"WebSocket"`、`"Mqtt"` 中一项或两项的数组，元素须唯一。包含 `"WebSocket"` 时启用 WS 服务端。 | `["WebSocket"]` |
| `HttpEventSubscriptionTransport` | 用 HTTP 资源地址订阅事件时走的传输，填 `"WebSocket"` 或 `"Mqtt"`。资源初读仍走 HTTP。 | `"WebSocket"` |
| `WebSocketPortOffset` | HTTP 端口到 WS 端口的偏移，填正 JSON 整数。启用 WS 监听或从 HTTP 地址换算 WS 地址时，相加后的端口须在 1–65535 内。 | `1` |
| `encoding` | 本机发起 WS 连接时请求的事件编码，填小写 `"json"` 或 `"messagepack"`。 | `"json"` |
| `PerformanceLevel` | 出站 WS 订阅默认请求的载荷级别，填 JSON 整数 `0`（完整事件）或 `1`（精简事件，包含样本值和可选时间戳）。 | `0` |
| `WebSocketResubscribeIntervalMs` | WS 重连后相邻重订阅请求的发送间隔，填非负整数毫秒。`0` 取消节流等待。空值或非法值回退。 | `10` ms |

只设置 `"encoding": "messagepack"` 会请求级别 `0`。MessagePack 由双方按连接协商，缺少确认时使用 JSON。调用方显式指定的订阅级别优先，包括显式指定 `0`。同组任一订阅实际要求级别 `0`，远端就发送完整事件。

`Accept` 用于 HTTP 资源请求，`encoding` 用于出站 WS 事件。MQTT 事件使用 UTF-8 JSON，样本通过 `Context` 传输。

### MQTT

| 字段 | 用途和可填值 | 省略时 |
| --- | --- | --- |
| `MqttBrokerHost` | Broker 主机名或 IP，字符串，例如 `"broker.example"`。只填主机部分。 | `"localhost"` |
| `MqttBrokerPort` | Broker 的 TCP 端口，填 1–65535 的 JSON 整数。 | `1883` |
| `MqttClientId` | 当前应用实例在 Broker 上的标识，填非空字符串或 `null`。各实例应使用不同标识。 | `null`，模块生成标识并在重连时沿用 |
| `MqttSourceHttpBaseUri` | MQTT 发布时使用的本应用来源 HTTP 地址，例如 `"http://device.example:8000"`。可填 `null`，地址路径可省略或填根路径 `/`。 | `null`，由有效的 `IP` 和 `Port` 组成来源地址 |
| `MqttKeepAliveSeconds` | MQTT 连接的保活时间，填 0–65535 的 JSON 整数秒。`0` 关闭保活。 | `30` 秒 |
| `MqttDemandRenewIntervalSeconds` | 订阅端续发资源观察需求的间隔，填正 JSON 整数秒。 | `300` 秒 |
| `MqttResourceLeaseTimeoutSeconds` | 来源端在收到最近一次观察需求后保留观察租约的时间，填正 JSON 整数秒。 | `600` 秒 |
| `MqttLeaseScanIntervalSeconds` | 来源端检查过期观察租约的间隔，填正 JSON 整数秒。 | `1` 秒 |
| `MqttOperationTimeoutSeconds` | MQTT 连接和传输操作的超时，填正 JSON 整数秒。 | `10` 秒 |
| `MqttEventSendMaxPayloadBytes` | 单条 MQTT 事件发送限额，填 1–1048576 的 JSON 整数，单位字节。 | `65536` 字节（64 KiB） |

MQTT 发布时，订阅端使用来源 HTTP 地址标识事件来源。监听地址与对外地址有差异时，可通过 `MqttSourceHttpBaseUri` 指定订阅端使用的地址。当前标准宿主通过 MQTT 明文 TCP 连接 Broker。

续租间隔、租约超时、扫描间隔和操作超时接受 `1` 到 `4294967` 秒。`MqttResourceLeaseTimeoutSeconds` 至少为 `MqttDemandRenewIntervalSeconds` 的两倍。租约超时减去续租间隔的余量须大于操作超时与扫描间隔之和。

发送限额按完整事件 JSON 的 UTF-8 字节数计算，包含消息字段和样本 `Context`。恰好达到上限允许入队。超限事件在入队前丢弃，控制台记录 `MessageTooLarge`、事件来源、类型和上限。

### 资源观测与变化发布

| 字段 | 用途和可填值 | 省略时 |
| --- | --- | --- |
| `ResourceObservationIntervalMs` | 自动轮询合格资源的周期，填正整数毫秒。空值或非法值回退。 | `500` ms |
| `ResourceSlowGetThresholdMs` | 观察读取触发慢 Get 日志的阈值，填正整数毫秒。日志记录后 getter 可继续运行。空值或非法值回退。 | `100` ms |
| `AutoObserveList` | 应用启动后常驻观察的本地资源。填规则数组，每条使用 `{"Path":"/device/Value"}` 或 `{"Regex":"^/device/.*$"}`。 | `[]`，无额外常驻观察 |
| `AutoDenyList` | 排除自动观察的本地资源，规则格式同 `AutoObserveList`。 | `[]`，无额外排除规则 |
| `ResourceMinDelta` | 数值标量变化发布的全局阈值，填有限的非负 JSON 数字。`0` 表示按值变化判断。 | `0` |
| `ResourceMinDeltaOverrides` | 按本地基础资源路径覆盖数值阈值。填例如 `[{"Path":"/device/Value","MinDelta":0.1}]`，路径须唯一。 | `[]`，各路径使用全局阈值 |

## 常见事件配置

| 使用方式 | EventPublishTransports | HttpEventSubscriptionTransport |
| --- | --- | --- |
| WS 默认发布及订阅 | `["WebSocket"]` | `"WebSocket"` |
| MQTT 发布及 HTTP 事件订阅 | `["Mqtt"]` | `"Mqtt"` |
| WS/MQTT 双发布，HTTP 订阅走 MQTT | `["WebSocket","Mqtt"]` | `"Mqtt"` |
| WS 发布，MQTT 仅订阅 | `["WebSocket"]` | `"Mqtt"` |

默认使用 WebSocket 传输事件。`EventPublishTransports` 包含 `"Mqtt"`，或 `HttpEventSubscriptionTransport` 为 `"Mqtt"` 时，应用会启动 MQTT 模块并挂载 `/MQTTTCM`。Broker 地址和端口在模块启用后才用于连接。将发布和订阅均设为 WebSocket 并重启即可关闭 MQTT。启用 MQTT 后，Broker 暂时不可用时，应用继续提供 HTTP 服务，MQTT 异步恢复连接。

HTTP 资源初读仍使用 HTTP，HTTP 事件订阅按 HttpEventSubscriptionTransport 选择单一模块。显式 mqtt 地址订阅需要先通过上述协议配置启用 MQTT 模块，不会按地址自动启动 MQTT；直接 mqtt 地址不提供资源 Get。显式 ws 订阅仍可用。双发布不跨协议去重。

启用 MQTT 后，通过 HTTP GET 或 CLI 的已有资源读取方式查看（默认 WebSocket 模式没有以下资源）：

- `/MQTTTCM/status`、`/MQTTTCM/printStatus`：模块、连接、队列及组件状态。
- `/MQTTTCM/subscriptions`、`/MQTTTCM/printSubscriptions`：当前业务订阅规则与需求发送诊断。
- `/MQTTTCM/observations`、`/MQTTTCM/printObservations`：本应用来源观察与租约状态。

状态查询不连接网络、不建立观察。规则 Ready 或 observe 的 Broker 接受只说明对应处理阶段，不证明来源在线或远端已建立观察。仅订阅模式下来源观察列表为空。
