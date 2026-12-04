# HT game protocol

[简体中文](README.md) · **English**

Client protocol definitions for the [HT game server template](https://github.com/haihhhhh/ht_server_game_template/blob/master/README.en.md). The server and client generate code from [game.proto](game.proto) at the same commit and share message IDs. The server uses Go. Choose the client language that suits your game.

## Follow one request

`Player.UseExpItem` takes a `UseExpItemReq`. On success, the response reports the remaining item count and the character's current experience and level. If the character levels up, the server sends `UseExpItemRep` first, then pushes a separate `LevelUpNotice` to the current connection. Ordinary requests return the data affected by that action. Entering the game or explicitly requesting a full state sync returns `PlayerState`.

Login starts with `Account.Login`. Supply a nonzero numeric `channel_id` and the identity fields required by that channel. After login, `Account.ListZones` returns the zones and the account's characters in each zone in a single response. Account and character IDs are `int64`. JavaScript clients need a representation that preserves the full 64-bit integer. See the [sample client](https://github.com/haihhhhh/ht_server_game_template/blob/master/docs/sample-client.en.md).

## Edit and generate

1. Define messages in [game.proto](game.proto). To split definitions, add root-level `.proto` files with the same `package` and `go_package`, and import them where needed.
2. Register messages that travel over the network in the appropriate group under `Messages`. Use `service/rpc` to pair requests with responses. The two field numbers give the message ID. For example, `Messages.basic = 1` and `Basic.login_req = 1` give `LoginReq` ID `1 × 256 + 1 = 257`. Gameplay code does not need to assign IDs by hand.
3. Follow the [template build guide](https://github.com/haihhhhh/ht_server_game_template/blob/master/docs/getting-started.en.md) to check out the sibling repositories and prepare protoc and the Go plugin. From the template root run `scripts\Generate-Protocol.bat` on Windows or `sh scripts/Generate-Protocol.sh` on Linux. The Go code and `catalog.json` go into the template's ignored `common/protocol/generated/` directory.
4. Generate client message types with the Protobuf compiler for the client language. Use the matching `catalog.json` to look up message IDs. The handshake does not send the mapping or enforce a protocol version. Coordinate client and server releases when renumbering messages or making incompatible field changes. See [responses and pushes](https://github.com/haihhhhh/ht_server_game_template/blob/master/docs/protocol-replies.en.md).

[MIT license](LICENSE)
