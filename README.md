# atcoder-standings-difficulty-analyzer-fix

AtCoder の順位表ページに、問題ごとの推定 Difficulty とその推移、Performance の推定値などを表示するユーザースクリプトです。

[iilj/atcoder-standings-difficulty-analyzer](https://github.com/iilj/atcoder-standings-difficulty-analyzer)（MIT License）をベースに、Rino-program が修正・改良した派生版です。

## インストール

Greasy Fork で公開予定です。

- Greasy Fork: 公開後に URL を追記

Tampermonkey などのユーザースクリプトマネージャーが必要です。

## 元バージョンからの主な変更点

### 1. 予測 AC 人数の計算修正

コンテスト中の「Predicted Difficulty」の予測に使う最終 AC 人数の計算を修正しました。

- 学習モデルの分母（順位表の全登録エントリ数）と、予測時の分母・乗数を同じ基準に統一
- 現在の提出者数より予測 AC 人数が少なくなる系統的な過小評価を解消
- モデル比較の下限を `Infinity` に変更
- 学習モデルに現在のコンテスト自身が含まれていても使用しないようガードを追加

### 2. Performance 予測シミュレーションの修正

- 残り AC 数が 0 になった問題で `break` して後続の問題・ユーザーへの割り当てを打ち切っていたバグを修正
- 予測 Performance が上振れする問題を改善

### 3. APerf 取得失敗時のフォールバックを追加

`data.ac-predictor.com` の APerf JSON が取得できない場合に、全ユーザーを `centerOfInnerRating` に潰すのではなく、順位表のレーティングと参加回数から内部レーティングを推定するようにしました。

### 4. AtCoder Problems 互換の Difficulty 計算

推定 Difficulty の計算を AtCoder Problems の推定器に合わせました。

- 実力値に ac-predictor の APerf ではなく、公式レーティング（コンテスト前の `OldRating`）と参加回数を使用
- 初参加者（`OldRating = 0`）や参加回数 0 のユーザーを除外
- ABC の A・B 問題（コンテスト番号 42 以降）は rated 参加者のみを対象
- 低レーティングの内部レートを 1 に切り上げないよう修正
- 削除済みアカウント（`UserIsDeleted`）の扱いを AtCoder Problems に合わせる

これにより、コンテスト終了後の Current Difficulty が AtCoder Problems の公表値に近づきます。

### 5. グラフ集計の切り替えチェックボックスを追加

チャート操作欄に「AP準拠のAC数でグラフ表示」チェックボックスを追加しました。

- **ON（初期値）**
  - Difficulty グラフと AC Count チャートを AP 準拠の対象者（初参加者・unrated などを除く）の AC 数で表示
  - 表の AP 互換値と整合
- **OFF**
  - 従来どおり全参加者の AC 数で表示
- 設定は `localStorage` に保存されます
- LastAcceptedTime チャートは対象外です

### 6. 7問構成 ABC 向けの新しい AC 比率モデルを追加

- `json/standings/abc7_100m.json` を追加
- 従来の 100 分 ABC モデルに加え、ABC482〜ABC487 の 7 問構成の AC 比率データを収録
- 100 分 ABC では `abc7_100m.json` を優先取得し、取得できない場合は従来の `abc_100m.json` にフォールバック
- その他のコンテスト種別・時間のモデルは従来のものを同梱

## 既知の制限

- 古いコンテストの順位表を後から開くと、後続コンテストの参加によって `Competitions` が更新されています。AtCoder Problems の公表 Difficulty はコンテスト時点のデータで計算されているため、完全には一致しないことがあります
- AtCoder Problems の推定時点から現在までに削除・非表示になった参加者は、現在の順位表ページから取得できません
- Predicted Difficulty の途中経過は、難問（E・F・G など）でまだ誤差が残ることがあります
- 学習モデルのうち 7 問構成の追加分は限られたコンテスト数から生成しています

## ファイル構成

```text
atcoder-standings-difficulty-analyzer-fix/
├─ atcoder-standings-difficulty-analyzer-fix.user.js
├─ LICENSE
├─ README.md
└─ json/
   └─ standings/
      ├─ abc7_100m.json
      ├─ abc_100m.json
      ├─ abc_120m.json
      ├─ arc_*.json
      └─ agc_*.json
```

## モデルデータについて

`json/standings/` 配下の AC 比率モデルは、元リポジトリのモデルデータと、AtCoder の公開結果および提出データから集計した AC 比率をまとめたものです。個人を特定できる情報は含みません。

## ライセンス

MIT License

- Original work: Copyright (c) iilj
  - https://github.com/iilj/atcoder-standings-difficulty-analyzer
- Modifications: Copyright (c) 2026 Rino-program

詳細は [LICENSE](LICENSE) を参照してください。
