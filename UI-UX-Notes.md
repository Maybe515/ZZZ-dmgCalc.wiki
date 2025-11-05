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
- 小画面では横スクロールを許容

## ♿ アクセシビリティ対応
### セマンティックHTML
- 意味のあるタグを優先
   - 見出し → `<h1>〜<h3>`
   - リスト → `<ul>/<li>`
   - 入力フォーム → `<label>` と `<input>` の関連付け

### ARIA属性
- 計算モード切替や非表示要素に適切なARIA属性を付与
   - 例：`aria-expanded="true/false"`
   - 例：`role="alert"` で計算結果をスクリーンリーダーに通知

### キーボード操作
- すべての操作が Tabキーで移動可能
- フォーカス時に視覚的なアウトラインを残す（`outline`を消さない）

## ✅ 設計の原則
- 明確さ：クラス名は役割が一目でわかるように
- 拡張性：将来的な多言語対応や新UI追加に耐えられる設計
- 一貫性：BEM命名とユーティリティクラスを混在させず整理
- アクセシビリティ優先：見た目よりも「誰でも使える」ことを重視

## 🔗 関連ページ
- [Home](https://github.com/Maybe515/ZZZ-dmgCalc/wiki/Home) – Wikiのトップページ
- [Getting Started](https://github.com/Maybe515/ZZZ-dmgCalc/wiki/Getting-Started) – 基本的な導入手順
- [Usage Guide](https://github.com/Maybe515/ZZZ-dmgCalc/wiki/Usage-Guide) – 詳細な操作ガイド
- [Data Structure](https://github.com/Maybe515/ZZZ-dmgCalc/wiki/Data-Structure) – JSON構造と拡張方法
