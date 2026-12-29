# map：HashMap と BTreeMap

[操作から探す](操作から探す.md) ・ [順番を復元](操作から探す.md#前後関係から順番を復元する) ・ [何回目の位置](操作から探す.md#値から出現位置を逆引きする) ・ [隣同士を統合](操作から探す.md#隣り合う要素を繰り返し統合する)

キーと値の組を保存する連想配列。`HashMap` は順序を保証せず、`BTreeMap` はキーを昇順に管理する。

| | `HashMap` | `BTreeMap` |
| --- | --- | --- |
| キーの走査順 | 保証なし | 昇順 |
| 検索・挿入・削除 | 平均 `O(1)` | `O(log n)` |
| 用途 | 出現回数などの集計 | キー順の列挙・範囲検索 |

## 出現回数を数える（HashMap）

入力済みの数列 `a` を走査。`entry` で初登場の値だけ0に初期化する。

```rust
use std::collections::HashMap;
let mut m = HashMap::new();
for &x in &a {
    *m.entry(x).or_insert(0) += 1;
}
```

## 追加・上書きと昇順の走査（BTreeMap）

[ペア列](入出力.md#ペア列)の同じキーは最後の値を残す。

```rust
use std::collections::BTreeMap;
let m: BTreeMap<_, _> = xy.into_iter().collect();
for (k, v) in m {
    println!("{k} {v}");
}
```

## 共通の基本操作

| 操作 | 意味・戻り値 |
| --- | --- |
| `m.insert(k, v)` | 追加または上書き。以前の値を `Option<V>` で返す |
| `m.get(&k)` | 値の参照を `Option<&V>` で返す（例：`Some(12)`） |
| `m.contains_key(&k)` | キーが存在すれば `true` |
| `m.remove(&k)` | 削除した値を `Option<V>` で返す |
| `m.len()` | 異なるキーの数 |

存在しないキーの `get()` は `None`。数値などの値を取り出したいときは `m.get(&k).copied().unwrap_or(0)` と書ける（`V: Copy`）。標準APIで十分なため独自スニペットは追加しない。

## 参考

- [Rust公式：HashMap](https://doc.rust-lang.org/std/collections/struct.HashMap.html)
- [Rust公式：BTreeMap](https://doc.rust-lang.org/std/collections/struct.BTreeMap.html)
