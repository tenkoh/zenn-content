---
title: "Go1.28で実験的に導入予定のCツールチェーン不要なcgoとは?"
emoji: "🔧"
type: "tech" # tech: 技術記事 / idea: アイデア
topics: ["go", "cgo"]
published: false
---

:::message
本記事は[Go Advent Calendar 2026](https://qiita.com/advent-calendar/2026/go)に参加しています。様々な記事があるのでぜひご覧ください。
:::

## この記事は何
Goでプログラミングをする中で `cgo` に出会うことがあります。
`cgo` はCとGoのコードを相互に利用し合うためのツールです。
Goで再実装することなく、Cで書かれた様々な処理を活用できるのが嬉しいですね。

最近、GoのProposalやIssueを追いかけている中で、次のIssueが目に留まりました。
[proposal: cmd/cgo: cgo without a C toolchain](https://github.com/golang/go/issues/81450)

え? Cツールチェーンなしで `cgo` を??[^1]
![universe_cat](/images/what-is-new-cgo/universe_cat.png)

[^1]: この画像は生成AIによって作成されました

本記事は、Go1.28で実験的に導入予定の、Cツールチェーン不要な `cgo` についてのまとめです。
私自身、`cgo` への理解が浅いため、まず現状の `cgo` について整理した上で、現在開発されている新しい `cgo` は何が変わるのかを明確にしていきます。

`cgo` に関する理解の甘さ・浅さがありましたら、コメント欄等でアドバイスを頂けると幸いです。

## 対象読者
- Goの新機能をキャッチアップしたい人

## 前提
- 2026年12月13日時点のGoリポジトリの[Issue 81450](https://github.com/golang/go/issues/81450)の内容に基づきます

## 導入: これまでのcgo
本題に入る前に、現状の `cgo` について整理しておきます。`cgo` に慣れ親しんでいる方は、この章は読み飛ばして頂いて構いません。

冒頭でも記載したように、 `cgo` はCとGoを相互に利用し合うためのツールです。簡単のために、まずGoからCコードを呼び出す方向を中心に記載していきます。

https://pkg.go.dev/cmd/cgo

使い方については、こちらの公式ブログを参照すると良いでしょう。
https://go.dev/blog/cgo

公式ブログからサンプルコードを引用させて頂きます。
```go
package rand

/*
#include <stdlib.h>
*/
import "C"

func Random() int {
    return int(C.random())
}
```

サンプルコードでは `C` パッケージをimportしていますが、これは標準のGoライブラリに実在するものではなく「疑似パッケージ」と呼ばれるものです。`import "C"` の直前に空行を挟まず書いたコメント（プリアンブル）は以下のように扱われます。
- プリアンブルには関数や変数の宣言および定義を含むあらゆるCコードを含めることができます。（上記のサンプルコードではヘッダファイルを `#include` しています）
- `#cgo` ディレクティブを使ってCコンパイラやリンカに渡すフラグを指定できます。（`#cgo` ディレクティブの詳細は本記事では扱いません）

このサンプルコードの `Random` を使うと、libcの `random` 関数が呼び出され、結果が返されます。まさにCコードをGoから呼び出す仕組みです。

では、上記のようなコードをビルドするとき、裏側で何が起きているのでしょうか。`cgo` は一体どのような働きをしているのでしょうか。


## 開発中の新しいcgo

## おわりに

## memo
Random()                          … 先輩が書いたコード（rand.cgo1.go）
  └ _Cfunc_random()               … グルー（Go 側、_cgo_gotypes.go）
      └ runtime.cgocall           … ランタイム（スタックの切り替えなど）
          └ _cgo_..._Cfunc_random … グルー（C 側、rand.cgo2.c）← C コンパイラが必要
              └ random()          … libc の本物の関数
