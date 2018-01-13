# Spiritual Blade 知見集
(本文中の「システム」等の言葉は基本的にすぴブレのシステムを指します)

## BGMデータ量削減術
Waveファイルを小さくして使いやすくする。
<details>
<summary>展開</summary>

システム上、音楽を流したいのならばmidi、もしくはwaveファイルしか流すことができません。  
しかしwaveファイルをそのまま使うと一曲辺りのサイズが大きくなってしまうという問題点を抱えています。

そこでBGMデータ量圧縮術を使うことにより、通常のwaveよりも小さいサイズのwaveファイルを作り、ゲーム中で再生できるようになります。  
(私の中では多分二番目くらいに革命的な発見だと思います。)

### 必要なもの
*午後のこーだ
懐かし(?)のエンコードソフトです。

### 手順
1. 起動する
2. メニューより設定を開き、MP3出力設定タブから出力するファイルの形式をWAVE形式にする。
![Step2](wiki/images/step2.png)
![Step3](wiki/images/step3.png)
3. 最初の画面でMP3デコードタブを開き、waveにしたいmp3を選び。デコード開始(注意：そもそもすでにwaveファイルならばここは飛ばしてください)
![Step4](wiki/images/step4.png)
4. 最初の画面でMP3エンコードタブを開き、 Step3でデコードされ出力されたwaveファイルを選択してエンコードします。
![Step5](wiki/images/step5.png)

出力されたファイルが目当てのデータ量が削減されたwaveファイルとなります。

### 簡単な解説
何故データ量が削減されたかというと、実のところ中身はmp3に近い状態(mp3で圧縮された状態)をwaveファイルにした形となっている。  
waveファイルは音声以外のデータがmp3よりも小さいはずなのでファイルによってはmp3の時よりもファイルサイズが小さくなるケースもある。  
もちろん音質はそのままである。  
(これを発見する前は仕方なく音質を落としていた)

</details>

## できること、できないこと
すぴブレのシステムの限界を知る。
<details>
<summary>展開</summary>

以下の文章中に出てくる記号の意味を示しておきます。 　

|記号|可否|
|:-:|:-:|
|<font color="Red">×</font>|どうやっても不可能|
|<font color="LightGreen">▲</font>|要検証|
|<font color="Cyan">●</font>|可能である可能性が高い|
|<font color="Yellow">★</font>|検証済み・かつ有用|

### 入力関係
|事象|可否|
|:-|:-:|
|マウスカーソルの位置(X/Y/Z)の確保|<font color="Red">×</font>|
|マウスクリックイベント|<font color="Red">×</font>|
|キー押しっぱなしイベント|<font color="Red">×</font>|
|文字入力|<font color="Cyan">●</font>|
|矢印キー|<font color="Cyan">●</font>|
|コントロール・シフトキー無効化|<font color="Cyan">●</font>|

### XML関係
|事象|可否|
|:-|:-:|
|マルチバイト-Unicode|<font color="Red">×</font>|
|ドラッグドロップ禁止|<font color="Yellow">★</font>|
|アーカイブ・暗号化|<font color="Red">×</font>|
|XMLからのHTML出力|<font color="LightGreen">▲</font>|
|XSLT|<font color="Yellow">★</font>|
|LIST・MAP構造の実装|<font color="Yellow">★</font>|

### アイテム関係
|事象|可否|
|:-|:-:|
|id30001以上|<font color="Red">×</font>|
|アイテムを一個単位で操作|<font color="Yellow">★</font>|
|アイテムを100以上所持|<font color="LightGreen">▲</font>|

### 音楽関係
|事象|可否|
|:-|:-:|
|MP3・Ogg|<font color="Red">×</font>|
|ループ|<font color="Yellow">★</font>|
|二重再生|<font color="LightGreen">▲</font>|

### イベント関係
|事象|可否|
|:-|:-:|
|りべいす風メッセージウィンドウ|<font color="LightGreen">▲</font>|

### バトル関係
|事象|可否|
|:-|:-:|
|部隊にいる全キャラの情報取得|<font color="Cyan">●</font>|
|りべいす風部隊移動|<font color="Red">×</font>|
|キャラ間の距離測定|<font color="Cyan">●</font>|
|部隊ワープ|<font color="LightGreen">▲</font>|
|ロジックでJavascript以外|<font color="Red">×</font>|

### その他
|事象|可否|
|:-|:-:|
|&lt;Powered>の&lt;Tag>のcol指定にパラメータ指定|<font color="LightGreen">▲</font>|
|ファイル書き込み＆読み込み|<font color="Red">×</font>|

</details>

## 描写にまつわる解説
すぴブレの画像表示は使用しているパソコンによって描写方法が変わります。  
特にIntel HD 4000等のオンボードビデオチップでは正常に表示されません。  
Radeon系は分かりませんがGeForce系ならば正常に表示されるはずです。  

## キャラステータス計算
ある意味一番大事？
<details>
<summary>展開</summary>

### 計算に用いられるパラメータ
下にあるようなキャラデータとジョブデータがあったとします。  
計算に必要なのは PasonのGrowとParam, JobのGrowです。  
ここでPasonのGrowはP-Grow, JobのGrowはJ-Growとしておきます。

```xml
<PasonData>
	<Pason name="chara" str="キャラ" help="=)">
		<Grow hp="135" mp="120" atc="145" def="135" mag="105" spd="120"/>
		<Param hp="140" mp="120" atc="140" def="130" mag="105" spd="110" mov="105"/>
	</Pason>
</PasonData>

<JobData>
	<Job name="human" str="人間" help="=)">
		<Grow hp="125" mp="100" atc="140" def="100" mag="105" spd="150"/>
	</Job>
</JobData>
```

### 計算式
まずは計算式です。  
途中で小数点が発生しますが、

係数XはHPMPとATCDEFMAGSPDで異なります  
HPMPの場合  
係数X ＝  0.02  
ATCDEFMAGSPDの場合  
係数X ＝  0.01  

乱数　＝ 1.05 ～ 0.995


基礎パラメータ ＝ Param * 0.4  
成長パラメータ ＝ P-Grow * J-Grow * 0.03 * 係数X * (レベル + 2)

パラメータ(int)＝ 成長パラメータ * (レベル + 2) + 基礎パラメータ * 乱数

### いざ計算
上記のキャラクターをレベル20で生成するケースを計算してみます。  
求めるのはとりあえずHPです。  

基礎パラメータ ＝ 140 * 0.4 = 56
成長パラメータ ＝ 135 * 125 * 0.03 * 0.02 = 10.125

パラメータ　　 ＝ 10.125 * (20 + 2) + 56 = 278 (小数点切り捨て)  

最大値 = 278 * 1.05　= 292 (小数点切り上げ)  
最小値 = 278 * 0.995 = 277 (小数点切り上げ)   

キャラのHPは277から292の間になると思います。

</details>