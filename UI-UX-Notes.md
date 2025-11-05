# 🎨 CSS設計とアクセシビリティ対応 -UI/UX Notes-
このページでは、ゼンレスゾーンゼロ ダメージ計算ツール（ZZZ Dmg Calc）における UI/UX 設計の方針と、CSS・アクセシビリティ対応の実装ルールをまとめます。

## 🧩 CSS設計方針
### BEM命名規則
- 基本形：`block__element--modifier`
- 例：
   - `card--two-column` → 2カラムレイアウトのカード
   - `kv__label` / `kv__value` → ラベルと値のペア
   - `result--fixed` → モバイル下部固定表示

### ユーティリティクラス
- 再利用性の高い小さなクラスを用意
- 例：
   - `.text-ellipsis` → 長いテキストを省略表示
   - `.u-fade-hover` → ホバー時にフェード効果

### レイアウト
- Flexbox / Grid を適材適所で利用
   - Flexbox → ラベルと値の横並び (`kv-list`)
   - Grid → 2カラムレイアウト (`card--two-column`)

## 📱 レスポンシブデザイン
- モバイルファーストで設計
- 1000px以上の画面幅では `.result--fixed` を非表示
- 小画面では横スクロールを許容し、情報を省略せず表示