## [Gitチートシート](https://training.github.com/downloads/ja/github-git-cheat-sheet.pdf)

## [Git-Book](https://git-scm.com/book/ja/v2)

### エイリアス

コマンドを短縮できるので便利。

```
git config --global alias.ls 'log --oneline'
git config --global alias.br branch
git config --global alias.sw switch
git config --global alias.cp cherry-pick
git config --global alias.cm commit
git config --global alias.rb 'rebase -i'
git config --global alias.sl 'stash list'
git config --global alias.sk 'stash -keep-index'
git config --global alias.df diff
git config --global alias.dfc 'diff --cached'
git config --global alias.ad add
git config --global alias.ph push
git config --global alias.ft fetch
```

消したいときは

```
git config --global --unset alias.xxxx
```

## [Git-Reference](https://git-scm.com/docs)
