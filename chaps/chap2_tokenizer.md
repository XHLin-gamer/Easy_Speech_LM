## 「スマホから聞こえる相手の声は、実は本人の声ではない」

めたん：突然だけど、「スマホから聞こえる相手の声は、本人の声そのものではない」って知ってたかしら？

ずんだもん：どういうことなのだ？ しゃべってるのは本人なのだ。

![alt text](assets/chap2_tokenizer/images/電話.png)

つむぎ：電話線にそのまま声を乗せるのは無理じゃん。いったん電気信号に変換すると誤差が出ちゃうってこと。

めたん：その通りよ。声はよりコンパクトな符号に変換されてから送られ、受け取った側でその符号から「合成音声」を作って流しているの。
つまり電話越しに聞こえるのは、あくまで「符号から作り直した声」であって、厳密には「本人によく似た別の声」なのよ。

ずんだもん：確かに、電話の声って音質が悪いのだ。符号化したときに、情報が削られてるからとは知らなかったのだ。でも、「本人じゃない！」って思ったことはないのだ。

めたん：そこが面白いところなのよ。多少音質が落ちても、私たちは本人の声として受け入れてしまうわ。
音楽ならなおさらで、MP3とFLACを聞き分けられる人なんざ、ほとんどいないわよ。

ずんだもん：人間の感覚って、意外と雑魚なのだ。

めたん：そうなのよ。だからこそ多くのコーデックのような、「人間の感覚では気づきにくい情報を削って、データを小さくする」技術が成り立つんだよ。

## ニューラルコーデック (Neural Codec)


ずんだもん：そもそもコーデックってなんなのだ？

![alt text](assets/chap2_tokenizer/images/Codec.svg)

つむぎ：コーデックというのは、データを符号に変換したり、逆にその符号を元のデータに戻したりするための仕組みだよ。
例えばさっき出てきた「MP3」とか「FLAC」は音楽の有名なコーデックだし、画像だと「JPEG」なんかも有名だね～。

めたん：ニューラルコーデックは、深層学習を使ったコーデックのことよ。音声データにおいて、従来の手法とは圧縮性能が桁違いなの。実際に聞き比べてみると実感できるわ。まずはつくよみちゃんの原音から。

<audio controls src="../chaps/assets/chap2_tokenizer/audio/reference_48k.wav" title="Title"></audio>

めたん：次に、ネット通話などでよく使われる「Opus」とニューラルコーデックの「Mimi」を同じデータ量まで落として、聞き比べてみようかしら。まず「Opus」からよ

<audio controls src="../chaps/assets/chap2_tokenizer/audio/opus_2.2k.wav" title="Title"></audio>

ずんだもん：うわ、ガビガビで何を言ってるのか分からないのだ！

めたん：では、同じくらいのビットレートで「Mimi」を使うと……

<!-- TODO: Mimiで圧縮・復元した音声のパスを入れる -->
<audio controls src="../chaps/assets/chap2_tokenizer/audio/qwen3_48k.wav" title="Title"></audio>

ずんだもん：ほとんど元の声と変わらないのだ！ いったいどうやってるのだ？

めたん：実はね、「VQ-VAE」という手法を使って……

つむぎ：はいはいはい！ それって、画像生成でもよく使われる手法だよね！

### VQ-VAE

![alt text](assets/chap2_tokenizer/images/vqvae1.png)

つむぎ：VQ-VAEは、ざっくりVAEのパーツとVQのパーツに分けられるんだよ。まずVAEのほうは、ペアになった2つのモデルでできてるんだ。1つ目のエンコーダーがデータを短いベクトルに変えて、2つ目のデコーダーがベクトルから元のデータに戻すの。これだけでもコーデックと結構似てるよね！

ずんだもん：データを短いベクトルに変えて、そして戻せるのはすごいのだ。

つむぎ：しかも面白いことに、そのベクトルをちょっとずらすと、微妙に違う別のデータが出てくるんだよ。例えば入力が画像だったら、ここのベクトルをいじるだけで、新しい画像が作れちゃうってわけ！

ずんだもん：データを自動でベクトルに変換する、まさにオートエンコーダーなのだ！ それで、その『量子化』っていうのは何なのだ？

つむぎ：「量子化」っていうのは、データをぎゅっと圧縮するために、ベクトルを離散的な「番号」に変えちゃうこと！ さっき、ベクトルをずらしても似たデータになるって言ったじゃん？ どうせ僅差だったら、細かいズレはマジでいらないし、近くに集まるやつらを「代表の1個」にまとめちゃえばよくない？ そうすればパターンが激減できるってワケ！ これがVQね！ちなみに、その代表たちはコードというんだよ。

めたん：説明だけだと分かりにくいので、画像の例でみてみよう。

![alt text](assets/chap2_tokenizer/images/vq_process.png)

つむぎ：MNISTの手書き数字で実際にやってみるね！まず、$28 \times 28$ の画像を $4 \times 4$ の小さなパーツに切り分けるよ。縦7個×横7個で、全部で49個になるね。次に、エンコーダーが各パーツを1本の短いベクトルに変換してもらうね。最後に、そのベクトルを「番号が付けられた代表」のうちいちばん似ているものに置き換えて、その『番号』だけを残すって感じ！

そうすると、$28 \times 28 = 784$ ピクセルの画像が、たった49個の整数で表せちゃうってわけ。番号が画像のパーツを表しているってわけて、何も書かれていない背景のパーツは、全部同じ「22番」になってるでしょ？

ずんだもん：エンコーダーが $4 \times 4$ の画像を4次元のベクトルにいったん圧縮して、一番近い代表の番号を探すのだ。その番号で画像を代用するのだね。

めたん：その代表点たちが、いわば「辞書」の役割を果たしてくれるよ。専門用語では**コードブック**と呼ぶのよ。
VQVAEの仕組みを整理すると、こうなるわよ。

1. エンコーダーが、データを「潜在空間」と呼ばれるベクトルの空間に写す。
2. 潜在空間の中に代表点をいくつか用意して、各ベクトルをいちばん近い代表点に置き換える。その代表点たち全体がコードブックと呼ばれる。
3. デコーダーが、代表点から元のデータを復元する。

このとき潜在空間は「どの代表点にいちばん近いか」で区切られるので、ボロノイ図のような形になるよ。

![alt text](../chaps/assets/chap2_tokenizer/images/ボロノイ.png)

ずんだもん：代表点選びがめちゃくちゃ重要なのだ！ もしそこでしくじったら、元のデータにうまく戻せなくなっちゃうのだ。

めたん：代表点は人力で選ぶ必要なんてないのよ。現代の深層学習モデルは、すべてデータから自動的に学習されないと困るわ。実際に学習を回すとこんな感じになるわよ。

<video controls>
  <source src="../chaps/assets/chap2_tokenizer/learningVqvae.mp4" type="video/mp4">
</video>

ずんだもん：これって、エンコーダーとデコーダーがベクトルたちを良い感じに散らばらせてくれて、コードブックの方がそれらを満遍なくカバーするなのだ！でも、具体的にはどうやって学習するのだ？

めたん：ここからは、実際にPyTorchのコードを見ながら仕組みを確かめてみようか。コードが難しいと感じる方は、考え方だけ拾って読み飛ばしても構わないわよ。

### Encoder & Decoder

つむぎ：ここからも、分かりやすい画像の例で説明するね！ まずはエンコーダーとデコーダーから見ていこう。基本はこんな感じの構造になるよ！

![alt text](assets/chap2_tokenizer/images/encoderAndDecoder.png)

ずんだもん：おおっ、由緒正しい、畳み込みニューラルネットワークの構造なのだ。

めたん：ええ、最新鋭のモデルでも、この部分の構造は昔からあるようなものを流用しているケースがまだ多いのよ

つむぎ：実際にpythonにするとこんな感じだよ！

```python
import torch
import torch.nn as nn
import torch.nn.functional as F

DIM = 4  # 潜在ベクトルの次元数

class VQVAE(nn.Module):
    def __init__(self, latent_dim: int = DIM):
        super().__init__()
        # kernel = stride = 2 → 畳み込みの窓が重ならない
        # 2 層で縦横 1/4 になる（28 → 7）。潜在ベクトル 1 つ => 4×4 ピクセルのパッチ 1 つ
        self.enc = nn.Sequential(
            nn.Conv2d(in_channels=1, out_channels=32, kernel_size=2, stride=2),
            nn.GELU(),
            nn.Conv2d(in_channels=32, out_channels=latent_dim, kernel_size=2, stride=2),
        )

        # エンコーダと対称な構成（7 → 28 に戻す）
        self.dec = nn.Sequential(
            nn.ConvTranspose2d(in_channels=latent_dim, out_channels=32, kernel_size=2, stride=2),
            nn.GELU(),
            nn.ConvTranspose2d(in_channels=32, out_channels=1, kernel_size=2, stride=2),
            nn.Sigmoid(),
        )
```

ずんだもん：昔からのPyTorchの書き方なのだ。懐かしすぎて涙が出ちゃうのだ。

### Vector Quantize

つむぎ：そして、ここからが肝心のVQの部分。エンコーダーが出した潜在ベクトルは、そのままデコーダーに渡すんじゃなくて、いったんコードブックの中で一番近いコードに置き換えてから渡すんだよ！

めたん：まずは、コードブックの定義から始めるわ。潜在空間にいくつの代表点を用意するか、つまり「辞書のサイズ」を決めるのよ。

```python
class VectorQuantizer(nn.Module):
    def __init__(self, codebook_size: int, latent_dim: int):
        super().__init__()
        self.embedding = nn.Embedding(codebook_size, latent_dim)
        nn.init.uniform_(self.embedding.weight, -1 / codebook_size, 1 / codebook_size)
```

つむぎ：そして、一番距離が近いコードをコードブックから引っ張り出す部分を素直に実装すると

```python
class VectorQuantizer(nn.Module):
    def __init__(self, codebook_size: int, latent_dim: int):
        super().__init__()
        self.embedding = nn.Embedding(codebook_size, latent_dim)
        nn.init.uniform_(self.embedding.weight, -1 / codebook_size, 1 / codebook_size)

    def quantize(self, x):
        # 全コードとのユークリッド距離を計算し、最も近いコードを選ぶ
        idx = torch.cdist(x, self.embedding.weight).argmin(-1)
        z = self.embedding.weight[idx]
        # Straight-Through 方式：順伝播では z を使い、逆伝播では勾配を x にそのまま流す
        z_q = x + (z - x).detach()
        return z_q, idx

    def forward(self, x):
        return self.quantize(x)
```

つむぎ：結構シンプルなコードだね。

めたん：ええ。初期化関数でコードブックを定義し、`quantize` 関数でいちばん距離が近いコードを探して、その値とIDを返すだけだわ。適当な乱数を入れて可視化すると、こんな感じになるの。

```python
vq = VectorQuantizer(codebook_size=8, latent_dim=2)
rand = torch.rand((1, 2))
```

![alt text](assets/chap2_tokenizer/images/vq_voronoi.png)

ずんだもん：あの変な式はなんなのだ？ `.detach()` って書いてあるのだ。

つむぎ：あれはね、一番小さい値を探す操作、つまりargminは微分できないのよ。これなしじゃ、勾配がここで途切れちゃうんだよ！

めたん：深層学習では、モデル全体で連鎖律によって勾配を計算してパラメータを更新する必要があるのよ。もし途中で勾配が途切れてしまうと、エンコーダー側が学習できなくなってしまうわ。

つむぎ：だから、この「最小値を探す」操作を無視して、勾配をそのまま通り抜けさせるやり方がストレートスルー**Straight-Through**方式だよ。`detach`はその部分を勾配計算から外すって意味なんだ。これを使うと、順伝播の数値はコードブックから選んだzqのままなのに、逆伝播のときだけ勾配が`z_q`から`z`へショートカットしてつながるんだよ！

| 通り抜けない | 通り抜ける |
| :---: | :---: |
| ![alt text](assets/chap2_tokenizer/images/non-ste_page-0001.jpg) | ![alt text](assets/chap2_tokenizer/images/ste_page-0001.jpg) |

### コードブックの学習方法

つむぎ：これでエンコーダーとデコーダーは学習できるようになったね。でもさ、まだ1つ抜けているもんがあるんだよ。

ずんだもん：……コードブックの学習なのだ？

つむぎ：正解。 ストレートスルー方式をよく見ると、ショートカットがあるから、勾配が1ミリもコードブックに流れないんだよ！

めたん：そこで、コードブック専用の損失を用意するのよ。それが、次の2つの損失ね。

```python
# 第1項: コードブックをエンコーダ出力に近づける（エンコーダ側は固定）
# 第2項: エンコーダ出力をコードに近づける＝Commitment Loss（コードブック側は固定）
codebook_loss = F.mse_loss(q, z.detach())
commitment_loss = F.mse_loss(z, q.detach())
vq_loss = codebook_loss + BETA * commitment_loss
```

つむぎ：ボロノイ図で言えば、`codebook_loss` は母点を点の集まりの中心へ動かして、`commitment_loss` は点を母点の近くに留めておく役割だよ。両側から歩み寄らせる感じだね。

ずんだもん：ここにも `.detach()` が入ってるのはなんでなのだ？ `F.mse_loss(q, z)`両方のMSEロスだけじゃダメなのだ？

つむぎ：`detach`で片方を定数として固定して2つの項に分けることで、コードブック側の更新とエンコーダー側の更新の強さを `BETA` で別々に調整できるようにしてるんだよ。

ずんだもん：なるほど、片方ずつ引っ張る強さを変えるためなのだ！

#### 完成版

つむぎ：それじゃあ、ここまでの部品を全部組み合わせて、VQ-VAEの完成版を見てみよう。圧縮して送るときに必要な代表点の番号（`idx`）も一緒に返すようにしてあるよ。

```python
# DIM   : 潜在ベクトルの次元数
# CODES : コードブックのサイズ（コード数）
# BETA  : Commitment Loss の重み
DIM, CODES, BETA = 4, 64, 0.25


class VectorQuantizer(nn.Module):
    def __init__(self, codebook_size: int, latent_dim: int, beta: float = BETA):
        super().__init__()
        self.beta = beta
        self.embedding = nn.Embedding(codebook_size, latent_dim)
        nn.init.uniform_(self.embedding.weight, -1 / codebook_size, 1 / codebook_size)

    def quantize(self, z):
        # 全コードとのユークリッド距離を計算し、最も近いコードを選ぶ
        idx = torch.cdist(z, self.embedding.weight).argmin(-1)
        q = self.embedding.weight[idx]

        # 第1項: コードブックをエンコーダ出力に近づける（エンコーダ側は固定）
        # 第2項: エンコーダ出力をコードに近づける＝Commitment Loss（コードブック側は固定）
        codebook_loss = F.mse_loss(q, z.detach())
        commitment_loss = F.mse_loss(z, q.detach())
        vq_loss = codebook_loss + self.beta * commitment_loss

        # Straight-Through 推定：順伝播では q を使い、逆伝播では勾配を z にそのまま流す
        z_q = z + (q - z).detach()
        return z_q, idx, vq_loss

    def forward(self, z):
        return self.quantize(z)


class VQVAE(nn.Module):
    def __init__(self, latent_dim: int = DIM, codebook_size: int = CODES, beta: float = BETA):
        super().__init__()
        # kernel = stride = 2 → 畳み込みの窓が重ならない
        # 2 層で縦横 1/4 になる（28 → 7）。潜在ベクトル 1 つ => 4×4 ピクセルのパッチ 1 つ
        self.enc = nn.Sequential(
            nn.Conv2d(in_channels=1, out_channels=32, kernel_size=2, stride=2),
            nn.GELU(),
            nn.Conv2d(in_channels=32, out_channels=latent_dim, kernel_size=2, stride=2),
        )

        # エンコーダと対称な構成（7 → 28 に戻す）
        self.dec = nn.Sequential(
            nn.ConvTranspose2d(in_channels=latent_dim, out_channels=32, kernel_size=2, stride=2),
            nn.GELU(),
            nn.ConvTranspose2d(in_channels=32, out_channels=1, kernel_size=2, stride=2),
            nn.Sigmoid(),
        )

        self.latent_dim = latent_dim
        self.quantizer = VectorQuantizer(codebook_size, latent_dim, beta)

    def encode(self, x):
        """
        x: (B, 1, 28, 28)
        戻り値: z_q     (B*7*7, DIM) 量子化後の潜在ベクトル
                idx     (B*7*7,)     各ベクトルに最も近いコード番号
                vq_loss ()           VQ損失
        """
        z_raw = self.enc(x)  # (B, DIM, 7, 7)
        # チャネル（＝潜在次元）を最後に移し、位置ごとのベクトルをすべて1行に並べる
        z = z_raw.permute(0, 2, 3, 1).reshape(-1, self.latent_dim)
        return self.quantizer(z)

    def decode(self, z_q):
        return self.dec(z_q)

    def forward(self, x):
        z_q, idx, vq_loss = self.encode(x)
        # (B*7*7, DIM) → (B, DIM, 7, 7) に戻してデコーダへ
        z_q = z_q.view(len(x), 7, 7, self.latent_dim).permute(0, 3, 1, 2)
        return self.decode(z_q), vq_loss, idx
```

つむぎ：完璧！

めたん：ちなみに、音声でも仕組みは同じなのよ。畳み込み計算の計算が一次元になり、画像のパッチの代わりに『1秒あたり数十個のフレーム』が並ぶだけね。

### MioCodecで実際に試してみよう

![alt text](assets/chap2_tokenizer/images/MioCodec.png)

めたん：それでは、実際の音声用コーデック『MioCodec』を使って、簡単に実験してみるわ。音声を離散トークンに変換するモデルなのだけれど、話者の声質やアイデンティティを、トークンとは別のベクトルとして取り出す仕組みになっているのよ

つむぎ：『何を話すか』と『誰の声で話すか』を分けるってことだね。 発想は納得だけど、話者の特徴って、たった1本のベクトルで表現しきれるもんなの？

めたん：正直なところ、細かいニュアンスまでは表現しきれない部分もあるわ。けれど、実用上は十分な性能が出るのよ。実際に聞いてみないとわからないから、例えば先ほどのつくよみちゃんの音声を入力してみるわ

<audio controls src="mio_original.wav" title="Title"></audio>

めたん：すると、このようなトークン列に変換されるわ。

```python
tensor([ 2041, 9600, 204, 11282, 1787, ...(全173個)..., 7550], device='cuda:0')
```

めたん：この音声は長さが6.91秒で、コーデックのフレームレートは25ヘルツ、つまり1秒あたり25トークンだから、合計173個のトークンになるのよ。このトークンと、つくよみちゃんの声の特徴ベクトルを合わせて再構築した音声がこちらね。

<audio controls src="mio_reconstructed.wav" title="Title"></audio>

ずんだもん：たった173個の数字から、ちゃんと元の声に戻ってるのだ！

めたん：そして面白いのはここからよ。このトークンが表しているのは主に「何を話しているか」という内容なの。つまり、トークンはそのままにして、別の話者の特徴ベクトルだけを入れ替えることもできるわ。例えば、こちらのひろゆきさんの参考音声から声の特徴ベクトルを取り出して入れ替えると……

| 参考音声ひろゆき | ひろゆきの声のつくよみちゃん |
| :---: |  :---: |
|<audio controls src="hiroyuki.wav" title="Title"></audio> | <audio controls src="tsukuyomi_hiroyuki.wav" title="Title"></audio>|

ずんだもん：おおっ、ひろゆきがつくよみちゃんの真似をしているみたいなのだ！

めたん：さらに、この仕組みは言語をまたいで使うこともできるのよ。例えば、ケネディ大統領の演説を、つくよみちゃんの声に変換することもでできるわ。

| 元の音声（ケネディ大統領） | つくよみちゃん変換後 |
| :---: | :---: |
| <audio controls src="source.wav" title="Title"></audio> | <audio controls src="tsukuyomi_kennedy.wav" title="Title"></audio> |

つむぎ：やるじゃん、英語の演説までそのまま声だけ変わるんだ。トークンと声質がきれいに分離できてる証拠だね。

めたん：ちなみに、こういうボイスチェンジャーじみたものは、もし深層学習を使用している場合は、パラメータのサイズはそれほどでかくなくでもいい性能を出せるわよ。このMioCodecのパラメータ容量は523メガしか使ってないし、もしボイチェンだけやりたい場合、必要なモデル容量は40MBくらいだけになるわ。

### Residual Vector Quantizer（残差ベクトル量子化）

めたん：では最後にもう一つ、さらに高い精度で音を再現する仕組みとして、『残差ベクトル量子化』を紹介するわ。

つむぎ：さっきの声はきれいに聞こえたけど、やっぱまだまだ足りないな。特に周波数の高い部分が取り除かれたような感じがする。

![alt text](assets/chap2_tokenizer/images/RVQIntro.png)

めたん：ええ、MioCodecのやり方は情報を極端に圧縮できる一方、取り除かれた情報も少なくないよ。また、周囲の環境音や繊細な音のディテールまではどうしても詰め込みきれない側面もあるの。それと、声質や録音環境は音声全体で固定長の1本のベクトルにまとめるため、途中で背景音や話者が変わるような変化も追いきれないわ。
<!-- 実験追加 -->

ずんだもん：なるほどなのだ！ 全体の特徴を1本のベクトルに抑えようだけだと、環境音みたいな細かい音がこぼれ落ちちゃうのだ。じゃあ、音声全体で1本にまとめるんじゃなくて、フレームごとに声質も環境音も丸ごと記録すればいいのだ？

めたん：まさにその発想なのよ。話者の特徴を別のベクトルに切り出すのではなく、「何を話すか」も「声質や環境音」もすべて同じ潜在空間に詰め込んで、フレームごとにそのまま正確に記録してしまおう、というやり方が望ましいわ。

つむぎ：なるほど！ 全部を一つの潜在空間に収めてしまえば、あとは『各フレームのベクトルをどれだけ精密に量子化できるか』っていう、ちょっと力技だけど純粋な精度の問題に置き換えられるんじゃん。

ずんだもん：精度問題なら簡単そうなのだ！辞書をめちゃくちゃ増やせば、環境音も細かい声の違いもピッタリ表せるのだ！

めたん：気持ちはわかるわ。けれど、辞書のサイズを増やして、高次元の潜在空間をまんべんなく母点で塗りつぶすのは現実的ではないのよ。代わりに、『RVQ』が使われるわ。1回の量子化で完璧に当てようとするのではなく、まず1つ目のコードブックで大まかに量子化するの。そして、表しきれなかった誤差、つまり『残差』を、別のコードブックでもう一度量子化するわ。これを何段も繰り返して、最後に全部足し合わせるのよ。

つむぎ：数字でいうと、$3.14159$ を「$3$」「$0.1$」「$0.04$」……みたいに、大まかな値から順に直していく感じだね。

| 段 | 残差 | 量子化 | 合計 |
| :---: | ---: | ---: | ---: |
| 1 | 3.14159 | 3 | 3 |
| 2 | 0.14159 | 0.1 | 3.1 |
| 3 | 0.04159 | 0.04 | 3.14 |

めたん：しかも、1024個のコードブックを8段重ねれば、代表点は8192個だけで $1024^8$ 通りを表せるわよ。

ずんだもん：小さい辞書を何冊も組み合わせるのだ！

めたん：実装は、先ほどの `VectorQuantizer` を段の数だけ並べるだけのことよ。

```python
class ResidualVectorQuantizer(nn.Module):
    def __init__(self, num_quantizers: int, codebook_size: int, latent_dim: int, beta: float = BETA):
        super().__init__()
        self.layers = nn.ModuleList(
            [VectorQuantizer(codebook_size, latent_dim, beta) for _ in range(num_quantizers)]
        )

    def quantize(self, x):
        residual = x
        z_q = torch.zeros_like(x)
        indices = []
        total_vq_loss = 0.0

        for vq in self.layers:
            q, idx, vq_loss = vq.quantize(residual)  # 各段で Straight-Through 込みの普通の VQ
            z_q = z_q + q
            residual = residual - q.detach()         # 表せなかった残りを次の段へ
            indices.append(idx)
            total_vq_loss = total_vq_loss + vq_loss

        return z_q, torch.stack(indices, dim=-1), total_vq_loss

    def forward(self, x):
        return self.quantize(x)
```

つむぎ：残りを次の段に渡してるだけだね。使う段数を変えれば、音質と通信量のバランスも調整できるよ。

![1793688062347](image/chap2_tokenizer/1793688062347.png)

めたん：実際にRVQを使ったコーデックの一つが『MIMI』で、論文の図がこちらよ。私たちが実装したものとよく似ているわよね。

つむぎ：まさにそれな。畳み込みで特徴を取り出して、一回目のベクトル量子化で『何を話すか』を抜き出す。そして、残差ベクトル量子化で『どう話すか』をフレームごとに決めて、最後は全部合わせて符号にするんだよね。音を再現するときは、それを足し合わせて戻すイメージだね！

めたん：それでは、実際のニューラルコーデックで使うコードブックの数を変えながら、聞き比べてみるわ。

<audio controls src="assets/chap2_tokenizer/audio/codebooks_ablation/original.wav" title="Title"></audio>

| 使ったコードブック | 合成音声 |
| ---: | --- |
| 1個（cb0） | <audio controls src="assets/chap2_tokenizer/audio/codebooks_ablation/original_codec_k01.wav" title="Title"></audio> |
| 2個 | <audio controls src="assets/chap2_tokenizer/audio/codebooks_ablation/original_codec_k02.wav" title="Title"></audio> |
| 3個 | <audio controls src="assets/chap2_tokenizer/audio/codebooks_ablation/original_codec_k03.wav" title="Title"></audio> |
| 5個 | <audio controls src="assets/chap2_tokenizer/audio/codebooks_ablation/original_codec_k05.wav" title="Title"></audio> |
| 9個 | <audio controls src="assets/chap2_tokenizer/audio/codebooks_ablation/original_codec_k09.wav" title="Title"></audio> |
| 16個（すべて） | <audio controls src="assets/chap2_tokenizer/audio/codebooks_ablation/original_codec_k16.wav" title="Title"></audio> |

ずんだもん：増やすほど元の声に近づくのだ！ 

<!-- 実験の追加？ -->

## まとめ

めたん：最後に、今回の内容を振り返りましょう。

- **Codec**：データを符号に変換し、符号から復元する仕組み。人間の感覚では気づきにくい情報を捨てて、データ量を減らす。
- **VQ-VAE**：エンコーダーでデータを潜在ベクトルに変換し、コードブックのいちばん近い代表点に置き換え（量子化）、デコーダーで復元する。データは「代表点の番号」の列として送れる。
- **学習の工夫**：`argmin` は微分できないため、Straight-Throughで勾配を通す。コードブックは `Codebook Loss` と `Commitment Loss` で学習する。
- **RVQ（残差ベクトル量子化）**：残った誤差を別のコードブックで繰り返し量子化して、精度を上げる。使う段数で、音質と通信量のバランスを調整できる。

## 参考文献

- https://zenn.dev/aratako_lm/articles/1214925e96bd58
- https://note.com/kikaben/n/nea10e7706656
- https://prj-beatrice.com/