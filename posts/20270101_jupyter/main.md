---
Keywords: 詳解確率ロボティクス,Jupyter Notebook
Copyright: (C) 2027 Ryuichi Ueda
---

# 詳解確率ロボティクスのコードをJupyter Notebook 7で動くようにした

　Ubuntuだとまだ6のままなので全然気づいてなかったんですが、世の中はもうJupyter Notebook 7（2023年リリース）を使ってるらしく、慌てて詳解確率ロボティクスのコードを修整しました。Macでいじってたらシミュレータのアニメーションが動く気配がなくて、いろいろ調べて更新しました。

## アニメーションの更新

　シミュレータのアニメーションに使っていたnbaggというもの（なんだかよく分かってない）がなくなっていて、かわりにwidgetという超絶一般名詞ツールを使えとのことです。


　Jupyter Notebook上のコードはこういうふうに変わります。


* バージョン6（修正前）

```bash
import matplotlib
matplotlib.use('nbagg')
import matplotlib.animation as anm
```

* バージョン7

```bash
import matplotlib
import matplotlib.animation as anm
from IPython import get_ipython  #以下2行追加（本当は「%matplotlib widget」の1行で良いが、
get_ipython().run_line_magic("matplotlib", "widget") #書籍ではあとで.pyファイルにするためにこう記述
```

　もっと手を入れないといけないのかなと思って焦りましたが、これだけで動きました。コードの修正はいいんですけど、書籍の訂正は大変ですので。


## numpyのlinalg.eigをlinalg.eighに

　もう上記の訂正が90%なのですが、いつごろからか`linalg.eig`が複素数を返すようになって、そのあと計算を進めると「虚数の部分を無視するな」と警告が出るようになったので直しました。`linalg.eigh`を使うといいみたいです。たぶんNotebookのバージョンは関係なくて、numpyのバージョンの問題です。

　`eig`のほうを使うとこんな感じになります。まず出力に`0.j`がつくようになります。

![](./eig.png)

そのまま計算すると、ワーニングが出ます。

![](./warning.png)


現場からは以上です。
