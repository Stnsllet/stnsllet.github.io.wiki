# 重要ファイル

以下のファイルはシステムが使用する重要なファイルです。
 変更する前にバックアップを取ってください。

**Systemフォルダ**

|ファイル名|説明|
|:-|:-|
|System/System.xml|ゲームシステムを定義するファイル|
|System/Fonts.xml|フォント定義ファイル|
|System/WindowDefine.xml|ウインドウを定義するファイル|
|System/WaveDefine.xml|音声を定義するファイル|
|System/BGMDefine.xml|ＢＧＭを定義するファイル|
|System/SystemPlane.xml|システム用画像ファイル|
|System/SystemMsg.xml|システム用メッセージファイル|
|System/HouseTexture.xml|全体マップポイントを定義する|
|System/AttackObj.xml|飛び道具の設定ファイル|
|System/KeyEvents.xml|ユーザー定義ショートカット|

**Eventフォルダ**

|ファイル名|説明|
|:-|:-|
|Event/GameStart.xml|ゲーム開始時のイベント|
|Event/LoadGame.xml|ロード時のイベント|
|Event/SaveGame.xml|セーブ直前のイベント|
|Event/Training.xml|訓練のイベント|
|Event/Tutorial.xml|F1キーを押したときのイベント|

**Dataフォルダ**

|ファイル名|説明|
|:-|:-|
|Data/AllHouse.xml|全体マップ定義ファイル|
|Data/ArmyFormation.xml|フォーメーション定義|
|Data/Item.xml|アイテム定義ファイル|
|Data/TypeName.xml|アイテムタイプ定義|
|Data/PasonFiles.xml|人物定義ファイル|
|Data/Job.xml|クラス定義ファイル|
|Data/Skill.xml|スキル定義ファイル|

## システムファイル
システムファイルはシステム全体の動作を定義します。
以下はSystem/System.xml内の定義です。

**&lt;System>**

|属性名|説明|
|:-|:-|
|name|ゲーム名|
|noex|０にすると透明の特殊処理を行う。|
|mirror|１にすると正方形化の特殊処理を行う。|
|windowlock|１にするとウインドウサイズが固定される。|

**&lt;Display>**

|属性名|説明|
|:-|:-|
|scale|標準の戦闘画面の大きさ|
|angle|標準の戦闘画面の角度|
|fisheye|画面の視野角|
|backcolor|背景(フォグ)色|
|BillBord|キャラなどのマテリアル|

**&lt;GameData>**

|属性名|説明|
|:-|:-|
|money|ゲームの通貨|
|maxpaty|最大部隊数|
|maxmember|部隊の人数|
|maxstock|最大待機メンバー数|
|empprice|雇用に必要な金額|
|lock|固定メンバー(複数指定可)|

**&lt;Battle>**

|属性名|説明|
|:-|:-|
|maxlev|最大レベル|
|nextexp|レベルアップしにくさ|
|combo|コンボ攻撃力増加率|
|soul|ソウルブレイズ係数|
|skilllev|最大スキルレベル|
|minscale|画面縮小最小値|
|maxscale|画面拡大最大値|
|patymove|戦闘中の移動モード|個人(0)・部隊(1)|

**&lt;Money>**

|属性名|説明|
|:-|:-|
|user|味方損害金額|
|enemy|敵撃破金額|
|neutral|敵撃破金額|

**&lt;Range>**

|属性名|説明|
|:-|:-|
|batin|戦闘突入距離|
|batkeep|戦闘継続距離|
|escape|回復開始距離|
|runmax|逃げ最大距離|
|formation|フォーメーション幅|
|tactics|従軍距離|

**&lt;BraveRate>**

|属性名|説明|
|:-|:-|
|up|敵撃破時の士気上昇値|
|down|味方死亡時の士気減少値|
|dleader|リーダー死亡時の士気減少値|

**&lt;Window>**

|属性名|説明|
|:-|:-|
|msgwait|メッセージ表示時のクリック禁止時間|
|File|ウインドウテクスチャ|

**&lt;World>**

|属性名|説明|
|:-|:-|
|speed|全体マップ移動速度|
|main|全体表示キャラ|
|charascale|表示キャラ大きさ|
|movingzoom|移動時の画面サイズ|
|maxzoom|最大画面サイズ|
|minzoom|最小画面サイズ|

**&lt;Item>**

|属性名|説明|
|:-|:-|
|wepon|標準装備武器|
|pow|能力アップアイテム|
