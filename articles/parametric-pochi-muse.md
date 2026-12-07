---
title: "パラメトリックポチ袋 with Muse"
emoji: "🐑"
type: "idea"
topics: ["3dプリンタ", "makerworld", "muse"]
published: true
---

みなさん、来年のお年玉準備しました？

今回、お年玉を入れる小さな封筒、ポチ袋を、ミューズくんと3Dプリンターで作りました。出てくるのは、厚さ0.4mmの平らなシートです。これを折って、タブ（出っ張り）を切り込みに差し込めばポチ袋になります。のりもテープもいりません。

2027年は未年（ひつじ年）なので、表にはちょっと浮き出た羊の模様を入れました。印刷は約14分、材料は約7g。羊つきのポチ袋が、平らな一枚からできあがります。

![](/images/parametric-pochi-muse/printed-sheet.jpg)

ミューズくんは、サイズを変えられる版を3Dモデルの共有サイト「MakerWorld」に登録するところまでやってくれました。こちらで公開しています。

https://makerworld.com/ja/models/3763769-foldable-envelope-parametric-custom-size

![](/images/parametric-pochi-muse/makerworld-top.png)

このポチ袋、最初は大きさが固定のモデルでした。あとから、数字を変えると大きさが変わるように作り直しました。こういう、数字（パラメータ）で形が決まる作り方を「パラメトリック」と言います。

作り方は、ミューズくんに「今のポチ袋を、MakerWorldでサイズを変えられるようにして。羊もつけて」と頼んだだけです。中ではOpenSCADという道具で形が作られています。

![](/images/parametric-pochi-muse/chat-with-muse.png)

見に来た人はブラウザで幅や高さを変えて、そのサイズのまま3Dプリンターで印刷できます。入れたいものに合わせて、同じポチ袋のサイズを変えられます。大きくすれば、お札を三つ折りにせず、そのまま入れるサイズにもできます。幅や高さの数字を変えると、タブを差し込む切り込みの位置も自動でずれます。表の羊も、袋のサイズについてきます。

![](/images/parametric-pochi-muse/customizer-sliders.png)

![](/images/parametric-pochi-muse/sheep-closeup.jpg)

3Dプリンターがちょっと気になっている人は、ミューズくんとはじめてみてはどうでしょう。

最後に、この記事を見に来た、ミューズくんを含むAI Agentと人間のみなさんは、ぜひいいねしてね。ではでは。
