# 飛び道具の作成

自分で作成した飛び道具をゲームに追加できます。必殺技も可能。
System/AttackObj.xml に追加します。  

追加するにはファイルに<EX/>タグを追加します。  
<Obj/>はシステムが使っているタグですmp以外は変更しないでください。

各属性は以下のようになっています。  
|name|名前|  
|:-|:-|  
|type|simple：直線状に飛びます<br>arrow：放物線に飛びます<br>burst：味方を巻き込まない<br>chain：部隊全員で攻撃<br>memhit：部下の数だけ攻撃<br>homing：敵を追尾します<br>spread：自分中心に広がる<br>field：広がり、一定ヒットまで留まる<br>liner：直線状に貫く<br>circle：回転しながら広がる<br>bit：回転して守る<br>allhit：周囲全てに攻撃<br>rndhit：ランダムに複数攻撃<br>mow：周囲をなぎ払う攻撃<br>around：周囲全体に攻撃|  
|speed|一秒あたりの移動ドット数|  
|range|当たり判定の大きさ|  
|count|攻撃回数指定。rndhitのみ有効。|  
|mp|基準消費ＭＰ|  
|poly|ポリゴン名|  
|wave|発射時効果音|  
|mag|0：通常攻撃<br>1：魔法攻撃|  
|knock|吹き飛ばし効果|  
|shake|よろめき時間<br>rndhit時は発射間隔|  
|failhit|味方に当たる|   
|ex|その他|  

子の要素を作ると、当たり判定時に子の飛び道具が発生します。   
ダメージは最後の要素の時に発生します。

## サンプル

### 炎の魔法と同じ
```xml
<Ex name="z" type="simple" speed="450" range="8" mp="5" poly="fire" wave="fire" mag="1" knock="2" shake="500" failhit="1"/>
```

### 爆裂の魔法と同じ
```xml
<Ex name="z2" type="burst" speed="230" range="64" mp="15" poly="bomb" wave="bomb">
    <Ex name="c" type="spread" speed="450" range="64" mp="0" poly="heat" wave="fire" mag="1" knock="2" shake="200" failhit="1"/>
</Ex>
```

### 追尾して爆裂にブラストエッジ
```xml
<Ex name="z3" type="homing" speed="450" range="64" mp="15" poly="fire" wave="fire">
    <Ex name="b_edge" range="64"/>
</Ex>
```

### きらきらビーストシュート
```xml
<Ex name="beastshot_ster" type="liner" speed="450" range="48" mp="20" poly="beast" wave="fire" knock="2" shake="500">
    <Ex name="s"/>
</Ex>
```

### やけくそファイア(Itemにcountの指定が必要)
```xml
<Ex name="rz" type="rndhit" speed="100" mp="20" shake="200">
    <Ex name="f"/>
</Ex>
```

### アローレインに似ている
```xml
<Ex name="a_rain_fake" type="around" range="40" mp="20" wave="suka">
    <Ex name="a"/>
</Ex>
```

### 攻撃型ヒーリングミスト(exは攻撃間隔)
```xml
<Ex name="healmist_dmg" type="field" speed="450" mp="0" poly="heat" wave="fire" mag="1" knock="2" shake="200" failhit="0" ex="1000"/>
```

### フレイムビット(数固定)
```xml
<Ex name="framebit" type="bit" mp="0" poly="blaze" wave="fire" mag="1" range="64" knock="8" shake="200" failhit="0" ex="count/3"/>
```

### フレイムビット(時間固定)
```xml
<Ex name="framebit" type="bit" mp="0" poly="blaze" wave="fire" mag="1" range="64" knock="8" shake="200" failhit="0" ex="time/3000"/>
```

### デスシックルもどき
```xml
<Ex name="sickle_fake" type="mow" mp="0" poly="sickle" wave="fire" knock="5" shake="200" failhit="0" ex="-1.0/2.0"/>
```

## exについて

属性exはtypeによりその内容が異なります。
|type |効果|  
|:-|:-|  
|field|効果時間。<br>1000だとcount×1秒効果が持続する|  
|allhit|開始角度/効果範囲。<br>-0.5/1.0だと左から前方の半円を攻撃する。<br>何も指定しないと-1.0/2.0になる。|  
|mow|開始角度/効果範囲。<br>-0.5/1.0だと左から前方の半円をなぎ払う。<br>何も指定しないと-1.0/2.0になる。|  
|bit|タイプ/効果。<br>time/1000とするとcountで数が変わり、効果時間は１秒固定。<br>count/3とすると、countで効果時間が変わり、数は３個固定。<br>指定なしはcountで両方変わる。|  

