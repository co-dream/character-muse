# character-Muse

Muse AI 專用角色資產一條龍 Skill：高精反平均臉大頭鎖臉（3:4）＋ Muse Image 單張直出 16:9 無頭無頸人物三視圖，支援參考圖洗光、改造型、皮膚改圖及配角／UGC 一槍 4 視圖。全程只用 Muse 原生 Muse Image，唔扣任何外部工具 credits。

A character-asset skill for Muse AI: face-locked 3:4 portrait, then a single-shot 16:9 headless three-view character sheet, generated entirely with Muse's native image tool.

## 安裝（Muse，Mac／網頁／手機通用）

Skill 係安裝入 Muse 帳戶，唔係安裝入 macOS 或任何作業系統，唔使開 Terminal。

1. 喺呢個 repo 頁面撳 **Code → Download ZIP**，下載成個 repo。
2. 開 Muse（Mac App、網頁版或手機版都得），開新對話，將下載返嚟嘅 zip **原個上載**（唔好先解壓）。
3. 貼上以下提示詞並送出：

   ```text
   請安裝附件 zip 入面嘅 character-Muse Skill（SKILL.md 連同 references/ 內所有檔案），保留原文唔好修改，設定為只喺我輸入 /character-muse 先啟用（絕不自動觸發）。安裝完成後請簡短確認已裝好嘅檔案清單同指令名稱。
   ```

4. 等 Muse 確認安裝完成。之後手打 `/character-muse` 即可使用。

> Custom skill 未必會出現喺 slash 選單，見唔到唔代表未裝好，直接手打指令就會啟用。Skill 跟 Muse 帳戶，裝一次之後同一個帳戶喺各裝置都用到。

## 用法

輸入 `/character-muse` 後揀路線：

1. **全套一條龍**（主力角色推薦）：先出 3:4 鎖臉大頭 → 人工確認 → 單張直出 16:9 無頭無頸三視圖
2. **只整單張大頭**：純文捏臉／附相洗光精修／改造型／改皮膚質感
3. **已有定稿大頭**：直接單張直出 16:9 人物三視圖
4. **配角／UGC 速出**：一步純文直出 16:9 四視圖（大頭＋正面＋90° 右側身＋背面）

## 檔案結構

```text
SKILL.md                        # Skill 主檔（只限 /character-muse 觸發）
references/
  craniofacial-catalog.md       # 骨相／面型目錄
  muse-portrait.md              # 鎖臉大頭 Prompt 規格
  muse-sheet.md                 # 三視圖 Prompt 規格
  scene-lighting.md             # 場景燈光參考
LICENSE                         # MIT
```

## 授權

MIT License，版權 Tai (co-dream)。詳見 [LICENSE](LICENSE)。
