# 萌え声AIを作りましょう 音声言語モデル入門【C109】

<!-- ### レビューの流れ

@keito0tada が章ごとに PR（Pull Request）を作成してくれました。以下の手順でレビューと修正を行ってください。

<img src="chaps/image/prScrShot.png" width="300" alt="章ごとのPR一覧">

#### 1行以内に収まる軽微な修正の場合

GitHubのSuggestion機能を使うと、1行程度の修正を素早くCommitできます。

1. 修正したい行の左側に表示される `+` ボタンをクリックします。

   <img src="chaps/image/conversationの作り方1.jpg" width="300" alt="コメントを追加したい行のプラスボタンを押す画面">

2. 入力欄の **Suggestion** 機能を使って修正案を入力・投稿すると、後から簡単に Commit して反映できます。

   <img src="chaps/image/Conversationの作り方2.jpg" width="300" alt="Suggestion欄に修正案を入力する画面">

#### より大掛かりな修正が必要な場合

図の追加や文章構成の大幅な見直しなど、複数行にわたる修正が必要な場合は、該当する PR のブランチに対して直接新しい Commit を追加してください。 -->
こんにちは、もしくはこんにちわ。こちら、同人誌「萌え声AIを作りましょう 音声言語モデル入門」の公式レポです。

音声言語モデルは言語モデル（そう、あのQwenやLlamaなど）を使って、音声系列の接続を予測することにより、新しく音声を作り出す仕組みです。
近年の音声言語モデルは驚異的なほどの音声クローン能力を有し、例えば、こちらのようなクローンも簡単にできちゃうです：

||出力音声| 
|:---:|:---:|
| 入力（クローン対象） |https://github.com/user-attachments/assets/44a5c41d-318d-4130-a174-03c9103a9579|  
| 出力|https://github.com/user-attachments/assets/7c6f70e8-e585-4602-b628-fa700ab3d5c8|  
| 参考音声（つくよみちゃんの録音） | https://github.com/user-attachments/assets/30a3e775-9cf5-4269-8cb3-41b18b175d02|  

そして、少しだけ芝居もかけられます：
<video controls src="audios/Dio_fish.mp4" title="Title"></video>

本書は言語モデルの基礎から、具体的な音声をトークンにどう変換するのか、言語モデルが音声トークンをどう処理するのかを分かりやすく紹介します。

<p align="center">
  <img src="./chaps/prePrint/preprint_page-0001.jpg" width="24%" />
  <img src="./chaps/prePrint/preprint_page-0002.jpg" width="24%" />
  <img src="./chaps/prePrint/preprint_page-0003.jpg" width="24%" />
  <img src="./chaps/prePrint/preprint_page-0004.jpg" width="24%" />
</p>

<details>
<summary><strong>一章目はこちら</strong></summary>
<br>
<img src="./chaps/prePrint/preprint_page-0004.jpg"/>
<img src="./chaps/prePrint/preprint_page-0005.jpg"/>
<img src="./chaps/prePrint/preprint_page-0006.jpg"/>
<img src="./chaps/prePrint/preprint_page-0007.jpg"/>
<img src="./chaps/prePrint/preprint_page-0008.jpg"/>
<img src="./chaps/prePrint/preprint_page-0009.jpg"/>
<img src="./chaps/prePrint/preprint_page-0010.jpg"/>
<img src="./chaps/prePrint/preprint_page-0011.jpg"/>

</details>



### 本文目次
| タイトル　 | 下書き | 校正 | 備考 |
|---|:---:|:---:|---|
| [1. 序論](chaps/chap1_intro.md)|  〇| 〇|  |
| [2. Neural Codec：連続から離散へ](chaps/chap2_tokenizer.md) | 〇 |  〇|  |
| [3. 音声言語モデル基礎](chaps/chap3_SLM_fundamental.md) | 〇 | 〇 |  |
| [4. 音声言語モデルの利用とその先の課題](chaps/chap4_responsible_usage.md)| 〇 | 〇 |  |
| [5. 結論](chaps/chap5_conclusion.md) |  〇|  〇|  |


### 謝辞

* [@keito0tada](https://github.com/keito0tada)
* [@TomoyasuOkada](https://github.com/TomoyasuOkada)
* [@shiro010](https://github.com/shiro010)
* [つくよみちゃん](https://tyc.rei-yumesaki.net/)

この作品は、フリー素材キャラクター「つくよみちゃん」の「つくよみちゃんコーパス」及び「つくよみちゃん万能ミニキャラ素材（きばやし様）」を使用しています。つくよみちゃんキャラクターライセンスに基づき公開しています。
```
■原作：夢前黎様
■つくよみちゃん公式サイト⇒https://tyc.rei-yumesaki.net/
```
<img src="chaps/assets/shared/characters/つくよみちゃん/01-26 頑張ります！.png" width="30%"/>
