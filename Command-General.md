## じゃんぷ
* [役職別](#役職別)
* [種類別](#種類別)
* [コマンド詳細](#コマンド詳細)

※ 引数の記号について  
`( )` ･･･ 必須  
`[ ]` ･･･ オプション  
`< >` ･･･ いずれかの値を指定、または省略できます。

***
## 役職別
#### 一般向け
* [/myrank](#myrank)
* [/mycoin](#mycoin)
* [/ranktop \[ページ\]](#ranktop-ページ)
* [/guild help](#guild-help)
* [/guild info \[ギルド\]](#guild-info-ギルド)
* [/guild list](#guild-list)
* [/guild join (ギルド)](#guild-join-ギルド)
* [/guild top \[ページ\]](#guild-top-ページ)
* [/guild coinTop \[ページ\]](#guild-cointop-ページ)

#### ギルド所属メンバー
* [/guild invite (プレイヤー)](#guild-invite-プレイヤー)
* [/guild leave](#guild-leave)
* [/guild payCoin (コイン数)](#guild-paycoin-数値)
* [/guild quest \<all>](#guild-quest-all)
* [/guild chat <on/off/toggle>](#guild-chat-onofftoggle)

#### ギルドサブリーダー以上のメンバー
* [/guild kick (メンバー)](#guild-kick-メンバー)
* [/guild setup setPrefix (接頭辞)](#guild-setup-setprefix-接頭辞)
* [/guild setup resetPrefix](#guild-setup-resetprefix-接頭辞)

#### ギルドリーダーのみ
* [/guild resignLeader](#guild-resignleader)
* [/guild setSubLeader (メンバー)](#guild-setsubleader-メンバー)
* [/guild setup setPosition](#guild-setup-setposition)
* [/guild setup flag \[フラグ\] <allow/deny>](#guild-setup-flag-フラグ-allowdeny)
* [/guild setup autoTax (コイン数) \[日数\]](#guild-setup-autotax-コイン数-日数)

***
## 種類別
#### 情報表示
* [/myrank](#myrank)
* [/mycoin](#mycoin)
* [/ranktop \[ページ\]](#ranktop-ページ)
* [/guild help](#guild-help)
* [/guild info \ギルド\]](#guild-info-ギルド)
* [/guild list](#guild-list)
* [/guild top \[ページ\]](#guild-top-ページ)
* [/guild coinTop \[ページ\]](#guild-cointop-ページ)

#### ギルド 1
* [/guild join (ギルド)](#guild-join-ギルド)
* [/guild invite (プレイヤー)](#guild-invite-プレイヤー)
* [/guild leave](#guild-leave)

#### ギルド 2
* [/guild payCoin (コイン数)](#guild-paycoin-数値)
* [/guild quest \<all>](#guild-quest-all)

#### チャット
* [/guild chat <on/off/toggle>](#guild-chat-onofftoggle)
* [/guild setup setPrefix (接頭辞)](#guild-setup-setprefix-接頭辞)
* [/guild setup resetPrefix](#guild-setup-resetprefix-接頭辞)

#### メンバー
* [/guild kick (メンバー)](#guild-kick-メンバー)
* [/guild resignLeader](#guild-resignleader)
* [/guild setSubLeader (メンバー)](#guild-setsubleader-メンバー)

#### ギルド領地
* [/guild setup setPosition](#guild-setup-setposition)
* [/guild setup flag \[フラグ\] <allow/deny>](#guild-setup-flag-フラグ-allowdeny)

#### その他
* [/guild setup autoTax (コイン数) \[日数\]](#guild-setup-autotax-コイン数-日数)

***
## コマンド詳細


### /myrank
##### 説明
現在のランクと、レベルアップまでの経験値を表示します。

##### 権限
```
guildsystem.command.myrank
# または
guildsystem.user
```


***
### /mycoin
##### 説明
現在の所持ギルドコインを表示します。

##### 権限
```
guildsystem.command.mycoin
# または
guildsystem.user
```


***
### /ranktop [ページ]
##### 引数
- `ページ`
  - 表示するページ数

##### 説明
プレイヤーランクのランキング一覧を表示します。

##### 権限
```
guildsystem.command.ranktop
# または
guildsystem.user
```


***
### /guild help
##### 説明
ギルドコマンドの一覧を表示します。

##### 権限
```
guildsystem.command.help
# または
guildsystem.user
```


***
### /guild info [ギルド]
##### 引数
- `ギルド`
  - ギルド名
##### 説明
指定ギルドの情報を表示します。  
※ 管理権限を持ったプレイヤーのみ、他のギルドの情報を表示できます。

##### 権限
```
guildsystem.command.info
# または
guildsystem.user
```

***
### /guild list
##### 説明
ギルド経験値順にギルドを一覧し、ギルドランクを表示します。

##### 権限
```
guildsystem.command.list
# または
guildsystem.user
```


***
### /guild join [ギルド]
##### 引数
- `ギルド`
    - 参加したいギルド名
##### 説明
指定したギルドに参加をリクエストします。  
リクエストしたあと、ギルドメンバーの誰かが許可することでギルドに参加できます。

※ 実行には権限に加え、ギルドに参加してない必要があります。  

以下の条件のとき、参加をリクエストできない場合があります：  
・脱退してから相当の日数が経っていない  
・ギルドのメンバー数が最大に達している  
・オンラインなギルドメンバーが一人もいない  

##### 権限
```
guildsystem.command.join
# または
guildsystem.user
```


***
### /guild top [ページ]
##### 引数
- `ページ`
  - 表示するページ数
##### 説明
ギルドランクのランキングを表示します。    

##### 権限
```
guildsystem.command.top
# または
guildsystem.user
```


***
### /guild coinTop [ページ]
##### 引数
- `ページ`
    - 表示するページ数
##### 説明
ギルドコインのランキングを表示します。

##### 権限
```
guildsystem.command.cointop
# または
guildsystem.user
```


***
### /guild invite (プレイヤー)
##### 引数
- `プレイヤー`
  - 参加招待を送るプレイヤーの MCID (オンラインのみ)
##### 説明
指定したプレイヤーにギルドへの参加招待を送ります。  

※ 実行には権限に加え、ギルドに参加している必要があります。  

以下の条件のとき、招待を相手にリクエストできない場合があります：  
・脱退してから相当の日数が経っていない  
・ギルドのメンバー数が最大に達している  
・既にギルドに所属している

##### 権限
```
guildsystem.command.invite
# または
guildsystem.user
```


***
### /guild leave
##### 説明
メッセージで操作を確認し、所属しているギルドから脱退します。

※ 実行には権限に加え、ギルドに参加している必要があります。  

以下の条件のとき、脱退できない場合があります：  
・ギルドに参加してから相当の日数が経っていない  
・ギルドのリーダーである

##### 権限
```
guildsystem.command.leave
# または
guildsystem.user
```


***
### /guild payCoin (数値)
##### 引数
- `数値`
  - 寄付するコイン数。１以上である必要があります。
##### 説明
所持しているギルドコインをギルドに寄付します。

※ 実行には権限に加え、ギルドに参加している必要があります。

##### 権限
```
guildsystem.command.paycoin
# または
guildsystem.user
```


***
### /guild quest \<all>
##### 引数
- `all` ･･･ 達成済みのクエストも含めて全て表示
##### 説明
進行中クエストの一覧を表示します。

※ 実行には権限に加え、ギルドに参加している必要があります。

##### 権限
```
guildsystem.command.quest
# または
guildsystem.user
```


***
### /guild chat \<on/off/toggle>
##### 引数
- `on` ･･･ ギルドチャットを有効
- `off` ･･･ ギルドチャットを無効
- `toggle` ･･･ ギルドチャットを有効または無効に切り替え
##### 説明
発言先をギルドチャットまたは一般チャットに切り替えます。

※ チャット連携ができないときに、強制的に一般チャットに切り替わる場合があります。  
※ 実行には権限に加え、ギルドに参加している必要があります。  

##### 権限
```
guildsystem.command.chat
# または
guildsystem.user
```


***
### /guild kick (メンバー)
##### 引数
- `メンバー`
  - キックするメンバーの MCID または UUID (オフライン可)
##### 説明
指定したメンバーをギルドからキックします。  
リーダーかサブリーダーであるメンバーはキックできません。

※ 実行には権限に加え、サブリーダー以上である必要があります。

##### 権限
```
guildsystem.command.kick
# または
guildsystem.user
```


***
### /guild setup setPrefix (接頭辞)
##### 引数
- `接頭辞`
    - ギルドチャットの接頭辞

##### 説明
ギルドチャットに表示される接頭辞を設定します。  

※ 接頭辞をリセットしたい場合は、[resetPrefix](#guild-setup-%E3%82%AE%E3%83%AB%E3%83%89-resetprefix-%E6%8E%A5%E9%A0%AD%E8%BE%9E) コマンドを使用してください。  
※ チャット連携ができないときは設定できません。  
※ 実行には権限に加え、サブリーダー以上である必要があります。

##### 権限
```
guildsystem.command.setprefix
# または
guildsystem.user
```


***
### /guild setup resetPrefix (接頭辞)
##### 引数
- `接頭辞`
    - ギルドチャットの接頭辞

##### 説明
ギルドチャットに表示される接頭辞を削除します。

※ チャット連携ができないときは設定できません。  
※ 実行には権限に加え、サブリーダー以上である必要があります。

##### 権限
```
guildsystem.command.resetprefix
# または
guildsystem.user
```


***
### /guild resignLeader
##### 説明
メッセージで操作を確認し、リーダーを辞職してギルドの一般メンバーになります。

※ 実行には権限に加え、リーダーである必要があります。

##### 権限
```
guildsystem.command.resignleader
# または
guildsystem.user
```


***
### /guild setSubLeader (メンバー)
##### 引数
- `メンバー`
    - メンバーの MCID (オンラインのみ)

##### 説明
指定したメンバーをサブリーダーに設定します。  
既存のサブリーダーはメンバーに降格されます。

※ 実行には権限に加え、リーダーである必要があります。

##### 権限
```
guildsystem.command.setsubleader
# または
guildsystem.user
```


***
### /guild setup setPosition
##### 説明
メッセージで操作を確認し、ギルド領地の中心地を現在地で設定します。  
一度設定すると変更できません。慎重に地点を設定してください。

※ 実行には権限に加え、リーダーである必要があります。  

以下の条件のとき、地点を設定できない場合があります：  
・許可されないワールドに設定しようとしている  
・既に地点が設定されている  
・地点範囲に他の領地が重なっている

##### 権限
```
guildsystem.command.setposition
# または
guildsystem.user
```


***
### /guild setup flag \[フラグ] <allow/deny>
##### 引数
- `フラグ`
    - 領地保護に設定するフラグ名
- `allow` ･･･ 指定フラグを許可
- `deny` ･･･ 指定フラグで禁止

##### 説明
ギルド領地に保護フラグを設定します。  

※ 実行には権限に加え、リーダーである必要があります。

##### 権限
```
guildsystem.command.flag
# または
guildsystem.user
```


***
### /guild setup autoTax (コイン数) \[日数]
##### 引数
- `コイン数`
    - 徴税するコイン数。０を指定してこの自動徴税を無効にできます。
- `日数`
    - 自動で徴税を行う日数。１以上を設定できます。

##### 説明
指定日数ログインしたギルドメンバーから、  
自動的にメンバーが所持するギルドコインをギルドへ徴税を行うように設定します。  

※ 実行には権限に加え、リーダーである必要があります。

##### 権限
```
guildsystem.command.autotax
# または
guildsystem.user
```
