## Forkについて

[CONTRIBUTING.md](https://github.com/tomoam/svelte-site-jp/blob/master/CONTRIBUTING.md)には次のように記述しています。

> このリポジトリはsveltejs/svelteのsiteディレクトリをフォークして作成されており、

この部分について具体的に記録を残しておきます。

### 経緯と考え方

[sveltejs/svelte](https://github.com/sveltejs/svelte)には、Svelte本体のコード(src)とドキュメントサイトのコード(site)が1つのリポジトリに入っています。  
ここを確認したところ、次のことがわかりました。

- siteは独立しており、Svelte本体のコードを直接参照していないため切り離せる
- siteはSvelte本体のリリースサイクルとはあまり関係なく更新される

この状況を踏まえ、ドキュメントサイトを翻訳するにあたって次のようにしたいと考えました。

- siteのみをForkしたい
  - 翻訳をするだけならSvelte本体のコードを修正する必要がないため
  - Svelte本体のコミットログが混ざると自分たちの修正部分を探すのが辛くなるため
- siteをルートに持ってきたい
  - herokuやVercel、netlifyといったサービスを使うのが楽になるため
    - デプロイしたいものがサブディレクトリにあると結構面倒になる
- コミットログは残したい
  - Svelteの素晴らしいドキュメントを書いてくれた人たちの足跡を残したかったため

これらの状況と私の希望を達成するにはどうしたらよいか考え、`git filter-branch`で分岐をすることにしました。

参考：[Splitting a subfolder out into a new repository](https://docs.github.com/en/github/using-git/splitting-a-subfolder-out-into-a-new-repository)

### 実際にどうやったか

```sh
# sveltejs/svelteからclone
git clone https://github.com/sveltejs/svelte.git
cd ./svelte

# filter-branchでsiteにあるファイル、siteに関係するコミットログだけ集めてくる
git filter-branch --prune-empty --subdirectory-filter site master

# originのurlを変更する
git remote set-url origin https://github.com/tomoam/svelte-site-jp.git

# push!
git push -u origin master
```

このように開始したため、ForkといってもGitHubのForkの機能を使ったわけではありません。


## 追従について

### 現在どのバージョンのドキュメントか

先ほど少し触れましたが、Svelteのドキュメントは更新がSvelte本体のリリースサイクルとは異なるようです。  
(もしこの認識が間違っていたらお知らせください！)  

Svelte本体のリリースサイクルとは別に変更が入る(例えばblogであったりチュートリアルの更新など)ので、厳密にどのバージョンか、ということ言い切るのは難しいです。  
タグが切られた段階で取り込むというのも考えましたが、そうすると公式ドキュメントとのズレが多くなる恐れがあります。  
それよりは定期的に確認して取り込んでいったほうがズレが少なくなると考えています。  

その場合、何日何時何分の時点か、ということであれば示せると思います。  
この情報をどこに載せるかまだ考えていませんが、これを忘れないように [#115](https://github.com/tomoam/svelte-site-jp/issues/115) を作成しました。


### ドキュメントの変更検知と更新頻度について

これもお約束はできません。  
Svelteのドキュメントが変更された場合の通知(RSSなど)などはなさそうなので、人間がリポジトリを見に行く必要があります。  
なるべく頻繁に確認しようとは思っていますが、もし私が気づいていなかったらIssueまたはSvelte日本のDiscordからお知らせください。


### 追従について

```sh
# このリポジトリをclone
git clone https://github.com/tomoam/svelte-site-jp.git
cd ./svelte-site-jp

# sveltejs/svelteをsveltejsという名前でremoteに追加
git remote add sveltejs https://github.com/sveltejs/svelte.git 
git fetch sveltejs

# sveltejsのmasterを`sveltejs-master`という名前でブランチを作成
git checkout -b sveltejs-master sveltejs/master  

# subtree splitでsveltejs-masterからsiteのみのブランチを`sveltejs-site`という名前で作成
git subtree split --prefix=site -b sveltejs-site 
git checkout sveltejs-site

# ブランチをmasterに戻し、masterからPR用のbranchを作成し、sveltejs-siteからマージ
git checkout master
git checkout -b update-to-xxx
git merge sveltejs-site

```


