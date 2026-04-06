# claude-zh

Claude Code CLI 繁體中文說明工具。

將 `claude -h` 的英文參數說明即時翻譯為繁體中文（台灣用語），讓你更快找到需要的參數。

## 效果預覽

```
$ claude-zh -h

用法：claude [選項] [命令] [提示詞]

Claude Code — 預設啟動互動式工作階段，使用 -p/--print 進行非互動式輸出

選項：
  --model <model>       目前工作階段使用的模型。可用別名（如 'sonnet'、'opus'）或完整名稱
  -c, --continue        繼續目前目錄中最近的對話
  -p, --print           輸出回應後結束（適用於管線）
  ...
```

## 安裝

### 前置需求

- [Claude Code](https://docs.anthropic.com/en/docs/claude-code) 已安裝（`claude` 指令可用）
- Bash 4.0 以上（macOS 使用者：`brew install bash`）

### 步驟

```bash
git clone https://github.com/chaochih/claude-zh.git
cd claude-zh
chmod +x claude-zh
```

將路徑加入 `PATH`（擇一）：

```bash
# zsh
echo 'export PATH="$PATH:'$(pwd)'"' >> ~/.zshrc
source ~/.zshrc

# bash
echo 'export PATH="$PATH:'$(pwd)'"' >> ~/.bashrc
source ~/.bashrc
```

## 使用方式

```bash
# 顯示繁體中文版 claude -h
claude-zh -h

# 無色彩輸出（適用於管線或重新導向）
claude-zh --no-color -h

# 顯示 claude-zh 版本
claude-zh --version
```

## 運作原理

`claude-zh` 不是靜態翻譯檔。每次執行時，它會：

1. 即時呼叫 `claude -h` 取得最新的英文說明
2. 逐行解析輸出，對照 `translations.sh` 翻譯表
3. 將描述文字替換為繁體中文，旗標名稱保持英文原文
4. 遇到未翻譯的新參數，保留英文原文（不會遺漏任何資訊）

這意味著當 Claude Code 更新新增參數時，`claude-zh` 仍然能正常運作——新參數會以英文顯示，等待社群補上翻譯。

## 貢獻翻譯

歡迎協助翻譯！編輯 `translations.sh`，格式很簡單：

```bash
# 選項翻譯
TRANSLATIONS["--flag-name"]="中文翻譯"

# 命令翻譯（加 cmd: 前綴）
TRANSLATIONS["cmd:command-name"]="中文翻譯"
```

### 翻譯原則

- 使用繁體中文（台灣用語）
- 旗標名稱、技術名詞（如 JSON、UUID、MCP）保持英文
- 翻譯應簡潔明瞭，但不省略重要資訊
- 括號內的範例值保持英文（如 `'sonnet'`、`'opus'`）

## 授權

MIT License
