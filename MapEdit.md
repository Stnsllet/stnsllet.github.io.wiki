# Mapエディット機能
Ｍａｐのエディットを行うにはエディットモードに変更します。  
各XMLファイルの中身はこのページの下に記しておきます。コピーしてお使いください。  
ただし動作環境は未改造のSpiritual Bladeを想定しています。  

NewLandEdit.xml ファイルをゲームにドラッグすると
新しいマップをエディットできます。
(ファイル名は Land/NewLandMap.lnd になります)
ファイル内にNewLandMap/40/40/48/48と書いてあります。
これを変更するとマップの大きさなどを変えることができます。
40|マップの大きさ、48|1チップあたりの大きさ

LandEdit.xml ファイルをゲームにドラッグすると
現在表示中のマップをエディットできます。
(戦闘マップのみ)

ワールドマップも同じファイル形式ですので、
コピーして作ることができます。

Info.xml ファイルをゲームにドラッグすると
座標を確認できます。

エディットウインドウのマップチップをクリックし、
マップをクリックするとチップを配置できます。
Shiftキーを押しながらホイールを動かすと、高さを変更できます。 
エディタウインドウのコマンドの意味は次の通りです。

|コマンド|意味|
|:-:|:--|
|SV|ファイルを保存します|
|LD|ファイルを読み出します|
|HI|高さ揃えモードにします<br/>※基準となる高さでマウスを押し、押したままドラッグしてください。|
|PA|塗りつぶしモードにします|
|RH|マップをデコボコにします|

## NewLandEdit.xml
```xml
<?xml version="1.0" encoding="shift_jis" ?>

<Event>
	<Mode mode="none"/>
	<Mode mode="battle"/>
	<Land path="NewLandMap/40/40/48/48"/>
	<LoadEvent path="EditTool/LandEdit.xml"/>
</Event>

```
## LandEdit.xml
```xml
<?xml version="1.0" encoding="shift_jis" ?>

<List>
	<Command com="landedit/edit"/>

	<Window name="LandEditCom" title="LandEdit" x="100" y="100" w="256" h="256">
		<Plane name="SV" x="8" y="8" com="landedit/save"/>
		<Plane name="LD" x="40" y="8" com="landedit/load"/>
		<Plane name="HI" x="72" y="8" com="landedit/hight"/>
		<Plane name="PA" x="104" y="8" com="landedit/paint"/>
		<Plane name="RH" x="136" y="8" com="landedit/rndhight/50/200"/>
		<Plane x="8" y="32" com="landedit/chip/1" tex="Tex/Land/heichi.png"/>
		<Plane x="40" y="32" com="landedit/chip/2" tex="Tex/Land/arechi.png"/>
		<Plane x="72" y="32" com="landedit/chip/3" tex="Tex/Land/mizu.png"/>
		<Plane x="104" y="32" com="landedit/chip/4" tex="Tex/Land/numa.png"/>
		<Plane x="136" y="32" com="landedit/chip/5" tex="Tex/Land/mori.png"/>
		<Plane x="168" y="32" com="landedit/chip/6" tex="Tex/Land/suna.png"/>
		<Plane x="200" y="32" com="landedit/chip/7" tex="Tex/Land/michi.png"/>
		<Plane x="8" y="64" com="landedit/chip/8" tex="Tex/Land/snow.png"/>
	</Window>

	<Command com="window/show/Infomation"/>
	<LoadEvent path="EditTool/ShowLandMap.xml"/>
</List>
```
## Info.xml
```xml
<?xml version="1.0" encoding="shift_jis" ?>

<Event>
	<Command com="window/show/Infomation"/>
</Event>

```