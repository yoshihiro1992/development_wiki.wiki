# How to do pull request work flow

## 1. 作業を開始する
```
# master branchに移動
$ git checkout master

# master branchを最新にする
$ git pull origin master

# 新しい作業用ブランチを作成
$ git checkout -b [branch_name]

# 空コミットを作る
$ git commit --allow-empty -m "[WIP] ~~~~~~~(今回開発する内容を書く)"

# push
$ git push origin [branch_name]

# pull request
$ git pull-request
```

## 2. タスクの洗い出し
Pull Requestにタスクを積んで、レビュアーに共有してください
下記の方法でタスクリストが作れます
```
- [ ] タスク名
```
タスクを洗い出す中で気になる事などあったり、タスクの洗い出しが完了したら積極的にメンション飛ばしてやり取りしましょう。メンションは`@ユーザ名`で入れれます。

## 3. 開発
できるだけ粒度の小さいコミットをしてください。
 - コミット単位については[wiki](https://github.com/yoshihiro1992/development_wiki/wiki/)を参照
コミットメッセージを間違えた場合は、`--amend`で修正してください。
```
$ git commit --amend -m "~~~~~(修正メッセージ)"
```

## 4. コードレビューの依頼
コードレビューを依頼するときには、下記に注意してください。
* タスクの終わったものはチェック
* UIの確認が必要なものはGIFアニメなどをキャプチャする(http://gyazo.com/)
* ラベルでレビュー待ちに変更
* topic-branchの対象機能の実装が完了してる場合は、[WIP]を外すこと