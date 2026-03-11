# git-practice

git の各種コマンドを試すための練習用リポジトリ。

## ブランチ構成

```
main:    A - B - C - D
                  \
feature:           E - F
```

## 練習できること

- `git reset` : main ブランチで A/B/C/D のコミットを使って練習
- `git merge` : feature ブランチを main にマージ
- `git rebase` : feature ブランチを main の先頭に付け替え
- `git cherry-pick` : feature のコミットを main に選んで取り込む
- `git log` / `git diff` : 履歴・差分の確認
