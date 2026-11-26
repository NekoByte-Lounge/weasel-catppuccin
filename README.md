# Catppuccin for Weasel（小狼毫）

為 Windows 版 Rime 輸入法前端 **Weasel（小狼毫）** 設計的 Catppuccin 主題：橫向候選欄、圓角視窗與 Mauve 膠囊高亮，內建 Catppuccin 四種官方口味。

候選窗示意：`1 你　2 尼　3 呢　4 泥　5 擬`，其中選中的候選以 Mauve 圓角膠囊標示。

## 特色

- **橫向候選欄**：`horizontal: true`，適合寬螢幕與短候選。
- **圓角**：候選窗圓角 12px，選中候選的膠囊圓角 10px。
- **四種口味**：Mocha、Macchiato、Frappé、Latte，全部使用 Catppuccin 官方色值。
- **明暗自動配對**：一般模式使用 Frappé，Windows 深色模式自動切換 Mocha（可自行改）。
- **Mauve 強調色**：選中候選、預編輯文字、翻頁箭頭統一使用 Mauve。
- **柔和陰影**：8px 陰影搭配 1px surface0 邊框，貼近 Windows 11 觀感。
- **註解完整**：所有設定都有中文註解，方便自行調整。

## 相容性

- 實測環境：**Weasel 0.17.4**、**Rime 1.13.1**、Windows 11。
- 需要支援 `style/layout` 巢狀設定的 Weasel 版本。
- `color_scheme_dark` 需要系統深色模式支援（Windows 10 1809 以上）。

## 安裝

1. 按 `Win + R`，輸入 `%APPDATA%\Rime` 後開啟資料夾。
2. 備份原有的 `weasel.custom.yaml`（如果沒有就略過）。
3. 將本倉庫的 [`weasel.custom.yaml`](weasel.custom.yaml) 複製到該資料夾。
4. 重新部署：
   - 右鍵點擊小狼毫托盤圖示 →「重新部署」；
   - 或執行安裝目錄中的 `WeaselDeployer.exe /deploy`。
5. 在任意輸入框打幾個字，確認候選窗樣式。

> **注意**：如果你原本的 `weasel.custom.yaml` 還有其他設定（例如 `app_options`），請手動合併 `patch:` 內容，不要直接覆蓋。
>
> 小狼毫的「輸入法設定」視窗會重新排版 `weasel.custom.yaml` 並移除註解；本倉庫的檔案是保留註解的母本，建議修改這份後再複製到使用者目錄。

## 內建口味

| 口味 | 識別名 | 視窗底色 | 主要文字 | 強調色（Mauve） |
| --- | --- | --- | --- | --- |
| Mocha | `catppuccin_mocha` | `#1e1e2e` | `#cdd6f4` | `#cba6f7` |
| Macchiato | `catppuccin_macchiato` | `#24273a` | `#cad3f5` | `#c6a0f6` |
| Frappé | `catppuccin_frappe` | `#303446` | `#c6d0f5` | `#ca9ee6` |
| Latte | `catppuccin_latte` | `#eff1f5` | `#4c4f69` | `#8839ef` |

目前預設：

```yaml
"style/color_scheme": catppuccin_frappe
"style/color_scheme_dark": catppuccin_mocha
```

## 切換口味

修改 `weasel.custom.yaml` 開頭的兩行，然後重新部署：

```yaml
# 全部使用 Mocha
"style/color_scheme": catppuccin_mocha
"style/color_scheme_dark": catppuccin_mocha
```

```yaml
# 跟隨系統：淺色 Latte、深色 Mocha
"style/color_scheme": catppuccin_latte
"style/color_scheme_dark": catppuccin_mocha
```

也可以直接在小狼毫的「輸入法設定」視窗中選擇配色。

## 自訂

### 圓角與間距

```yaml
layout:
  corner_radius: 12      # 候選窗圓角
  round_corner: 10       # 選中候選膠囊圓角
  margin_x: 14
  margin_y: 8
  candidate_spacing: 18
  hilite_padding_x: 9
  hilite_padding_y: 4
  shadow_radius: 8
```

- 想要更圓：把 `corner_radius` / `round_corner` 調大。
- 想要更緊湊：減少 `margin_x`、`margin_y`、`candidate_spacing`。

### 換強調色

把四種口味中的以下鍵改成其他 Catppuccin 色：

- `hilited_candidate_back_color`（選中候選底色）
- `hilited_text_color`（預編輯文字）
- `hilited_mark_color`
- `nextpage_color` / `prevpage_color`

選中候選上的文字色（`hilited_candidate_text_color`、`hilited_label_color`、`hilited_comment_text_color`）建議維持該口味的 base 色，對比最清楚。

| 強調色 | Mocha | Macchiato | Frappé | Latte |
| --- | --- | --- | --- | --- |
| Mauve（預設） | `#cba6f7` | `#c6a0f6` | `#ca9ee6` | `#8839ef` |
| Blue | `#89b4fa` | `#8aadf4` | `#8caaee` | `#1e66f5` |
| Lavender | `#b4befe` | `#b7bdf8` | `#babbf1` | `#7287fd` |
| Peach | `#fab387` | `#f5a97f` | `#ef9f76` | `#fe640b` |
| Teal | `#94e2d5` | `#8bd5ca` | `#81c8be` | `#179299` |

### 顏色格式

本主題使用 `color_format: rgba`，顏色寫成 `0xRRGGBBAA`，其中 `AA` 是透明度，`ff` 為不透明。例如 Mocha 的 Mauve `#cba6f7` 要寫成：

```yaml
hilited_candidate_back_color: 0xcba6f7ff
```

若改成 `color_format: abgr`，則要按 `0xAABBGGRR` 重新排列。

### 字型與字級

```yaml
font_face: "Microsoft YaHei UI, Microsoft YaHei"
font_point: 15
label_font_point: 13
comment_font_point: 12
```

`font_face` 支援逗號分隔的後備字型。若想用 Segoe UI，可改成 `"Segoe UI, Microsoft YaHei UI"`。

## 檔案結構

```text
.
├── weasel.custom.yaml   # 主題設定（複製到 %APPDATA%\Rime 使用）
├── README.md            # 本文件
└── .gitignore
```

## 授權與致謝

- 配色取自 [Catppuccin](https://catppuccin.com/)（MIT License）。
- 設定選項參考 [Rime Weasel Wiki](https://github.com/rime/weasel/wiki)：
  - [Weasel 定製化](https://github.com/rime/weasel/wiki/Weasel-%E5%AE%9A%E5%88%B6%E5%8C%96)
  - [小狼毫配色方案](https://github.com/rime/weasel/wiki/%E5%AE%9A%E5%88%B6%E5%B0%8F%E7%8B%BC%E6%AF%AB%E9%85%8D%E8%89%B2)
  - [示例](https://github.com/rime/weasel/wiki/%E7%A4%BA%E4%BE%8B)
- 本設定檔可自由修改與分享。
