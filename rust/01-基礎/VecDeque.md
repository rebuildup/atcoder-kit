# VecDeque：キュー（先入れ先出し）

両端を使うキュー。[BFS](../02-アルゴリズム/グラフ/BFS.md)では末尾に追加し先頭から取り出す。

## 基本操作

入力済みの配列 `a` をキューに変換。

```rust
use std::collections::VecDeque;
let mut q = VecDeque::from(a);
```

先頭と末尾の追加は `q.push_front(x)`、`q.push_back(x)`。取り出しは `q.pop_front()`、`q.pop_back()`、参照だけなら `q.front()`、`q.back()`。空のときは `None`。両端の操作は償却 O(1)。

## 参考


- [Rust公式：VecDeque](https://doc.rust-lang.org/std/collections/struct.VecDeque.html)
