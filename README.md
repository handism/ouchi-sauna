# おうちサウナ

写真のような3DCGのサウナを、ブラウザで楽しめるサイトです。

**https://handism.github.io/ouchi-sauna/**

![おうちサウナ](ogp.jpg)

## できること

- サウナ室(下段・上段・左の席)、水風呂、外気浴を行き来する
- ドラッグでまわりを見渡す
- ロウリュで湯気を立てる、水をすくう、深呼吸する
- 景色を「夕暮れの海」と「冬の森」から選ぶ
- 照明、薪の火加減、音量、タイマーを調整する

イヤホンをつけると、薪の音がストーブの方向から聞こえます。

## しくみ

Blender(Cycles)で席ごとに360度の景色を描いておき、ブラウザではそれをWebGL2で表示しています。光の計算を先に済ませているので、表示のときの負担は軽めです。湯気、炎、波、水面、雪、葉の揺れは、表示しながら重ねています。

外部ライブラリは使っていません。HTMLファイル1つと、`data/` の画像だけで動きます。

## 手元で動かす

```sh
python3 -m http.server 8000
```

ブラウザで http://localhost:8000/ を開きます。`index.html` を直接開いても、画像を読み込めないため動きません。

## 使った素材

- 3Dモデル、材質、空と森の写真: [Poly Haven](https://polyhaven.com/)(CC0)
- フォント: [Zen Kaku Gothic New](https://fonts.google.com/specimen/Zen+Kaku+Gothic+New)(SIL Open Font License)
