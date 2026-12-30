# character-muse

Muse AI 專用角色資產一條龍 Skill：先生成高精、反平均臉嘅 3:4 鎖臉大頭，經你確認後，再用 Muse Image 單張直出 16:9 無頭無頸人物三視圖。全程只用 Muse 原生圖片生成，唔需要外部生圖工具或外部 credits，但出圖會用你 Muse 帳戶自己嘅配額。

A character-asset skill for Muse AI: a face-locked 3:4 portrait first, then — after your approval — a single-shot 16:9 headless three-view character sheet, generated entirely with Muse's native image tool.

## 呢個 Skill 做咩

- **🎬 全套一條龍**（主力角色推薦）：3:4 鎖臉大頭 → 人工確認 → 16:9 無頭無頸三視圖
- **🎨 只整單張大頭**：純文捏臉／參考圖洗光精修／改造型／改皮膚質感
- **🧍 已有定稿大頭**：直接單張直出 16:9 人物三視圖
- **⚡ 配角／UGC 速出**：一步純文直出 16:9 四視圖（大頭＋正面＋90° 右側身＋背面）

Skill 只會喺你明確輸入 `/character-muse` 時啟用，唔會因為日常對話提到角色或相片而自動觸發。

## 使用界線

- 真人相只用你本人，或者已獲本人同意嘅相；未成年人要監護人同意。唔好用嚟冒充、誤導或者羞辱他人。
- 未滿 18 歲角色固定素顏、衣領不低於鎖骨、唔露肩、唔寫身材曲線。
- 測試樣本細，換角色或服裝未必次次成功，出圖後請逐項核對。

## 安裝（交俾 Muse.ai）

唔使開 Terminal，亦唔使自己解壓。開 [muse.ai](https://muse.ai) 新對話，將下面成段安裝指令貼上並送出，Muse 就會自己從 GitHub 下載同安裝：

```text
請幫我安裝呢個 Muse Skill：
https://github.com/co-dream/character-muse

請從呢個公開 GitHub repo 下載 SKILL.md 同 references/ 入面全部 4 份檔案，安裝做我帳戶嘅 custom skill，名稱 character-muse。保留所有檔案原文，唔好修改、撮寫或翻譯；設定為只喺我明確輸入 /character-muse 先啟用，絕不自動觸發。安裝前先檢查檔案清單同內容有冇要求密碼、API key、付款或上載私人資料；如有異常，先停低話我知。安裝完成後，請核實 skill 可以被搜尋到，並簡短列出已安裝檔案同啟用指令。唔好喺安裝期間生成任何圖片。
```

等 Muse 確認安裝完成就可以用。Skill 係安裝入 Muse 帳戶，唔係安裝入電腦或手機作業系統；同一個帳戶喺網頁、Mac App 同手機版都用到。

### 後備方法：手動上載 ZIP

如果 Muse 讀唔到 GitHub 連結，可以喺 repo 頁面撳 **Code → Download ZIP**，開 Muse 新對話，將 zip 原個上載（唔好先解壓），再貼上：

```text
請安裝附件 zip 入面嘅 character-muse Skill（SKILL.md 連同 references/ 內所有檔案），保留原文唔好修改，設定為只喺我輸入 /character-muse 先啟用（絕不自動觸發）。安裝完成後請簡短確認已裝好嘅檔案清單同指令名稱。
```

## 使用方法

喺 Muse 對話輸入：

```text
/character-muse
```

然後按選單揀路線（覆數字就得）。Custom skill 未必會出現喺 slash 選單，見唔到唔代表未裝好，直接手打指令就會啟用。

## 檔案結構

```text
SKILL.md                        # Skill 主檔（只限 /character-muse 觸發）
references/
  craniofacial-catalog.md       # 骨相／面型目錄
  muse-portrait.md              # 鎖臉大頭 Prompt 規格
  muse-sheet.md                 # 三視圖 Prompt 規格
  scene-lighting.md             # 場景燈光參考
CHANGELOG.md                    # 版本改動紀錄（唔使安裝）
README.md                       # 本說明
LICENSE                         # MIT License
```

## 參考與鳴謝

設計時參考過以下公開分享嘅思路；v2 起相關範本已用自己文字重寫。兩位作者同本 Skill 冇合作或背書關係。

- Billel（[@billelxyz](https://x.com/billelxyz/status/2134231591895322866)）：一張圖並排多個視角嘅角色設定圖。
- Joey 嘅 Castkit：無頭空領口服裝展示、無影平光底圖。

## License

係，呢個 Skill 採用 **MIT License**，版權屬於 Tai (co-dream)。你可以自由使用、修改同再分發，只需保留版權同授權聲明。詳見 [LICENSE](LICENSE)。
