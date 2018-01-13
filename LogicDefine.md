<details>
<summary>ページショートカット</summary>
* [ActOk](#ActOk) - 行動可能かチェックする  
* [Action](#Action) - 行動させる  
* [CharaInfo](#CharaInfo) - キャラクタ情報の取得  
* [Choice](#Choice) - 一つだけ実行する  
* [Default](#Default) - デフォルトのロジックを実行  
* [Eval](#Eval) - 指定関数実行  
* [Event](#Event) - イベント実行  
* [ExtraAttack](#ExtraAttack) - 特殊武器による攻撃  
* [Function](#Function) - 関数実行  
* [Hp](#Hp) - ＨＰチェック  
* [Mp](#Mp) - ＭＰチェック  
* [InBattle](#InBattle) - 戦闘チェック  
* [Job](#Job) - 常に実行  
* [Once](#Once) - 一度だけ実行  
* [Range](#Range) - 距離チェック  
* [Script](#Script) - スクリプト  
* [State](#State) - 状態チェック  
* [Trigger](#Trigger) - 何かが起こると、実行  
</details>
## <a name="ActOk"> &lt;ActOk> </a>
**行動可能かチェックする**


```xml
<ActOk>
　　コマンド
　　・・・
</ActOk>
```

| 属性 | 説明 |
|:-|:-|

キャラクタが攻撃可能になっていると内部コマンドを実行する。

## <a name="Action"> &lt;Action> </a>
**行動させる**


```xml
<Action type="種類" waza="必殺技名">
　　コマンド
　　・・・
</Action>
```

| 属性 | 説明 |
|:-|:-|
| type | attack・・・現在の武器で攻撃<br>stop・・・キャンセル<br>special・・・必殺技<br>recover・・・回復開始<br>dead・・・即死<br> |  
| waza | typeがspecialだった場合の技名 |  

実行できたら内部コマンドを実行する。
行動間隔や必殺技使用回数などの制限を受けない。

## <a name="CharaInfo"> &lt;CharaInfo> </a>
**キャラクタ情報の取得**


```xml
<CharaInfo func="関数名" base="基本情報">
　　コマンド
　　・・・
</CharaInfo>
```

| 属性 | 説明 |
|:-|:-|
| func | データを渡す関数名 |  
| base | データ名(複数指定可能、値はコマンドparam/memberを参照)。 |  

関数型コマンド。baseは基本能力値(装備・リーダー補正なしの状態)の情報。
関数の戻り値がtrue、もしくは文字列をコマンドとして実行した結果がOKならば内部コマンドを実行する。

## <a name="Choice"> &lt;Choice> </a>
**一つだけ実行する**


```xml
<Choice>
　　コマンド
　　・・・
</Choice>
```

| 属性 | 説明 |
|:-|:-|

内部コマンドを上から順に実行していき、
実行できたら停止する。

## <a name="Default"> &lt;Default> </a>
**デフォルトのロジックを実行**


```xml
<Default/>
```

| 属性 | 説明 |
|:-|:-|

通常のロジックを実行する。

## <a name="Eval"> &lt;Eval> </a>
**指定関数実行**


```xml
<Eval func="関数">
　　コマンド
　　・・・
</Eval>
```

| 属性 | 説明 |
|:-|:-|
| func | 関数として評価される式 |  

関数型コマンド。
関数の戻り値がtrue、もしくは文字列をコマンドとして実行した結果がOKならば内部コマンドを実行する。

## <a name="Event"> &lt;Event> </a>
**イベント実行**


```xml
<Event>
　　イベント
　　・・・
</Event>
```

| 属性 | 説明 |
|:-|:-|

内部をイベントとして実行。
この内部であればパラメータも指定可能。

## <a name="ExtraAttack"> &lt;ExtraAttack> </a>
**特殊武器による攻撃**


```xml
<ExtraAttack wep="武器アイテムID">
　　コマンド
　　・・・
</ExtraAttack>
```

| 属性 | 説明 |
|:-|:-|
| wep | 武器として使用するアイテムＩＤ |  

装備していない武器で一時的に攻撃する。
攻撃したら内部コマンドを実行。

## <a name="Function"> &lt;Function> </a>
**関数実行**


```xml
<Function name="関数名" data="データ" params="パラメータ">
　　コマンド
　　・・・
</Function>
```

| 属性 | 説明 |
|:-|:-|
| data | 引数として使用するデータ(複数指定可能)。<br>id・・・キャラクタのバトル中ＩＤ<br>name・・・キャラクタの名前ＩＤ<br>army・・・軍隊名ＩＤ<br>time・・・ゲームの内部時間(1/1000秒単位) |  
| params | 引数として使用するパラメータ(複数指定可能)。 |  

関数型コマンド。dataとparamsを両方指定した場合はdataが先頭部分の引数になる。
関数の戻り値がtrue、もしくは文字列をコマンドとして実行した結果がOKならば内部コマンドを実行する。

## <a name="Hp"> &lt;Hp> </a>
**ＨＰチェック**


```xml
<Hp p="割合">
　　コマンド
　　・・・
</Hp>
```

| 属性 | 説明 |
|:-|:-|
| p | hpの% |  
| rev | 条件反転 |  

Hpがp%以下になると内部コマンド実行。
	revが1の場合はMpがp%より大きくなると内部コマンド実行。

## <a name="Mp"> &lt;Mp> </a>
**ＭＰチェック**


```xml
<Mp p="割合">
　　コマンド
　　・・・
</Mp>
```

| 属性 | 説明 |
|:-|:-|
| p | mpの% |  
| rev | 条件反転 |  

Mpがp%以下になると内部コマンド実行。
	revが1の場合はMpがp%より大きくなると内部コマンド実行。

## <a name="InBattle"> &lt;InBattle> </a>
**戦闘チェック**


```xml
<InBattle>
　　コマンド
　　・・・
</InBattle>
```

| 属性 | 説明 |
|:-|:-|

戦闘中であれば内部コマンド実行。

## <a name="Job"> &lt;Job> </a>
**常に実行**


```xml
<Job>
　　コマンド
　　・・・
</Job>
```

| 属性 | 説明 |
|:-|:-|

常に内部コマンドを実行する。

## <a name="Once"> &lt;Once> </a>
**一度だけ実行**


```xml
<Once>
　　コマンド
　　・・・
</Once>
```

| 属性 | 説明 |
|:-|:-|

内部コマンドを実行する。実行に成功するとそのコマンドは消える。

## <a name="Range"> &lt;Range> </a>
**距離チェック**


```xml
<Range enemy="距離" hit="1">
　　コマンド
　　・・・
</Range>
```

| 属性 | 説明 |
|:-|:-|
| data | 距離をチェックして実行する。<br>enemy・・・敵との距離がこの値以下なら実行<br>hit・・・1に設定すると、現在使用中の<br>　　武器が届く範囲をチェックして実行。 |  

複数の武器を持っていると、現在使用中の武器が変わることに注意。

## <a name="Script"> &lt;Script> </a>
**スクリプト**


```xml
<Script lang="言語">
スクリプト・・・
</Script>
```

| 属性 | 説明 |
|:-|:-|
| lang | 使用する言語。JavaScript・VBScriptなど。 |  

関数系コマンドで使用するスクリプトを定義する。

## <a name="State"> &lt;State> </a>
**状態チェック**


```xml
<State act="状態" special="必殺技名">
　　コマンド
　　・・・
</State>
```

| 属性 | 説明 |
|:-|:-|
| act | チェックする状態。詳細はイベントのState参照。 |  
| special | チェックする技名。 |  

イベントと違い、hp・mpはチェックできない。

## <a name="Trigger"> &lt;Trigger> </a>
**何かが起こると、実行**


```xml
<Trigger type="トリガ">
　　コマンド
　　・・・
</State>
```

| 属性 | 説明 |
|:-|:-|
| type | チェックする状態。<br>dead・・・死亡時<br>levup・・・レベルアップ時<br>avoid・・・アヴォイド発動時<br>counter・・・カウンター発動時<br>antimagic・・・アンチマジック(魔消魂)発動時<br>revive・・・復活時<br>potion・・・ポーション使用時 |  

特定のことが起こった瞬間、内部コマンドを実行する。

