# データファイル

以下のファイルはゲームに登場するアイテムや
登場人物を定義するファイルです。

## アイテム定義ファイル

アイテム定義ファイルはアイテムを定義します。  
&lt;File> アイテムテクスチャの定義  
&lt;ItemFile> path アイテムファイルへのパス   

```xml
<Item id="0" type="種類" str="名前" help="説明">
    <Data atc="0" def="0" mag="0" spd="0" len="0" rare="0" mtype="飛び道具" ex="その他" tex="テクスチャ" pow="攻撃力" count="発射数"/>
    <Skill name="スキル名" level="レベル"/>
    <Skill/>
    ・・・
</Item>
```

|属性名|説明|
|:-|:-|
|id|アイテム番号(30000まで)|
|type|種類(TypeName.xmlに定義)|
|str|アイテム名|
|help|説明|
|atc|攻撃力|
|def|防御力|
|mag|魔力|
|spd|行動速度|
|len|射程距離|
|pow|攻撃力(デフォルト1)|
|count|連続攻撃系の発射数(デフォルト1)|
|rare|１にすると貴重品|
|mtype|飛び道具の種類|
|ex|sw/種類 にすると防具も武器扱い<br/>ch/アイテム番号 にすると他の武器効果追加<br/>pow/種類/効果量 にすると成長アイテム<br/>種類はlev,hp,mp,atc,def,mag,spd<br/>class/必要レベル でデフォルトのクラスにランクアップ<br/>class/必要レベル/次のクラス で特定クラスにランクアップ<br/>class/必要レベル/番号 でnextの番号指定(1がデフォルト2が二番目)<br/>skill/スキル名/レベル にするとスキル習得アイテム|
|Skill|付いているスキル・４種類まで|

# 人物定義ファイル

人物定義ファイルは人物を定義します。

&lt;File> ファイルへのパス

```xml
<Pason name="ＩＤ" str="名前" help="説明">
    <Grow  hp="100" mp="100" atc="100" def="100" mag="100" spd="100"/>
    <Param hp="100" mp="100" atc="100" def="100" mag="100" spd="100" mov="100"/>
    <Ex tex="テクスチャ" news="情報名" equip="追加装備" job="雇用時のクラス" empeq="雇用時の装備" emprate="雇用金倍率" logic="ロジック" defwep="標準武器"/>
    <Skill lev="習得レベル" name="スキル名"/>
    <Skill/>
    ・・・
</Pason>
```

|属性名|説明|
|:-|:-|
|name|名前ＩＤ(半角15文字まで)|
|str|キャラ名前|
|help|説明|
|Grow|成長率|
|Param|初期能力|
|tex|表示テクスチャ|
|news|情報(Newsウインドウと同じ)|
|equip|装備できるアイテムの種類追加|
|job|雇用時の初期クラス|
|empeq|雇用時に装備しているアイテム(複数指定可)|
|emprate|雇用に必要な金額倍率(2.0だと二倍)|
|logic|バトルAIのロジック名|
|defwep|特別武器アイテム(複数指定可)|
|Skill|習得スキル|


# クラス定義ファイル

クラス定義ファイルはクラスを定義します。

```xml
<Job name="ID" str="名前" help="説明">
    <Grow hp="100" mp="100" atc="100" def="100" mag="100" spd="100"/>
    <Battle tex="テクスチャ" mov="移動タイプ" type="戦闘タイプ" weprnd="確率"/>
    <Ex type="装備の種類" next="ランクアップクラス" logic="ロジック" defwep="標準武器"/>
    <Skill lev="習得レベル" name="スキル名"/>
    <Skill/>
    ・・・
</Job>
```

|属性名|説明|
|:-|:-|
|name|名前ＩＤ(半角15文字まで)|
|str|クラス名前|
|help|説明|
|Grow|成長率|
|tex|表示テクスチャ|
|weprnd|武器ランダム選択率(0～100)|
|mov|移動タイプ(MovType.xmlに定義)|
|type|戦闘タイプ<br/>nobat : 戦闘・移動しない<br/>block : キャラクタを通さない・戦闘・移動しない<br/>nomove : 移動しない<br/>raging : 回復しない<br/>escape : 逃げる|
|type|装備できるアイテム|
|next|ランクアップしたときのクラス(複数指定可)|
|logic|バトルAIのロジック名|
|defwep|特別武器アイテム(複数指定可)|
|Skill|習得スキル|

初期能力は<Pason>で、成長率は<Pason>×<Job>で決まる  
スキルは一人８種類まで習得可能

特別武器を指定すると、何も装備しなくても魔法などが使える。(例：defwep="3003")  
特別武器に指定したアイテムのパラメータ・スキルは適用されない。

