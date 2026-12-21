# BinaryHeap：優先度付きキュー

標準ライブラリの `BinaryHeap<T>` は、追加順ではなく値の優先順位で要素を取り出す。**標準は最大値優先**。外部クレートは不要。

## 最大値から取り出す

入力済みの数列 `a` をヒープにする。`pop` は空なら `None`。

```rust
use std::collections::BinaryHeap;
let mut q = BinaryHeap::from(a);
let best = q.pop();
```

## 最小値から取り出す

`Reverse` で順序を逆にする。追加は `q.push(Reverse(x));`。[ダイクストラ法](../02-アルゴリズム/グラフ/ダイクストラ法.md)にも使える。

```rust
use std::cmp::Reverse;
use std::collections::BinaryHeap;
let mut q: BinaryHeap<_> = a.into_iter().map(Reverse).collect();
let best = q.pop().map(|Reverse(x)| x);
```

## よく使う操作

`push(x)` で要素を追加し、`peek()` で最優先の値を参照、`pop()` で削除して値を受け取る。要素数は `len()`、空かどうかは `is_empty()` で確認する。

| 操作 | 計算量 |
| --- | --- |
| `push()` | 最悪 `O(log n)` |
| `pop()` | `O(log n)` |
| `peek()` | `O(1)` |
| `len()` / `is_empty()` | `O(1)` |

`BinaryHeap` の内部格納順はソート順ではない。`pop()` の繰り返しで優先順に取り出せる。ダイクストラ法など、次に処理する最小・最大の要素を効率よく選びたい場面で使う。

## 参考

- [Rust公式：BinaryHeap](https://doc.rust-lang.org/std/collections/struct.BinaryHeap.html)
- [Rust公式：Reverse](https://doc.rust-lang.org/std/cmp/struct.Reverse.html)
