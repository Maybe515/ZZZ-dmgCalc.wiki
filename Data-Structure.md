# 📘 JSON構造と拡張方法 -Data Structure-
このページでは、ゼンレスゾーンゼロ ダメージ計算ツール（ZZZ Dmg Calc）で使用している JSON データの構造と、データを追加する方法について解説します。

## 🗂️ データファイルの構成
```
📂 project-root/
└─📂 json/
   ├─agents.json        # エージェント情報
   ├─enemies.json       # エネミー情報
   └─helpTexts.json     # ヘルプテキスト群
```
- `agents.json`：エージェント選択時に呼び出すエージェント情報
- `enemies.json`：エネミー選択時に呼び出すエネミー情報 
- `helpTexts.json`：（？）をクリックした時に呼び出すテキスト群

## 👤 agents.json の構造
```json
{
  "アンビー・デマラ": { 
    "faction": "邪兎屋", 
    "specialty": "撃破", 
    "attribute": "電気", 
    "image": "anby.webp", 
    "rank": "a", 
    "link": "2" 
  },
}
```

**フィールド説明**
- アンビー・デマラ(name)：プルダウンに表示されるキャラクター名
- **faction**：陣営
- **specialty**：役割
- **attribute**：属性
- **image**：アイコン画像のファイル名
- **rank**：キャラのランク
- **link**：HoYoWikiのキャラページURLの末番

## 👾 enemies.json の構造
```json
{
  "ティルヴィング": { 
    "attrWeak": "氷、エーテル" , 
    "attrResist": "なし" }
  }
}
```

**フィールド説明**
- ティルヴィング(name)：プルダウンに表示されるエネミー名
- **attrWeak**：弱点属性
- **attrResist**：耐性属性

## 📜 helpTexts.json の構造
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
- **text**：ヘルプテキストとして表示されるテキスト。
   - `,`で区切ることにより`改行 <br>`することが可能。
   - HTMLタグやタグよるCSS装飾も利用可能。

## 📐 設計方針
- JSON駆動：UIはデータに依存し、コード修正なしでキャラや敵を追加可能
- 拡張性：新しいデータを追加しても既存構造を壊さない
- 国際化：多言語対応を前提に設計

## 🔗 関連ページ
- [Home](https://github.com/Maybe515/ZZZ-dmgCalc/wiki/Home) – Wikiのトップページ
- [Getting Started](https://github.com/Maybe515/ZZZ-dmgCalc/wiki/Getting-Started) – 基本的な導入手順
- [Usage Guide](https://github.com/Maybe515/ZZZ-dmgCalc/wiki/Usage-Guide) – 詳細な操作ガイド
- [UI/UX Notes](https://github.com/Maybe515/ZZZ-dmgCalc/wiki/UI-UX-Notes) – CSS設計とアクセシビリティ対応