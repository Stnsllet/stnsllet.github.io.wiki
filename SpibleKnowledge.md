# Spiritual Blade 知見集
(本文中の「システム」等の言葉は基本的にすぴブレのシステムを指します)

## BGMデータ量削減術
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
![Step2](https://github.com/Stnsllet/stnsllet.github.io/wiki/images/step2.png)
![Step3](https://github.com/Stnsllet/stnsllet.github.io/wiki/images/step3.png)
3. 最初の画面でMP3デコードタブを開き、waveにしたいmp3を選び。デコード開始(注意：そもそもすでにwaveファイルならばここは飛ばしてください)
![Step4](https://github.com/Stnsllet/stnsllet.github.io/wiki/images/step4.png)
4. 最初の画面でMP3エンコードタブを開き、 Step3でデコードされ出力されたwaveファイルを選択してエンコードします。
![Step5](https://github.com/Stnsllet/stnsllet.github.io/wiki/images/step5.png)

出力されたファイルが目当てのデータ量が削減されたwaveファイルとなります。

### 簡単な解説
何故データ量が削減されたかというと、実のところ中身はmp3に近い状態(mp3で圧縮された状態)をwaveファイルにした形となっている。  
waveファイルは音声以外のデータがmp3よりも小さいはずなのでファイルによってはmp3の時よりもファイルサイズが小さくなるケースもある。  
もちろん音質はそのままである。  
(これを発見する前は仕方なく音質を落としていた)

