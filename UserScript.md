> [English version](UserScript-en) is also available.

ここにあるWebUIをいじるスクリプトは `example.com/web/...` といったURLで起動するように書いている場合が多く、これは `example.com` を開いて `/web/...` に転送した場合には起動しません。そのような場合はページを再読み込みすることで起動できます。Tampermonkeyなど一部拡張機能ではユーザーが自分で include/match パターンを追加できるので、`https://example.com/*` といったパターンを追加してしまうのも手です。

* [Mastodon - Open status/account on dropping URLs](https://gist.github.com/unarist/a5998d24c5bcb207376ab22c05f24e5c)  
  投稿やアカウントのURLをWebUIにドラッグドロップすると、それをWebUI内で開くやつ。複数鯖でMastodonを使っている人はもちろん、domain/@user/12345なURLで投稿を見てふぁぼやブーストしたい時にもサッとできて便利。
* [Mastodon - Open post link in WebUI](https://gist.github.com/unarist/9bed2c719f42853b9588104e6fdb0a20)  
  投稿中に書かれた投稿URLやプロフィールURLの直前に追加された吹き出しアイコンをクリックすると、WebUI内で開けたら開くやつ。ついでにTwitter投稿をポップアップ表示したりもできます。対応してないURLにも追加されるのは諦めて。
* [Mastodon - Make fullscreen on clicking media modal](https://gist.github.com/unarist/31d8eae2e2c633a51897858b83b0e7f3)  
  添付画像をクリックしてポップアップ表示されたところから、さらにその画像をクリックすることで全画面表示にするやつ。
* [Mastodon - Expand Quesdon answer](https://gist.github.com/unarist/348f4d39184330cd2b3c78efe9b9f75e)  
Quesdonの回答は長すぎると続きはWebで、になるところを、続きも読み込んでWebUI内に埋め込むやつ。
* [Mastodon - 期限付きミュート](https://gist.github.com/unarist/91da256246fb438811f2e1a05785abad)  
ユーザーミュートダイアログで期間を指定できるようにするやつ。ブラウザ側に記憶されるので、そのブラウザでWebUIを開かないと自動解除は行なわれないので注意。
* [:don: - Add web+mastodon://follow link to user page](https://gist.github.com/unarist/4c207086ece2a370f786a240a7b448d0)  
  domain/@userなユーザーページにリモートフォローのリンクを足すやつ。web+mastodonはWebUI開いてちょっと待つと「登録しますか？」とか聞いてくるあれ。

2カラムレイアウト関連（最近のバージョンだとちょっと挙動が怪しい）

* [:don: - タブレットモード](https://gist.github.com/unarist/71067609416aed633cf74eddb6feb725)
* [Mastodon - Mobile Composer](https://gist.github.com/unarist/08f56c49986d3b1775fe88bc918cac50)

おまけ

* [:don: - スラングにabbrつけるやつ](https://gist.github.com/unarist/ce93c77eee6ff9bf51491ff06a3109d3)  
![image](https://user-images.githubusercontent.com/705555/44406296-394fab00-a596-11e8-8d26-4c3cb591421e.png)

## 他サイト

* [Pixiv - Replace "Pawooでシェア" with web+mastodon button](https://gist.github.com/unarist/79068e361c8cf69af4b7a520914e1259)  
Pawooでシェアするボタンを web+mastodon:// リンクに置き換えるやつ。

## for admins

* [Mastodon - PII spoiler](https://gist.github.com/unarist/60d3cea2a4ac37f8e302209df6d170f6)  
ローカルアカウントのIPアドレスとメールアドレスを隠して、クリックしないと表示できないようにするやつ。気休め。


## for devs

* [Mastodon - Add debug tools to window.mstdbg](https://gist.github.com/unarist/9722831a794b5537dc0f749ee49da55a)
* [Mastodon - Replace web client with specified assets](https://gist.github.com/unarist/f02e18e7c1bb3ce9bdf4fbee065985f8)

