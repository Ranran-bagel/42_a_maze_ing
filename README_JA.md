# A-Maze-ing

Pythonで迷路を生成し、入口から出口までの最短経路を表示するアプリです。生成方法は3種類から選べます。迷路と最短経路はテキストファイルにも保存されます。

[English README](README.md)

## 実行画面

| Kruskal (shortest path) | DFS (cyan walls) | Prim (pink walls) |
|---|---|---|
| ![kruskal](docs/images/kruskal_path.png) | ![dfs](docs/images/dfs_path_cyan.png) | ![prim](docs/images/prim_pink.png) |


緑が入口、赤が出口、黄色が最短経路です。中央の「42」は通れません。

## 実行方法

Python 3.10以上とpipを用意し、リポジトリのルートで次のコマンドを実行します。描画には42のLinux環境向けのMiniLibXを使うため、macOSでは画面を表示できません。

```sh
make install
make run
```

付属の [config.txt](config.txt) では、Kruskal法で20×20の迷路を生成し、結果を `output_file.txt` に保存します。

| キー | 操作 |
| --- | --- |
| `1` | 迷路を再生成し、出力ファイルを更新 |
| `2` | 最短経路の表示・非表示を切り替え |
| `3` | 壁の色を変更 |
| `4` / `Q` / `Esc` | 終了 |

## 生成方法の切り替え

`config.txt` の `ALGORITHM` を変更して再起動します。`SEED=42` のように乱数シードを固定すると、同じ設定で起動するたびに同じ迷路を再現できます。

| 設定値 | 通路の作り方 |
| --- | --- |
| [`dfs`](mazegen/algorithms/dfs_algorithm.py) | 未訪問のマスへ進み、行き止まりではスタックを使って分岐点まで戻ります。 |
| [`prim`](mazegen/algorithms/prim_algorithm.py) | 訪問済みの領域と未訪問のマスを結ぶ辺から、ランダムに1本ずつ選びます。 |
| [`kruskal`](mazegen/algorithms/kruskal_algorithm.py) | 辺をランダムな順に調べ、Union-Findで別のグループに属するマス同士だけをつなぎます。 |

`PERFECT=True` では入口から出口までの道が1通りになります。`False` ではさらに壁を取り除き、行き止まりを減らしてループを作ります。

## 構成と実装

[起動時](a_maze_ing.py)に[設定ファイルを解析](amazing/config_parser.py)し、必須項目がそろっているか、入口と出口が迷路内の異なる位置にあるかを確認します。

```mermaid
flowchart TD
    A["config.txt"] --> B["設定の解析・検証"]
    B --> C["MazeGenerator で迷路を生成"]
    C --> D["BFS で最短経路を探索"]
    C --> E["ファイル出力"]
    C --> F["画面描画"]
    D -->|移動方向| E
    D -->|座標| F
```

- **迷路の表現**　どの生成方法でも、迷路を [`Cell`](mazegen/cell.py) の二次元配列で表します。各マスの下位4ビットに北・東・南・西の壁の有無を割り当て、通路を開くときは[両側のマスを同時に更新](mazegen/algorithms/utils.py)します。
- **経路の利用**　[幅優先探索（BFS）](mazegen/pathfinding.py)で各マスの訪問元を記録し、出口から逆にたどって最短経路を復元します。[画面描画](amazing/renderer.py)には座標列を使い、[ファイル出力](mazegen/generator.py)では壁を1マスにつき16進数1桁、経路を移動方向の文字列（N・E・S・W）で記録します。
- **パッケージの再利用**　設定ファイルの読み込みと画面描画はアプリ側で行います。他のPythonプロジェクトでは、[`mazegen`](mazegen/__init__.py) の `MazeGenerator` に [`MazeConfig`](mazegen/config.py) を渡すと、MiniLibXなしで迷路の生成と経路探索ができます。

## 使用技術・開発環境

| 分類 | 使用技術 |
| --- | --- |
| 言語 | Python 3.10以上 |
| 描画ライブラリ | MiniLibX |
| 開発環境・ツール | Linux、Git、[Make](Makefile)、[setuptools](pyproject.toml) |
| コード品質管理 | flake8、mypy（`make lint`） |

## 開発体制と担当範囲

42 Tokyoの課題として、2人で開発しました。

### wezhou（リポジトリ所有者）

- 設定ファイルの解析とバリデーション
- 迷路生成アルゴリズム（DFS・Prim法・Kruskal法）の実装
- BFSによる最短経路探索とファイル出力
- 迷路生成・経路探索処理の設計とPythonパッケージ（`mazegen`）化

### mmoriya

- MiniLibXを用いた迷路の描画
- キーボード操作や経路表示などのUI実装
