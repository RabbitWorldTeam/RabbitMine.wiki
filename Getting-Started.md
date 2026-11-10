# 创建矿场

RabbitMine 2.0 面向 Minecraft 1.21.1、NeoForge 21.1.265 或更新的 21.1.x。将模组 JAR 放进客户端和服务端的 `mods/`。

1. 主手拿木锄，在同一维度左键、右键各选一个对角方块。
2. 执行 `/rabbitmine create quarry`。新矿场初始停用，默认材料为石头。
3. 在选区外站到安全地面，执行 `/rabbitmine setSafetyPoint quarry`。
4. 执行 `/rabbitmine enable quarry`。需要重新填充时执行 `/rabbitmine refresh quarry`。

管理命令需要权限等级 2。刷新会覆盖选区内的方块，停用会安排清空选区。

| 指令 | 用途 |
| --- | --- |
| `/rabbitmine list` | 查看矿场 |
| `/rabbitmine create <名称>` | 按选区创建矿场 |
| `/rabbitmine setSafetyPoint <名称>` | 保存执行者当前位置 |
| `/rabbitmine enable <名称>` | 启用矿场并准备填充 |
| `/rabbitmine disable <名称>` | 停用矿场并安排清空选区 |
| `/rabbitmine refresh <名称>` | 安排刷新已启用的矿场 |
| `/rabbitmine delete <名称>` | 移除矿场配置 |
| `/rabbitmine reload` | 重新加载矿场配置 |
