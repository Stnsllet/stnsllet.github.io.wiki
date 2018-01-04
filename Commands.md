# コマンドの書き方

コマンド(&lt;Command/>)はシステムの色々な機能を実行できます。  
```xml
<Command com="システム名/コマンド/コマンド・・・"/>
```
システム名には以下のものがあります。

<details>
<summary>ページショートカット</summary>

* [battle](#battle) - 戦闘画面の操作が可能です。  
* [data](#data) - ユーザーデータを操作する。  
* [landedit](#landedit) - マップエディットモードの操作。  
* [param](#param) - ゲームパラメータを取得する。  
* [tutorial](#tutorial) - チュートリアルを操作します。
* [window](#window) - ウインドウを操作する。
* [world](#world) - 全体マップを操作する。  
* [ex](#ex) - その他、システムコマンド。
</details>

## <a name="battle"> &lt;battle> </a>
**戦闘画面の操作が可能です。**


+ battle/blackout
    + 戦闘画面を真っ暗にする
+ battle/setbord/システムプレーン名/x/y/z
    + 戦闘に立て札を立てる
+ battle/maxlev/最大レベル
    + 最大レベルを変更する

## <a name="data"> &lt;data> </a>
**ユーザーデータを操作する。**


+ data/delete/キャラ名
    + 強制解雇する
+ data/member/キャラ名
    + メンバーに入っているかチェックする
+ data/unview/キャラ名
    + 一時的にメンバーからはずす
+ data/review/キャラ名
    + unviewで外したメンバーを待機メンバーに戻す
+ data/changepaty/キャラ名/部隊番号
    + 所属部隊を変更する
+ data/class/キャラ名/クラス名
    + クラスを変更する
+ data/skill/キャラ名/スキル名/レベル
    + スキルを追加する。マイナスにすると削除
+ data/maxmember/最大メンバー数
    + 編成できる部隊当たりの人数を変更する
+ data/maxpaty/最大部隊数
    + 編成できる部隊数を変更する
+ data/have/アイテム番号/数
    + アイテムを持っているかチェック
+ data/deleteitem/アイテム番号
    + アイテムを削除する(複数指定可)
+ data/deleteitemtype/種類名
    + アイテムを種類別で削除する
    + (All,Wepon,BodyAcs,Pow,Event)
+ data/alldelete
    + 全データを削除する
+ data/cleardata
    + クリアデータ化する
    + (全ての装備アイテムを外し、アイテム以外を削除)

## <a name="landedit"> &lt;landedit> </a>
**マップエディットモードの操作。**

+ landedit/edit
    + エディットモードにする
+ landedit/paint
    + ペイントモードにする
+ landedit/hight
    + 高さ揃えモードにする
+ landedit/rndhight/最小箇所数/最大箇所数
    + 指定数、デコボコにする
+ landedit/chip/チップID/テクスチャ名
    + チップ配置モードにする
+ landedit/save
    + エディットデータを保存する
+ landedit/load
    + エディットデータを読み込む

## <a name="param"> &lt;param> </a>
**ゲームパラメータを取得する。**

+ param/rnd/セットパラメータ名/データ/データ・・・
    + データの内からランダムで一つ選択する
+ param/nowtime/セットパラメータ名
    + ゲーム起動時からのゲーム時間を取得
+ param/itemname/セットパラメータ名/アイテム番号
    + アイテムの名前を取得する
+ param/itemtype/セットパラメータ名/アイテム番号
    + アイテムのタイプ名を取得する
+ param/korank/セットパラメータ名/ランキング番号(1～)
    + 倒した数のランキング？位のキャラ名を取得
+ param/leader/セットパラメータ名/部隊ＩＤ
    + リーダーのキャラＩＤを取得する。
    + 部隊ＩＤをexと指定するとパーティ。
+ param/patycount/セットパラメータ名
    + ユーザーの全部隊数を取得する。
+ param/batpos/セットパラメータ名/キャラＩＤ
    + 戦闘キャラの X/Y/方向 を取得する。
+ param/selchar/セットパラメータ名
    + 戦闘時選択中のキャラ名 を取得する。
+ param/batresult/セットパラメータ名/タイプ
    + 戦闘結果を取得する 

        |タイプ|取得できる結果|
        |:-|:-:|
        |bonus|ボーナス金額 |
        |ko|撃破金額 |
        |medical|治療費金額 |
        |time|戦闘時間 |
        |combo|最大連続ヒット| 

+ param/member/セットパラメータ名/キャラＩＤ/データ名
    + ユーザーデータを取得する 

        |データ名|取得できるデータ|
        |:-|:-:|
        |alllevel|総計レベル |
        |level|レベル |
        |name|キャラ名 |
        |jobname|クラス名 |
        |pason|キャラＩＤ |
        |job|クラスＩＤ |
        |wep| 武器| 
        |body |防具 |
        |acs| アクセサリ |
        |kill| 撃破数| 

+ param/skilllev/セットパラメータ名/キャラＩＤ/スキルＩＤ
    + 所有スキルのレベルを取得する。
+ param/batcount/セットパラメータ名/軍隊名/タイプ
    + 軍隊の数を取得する

        |タイプ|軍隊の数|
        |:-|:-:|
        |entry|総参加人数 |
        |dead|敗退数 |
        |live|生存数 |

    + 逃走数は(参加人数 - 生存数)になる。 

## <a name="tutorial"> &lt;tutorial> </a>
**チュートリアルを操作します。**

+ tutorial/ウインドウ名
    + チュートリアルを実行する

## <a name="window"> &lt;window> </a>
**ウインドウを操作する。**

+ window/show/ウインドウ名/パラメータ
    + ウインドウを表示する。
    + すでに表示済みのウインドウは再描写する
+ window/new/ウインドウ名/パラメータ
    + ウインドウを新しく表示する
+ window/close/ウインドウ名
    + ウインドウを閉じる
+ window/nextmsg
    + メッセージを進める
+ window/comwnd/ウインドウ名
    + コマンドウインドウを表示する
+ window/pos/ウインドウ名/x/y
    + ウインドウの位置を変更する
+ window/restore/ウインドウ名
    + ウインドウを再描写する
+ window/shopitem
    + ショップウインドウとアイテムウインドウを表示する
+ window/inmsg/ウインドウ名
    + メッセージ中もウインドウを選択できるようにする
+ window/frame/テクスチャ番号
    + ウインドウフレームを変更する
+ window/nomsg
    + メッセージ中でないことをチェック
+ window/filter/ファイルパス
    + 画面にテクスチャでフィルタをかける
    + 例：window/filter/Tex/Poly/wwall.png

## <a name="world"> &lt;world> </a>
**全体マップを操作する。**

+ world/stop
    + 移動を停止する
+ world/locale/全体マップ位置名
    + 現在位置を変更する
+ world/move/全体マップ位置名
    + 指定位置に移動する
+ world/stay
    + 移動中でないかチェックする
+ world/zoom/表示倍率
    + 表示倍率を変更する
+ world/main/キャラテクスチャ名
    + 表示キャラを変更する
+ world/land/ファイルパス・・
    + 全体マップの地形ファイルを変更する
    + 例：world/land/Land/AllWorld.lnd

## <a name="ex"> &lt;ex> </a>
**その他、システムコマンド。**

+ ex/shake/大きさ/時間
    + 画面を揺らす
+ ex/systemwait
    + タイマーを現時点までウェイトさせる
    + どうやら時間を同期するらしいです。
    ```c++
        //超要約
        Sleep(){
            OldTime = timeGetTime()
        }
    ```
+ ex/newscheck/ファイル名/ファイル名/・・・
    + ニュースがあるか判定する
+ ex/loadcheck
    + Saveファイルがあるか判定する
+ ex/backcolor/色
    + 背景色を指定する
    + 例 : 0xffff0000 (赤)
+ ex/gameover
    + alldeleteした後にGameStart.xmlを呼びます。
    + 元のエディタマニュアルには載っていないコマンド
