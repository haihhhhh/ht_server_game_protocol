# HT 游戏协议

**简体中文** · [English](README.en.md)

[HT 游戏服务端模板](https://github.com/haihhhhh/ht_server_game_template)的客户端协议源。客户端和服务端从同一提交的 [game.proto](game.proto) 生成代码，共用消息编号。服务端用 Go，客户端可以选择自己的语言。

## 从一次请求读起

以使用经验道具为例，`Player.UseExpItem` 接收 `UseExpItemReq`，成功时返回该道具的剩余数量、角色当前经验和等级。发生升级时，服务端先回 `UseExpItemRep`，再向当前连接推送 `LevelUpNotice`。普通操作只返回与本次请求有关的数据，进入游戏或主动查询完整状态时才返回 `PlayerState`。

登录从 `Account.Login` 开始，客户端必须传非零的数字 `channel_id`，其余字段按渠道约定填写。登录成功后，`Account.ListZones` 一次返回区服及各区已有角色。账号和角色 ID 都是 `int64`，JavaScript 客户端应使用能保留 64 位整数精度的表示。[示例客户端](https://github.com/haihhhhh/ht_server_game_template/blob/master/docs/sample-client.md)

## 修改和生成

1. 在 [game.proto](game.proto) 定义消息。需要独立文件时，可在仓库根目录添加使用相同 `package` 和 `go_package` 的 `.proto`，并在引用处导入。
2. 在 `Messages` 下对应分组登记需要上网传输的消息，用 `service/rpc` 配对请求和响应。编号由两层字段号生成。例如 `Messages.basic = 1`、`Basic.login_req = 1`，所以 `LoginReq` 的编号为 `1 × 256 + 1 = 257`。业务调用不必手填编号。
3. 按[模板构建指南](https://github.com/haihhhhh/ht_server_game_template/blob/master/docs/getting-started.md)放好平级仓库并准备 protoc 和 Go 插件。在模板根目录运行 Windows 的 `scripts\Generate-Protocol.bat` 或 Linux 的 `sh scripts/Generate-Protocol.sh`。Go 代码和 `catalog.json` 都输出到模板的 `common/protocol/generated/`，不提交生成物。
4. 客户端用对应语言的 Protobuf 工具生成消息类，并用同一版 `catalog.json` 识别消息编号。握手不下发映射，也不强制校验协议版本。改编号或引入不兼容字段时，两端要配套发布。[响应与推送格式](https://github.com/haihhhhh/ht_server_game_template/blob/master/docs/protocol-replies.md)

[MIT 许可证](LICENSE)
