# 詳細は[公式サイト](https://tomakura.com/aiink)をご覧ください

# About AIink
AIinkは、ChatGPTとCOEIROINKやVOICEVOXを連携し、好きなキャラクターと音声で会話するソフトウェアです。
<br>※ソフトウェア自体はフリーですが、OpenAIのAPIを利用するため、OpenAIからAPI利用料を請求されます。
<br>1会話(設定714文字・3回話した場合)あたりの費用は$0.02(約3円)ほどです。
<br>(OpenAIアカウント作成時に5ドル分のクレジット(期限3か月)がもらえるため、しばらくは無料で使用できます。[ソース](https://yuryoweb.com/chatgpt-api/#:~:text=%E8%AA%B2%E9%87%91%E5%AF%BE%E8%B1%A1%E3%81%A7%E3%81%99%E3%80%82-,ChatGPT%20API%EF%BC%88gpt%2D3.5%2Dturbo%EF%BC%89%E3%81%AF%E3%80%811%2C000,%E6%96%99%E9%87%91%E3%81%8C%E7%99%BA%E7%94%9F%E3%81%97%E3%81%BE%E3%81%99%E3%80%82))

## できること
AIinkでは、以下のことができます
- COEIROINKとVOICEVOXの好きなキャラクターと話すことができる(※1)
- 音声認識により、実際に声で会話することができる
- キャラクターのふるまいを設定できる
- 会話履歴を保存して、後から会話を継続することができる(※2)
- その他さまざまな機能を制作中

# 動作環境
**現在Windowsのみ対応しています**
- COEIROINKやVOICEVOXが動く環境
- Windows 64Bit (※32Bit環境では動作しません)
- 画面解像度 HD以上

# 使い方
**ダウンロード**  
[Releasesページ](https://github.com/tomakura-aren/Aiink/releases)より、最新のAIink_V〇-〇-〇.zipをダウンロードしてください。

**インストールと実行**  
1. ダウンロードしたzipファイルを適当な場所に置き、解凍してください。(7zipでの解凍が好ましいです)<br>(※Program Files内には置かないでください)
2. COEIROINK･VOICEVOXをダウンロードし、ソフト名のフォルダに解凍してください。
<br><br>(例: COEIROINKフォルダ直下にCOEIROINKのファイルを置く)<br>
![image](https://github.com/tomakura-aren/Aiink/assets/38022277/89b360d1-7490-4e89-b396-40d746a7c289)
<br>VOICEVOXも同じように置きます<br>
**(どちらか片方だけでも動作します)**
3. (COEIROINKのみ)会話したいキャラクターのMYCOEを"AIink/COEIROINK/speaker_info"の中に解凍してください(普段と同じように入れればOKです)

<br>**COEIROINK･VOICEVOX直下にあるrun.exeを、COEIROINKの方はCOE.exe、VOICEVOXの方はVOX.exeに変更してください！でないと動きません！**

<br><br>AIink内の｢AIink.exe｣をダブルクリックして起動してください。<br>｢Windows によって PC が保護されました｣と表示された場合、メッセージ内の｢詳細情報｣をクリックして起動してください。

**設定**
1. 右下にある｢設定を開く｣を押して設定ウィンドウを開きます。
2. 上部にあるラジオボタンから、会話したいキャラクターの使用するアプリを選んでください。
3. ｢OpenAIのAPIキーを入力｣を押し、出てきたウィンドウにAPIキーを入れ、｢Ok｣を押します。
<br>APIキーを作成する方法は[こちらのようなページ](https://note.com/libproc/n/nc777ee0b3bf0)を参照してください。
4. ｢キャラクター設定の編集｣を押してキャラクター設定ウィンドウを開き、自分の名前･キャラクター名･キャラクター設定などを記入してください。
<br><br>(例: ずんだもんと会話したい場合)<br>
![image](https://github.com/tomakura-aren/Aiink/assets/38022277/ba8f0efb-f3c3-4e1f-a535-d69f76d7e071)
<br>｢GPTに教えるキャラクター設定｣の内容により、ChatGPTのふるまいが変わります。自身で考えて記述することも可能ですが、<br>[こちら](https://chatgpt-lab.com/n/n28140f24debe)を参考に作成するとよい結果を得ることができます。
<br><br>話者IDとは、COEIROINKやVOICEVOX内のキャラクター(音声)を識別するための数値のことです。以下の方法で話者IDを確認してください。
<br>  1. AIink内のCOEIROINKまたはVOICEVOXを開き、｢エンジンを起動中｣の表示が消えるまで待つ
<br>  2. リンクをクリックして、一覧を表示します。[COEIROINKはここをクリック](http://localhost:50031/speakers)・[VOICEVOX](http://localhost:50021/speakers)
<br>  3. 使用したいキャラクター･スタイルの話者IDを探します
<br><br>  (例: VOICEVOX)
  ![image](https://github.com/tomakura-aren/Aiink/assets/38022277/6d5a3fc0-7f17-44d1-82f8-f1754d1e0a15)
  <br>この中から探す。F12で開発者ツールを開き、ソースからSpeakersを選択すると、見やすいものが出てくる<br>
  ![image](https://github.com/tomakura-aren/Aiink/assets/38022277/fb1b2c76-634b-483c-bedf-ee760ab79aac)
  <br>ずんだもんのノーマルを見てみると、「｢"id": 3」つまり話者IDは3となる<br><br>

<br><br>詳細は[公式サイト](https://tomakura.com/aiink/howtouse)に記載しています。(※制作中)

# ライセンス
AIinkは GPL License の下でリリースされています。詳しくは[LICENSEファイル](https://github.com/tomakura-aren/Aiink/blob/main/LICENSE)を参照してください。

# ガイドライン
AIinkを使用する前に、必ずガイドラインをご覧ください。<br>AIinkのガイドラインは[公式サイト](https://tomakura.com/aiink/guidelines)を参照してください。(※制作中)<br>特に、AIinkを動画などで使用する場合や、コードの修正･再配布する場合などは必ず全て理解した上での使用をお願いいたします。

# ご支援お待ちしております
**[pixivFANBOX](https://tomakura.fanbox.cc/)**
<br>月500円でベータ版の試用ができます！

# 脚注
(※1): COEIROINKやVOICEVOXのキャラクターを使用する場合は、必ず各キャラクターの規約を確認してください。AIinkのガイドラインをご覧ください。
<br>(※2): この機能は開発中です。リリースまでしばらくお待ちください。