## コマンド一覧
※ 引数の記号について  
`( )` ･･･ 必須  
`[ ]` ･･･ オプション  
`< >` ･･･ いずれかの値を指定、または省略できます。

***
## 種類別
#### プレイヤー
* /guildsystem listPlayers
* /guildsystem user (プレイヤー)
* /guildsystem rank (プレイヤー)
* /guildsystem setRank (プレイヤー) (数値)
* /guildsystem addExp (プレイヤー) (数値)
* /guildsystem getCoin (プレイヤー)
* /guildsystem setCoin (プレイヤー) (数値)
* /guildsystem addCoin (プレイヤー) (数値)
* /guildsystem removeCoin (プレイヤー) (数値)

#### ギルド
* /guildsystem listGuilds
* /guildsystem createGuild (ギルド)
* /guildsystem deleteGuild (ギルド)

#### ギルド運営用
* /guildsystem guild (ギルド) kick (プレイヤー)
* /guildsystem guild (ギルド) resignLeader
* /guildsystem guild (ギルド) setLeader (プレイヤー)
* /guildsystem guild (ギルド) setSubLeader (プレイヤー)
* /guildsystem guild (ギルド) invite (プレイヤー)
* /guildsystem guild (ギルド) info
* /guildsystem guild (ギルド) addCoin (数値)
* /guildsystem guild (ギルド) removeCoin (数値)
* /guildsystem guild (ギルド) setCoin (数値)
* /guildsystem guild (ギルド) setPrefix (接頭辞)
* /guildsystem guild (ギルド) removePrefix
* /guildsystem guild (ギルド) autoTax (コイン数) [日数]
* /guildsystem guild (ギルド) sendMail (メッセージ...)
* /guildsystem guild (ギルド) leaderLockDays (日数)

#### プラグイン拡張機能
* /guildsystem listExtensions
* /guildsystem loadExtension (ファイル)
* /guildsystem unloadExtension (拡張)
* /guildsystem reloadExtension (拡張)

#### その他
* /guildsystem info
* /guildsystem exportItem (ファイル)
* /guildsystem giveExportedItem (ファイル)
* /guildsystem reload

***
## コマンド詳細
