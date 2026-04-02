# 📘 JSON構造と拡張方法 -Data Structure-
このページでは、ゼンレスゾーンゼロ ダメージ計算ツール（ZZZ Dmg Calc）で使用している JSON データの構造について解説します。

## 📐 設計方針
- JSON駆動：UIはデータに依存し、コード修正なしでキャラや敵を追加可能
- 拡張性：新しいデータを追加しても既存構造を壊さない
- 国際化：多言語対応を前提に設計

## 🗂️ データファイルの構成
```
📂 root/
└─ 📁 assets/
   └─ 📂 data/
      ├── 📁 languages/    # 言語データ
      │   ├─ en.json       
      │   └─ jp.json       
      ├─ agents.json       # エージェント情報
      ├─ enemies.json      # エネミー情報
      └─ helpTexts.json    # ヘルプテキスト群
```

## 👤 agents.json
- エージェント選択時に読み込むエージェント情報

### 構造
```json
{
  "anby": { 
    "factionId": "cunning_hares", 
    "specialtyId": "stun", 
    "attributeId": "electric", 
    "image": "anby.webp", 
    "rank": "a", 
    "link": "2" 
  },
}
```

#### フィールド説明
- **anby (name)**：キャラクター名
- **factionId**：陣営
- **specialtyId**：役割
- **attributeId**：属性
- **image**：アイコン画像のファイル名
- **rank**：キャラクターのランク
- **link**：HoYoWikiのページURLの末番

## 👾 enemies.json
- エネミー選択時に読み込むエネミー情報 

### 構造
```json
{
  "tyrfing": { 
    "weakAttrId": ["ether", "ice"], 
    "resistAttrId": ["none"], 
    "image": "tyrfing.webp", 
    "link": "460" 
  },
  "newborn_dead_end_butcher": { 
    "weakAttrId": ["ether", "ice"], 
    "resistAttrId": ["none"], 
    "image": "newborn_dead_end_butcher.webp", 
    "gif": "ferocious_grip.gif", 
    "link": "417" 
  },
}
```

#### フィールド説明
- **tryfing (name)**：エネミー名
- **attrWeakId**：弱点属性
- **attrResistId**：耐性属性
- **image**：アイコン画像のファイル名
- **gif**：ドロップする強化素材の画像
- **link**：HoYoWikiのページURLの末番

## 📜 helpTexts.json
- （？）アイコンをクリックした時に読み込むテキスト群

### 構造
```json
{
  "data-key": {
    "text": [
      "Text1",
      "Text2"
    ]
  },
}
```

#### フィールド説明
- **data-key**：ヘルプテキストを参照するためのID。
   - HTMLのタグ内に記載された `data-key` の値と連携している。
      ```html
      <span class="info-circle info-btn" data-key="result">？</span>
      ```
- **Text1, Text2**：ヘルプテキストとして表示されるテキスト。
   - `,`で区切ることにより`改行 <br>`することが可能。
   - HTMLタグやタグよるCSS装飾も利用可能でテキストに直接書き込むことで適用される。

## 🌐 languages json
- 言語選択時に読み込む言語データ

### 構造
```json
{
  "data-i18n": "Text"
}
```

**記入例**
```json
// jp.json
{
  "headerTitle": "ゼンレスゾーンゼロ ダメージ計算ツール",
  "atk": "最終攻撃力 [N]",
  "agent.anby": "アンビー・デマラ",
  "faction.cunning_hares": "邪兎屋",
  "specialty.stun": "撃破",
  "attribute.electric": "電気",
  "enemy.tyrfing": "ティルヴィング"
}

// en.json
{
  "headerTitle": "Zenless Zone Zero Damage Calculate",
  "atk": "Attack [N]",
  "agent.anby": "Anby Demara",
  "faction.cunning_hares": "Cunning Hares",
  "specialty.stun": "Stun",
  "attribute.electric": "Electric",
  "enemy.tyrfing": "Tyrfing"
}
```

#### フィールド説明
- **data-i18n**：参照するためのID。
   - HTMLのタグ内に記載された `data-i18n` の値と連携している。
      ```html
      <label for="atk" class="form__label" data-i18n="atk">最終攻撃力 [N] </label>
      ```
   - Javascript上では `agents.json` や `enemies.json` の情報と連携する形で運用しており、関連するIDはカンマ区切りでカテゴライズしている。
   - 命名の仕方は基本的に英語表記を採用しており、小文字表記にし、スペースはアンダーバーに置換している。
- **Text**：言語ごとに置換させたいテキスト。

## 🔗 関連ページ
- [Home](https://github.com/Maybe515/ZZZ-dmgCalc/wiki/Home) – Wikiのトップページ
- [UI/UX Notes](https://github.com/Maybe515/ZZZ-dmgCalc/wiki/UI-UX-Notes) – CSS設計とアクセシビリティ対応