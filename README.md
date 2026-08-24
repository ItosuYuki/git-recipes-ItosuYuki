# git-recipes-ItosuYuki
## PartA

### A1.新しいコミットを作る前、.git/objects/ のファイル数は？なぜゼロではない？

```
find .git/objects -type f | wc -l                                                           
       3
```
理由:READMEファイルが作成されたため、その他のファイルも同時に作成されたと考えられる。

### A2. kitchen ブランチにいるとき .git/HEAD の中身は？ブランチのファイルの中身は？

```
cat .git/HEAD && cat .git/refs/heads/kitchen/ItosuYuki
ref: refs/heads/kitchen/ItosuYuki
c6bc6c4796ceff863ca9df0e74728b4789a0e2dc
```

### A3.git cat-file -p HEAD^{tree} を実行 — tree オブジェクトには何が並んでいる？
```
git cat-file -p HEAD^{tree}
100644 blob 6df119de862b893b0fc143ecb9ae7c6641ab141f	README.md
```

### A4.最初のコミットに HEAD をデタッチし、cat .git/HEAD で証明。git checkout -b rescue で脱出し、戻ってからそのブランチを消す。
```
 git log --oneline | tail -1                      
c6bc6c4 first commit

git checkout c6bc6c4 && cat .git/HEAD
Note: switching to 'c6bc6c4'.

You are in 'detached HEAD' state. You can look around, make experimental
changes and commit them, and you can discard any commits you make in this
state without impacting any branches by switching back to a branch.

If you want to create a new branch to retain commits you create, you may
do so (now or later) by using -c with the switch command. Example:

  git switch -c <new-branch-name>

Or undo this operation with:

  git switch -

Turn off this advice by setting config variable advice.detachedHead to false

HEAD is now at c6bc6c4 first commit
c6bc6c4796ceff863ca9df0e74728b4789a0e2dc


git checkout -b rescue && git checkout kitchen/ItosuYuki && git branch -d rescue
Switched to a new branch 'rescue'
Switched to branch 'kitchen/ItosuYuki'
Deleted branch rescue (was c6bc6c4).
```

## PartB
統合前
```
1b51432 a1
84bd59e a2
72c51ca a3
18e078a a4
c6bc6c4 first commit
```
統合後
```
62ee665 feat: add curry recipe
c6bc6c4 first commit
```

## PartC
コンフリクトブロック
```
<<<<<<< HEAD
MILD
=======
EXTRA SPICY
>>>>>>> spicy-version
```
グラフ
```
git log --oneline --graph -6
*   4873159 (HEAD -> kitchen/ItosuYuki, origin/kitchen/ItosuYuki) conflict resolution
|\  
| * 9636c71 (origin/spicy-version, spicy-version) change EXTRA SPICY
* | aca99e0 change MILD
|/  
* d5f4fc4 feat: improve curry recipe
* 62ee665 feat: add curry recipe
* c6bc6c4 (origin/main, origin/HEAD, main) first commit
```

## PartD
2つのSHA
```
bb057ba (HEAD -> dessert) add cake
87a7d63 (HEAD -> kitchen/ItosuYuki) add cake
```
理由:元のコミットの変更内容を新しいコミットとして作成するため、SHAが異なる。
