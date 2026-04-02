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
- エージェント選択時に呼び出すエージェント情報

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
  }, ...
}
```

**フィールド説明**
- **anby(name)**：キャラクター名
- **factionId**：陣営
- **specialtyId**：役割
- **attributeId**：属性
- **image**：アイコン画像のファイル名
- **rank**：キャラクターのランク
- **link**：HoYoWikiのページURLの末番

## 👾 enemies.json
- エネミー選択時に呼び出すエネミー情報 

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

**フィールド説明**
- trywing(name)：エネミー名
- **attrWeakId**：弱点属性
- **attrResistId**：耐性属性
- **image**：アイコン画像のファイル名
- **gif**：ドロップする強化素材の画像
- **link**：HoYoWikiのページURLの末番

## 📜 helpTexts.json
- （？）アイコンをクリックした時に呼び出すテキスト群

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

**フィールド説明**
- **data-key**：ヘルプテキストを呼び出すためのID
- **Text1, Text2**：ヘルプテキストとして表示されるテキスト。
   - `,`で区切ることにより`改行 <br>`することが可能。
   - HTMLタグやタグよるCSS装飾も利用可能でテキストに直接書き込むことで適用される。

##





## 🔗 関連ページ
- [Home](https://github.com/Maybe515/ZZZ-dmgCalc/wiki/Home) – Wikiのトップページ
- [Usage Guide](https://github.com/Maybe515/ZZZ-dmgCalc/wiki/Usage-Guide) – 詳細な操作ガイド
- [UI/UX Notes](https://github.com/Maybe515/ZZZ-dmgCalc/wiki/UI-UX-Notes) – CSS設計とアクセシビリティ対応