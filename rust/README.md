# Rust

[提出テンプレート](template.rs) ・ [入出力](01-基礎/入出力.md) ・ [基本操作](01-基礎/基本操作.md) ・ [解法比較](02-アルゴリズム/README.md)

## 頻出記法

[bit全探索](02-アルゴリズム/bit全探索.md#rustの最小パターン) ・ [3個まで選ぶ](02-アルゴリズム/全探索.md#3個まで選ぶ) ・ [二択から選ぶ](02-アルゴリズム/bit全探索.md#二択から選ぶ) ・ [スイッチ](02-アルゴリズム/bit全探索.md#接続先を数える)

テンプレートの `read()` を使用。配列を並べ替えるなら `let mut a`。文字列の添字はバイト単位で、ここでは ASCII を想定。

- **整数・文字列**　`let n: usize = read();` ・ `let s: String = read();`
- **2整数**　`let (n, m) = (read::<usize>(), read::<usize>());`
- **数列**　`let a: Vec<i64> = (0..n).map(|_| read()).collect();`
- **ペア列**　`let ab: Vec<(usize, usize)> = (0..m).map(|_| (read(), read())).collect();`
- **個数＋番号列**　`let k: usize = read();` ・ `let ids: Vec<usize> = (0..k).map(|_| read()).collect();`
- **出力**　`println!("{ans}");` ・ `println!("{}", a.iter().map(i64::to_string).collect::<Vec<_>>().join(" "));`
- **初期化**　`let mut seen = vec![false; n + 1];` ・ `let mut g = vec![vec![0; w]; h];`
- **添字と値**　`for (i, &x) in a.iter().enumerate() { }`
- **ペア・並行走査**　`for &(x, y) in &ab { }` ・ `for (x, y) in a.iter().zip(&b) { }`
- **昇順・降順**　`a.sort_unstable();` ・ `a.sort_unstable_by(|x, y| y.cmp(x));`
- **合計・正の個数**　`a.iter().sum::<i64>()` ・ `a.iter().filter(|&&x| x > 0).count()`
- **全て・どれか**　`a.iter().all(|&x| x > 0)` ・ `a.iter().any(|&x| x > 0)`
- **最小・最大を更新**　`ans = ans.min(x);` ・ `ans = ans.max(x);`
- **区間・置換**　`&s[l..r]` ・ `s.replace("a", "b")`
- **桁を数値へ**　`let digits: Vec<_> = s.bytes().map(|c| c - b'0').collect();`
- **bit・個数**　`(mask >> i) & 1` ・ `mask.count_ones()`

`for x in a` は Vec を消費する。再度使うなら `for &x in &a`。`usize` の 0 から 1 を引かない。

## 目的から探す

**入力と出力**　[数列](01-基礎/入出力.md#数列) ・ [文字列](01-基礎/入出力.md#文字列) ・ [ペア列](01-基礎/入出力.md#ペア列) ・ [整数行列](01-基礎/入出力.md#整数行列) ・ [文字グリッド](01-基礎/入出力.md#文字グリッド) ・ [無向グラフ](01-基礎/入出力.md#無向グラフ) ・ [重み付きグラフ](01-基礎/入出力.md#重み付きグラフ) ・ [区間クエリ](01-基礎/入出力.md#区間クエリ) ・ [出力](01-基礎/入出力.md#出力) ・ [空白区切り](01-基礎/入出力.md#空白区切り)

**基本操作**　[文字列](01-基礎/基本操作.md#文字列) ・ [置換](01-基礎/基本操作.md#置換) ・ [桁と数値](01-基礎/基本操作.md#桁と数値) ・ [ビット](01-基礎/基本操作.md#ビット) ・ [配列](01-基礎/基本操作.md#配列) ・ [集計](01-基礎/基本操作.md#集計)

**解法**　[全探索](02-アルゴリズム/全探索.md) ・ [二分探索](02-アルゴリズム/探索/二分探索.md) ・ [累積和](02-アルゴリズム/配列/累積和.md) ・ [BFS](02-アルゴリズム/グラフ/BFS.md) ・ [DP](02-アルゴリズム/DP.md) ・ [スニペット](スニペット.md)

## 基礎

- [入出力](01-基礎/入出力.md) — `read<T>()`・`Vec<T>` の1次元／2次元入力・空白区切り出力・文字列
- [数値操作と交換](01-基礎/数値操作と交換.md) — `abs`・三角関数（`sin/cos/tan`）・`min/max`・`swap`
- [ビット操作](01-基礎/ビット操作.md) — `count_ones()`・ビット集合・ビットマスク
- [乱数・計測・検証](01-基礎/乱数・計測・検証.md) — `rand`・`Instant`・`assert!`
- [Vec](01-基礎/Vec.md) — 可変長配列・スタック・反転
- [VecDeque](01-基礎/VecDeque.md) — キュー・FIFO・先頭からの取り出し
- [BinaryHeap](01-基礎/BinaryHeap.md) — 優先度付きキュー・最大値／最小値の取り出し
- [Set：HashSet・BTreeSet](01-基礎/HashSet.md) — 重複排除・順序付き集合・集合演算・スニペット
- [map](01-基礎/Map.md) — HashMap・BTreeMap・出現回数・キーの昇順
- **[スニペットの使い方・用途別一覧](スニペット.md)** — 解説から接頭辞を確認し、必要なコードだけ展開

## 実践

- [文字列の区間クエリ](03-実践/文字列の区間クエリ.md) — 実際の解答を基に改善する

## 補助資料・コード

- **[スニペット定義（単一の正本）](snippets/rust.json)** — 以前の最小セット・元データの重複ファイルは廃止
- [行単位入力](templates/line_input.rs) / [proconio](templates/proconio.rs) / [Scanner](templates/abc.rs)
- [テスト可能な参考実装](src/lib.rs) — `rust/src/` にある関数集。通常の書き方として優先するものではない
- [AtCoderの環境・ツール](../atcoder/環境とツール.md)

知識の基本単位はトピックのMarkdown。`.rs` は再利用やテストの意味がある場合に限って補助的に使う。資料内のコード例は、単独の関数・`main()`・テンプレート依存の断片を区別して読む。

[参考資料](../参考資料.md) / [学習状況](../学習状況.md)


## 提出用テンプレート

**[最小の署名付きテンプレート `template.rs`](template.rs)** — `read<T>()` と空の`main()`、短い出典リンク・GitHub/AtCoderアカウント情報、末尾のメモ・参考リンク欄。

入力は標準の `read<T>()` で空白区切りの値を1つずつ読む。普段は入力関数を追加しない。必要な処理のみ[スニペット一覧](スニペット.md)から追加する。

原本は [`templates/contest.rs`](templates/contest.rs)。`main` 更新時にActionsが短い出典リンク付きの `template.rs` を再生成する。キット外の参照・コピー元のURLは、必要に応じて末尾の `Notes / refs` に記録する。キット自体の事前公開URLはヘッダーにある。[AtCoder利用ルール](../atcoder/利用ルール.md)で使い分ける。
