# DFS（深さ優先探索）

[解法比較に戻る](../README.md)

グラフの頂点を深くたどり、行き止まりで戻る探索方法。訪問済みの頂点は再訪問しない。

## 隣接リスト

[入力から作った隣接リスト](../../01-基礎/入出力.md#無向グラフ) `g` と始点 `s` から到達できる頂点を調べる。O(V+E)。深いグラフにも使える。


```rust
let mut seen = vec![false; g.len()];
let mut stack = vec![s];
seen[s] = true;
while let Some(v) = stack.pop() {
    for &u in &g[v] {
        if !seen[u] {
            seen[u] = true;
            stack.push(u);
        }
    }
}
```

## 再帰によるDFS

現在の頂点を訪問済みにし、未訪問の隣接頂点へ再帰的に進む。

```rust
fn dfs(v: usize, g: &[Vec<usize>], seen: &mut [bool], order: &mut Vec<usize>) {
    seen[v] = true;
    order.push(v);
    for &to in &g[v] {
        if !seen[to] {
            dfs(to, g, seen, order);
        }
    }
}
```

### 呼び出し例

```rust
let mut seen = vec![false; g.len()];
let mut order = Vec::new();
dfs(s, &g, &mut seen, &mut order);
```

訪問順は隣接リストに書いた順番で変わる。`seen[v] = true`を再帰の前に行うのは、同じ辺を行き来しないため。

## 到達判定

DFSを実行した後、`seen[target]` が `true` なら始点から目標に到達できる。

## 連結成分数（無向グラフ）

未訪問の頂点からDFSを開始するたび、連結成分を1つ見つけたことになる。

```rust
let mut seen = vec![false; g.len()];
let mut order = Vec::new();
let mut components = 0;
for v in 0..g.len() {
    if !seen[v] {
        components += 1;
        dfs(v, &g, &mut seen, &mut order);
    }
}
```

## 計算量

隣接リストでは時間 `O(V + E)`（頂点数`V`・辺数`E`）。訪問済み配列・再帰スタック・訪問順の配列はそれぞれ最大 `O(V)` の追加空間を使う。

- 再帰が深いとスタックオーバーフローし得る。深い場合は `Vec` をスタックに使う反復DFSを検討する。
- DFSは最短距離を保証しない。重みなしグラフの最短距離にはBFSを使う。
