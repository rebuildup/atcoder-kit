# Vec：可変長配列

[数列の入力](入出力.md#数列) ・ [空白区切り出力](入出力.md#空白区切り) ・ [ソート](../02-アルゴリズム/ソート.md)

## 基本操作

`a: Vec<i64>`、比較する値 `x`。変更には `mut` が必要。`a[i]` は範囲外でパニックし、`a.get(i)` は `None` を返す。

| 目的 | 書き方 |
|---|---|
| 空の配列 | `let mut a: Vec<i64> = Vec::new();` |
| 同じ初期値をn個 | `let mut a = vec![x; n];` |
| 長さ、空判定 | `a.len()`、`a.is_empty()` |
| 追加、取り出す | `a.push(x);`、`a.pop()` |
| 区間を切り出す | `&a[l..r]` |

## 合計と畳み込み

合計は `a.iter().sum::<i64>()`、積は `a.iter().product::<i64>()`。初期値を指定するなら次の形。

```rust
let sum = a.iter().fold(init, |s, &v| s + v);
```

## 条件に一致する個数

条件を追加するなら `filter` の中を変更する。

```rust
let count = a.iter().filter(|&&v| v >= x && v % 2 == 0).count();
```

## 条件に合う要素・位置を探す

最初の値は `a.iter().find(|&&v| v > x).copied()`、位置は `a.iter().position(|&v| v == x)`。末尾から探すには `rposition`。見つからなければ `None`。

### 全件・存在・不在を判定する

`a.iter().all(|&v| v >= x)` は全件、`a.iter().any(|&v| v >= x)` は存在。空なら順に true、false。不在は `!a.contains(&x)`。

## 最小値・最大値とその位置

`a.iter().min()` と `max()` は参照を返す。位置も必要なら次の形。空なら `None`、同値の最大は最後、最小は最初。

```rust
let best = a.iter().enumerate().max_by_key(|&(_, &v)| v);
```

## 反転と逆順の走査

元を変えるなら `a.reverse();`、元を残すなら `a.iter().rev()`。

## スタック（後入れ先出し）

`a.push(x);` で積み、`a.pop()` で取り出す。先入れ先出しには [VecDeque](VecDeque.md)。

## 参考


- [Rust公式：Vec](https://doc.rust-lang.org/std/vec/struct.Vec.html)
