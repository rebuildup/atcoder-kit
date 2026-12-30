# 動的計画法

図で行・列と更新先を確認　[日 × 活動](問題文から実装へ.md#日別の選択) ・ [日 × 残り体力](問題文から実装へ.md#体力制約)

[解法比較に戻る](README.md)

状態の意味・初期値・遷移順を先に決める。

## 1次元DP

1つ先または2つ先の足場へ移動し、高さの差の絶対値を支払う最小コスト。O(N)。

空でない高さ列 `h` から `ans` を求める。

```python
n = len(h)
dp = [0] * n
for i in range(1, n):
    dp[i] = dp[i - 1] + abs(h[i] - h[i - 1])
    if i >= 2:
        dp[i] = min(dp[i], dp[i - 2] + abs(h[i] - h[i - 2]))
ans = dp[-1]
```

<details>
<summary>関数で使う場合（frog）</summary>

```python
def frog(h):
    n = len(h)
    dp = [0] * n
    for i in range(1, n):
        dp[i] = dp[i - 1] + abs(h[i] - h[i - 1])
        if i >= 2:
            dp[i] = min(dp[i], dp[i - 2] + abs(h[i] - h[i - 2]))
    return dp[-1]
```

</details>

hは空でない。dp[i]は足場iへの最小コスト。

## 0/1ナップサック

各品物を1回まで選び、重さW以下で価値を最大化。O(NW)、メモリO(W)。

容量 `W` と (重さ, 価値) の列 `items` から `ans` を求める。

```python
dp = [0] * (W + 1)
for w, v in items:
    for j in range(W, w - 1, -1):
        dp[j] = max(dp[j], dp[j - w] + v)
ans = dp[W]
```

<details>
<summary>関数で使う場合（knapsack）</summary>

```python
def knapsack(W, items):
    dp = [0] * (W + 1)
    for w, v in items:
        for j in range(W, w - 1, -1):
            dp[j] = max(dp[j], dp[j - w] + v)
    return dp[W]
```

</details>

重さは非負整数。dp[j]は容量j以下の最大価値。後ろから更新して同じ品物の再使用を防ぐ。

## bit DP

始点0から全頂点をちょうど1回ずつ訪れる最小コスト。costは全頂点間の移動コスト（移動不可はinf）。

```python
def visit_all(cost):
    n = len(cost)
    inf = float("inf")
    dp = [[inf] * n for _ in range(1 << n)]
    dp[1][0] = 0
    for mask in range(1 << n):
        for v in range(n):
            if dp[mask][v] == inf:
                continue
            for u in range(n):
                if ((mask >> u) & 1) == 0:
                    nxt = mask | (1 << u)
                    dp[nxt][u] = min(dp[nxt][u], dp[mask][v] + cost[v][u])
    return min(dp[-1])
```

n ≥ 1。dp[mask][v]は訪問集合maskで最後にvにいる最小コスト。始点へ戻る巡回路なら最後の戻りコストも加える。O(N² 2^N)、メモリO(N 2^N)。

再帰による状態遷移なら [functools.cache](../01-基礎/標準ライブラリ.md#functools) も使える。ただし深い再帰を避ける。
