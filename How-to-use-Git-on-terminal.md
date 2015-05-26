# Git on terminal
## Hub
hubコマンドは、Chris Wanstrathを中心に開発されているソフトウェア
* [Hub](https://github.com/github/hub)  

### Initial setting

Homebrewなら
```
brew install hub
```
その他の環境
```
curl “http://hub.github.com/standalone -sLo ~/bin/hub”
```
```
chmod +x ~/bin/hub
```
bashの場合
```
echo 'export PATH="~/bin:$PATH"' >> ~/.bash_profile
```
```
eval "$(hub alias -s)"      # bash
```

zshの場合

下記のような .zshrcでaliasを指定:
```.zshrc
if which hub >/dev/null 2>&1; then
  alias git='hub'
  compdef hub=git
fi
alias git='hub'
```
その後、読み込み:
```
exec zsh
```

### 参考
- [hub コマンドで zsh の補完を利用する](http://superbrothers.hatenablog.com/entry/2012/07/04/223451)
- [githubのhubコマンドを補完するzsh補完関数を作ってみた](http://blog.glidenote.com/blog/2012/02/25/hub-zsh-completion/)
- [hubコマンドを利用&&プロンプトにgitのブランチ等を表示している人向けのzsh高速化](http://qiita.com/yaotti/items/0af5d50f4f52d22a46fe)
- [GitHubユーザーのためのhubコマンド](http://qiita.com/yaotti/items/a4a7f3f9a38d7d3415e3)

## git 
Pull Requestを送る場合
```
$ git clone ~~~
$ git branch -a
$ git checkout -b <topic_branch> <今のbranch>
$ git branch -a
$ vim ~~~
$ git add ~~
$ git commit -m ""
$ git push origin <topic_branch>
$ git branch -a
```
その後、Browserに行き、githubのブランチをpushしたtopic_branchに切り替える。  
相手にPull Requestを送るための差分に間違いがなければ、「Create Pull Request」をクリックしてください。表示されたフォームにPull Requestを取り込んでもらうためのコメントを記載します
(参考) 
- [GitHub「完璧なプルリクの書き方を教えるぜ」](http://qiita.com/umanoda/items/93aec41213f8e3ce14c8)
- [How to write the perfect pull request](https://github.com/blog/1943-how-to-write-the-perfect-pull-request)

### 開発途中でPull Requestを送る
#### 開発中のPull Requestはタイトルの先頭に[WIP]と付ける。
Pull Requestは、ソフトウェアの設計や実装について論議を始めるとても良いきっかけになる
GitHubでは、Pull Requestを早い段階から作成することによって、レビュアからフィードバックを得て、設計や実装の意識を合わせていき、少しずつ品質の高いコードを書き上げていくことができます。
ある程度イメージできる簡単なコードを書いてPull Requestを作成することによって、機能自体は開発が途中の状態でも、まわりの人からフィードバックを受け取ることができます。より内容をわかりやすく伝えるため**Pull Requestにタスクリスト**を記載すると、何の実装が終わっていてこれからどうするつもりなのかがわかるためレビュアにとって有益ですし、自分の備忘録としても使えます。

送ったPull Requestのブランチにコミットを追加していけば、そのコミットは送信済みのPull Requestに自動的に追加されていきます。
そして覚えておいていただきたいのは、**Pull Requestに関係のない変更を加えないこと**です。関係のない作業はほかのブランチで行いましょう。  

#### リポジトリのメンテナンス
```
$ git remote add upstream <url>
$ git fetch upstream
$ git merge upstream/master  # ローカルでmasterブランチにいること
```

### ForkせずにブランチからPull Requestを送る
```
$ git clone <url>
     or
$ git pull 
$ git checkout -b <branch_name>
$ git push -u origin <branch_name>
     略~新機能実装~
$ git commit -am "<commit_name>"
$ git push
$ git pull-request
```


### hub pull-request
hub pull-requestコマンドは、Pull Requestを作成する機能を提供します。GitHubの画面を操作せずともPull Requestを作成できます。
```
$ hub pull-request -b github-book:master -h hirocaster:index5-draft
```
これはhirocasterのindex5-draftブランチからgithub-bookのmasterブランチへPull Requestを作成するコマンドです。コマンドを実行するとエディタが起動します。そこに通常のPull Requestと同様に記述してください。1行目がPull Requestのタイトルになります。1行あけて3行目からがPull Requestの本文となります。
もしindex5-draftの作業はすでに作成されているIssue#123の作業であったとするならば、IssueをそのままPull Requestにすることが可能です。この場合は、
```
$ hub pull-request -i 123 -b github-book:master -h hirocaster:index5-draft
```
のようにして-iオプションを付けて、Issueの番号を付加してください。このIssueをそのままPull Requestにするという操作はWebからは現在できないので、覚えておくと便利です。

### Github Flow
ワークフローの全体は次のようになります。  
1.masterブランチは常にデプロイできる状態とする  
2.新しい作業をするときはmasterブランチから記述的な名前のブランチを作成する  
3.作成したローカルリポジトリのブランチにコミットする  
4.同名のブランチをGitHubのリポジトリに作成し、定期的にpushする  
5.助けてほしいときやフィードバックが欲しいときはPull Requestを作成し、Pull Requestでやりとりする  
6.ほかの開発者がレビューし、作業終了を確認したらmasterブランチにマージする  
7.masterブランチへマージしたら、ただちにデプロイする  

**このワークフローで絶対に守らなければならないルールは`「masterブランチは常にデプロイできる状態にする」`ということ**  
**テストが書かれていないコードや、テストを落としてしまうようなコードを絶対にmasterブランチに入れてはいけない。**

そのためCIが重要  
topic-branchは定期的にpushする(コードのバックアップにもなりますし、チームの開発者が定期的にコミュニケーションをする機会を与えられます。)

### Github Flowの開発環境
- 継続的インテグレーション
 - Jenkins
 - [Travis CI](https://travis-ci.org/)
- デプロイ作業は完全自動化
 - Capistrano
 - Fabric

参考
- [Travis CIを使ってみた: GitHubのレポジトリにバッジを貼りたかったから](http://rcmdnk.github.io/blog/2014/09/08/computer-github-travis/)  
ワークフローを実践するためには、  
全員がテストコードをきちんと書き、テストの自動化を徹底する。テストコードのメンテナンスも重要。

### チームでGithub Flowを実践するために
できる限り1つ1つの`topic-branch`の粒度を細かくする。
最終的に実装したいものをできる限り分解して、topic-branchを作成する。  
--- **Why** ---
新機能の実装に2週間かかるとすると、1つの`topic-branch`に2週間分のコード量があり、`Pull Request`が届いたとすると、コードレビューする側の負担もとても大きくなる。

開発期間やコード量が大きくなればなるほど、コードレビューに対するコストが増えます。  
レビュアは機能を作成した背景を理解するのは複雑になり、コードを隅々まで見るのは困難になります。  
よってバグが入り込みやすくなります。そして、ゆくゆくはコードレビューがいい加減なチームになっていく傾向があります。

--- **Conclusion** ---
2週間で開発が終了するブランチよりも、1週間で開発が終了するブランチのほうが、コード量が少なく、レビュアはコードを理解するために必要なコストが少ないため、masterブランチに取り込みやすくなります。では、3日間で開発したコードなら？ 1日で開発したコードならどうでしょうか？

**Pull Requestをためないように、きちんとレビュアーをassignさせる**
