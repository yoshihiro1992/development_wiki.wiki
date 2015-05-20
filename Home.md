-----------
## Set up
* [Wantedlyで行っている開発者用Macの設定方法（主にインターン用）](http://qiita.com/awakia/items/6507fe91b1ad38cbe072)  
* [Wantedlyで開発するときにとりあえず設定してもらう事一覧](http://qiita.com/awakia/items/4c599ebe29a8b2b6ca27)  

## Development process  
* [開発フロー研修 @ Wantedly](http://qiita.com/awakia/items/c571e93e96a1ec28044f)
* [Github Flow](https://gist.github.com/Gab-km/3705015)

## 抜粋
### 標準的なフロー
1. Issue を作る (コードを書く前に十分に議論、設計をする)
2. Branch を作る
3. コードを書いて幾つか Commit を重ねる
4. [WIP]でPull Requestを出す。 (この時何が終わってないのかも書くと良い)
5. レビュアーをAssignする。 (相談事があるときはここで相談する)
6. コードを書き進める
7. 終わったら、[WIP]を外し、レビューアーをmentionする
8. レビューを受け、コードを修正する
9. レビューも終わり、テストが通っていたらマージされる
10. デプロイ
11. デプロイ後の確認  
※ 問題の大きさが小さい時は適宜省略して運用してます  

### 1. Issueを作る
大きなプロジェクトになる場合、まずはIssueを立て、しっかり方針や、やる内容、設計などを検討すること。 
 
大きな議論はPull Requestよりも最初のIssueの時点でやってしまうほうが良い。コードを書かれると根本の指摘がしにくくなる。また、コードの指摘とそもそもの議論が混じるととわかりにくくなる。 
 
Bugも、Errorも基本的にはIssueになっているので、すごく細かいPull Request以外はすべて元になるIssueがある状態が保たれるようにすると良い。  

### 良いIssueの書き方
* 専門知識がなくても、わかりやすいタイトルを付ける  
* WHYを書く
* 今ここにいない人のことも考える
 * 新入社員、他のチームで近い部分を変更する人、1年後のすでに他人となった自分
 * git blameや検索で、後で見られることも実際何度もあった

```
Title: Terraformの導入 <- Bad
```

```
Title: AWSの設定をコードで管理できるようにする <- Good
```
Terraformのことは内容に書いていく

```
## why
- AWSでコンソールポチポチを無くしたい
- 属人性を排除したい

## what

[Terraform](https://www.terraform.io/)を使ってAWSの設定をコード化する
まずは、RDSの設定から書き換える
```

### 2. Branchを作る
#### 最新のmasterにする

```
git checkout master && git pull origin master && git fetch -p origin
```
`fetch -p origin`にすることで、周りの人が進めているブランチもいい具合にフェッチできる

#### ブランチを切る
```
git checkout -b yoshihiro/facebook_ads
```
`<ユーザー名>/<ブランチ名>`でブランチを切る  
`ブランチ名`は、commitメッセージとは異なり、`add_hogehoge`, `fix_hogehoge`みたいな文法的に正しい名前より、キーワードを`_`でつなぐみたいな名前のほうが、補完も効きやすくてわかりやすい。`add_`や`fix_`などで4文字取るのは無駄だしprefixがかぶりやすくなるので補完の妨げになる。

### 3. コードを書いて幾つかCommitを重ねる

#### コミットの単位
簡単にいえば、**大きすぎるよりは小さすぎるほうがいい**

オープンソースだと、`1機能 = 1 Commit = 1 Pull Request`のようなことが求められたりする。
しかし、会社でやる場合は、そこまで大きい必要はなく、どんどん小さくコミットして、`1つの機能のまとまり = 1 Pull Request`ぐらいが良い。

理想的には、以下の様なことが守られているといい。
- 1つの作業のまとまりである
 * 逆にいえば、複数の作業を同時にしない
 * 特に、リファクタと機能追加を同時にしない
- どこをとっても実行可能である
 * 実際、Typoとかちょっとしたバグがあるときは、気にせず、FixのCommitを重ねて良い
- 機械的に生成した時は、生成のコマンドだけで1つのコミットにして、書き換えた部分は別コミットにする

#### コミットメッセージの書き方
例: `Add delete_at column to users`, `Fix #1234`
* 1文字目は大文字は、動詞の原形を用いる
* ピリオドは付けない
詳細が書きたい場合は、空行を入れたあとに何行でも書くことができるが、詳細を書かないといけないぐらいならもっと小さくコミットしておいたら良いことが多い。  
また、実際コミットメッセージの詳細はあまり読まれないので、重要な詳細はPull Requestに書いたほうが価値が高い。

#### 参考
* [How to Write a Git Commit Message - Chris Beams](http://chris.beams.io/posts/git-commit/)
* [Writing good commit messages · erlang/otp Wiki · GitHub](https://github.com/erlang/otp/wiki/Writing-good-commit-messages)
* [提言: コミットメッセージの一行目には要求仕様を書け](http://qiita.com/magicant/items/882b5142c4d5064933bc)

#### TODOメッセージの書き方
```ruby:hoge.rb
# TODO(yoshihiro): Remove this method after 2015/08/01
def hoge
  @fuga += 1  # NOTICE(yoshihiro): To avoid hoge gem bug, See #12345  
end
```
`#`の後に空白を1つ空ける。  
同じ行にコメントを書く場合は、2つ空白を空けるのがGoogle流。少し読みやすいし、"#"で検索すると確実にコメント行を見つけられる。  
コメントの出だしは、`TODO(ユーザー名):`, `WARNING(ユーザー名):`などにすると良い。恒久的に使えるコメントはこういう形式じゃなく普通に
```
# comment message
```
で良い。ユーザー名は基本的には書いた人、担当者が明確に決まってる場合のみ。

基本的に、TODOやNOTICEなどは、放置されたり、原因が修正されていたりする。そのため、後々になってこのコードを触る人が判断できる情報:
* 誰に聞いたらこの問題がわかるのか
* いつまでにやるTODOなのか
* 詳細が書かれたリンクやIssue ID
などを書いてあげると親切。

### 4. [WIP]でPull Requestを出す。
[WIP]とはWork In Progressの略

コードが書き終わらないタイミングでもPull Requsetを出してしまうことで、早い段階で周りに自分のやっていることを示し、方向修正やアドバイスをもらうことができる。

Pull Requestの先はmasterでOK。ブランチ戦略は基本Github Flowと呼ばれるもの。(iOSのプロジェクトで複数チームが開発する場合はGit Flowのほうがよさそう)  
大きなプロジェクトではそれ用のbranchを切り(e.g. `rails4`)、そこにどんどんPull Requestを送る形にする。
- [Pull Request Tutorial](https://www.thinkful.com/learn/github-pull-request-tutorial/)
 *  基本的には、Github Flowの進化系。
- [Github Flow](https://gist.github.com/Gab-km/3705015)

続きは後ほど。。。。。。

