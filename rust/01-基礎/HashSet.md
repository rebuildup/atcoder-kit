# HashSet：重複を除く・種類数を数える

## n個の整数から、異なる値の個数を数える

[数列](入出力.md#数列) `a` を集める。平均 O(N)。

```rust
use std::collections::HashSet;
let d: HashSet<_> = a.iter().copied().collect();
let ans = d.len();
```

## 基本操作をコピーする

入力を保存しないときはその場で追加。`insert` は新規なら true。存在判定は `d.contains(&x)`、削除は `d.remove(&x)`。各操作は平均 O(1)。

```rust
use std::collections::HashSet;
let n: usize = read();
let mut d = HashSet::new();
for _ in 0..n {
    d.insert(read::<i64>());
}
let ans = d.len();
```

## エディタで展開する（スニペット）

[`hashset` / `hset`](../スニペット.md) は import と初期化まで展開する。

## BTreeSet：順序付き集合

昇順に列挙する。挿入・検索・削除は O(log N)。

```rust
use std::collections::BTreeSet;
let d: BTreeSet<_> = a.iter().copied().collect();
let sorted: Vec<_> = d.into_iter().collect();
```

## 集合演算

同じ型の集合 `a, b` に対し共通部分は `intersection`、和は `union`、差は `difference`、対称差は `symmetric_difference`。HashSetの列挙順は不定。

```rust
let common: Vec<_> = a.intersection(&b).copied().collect();
```



## 参考


- [Rust公式：BTreeSet](https://doc.rust-lang.org/std/collections/struct.BTreeSet.html)
- [Rust公式：HashSet](https://doc.rust-lang.org/std/collections/struct.HashSet.html)
- [Rust by Example 日本語：HashSet](https://doc.rust-jp.rs/rust-by-example-ja/std/hash/hashset.html)
