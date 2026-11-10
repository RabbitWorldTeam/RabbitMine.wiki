# 矿场配置与刷新

| 文件 | 内容 |
| --- | --- |
| `config/rabbitmine.json` | 每个矿场的维度、边界、安全点、状态和填充权重 |
| `config/rabbitmine-common.toml` | 选区工具、每 tick 刷新方块数和 HTTP 端口 |

在 `rabbitmine.json` 对应矿场的 `mines` 中填写方块 ID 和正数权重，保存后执行 `/rabbitmine reload`。下例每个位置有 10% 概率填入铁矿石。

```json
"mines": [
  { "block": "minecraft:stone", "weight": 9 },
  { "block": "minecraft:iron_ore", "weight": 1 }
]
```

## HTTP 刷新

接口默认端口为 `8124`。向 `POST /api/refresh` 发送 JSON，例如 `{"name":"quarry","delay":30}`。延迟按秒计算，随后还有 10 秒游戏内倒计时。

接口本身无鉴权。通过防火墙限制访问来源。当前的 `/api/open` 和 `/api/close` 仍引用旧命令名，启停矿场请使用游戏指令。
