## 正誤表

下記の誤りがありました。お詫びして訂正いたします。

本ページに掲載されていない誤植など間違いを見つけた方は、japan@oreilly.co.jpまでお知らせください。

### 初版第1刷

#### ■3章 3.3.4 ブランチとコミットの表示 P.68
**誤**
```
$ git show-branch
! [bugs/pr-1] Fix Problem Report 1 ❶
* [dev] Improve the new development ❷
! [main] Added Bob's fixes. ❸
---
* [dev] Improve the new development.
* [dev^] Start some new development.
+ [bugs/pr-1] Fix Problem Report 1.
+*+ [main] Add Bob's fixes.
```

**正**
```
$ git show-branch
! [bugs/pr-1] Fix Problem Report 1 ❶
* [dev] Improve the new development ❷
! [main] Added Bob's fixes. ❸
---
* [dev] Improve the new development.
* [dev^] Start some new development.
+ [bugs/pr-1] Fix Problem Report 1.
+*+ [main] Added Bob's fixes.
```

#### ■11章 11.1.7 refspec P.268
**誤**

> refspecがなければ、ローカルリポジトリとリモートリポジトリで共通にあるすべてのブランチに対するあなたのコミットをリモートリポジトリに送る。リモートリポジトリにまだないローカルブランチは送られない。ブランチはすでに存在していなければならないし、同名でなければならない。

**正**

> refspecがなければ、デフォルトではカレントブランチと同名のリモートブランチがすでに存在していてこれらの間でリモート追跡ブランチの対応付けがされている場合にのみカレントブランチのあなたのコミットをリモートリポジトリに送る。

※ 補足:「誤」の方の記述はGitのバージョン2.0より前のバージョンでのデフォルトの動作で、バージョン2.0から「正」の方の記述の動作になっています。