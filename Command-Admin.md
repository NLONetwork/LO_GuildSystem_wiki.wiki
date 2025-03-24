## じゃんぷ
* [種類別](#種類別)
* [コマンド詳細](#コマンド詳細)

※ 引数の記号について  
`( )` ･･･ 必須  
`[ ]` ･･･ オプション  
`< >` ･･･ いずれかの値を指定、または省略できます。

***
## 種類別
#### プレイヤー
* [/guildsystem listPlayers](#guildsystem-listplayers)
* [/guildsystem user (プレイヤー)](#guildsystem-user-%E3%83%97%E3%83%AC%E3%82%A4%E3%83%A4%E3%83%BC)
* [/guildsystem getRank (プレイヤー)](#guildsystem-getrank-%E3%83%97%E3%83%AC%E3%82%A4%E3%83%A4%E3%83%BC)
* [/guildsystem setRank (プレイヤー) (数値)](#guildsystem-setrank-%E3%83%97%E3%83%AC%E3%82%A4%E3%83%A4%E3%83%BC-%E6%95%B0%E5%80%A4)
* [/guildsystem addExp (プレイヤー) (数値)](#guildsystem-addexp-%E3%83%97%E3%83%AC%E3%82%A4%E3%83%A4%E3%83%BC-%E6%95%B0%E5%80%A4)
* [/guildsystem getCoin (プレイヤー)](#guildsystem-getcoin-%E3%83%97%E3%83%AC%E3%82%A4%E3%83%A4%E3%83%BC)
* [/guildsystem setCoin (プレイヤー) (数値)](#guildsystem-setcoin-%E3%83%97%E3%83%AC%E3%82%A4%E3%83%A4%E3%83%BC-%E6%95%B0%E5%80%A4)
* [/guildsystem addCoin (プレイヤー) (数値)](#guildsystem-addcoin-%E3%83%97%E3%83%AC%E3%82%A4%E3%83%A4%E3%83%BC-%E6%95%B0%E5%80%A4)
* [/guildsystem removeCoin (プレイヤー) (数値)](#guildsystem-removecoin-%E3%83%97%E3%83%AC%E3%82%A4%E3%83%A4%E3%83%BC-%E6%95%B0%E5%80%A4)


#### ギルド
* [/guildsystem listGuilds](#guildsystem-listguilds)
* [/guildsystem createGuild (ギルド) (リーダー) [スキルツリー]](#guildsystem-createguild-%E3%82%AE%E3%83%AB%E3%83%89-%E3%83%AA%E3%83%BC%E3%83%80%E3%83%BC-%E3%82%B9%E3%82%AD%E3%83%AB%E3%83%84%E3%83%AA%E3%83%BC)
* [/guildsystem deleteGuild (ギルド)](#guildsystem-deleteguild-%E3%82%AE%E3%83%AB%E3%83%89)

#### ギルド運営用
* [/guildsystem guild (ギルド) kick (プレイヤー)](#guildsystem-guild-%E3%82%AE%E3%83%AB%E3%83%89-kick-%E3%83%A1%E3%83%B3%E3%83%90%E3%83%BC)
* [/guildsystem guild (ギルド) resignLeader](#guildsystem-guild-%E3%82%AE%E3%83%AB%E3%83%89-resignleader)
* [/guildsystem guild (ギルド) setLeader (プレイヤー)](#guildsystem-guild-%E3%82%AE%E3%83%AB%E3%83%89-setleader-%E3%83%A1%E3%83%B3%E3%83%90%E3%83%BC)
* [/guildsystem guild (ギルド) setSubLeader (プレイヤー)](#guildsystem-guild-%E3%82%AE%E3%83%AB%E3%83%89-setsubleader-%E3%83%A1%E3%83%B3%E3%83%90%E3%83%BC)
* [/guildsystem guild (ギルド) setSkilltree (スキルツリー)](#guildsystem-guild-%E3%82%AE%E3%83%AB%E3%83%89-setskilltree-%E3%82%B9%E3%82%AD%E3%83%AB%E3%83%84%E3%83%AA%E3%83%BC)
* [/guildsystem guild (ギルド) addSkill (スキル)](#guildsystem-guild-%E3%82%AE%E3%83%AB%E3%83%89-addskill-%E3%82%B9%E3%82%AD%E3%83%AB)
* [/guildsystem guild (ギルド) removeSkill (スキル)](#guildsystem-guild-%E3%82%AE%E3%83%AB%E3%83%89-removeskill-%E3%82%B9%E3%82%AD%E3%83%AB)
* [/guildsystem guild (ギルド) invite (プレイヤー)](#guildsystem-guild-%E3%82%AE%E3%83%AB%E3%83%89-invite-%E3%83%97%E3%83%AC%E3%82%A4%E3%83%A4%E3%83%BC)
* [/guildsystem guild (ギルド) info](#guildsystem-guild-%E3%82%AE%E3%83%AB%E3%83%89-info)
* [/guildsystem guild (ギルド) addCoin (数値)](#guildsystem-guild-%E3%82%AE%E3%83%AB%E3%83%89-addcoin-%E6%95%B0%E5%80%A4)
* [/guildsystem guild (ギルド) removeCoin (数値)](#guildsystem-guild-%E3%82%AE%E3%83%AB%E3%83%89-removecoin-%E6%95%B0%E5%80%A4)
* [/guildsystem guild (ギルド) setCoin (数値)](#guildsystem-guild-%E3%82%AE%E3%83%AB%E3%83%89-setcoin-%E6%95%B0%E5%80%A4)
* [/guildsystem guild (ギルド) setPrefix (接頭辞)](#guildsystem-guild-%E3%82%AE%E3%83%AB%E3%83%89-setprefix-%E6%8E%A5%E9%A0%AD%E8%BE%9E)
* [/guildsystem guild (ギルド) resetPrefix](#guildsystem-guild-%E3%82%AE%E3%83%AB%E3%83%89-resetprefix-%E6%8E%A5%E9%A0%AD%E8%BE%9E)
* [/guildsystem guild (ギルド) autoTax (コイン数) \[日数\]](#guildsystem-guild-%E3%82%AE%E3%83%AB%E3%83%89-autotax-%E3%82%B3%E3%82%A4%E3%83%B3%E6%95%B0-%E6%97%A5%E6%95%B0)
* [/guildsystem guild (ギルド) sendMail (メッセージ...)](#guildsystem-guild-%E3%82%AE%E3%83%AB%E3%83%89-sendmail-%E3%83%A1%E3%83%83%E3%82%BB%E3%83%BC%E3%82%B8)
* [/guildsystem guild (ギルド) leaderLockDays (日数)](#guildsystem-guild-%E3%82%AE%E3%83%AB%E3%83%89-leaderlockdays-%E6%97%A5%E6%95%B0)

#### プラグイン拡張機能
* [/guildsystem listExtensions](#guildsystem-listextensions)
* [/guildsystem loadExtension (ファイル)](#guildsystem-loadextension-%E3%83%95%E3%82%A1%E3%82%A4%E3%83%AB)
* [/guildsystem unloadExtension (拡張)](#guildsystem-unloadextension-%E6%8B%A1%E5%BC%B5)
* [/guildsystem reloadExtension (拡張)](#guildsystem-reloadextension-%E6%8B%A1%E5%BC%B5)

#### アイテム
* [/guildsystem exportItem (ファイル)](#guildsystem-exportitem-%E3%83%95%E3%82%A1%E3%82%A4%E3%83%AB)
* [/guildsystem giveExportedItem (ファイル)](#guildsystem-giveexporteditem-%E3%83%95%E3%82%A1%E3%82%A4%E3%83%AB)

#### その他
* [/guildsystem info](#guildsystem-info)
* [/guildsystem reload](#guildsystem-reload)

***
## コマンド詳細

### /guildsystem listPlayers
##### 説明
サーバーに接続してるプレイヤーを一覧し、所属しているギルドも表示します。  
ログインしているギルドのメンバーを探すときに役立ちます。
##### 権限
```
guildsystem.command.guildsystem
guildsystem.player.list
# または
guildsystem.admin
```

***
### /guildsystem user (プレイヤー)
##### 引数
- `プレイヤー`
  - プレイヤーの MCID または UUID (オフライン可)

##### 説明
指定されたプレイヤーの情報を表示します。  
一度もギルドシステムにロードされていないプレイヤーは表示できません。  

表示内容：  
・ランクとレベルアップまでの経験値量  
・獲得経験値量  
・最終ログイン日時  
・所属ギルド名  
・所持ギルドコイン数

##### 権限
```
guildsystem.command.guildsystem
guildsystem.player.list
# または
guildsystem.admin
```


***
### /guildsystem getRank (プレイヤー)
##### 引数
- `プレイヤー`
    - プレイヤーの MCID (オンラインのみ)

##### 説明
指定されたプレイヤーのランクとレベルアップまでの経験値を表示します。  

##### 権限
```
guildsystem.command.guildsystem
guildsystem.player.manage.rank
# または
guildsystem.admin
```


***
### /guildsystem setRank (プレイヤー) (数値)
##### 引数
- `プレイヤー`
    - プレイヤーの MCID (オンラインのみ)
- `数値`
    - 設定するランク量。０以上である必要があります。

##### 説明
指定されたプレイヤーのランクを再設定します。  

このコマンドにより以下の処理が実行されます：  
・レベルアップまでの経験値を再計算  
・[PlayerExpUpdateEvent](https://github.com/NLONetwork/LO_GuildSystem/blob/master/src/main/java/com/gmail/necnionch/myplugin/guildsystem/bukkit/events/PlayerExpUpdateEvent.java)  
・ランクアップ報酬 (ランクアップできる場合)  

##### 権限
```
guildsystem.command.guildsystem
guildsystem.player.manage.rank
# または
guildsystem.admin
```


***
### /guildsystem addExp (プレイヤー) (数値)
##### 引数
- `プレイヤー`
    - プレイヤーの MCID (オンラインのみ)
- `数値`
    - 設定する経験値量。１以上である必要があります。

##### 説明
指定されたプレイヤーに経験値を与えます。  

このコマンドにより以下の処理が実行されます：  
・レベルアップまでの経験値を再計算  
・[PlayerExpUpdateEvent](https://github.com/NLONetwork/LO_GuildSystem/blob/master/src/main/java/com/gmail/necnionch/myplugin/guildsystem/bukkit/events/PlayerExpUpdateEvent.java)  
・ランクアップ報酬 (ランクアップできる場合)

##### 権限
```
guildsystem.command.guildsystem
guildsystem.player.manage.rank
# または
guildsystem.admin
```


***
### /guildsystem getCoin (プレイヤー)
##### 引数
- `プレイヤー`
    - プレイヤーの MCID または UUID (オフライン可)

##### 説明
指定されたプレイヤーの所持ギルドコインを表示します。

##### 権限
```
guildsystem.command.guildsystem
guildsystem.player.manage.coin
# または
guildsystem.admin
```


***
### /guildsystem setCoin (プレイヤー) (数値)
##### 引数
- `プレイヤー`
    - プレイヤーの MCID または UUID (オフライン可)
- `数値`
    - 設定するコイン数。

##### 説明
指定されたプレイヤーの所持ギルドコインを再設定します。

このコマンドにより以下の処理が実行されます：  
・[PlayerCoinUpdateEvent](https://github.com/NLONetwork/LO_GuildSystem/blob/master/src/main/java/com/gmail/necnionch/myplugin/guildsystem/bukkit/events/PlayerCoinUpdateEvent.java)  
※ プレイヤーがオフラインの場合は、次回オンライン時に実行されます。

##### 権限
```
guildsystem.command.guildsystem
guildsystem.player.manage.coin
# または
guildsystem.admin
```


***
### /guildsystem addCoin (プレイヤー) (数値)
##### 引数
- `プレイヤー`
    - プレイヤーの MCID または UUID (オフライン可)
- `数値`
    - 付与するコイン数。

##### 説明
指定されたプレイヤーの所持ギルドコインを付与します。

このコマンドにより以下の処理が実行されます：  
・[PlayerCoinUpdateEvent](https://github.com/NLONetwork/LO_GuildSystem/blob/master/src/main/java/com/gmail/necnionch/myplugin/guildsystem/bukkit/events/PlayerCoinUpdateEvent.java)  
※ プレイヤーがオフラインの場合は、次回オンライン時に実行されます。

##### 権限
```
guildsystem.command.guildsystem
guildsystem.player.manage.coin
# または
guildsystem.admin
```


***
### /guildsystem removeCoin (プレイヤー) (数値)
##### 引数
- `プレイヤー`
    - プレイヤーの MCID または UUID (オフライン可)
- `数値`
    - 削除するコイン数。

##### 説明
指定されたプレイヤーの所持ギルドコインを削除します。

このコマンドにより以下の処理が実行されます：  
・[PlayerCoinUpdateEvent](https://github.com/NLONetwork/LO_GuildSystem/blob/master/src/main/java/com/gmail/necnionch/myplugin/guildsystem/bukkit/events/PlayerCoinUpdateEvent.java)  
※ プレイヤーがオフラインの場合は、次回オンライン時に実行されます。

##### 権限
```
guildsystem.command.guildsystem
guildsystem.player.manage.coin
# または
guildsystem.admin
```


***
### /guildsystem listGuilds
##### 説明
アクティブ時間順にギルドを一覧し、ギルドランクと最終アクティブ時間を表示します。  

##### 権限
```
guildsystem.command.guildsystem
guildsystem.guild.list
# または
guildsystem.admin
```


***
### /guildsystem createGuild (ギルド) (リーダー) [スキルツリー]
##### 引数
- `ギルド`
    - 作成するギルド名
- `リーダー`
    - リーダーに設定するプレイヤーの MCID または UUID (オフライン可)
- `スキルツリー`
    - スキルツリー名 (省略可) <sub>(v1.3.0 以上で追加予定)</sub>

##### 説明
新しいギルドを作成します。  
ギルド名には 2~16 文字までの半角英数字が利用できます。  

このコマンドにより以下の処理が実行されます：  
・[GuildCreateEvent](https://github.com/NLONetwork/LO_GuildSystem/blob/master/src/main/java/com/gmail/necnionch/myplugin/guildsystem/bukkit/events/GuildCreateEvent.java)

##### 権限
```
guildsystem.command.guildsystem
guildsystem.guild.create
# または
guildsystem.admin
```


***
### /guildsystem deleteGuild (ギルド)
##### 引数
- `ギルド`
    - 削除するギルド名

##### 説明
メッセージで操作を確認し、既存のギルドを削除します。

このコマンドにより以下の処理が実行されます：  
・[GuildQuestUnloadEvent](https://github.com/NLONetwork/LO_GuildSystem/blob/master/src/main/java/com/gmail/necnionch/myplugin/guildsystem/bukkit/events/GuildQuestUnloadEvent.java)  
・[GuildMemberKickEvent](https://github.com/NLONetwork/LO_GuildSystem/blob/master/src/main/java/com/gmail/necnionch/myplugin/guildsystem/bukkit/events/GuildMemberKickEvent.java)  
・[GuildDeleteEvent](https://github.com/NLONetwork/LO_GuildSystem/blob/master/src/main/java/com/gmail/necnionch/myplugin/guildsystem/bukkit/events/GuildDeleteEvent.java)  
・WorldGuardに設定されたギルド領地の削除  
・ギルドに関するファイルの完全削除  

##### 権限
```
guildsystem.command.guildsystem
guildsystem.guild.delete
# または
guildsystem.admin
```


***
### /guildsystem guild (ギルド) kick (メンバー)
##### 引数
- `ギルド`
  - ギルド名
- `メンバー`
  - キックするメンバーの MCID または UUID (オフライン可)

##### 説明
指定したメンバーをギルドからキックします。

このコマンドにより以下の処理が実行されます：  
・ギルド領地のメンバーリストの更新  
・[GuildMemberKickEvent](https://github.com/NLONetwork/LO_GuildSystem/blob/master/src/main/java/com/gmail/necnionch/myplugin/guildsystem/bukkit/events/GuildMemberKickEvent.java)  

##### 権限
```
guildsystem.command.guildsystem
guildsystem.guild.manage
# または
guildsystem.admin
```


***
### /guildsystem guild (ギルド) resignLeader
##### 引数
- `ギルド`
    - ギルド名

##### 説明
メッセージで操作を確認し、ギルドのリーダーをメンバーに降格させます。  
サブリーダーがいる場合は、そのプレイヤーを新しいギルドリーダーに変更します。

このコマンドにより以下の処理が実行されます：  
・[GuildMemberUpdateEvent](https://github.com/NLONetwork/LO_GuildSystem/blob/master/src/main/java/com/gmail/necnionch/myplugin/guildsystem/bukkit/events/GuildMemberUpdateEvent.java)  
・[GuildLeaderUpdateEvent](https://github.com/NLONetwork/LO_GuildSystem/blob/master/src/main/java/com/gmail/necnionch/myplugin/guildsystem/bukkit/events/GuildLeaderUpdateEvent.java)

##### 権限
```
guildsystem.command.guildsystem
guildsystem.guild.manage
# または
guildsystem.admin
```


***
### /guildsystem guild (ギルド) setLeader (メンバー)
##### 引数
- `ギルド`
    - ギルド名
- `メンバー`
    - メンバーの MCID または UUID (オフライン可)

##### 説明
ギルドのリーダーを指定メンバーに設定します。  
既存のリーダーはメンバーに降格されます。

このコマンドにより以下の処理が実行されます：  
・[GuildMemberUpdateEvent](https://github.com/NLONetwork/LO_GuildSystem/blob/master/src/main/java/com/gmail/necnionch/myplugin/guildsystem/bukkit/events/GuildMemberUpdateEvent.java)  
・[GuildLeaderUpdateEvent](https://github.com/NLONetwork/LO_GuildSystem/blob/master/src/main/java/com/gmail/necnionch/myplugin/guildsystem/bukkit/events/GuildLeaderUpdateEvent.java)

##### 権限
```
guildsystem.command.guildsystem
guildsystem.guild.manage
# または
guildsystem.admin
```


***
### /guildsystem guild (ギルド) setSubLeader (メンバー)
##### 引数
- `ギルド`
    - ギルド名
- `メンバー`
    - メンバーの MCID または UUID (オフライン可)

##### 説明
ギルドのサブリーダーを指定メンバーに設定します。  
既存のサブリーダーはメンバーに降格されます。

このコマンドにより以下の処理が実行されます：  
・[GuildMemberUpdateEvent](https://github.com/NLONetwork/LO_GuildSystem/blob/master/src/main/java/com/gmail/necnionch/myplugin/guildsystem/bukkit/events/GuildMemberUpdateEvent.java)  
・[GuildLeaderUpdateEvent](https://github.com/NLONetwork/LO_GuildSystem/blob/master/src/main/java/com/gmail/necnionch/myplugin/guildsystem/bukkit/events/GuildLeaderUpdateEvent.java)

##### 権限
```
guildsystem.command.guildsystem
guildsystem.guild.manage
# または
guildsystem.admin
```


***
### /guildsystem guild (ギルド) setSkilltree (スキルツリー)
##### 引数
- `ギルド`
    - ギルド名
- `スキルツリー`
    - スキルツリー名

##### 説明
ギルドのスキルツリーを変更します。  
獲得しているスキルは全て削除されます。  
<sub>(v1.3.0 以上で追加予定)</sub>

このコマンドにより以下の処理が実行されます：  
・[GuildSkilltreeChangeEvent](https://github.com/NLONetwork/LO_GuildSystem/blob/master/src/main/java/com/gmail/necnionch/myplugin/guildsystem/bukkit/events/GuildSkilltreeChangeEvent.java)  

##### 権限
```
guildsystem.command.guildsystem
guildsystem.guild.manage
# または
guildsystem.admin
```


***
### /guildsystem guild (ギルド) addSkill (スキル)
##### 引数
- `ギルド`
    - ギルド名
- `スキル`
    - スキル名

##### 説明
指定したスキルをギルドの獲得スキルに加えます 
<sub>(v1.3.0 以上で追加予定)</sub>

このコマンドにより以下の処理が実行されます：  
・[GuildSkilltreeSkillAddEvent](https://github.com/NLONetwork/LO_GuildSystem/blob/master/src/main/java/com/gmail/necnionch/myplugin/guildsystem/bukkit/events/GuildSkilltreeSkillAddEvent.java)  

##### 権限
```
guildsystem.command.guildsystem
guildsystem.guild.manage
# または
guildsystem.admin
```


***
### /guildsystem guild (ギルド) removeSkill (スキル)
##### 引数
- `ギルド`
    - ギルド名
- `スキル`
    - スキル名

##### 説明
指定したスキルをギルドの獲得スキルから削除します
<sub>(v1.3.0 以上で追加予定)</sub>

このコマンドにより以下の処理が実行されます：  
・[GuildSkilltreeSkillRemoveEvent](https://github.com/NLONetwork/LO_GuildSystem/blob/master/src/main/java/com/gmail/necnionch/myplugin/guildsystem/bukkit/events/GuildSkilltreeSkillRemoveEvent.java)  

##### 権限
```
guildsystem.command.guildsystem
guildsystem.guild.manage
# または
guildsystem.admin
```


***
### /guildsystem guild (ギルド) invite (プレイヤー)
##### 引数
- `ギルド`
    - ギルド名
- `プレイヤー`
    - プレイヤーの MCID (オンラインのみ)

##### 説明
指定プレイヤーにギルドの招待を送ります。  
プレイヤーが招待を確認したあと、ギルドに参加します。

##### 権限
```
guildsystem.command.guildsystem
guildsystem.guild.manage
# または
guildsystem.admin
```


***
### /guildsystem guild (ギルド) info
##### 引数
- `ギルド`
    - ギルド名

##### 説明
ギルドの情報を表示します。

表示内容：  
・ギルドランクと総経験値量  
・ギルドコイン  
・ギルド領地の座標  
・ギルド領地の保護フラグ  
・自動徴税の設定内容  
・リーダーロックの設定内容  
・スキルツリーと獲得スキル数  
・メンバーの一覧 (最終ログイン日時順)

##### 権限
```
guildsystem.command.guildsystem
guildsystem.guild.manage
# または
guildsystem.admin
```


***
### /guildsystem guild (ギルド) addCoin (数値)
##### 引数
- `ギルド`
  - ギルド名
- `数値`
  - 付与するコイン数

##### 説明
ギルドにギルドコインを付与します。

このコマンドにより以下の処理が実行されます：  
・[GuildCoinUpdateEvent](https://github.com/NLONetwork/LO_GuildSystem/blob/master/src/main/java/com/gmail/necnionch/myplugin/guildsystem/bukkit/events/GuildCoinUpdateEvent.java)


##### 権限
```
guildsystem.command.guildsystem
guildsystem.guild.manage
# または
guildsystem.admin
```


***
### /guildsystem guild (ギルド) removeCoin (数値)
##### 引数
- `ギルド`
    - ギルド名
- `数値`
    - 削除するコイン数

##### 説明
ギルドにギルドコインを削除します。

このコマンドにより以下の処理が実行されます：  
・[GuildCoinUpdateEvent](https://github.com/NLONetwork/LO_GuildSystem/blob/master/src/main/java/com/gmail/necnionch/myplugin/guildsystem/bukkit/events/GuildCoinUpdateEvent.java)


##### 権限
```
guildsystem.command.guildsystem
guildsystem.guild.manage
# または
guildsystem.admin
```


***
### /guildsystem guild (ギルド) setCoin (数値)
##### 引数
- `ギルド`
    - ギルド名
- `数値`
    - 設定するコイン数

##### 説明
ギルドが持つギルドコインを再設定します。

このコマンドにより以下の処理が実行されます：  
・[GuildCoinUpdateEvent](https://github.com/NLONetwork/LO_GuildSystem/blob/master/src/main/java/com/gmail/necnionch/myplugin/guildsystem/bukkit/events/GuildCoinUpdateEvent.java)


##### 権限
```
guildsystem.command.guildsystem
guildsystem.guild.manage
# または
guildsystem.admin
```


***
### /guildsystem guild (ギルド) setPrefix (接頭辞)
##### 引数
- `ギルド`
    - ギルド名
- `接頭辞`
    - ギルドチャットの接頭辞

##### 説明
ギルドチャットに表示される接頭辞を設定します。  
※ 接頭辞をリセットしたい場合は、[resetPrefix](#guildsystem-guild-%E3%82%AE%E3%83%AB%E3%83%89-setprefix-%E6%8E%A5%E9%A0%AD%E8%BE%9E) コマンドを使用してください。  
※ N8ChatCasterプラグインが利用可能な時のみ

##### 権限
```
guildsystem.command.guildsystem
guildsystem.guild.manage
# または
guildsystem.admin
```


***
### /guildsystem guild (ギルド) resetPrefix (接頭辞)
##### 引数
- `ギルド`
    - ギルド名

##### 説明
ギルドチャットに表示される接頭辞を削除します。  
※ N8ChatCasterプラグインが利用可能な時のみ

##### 権限
```
guildsystem.command.guildsystem
guildsystem.guild.manage
# または
guildsystem.admin
```


***
### /guildsystem guild (ギルド) autoTax (コイン数) [日数]
##### 引数
- `ギルド`
  - ギルド名
- `コイン数`
  - 徴税するコイン数。０を指定してこの自動徴税を無効にできます。
- `日数`
  - 自動で徴税を行う日数。１以上を設定できます。

##### 説明
指定日数ログインしたギルドメンバーから、  
自動的にメンバーが所持するギルドコインをギルドへ徴税を行うように設定します。  

##### 権限
```
guildsystem.command.guildsystem
guildsystem.guild.manage
# または
guildsystem.admin
```


***
### /guildsystem guild (ギルド) sendMail (メッセージ...)
##### 引数
- `ギルド`
    - ギルド名
- `メッセージ`
    - メールの内容

##### 説明
ギルドメンバーにメールを送信します。

##### 権限
```
guildsystem.command.guildsystem
guildsystem.guild.manage
# または
guildsystem.admin
```


***
### /guildsystem guild (ギルド) leaderLockDays (日数)
##### 引数
- `ギルド`
    - ギルド名
- `日数`
    - リーダーを自動的に降格させない日数

##### 説明
オフラインが続いたギルドリーダーを自動的にメンバーへ降格しない日数を設定します。  
この機能によってリーダーはメンバーになり、サブリーダーがリーダーに設定されます。

##### 権限
```
guildsystem.command.guildsystem
guildsystem.guild.manage
# または
guildsystem.admin
```


***
### /guildsystem listExtensions
##### 説明
ロードされている拡張機能の一覧を表示します。

##### 権限
```
guildsystem.command.guildsystem
guildsystem.extension.list
# または
guildsystem.admin
```


***
### /guildsystem loadExtension (ファイル)
##### 引数
- `ファイル`
    - ロードする拡張機能のファイル名 (拡張子不要)

##### 説明
指定された拡張機能をファイルからロードします。  
※ 拡張機能については、[[拡張機能|Extension]] を参照してください。


##### 権限
```
guildsystem.command.guildsystem
guildsystem.extension.load
# または
guildsystem.admin
```


***
### /guildsystem unloadExtension (拡張)
##### 引数
- `拡張`
    - 拡張機能名

##### 説明
指定された拡張機能をアンロードします。  

##### 権限
```
guildsystem.command.guildsystem
guildsystem.extension.unload
# または
guildsystem.admin
```


***
### /guildsystem reloadExtension (拡張)
##### 引数
- `拡張`
    - 拡張機能名

##### 説明
指定された拡張機能をリロードします。

##### 権限
```
guildsystem.command.guildsystem
guildsystem.extension.reload
# または
guildsystem.admin
```


***
### /guildsystem info
##### 説明
ギルドシステムのプラグイン情報と設定内容の一部を表示します。  

##### 権限
```
guildsystem.command.guildsystem
guildsystem.manage
# または
guildsystem.admin
```


***
### /guildsystem exportItem (ファイル)
##### 引数
- `ファイル`
    - 書き出すファイル名 (拡張子不要)

##### 説明
手に持ったアイテムを指定ファイルに保存します。  
カスタムアイテムを報酬として設定するときに利用できます。  

※ [giveExportedItem](#guildsystem-giveexporteditem-ファイル) コマンドで書き出したアイテムを読み込むことができます。

##### 権限
```
guildsystem.command.guildsystem
guildsystem.item.manage
# または
guildsystem.admin
```


***
### /guildsystem giveExportedItem (ファイル)
##### 引数
- `ファイル`
    - 書き出したファイル名 (拡張子不要)

##### 説明
指定されたファイルから書き出したアイテムをロードし、実行者に与えます。  

※ [exportItem](#guildsystem-exportitem-ファイル) コマンドでアイテムを書き出すことができます。

##### 権限
```
guildsystem.command.guildsystem
guildsystem.item.manage
# または
guildsystem.admin
```


***
### /guildsystem reload
##### 説明
ギルドシステムのプラグイン設定を再読み込みします。  

このコマンドにより以下の処理が実行されます：  
・メモリにキャッシュしているデータを直ちに保存  
・設定ファイルの再読み込み  
・メッセージ言語ファイルの再読み込み  
・スクリプトの再読み込み (BukkitJS有効時)  
・ギルド領地のフラグ再設定  
・ギルド週ランキングの初期化

##### 権限
```
guildsystem.command.guildsystem
# または
guildsystem.admin
```
