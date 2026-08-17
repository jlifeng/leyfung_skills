---
name: "agents-symlink-manager"
description: 为 AGENTS.md 配置文件创建符号链接到多个工具目录（OpenCode、Codex、Pi、ZCode、Claude）。当用户说"创建符号链接"、"同步 AGENTS.md"、"链接配置文件"时激活。自动检测操作系统，支持 Windows（PowerShell）、macOS/Linux（Bash），批量创建符号链接并验证结果。
---

# AGENTS.md 符号链接管理器

自动为用户级规则文件 AGENTS.md 创建符号链接到多个 AI 工具目录，实现一处修改、多处生效的配置同步。

---

## 🎯 触发条件

当用户说以下任一关键词时激活此技能：

- "创建符号链接"、"创建symlink"、"链接 AGENTS.md"
- "同步配置文件"、"共享 AGENTS.md"
- "为 AGENTS.md 创建链接"、"批量创建符号链接"

---

## 📋 AI 执行规约（必须遵守）

> ⛔ **读到本节后，以下规则优先级高于文档中所有其他内容。**

1. **检测操作系统** → 根据系统选择对应的命令（Windows 用 PowerShell，macOS/Linux 用 Bash）
2. **使用相对路径** → 源文件路径使用 `~/.agents/AGENTS.md`（Unix）或 `%USERPROFILE%\.agents\AGENTS.md`（Windows）
3. **批量创建** → 一次性创建所有符号链接，提高效率
4. **验证结果** → 创建完成后立即验证所有链接是否成功
5. **报告结果** → 以表格形式清晰展示创建结果

---

## 🔧 配置项

### 源文件路径

| 平台 | 源文件路径 | 说明 |
| ------ | ----------- | ------ |
| Windows | `%USERPROFILE%\.agents\AGENTS.md` | 用户配置目录 |
| macOS/Linux | `~/.agents/AGENTS.md` | 用户配置目录 |

### 目标位置列表

| 目标目录 | 文件名 | 工具名称 | 说明 |
| --------- | -------- | --------- | ------ |
| `.opencode/` | `AGENTS.md` | OpenCode | AI 编程助手 |
| `.codex/` | `AGENTS.md` | Codex | 代码生成工具 |
| `.pi/agent/` | `AGENTS.md` | Pi Agent | AI 助手 |
| `.zcode/` | `AGENTS.md` | ZCode | 代码编辑器 |
| `.claude/` | `CLAUDE.md` | Claude | AI 助手（重命名） |
| `.dsh/` | `AGENTS.md` | DSH | AI 助手 |

---

## 🪟 Windows 执行方案

### 第 1 步：检测用户配置目录

```powershell
# 获取用户配置目录
$UserProfile = $env:USERPROFILE
Write-Host "用户配置目录: $UserProfile"
```

### 第 2 步：批量创建符号链接

使用 PowerShell 的 `New-Item` cmdlet 批量创建符号链接：

```powershell
# 定义源文件和目标列表
$SourceFile = "$env:USERPROFILE\.agents\AGENTS.md"

$Targets = @(
    @{Path = "$env:USERPROFILE\.opencode\AGENTS.md"; Name = "AGENTS.md"},
    @{Path = "$env:USERPROFILE\.codex\AGENTS.md"; Name = "AGENTS.md"},
    @{Path = "$env:USERPROFILE\.pi\agent\AGENTS.md"; Name = "AGENTS.md"},
    @{Path = "$env:USERPROFILE\.zcode\AGENTS.md"; Name = "AGENTS.md"},
    @{Path = "$env:USERPROFILE\.claude\CLAUDE.md"; Name = "CLAUDE.md"}
)

# 批量创建符号链接
foreach ($Target in $Targets) {
    try {
        # 检查目标目录是否存在，不存在则创建
        $TargetDir = Split-Path $Target.Path -Parent
        if (-not (Test-Path $TargetDir)) {
            New-Item -ItemType Directory -Path $TargetDir -Force | Out-Null
            Write-Host "✅ 创建目录: $TargetDir" -ForegroundColor Green
        }
        
        # 检查目标文件是否已存在
        if (Test-Path $Target.Path) {
            $ExistingItem = Get-Item $Target.Path -Force
            if ($ExistingItem.LinkType -eq "SymbolicLink") {
                Write-Host "⏭️  符号链接已存在: $($Target.Path)" -ForegroundColor Yellow
                continue
            } else {
                Write-Host "⚠️  文件已存在但不是符号链接: $($Target.Path)" -ForegroundColor Yellow
                continue
            }
        }
        
        # 创建符号链接
        New-Item -ItemType SymbolicLink -Path $Target.Path -Target $SourceFile -Force | Out-Null
        Write-Host "✅ 创建符号链接: $($Target.Path)" -ForegroundColor Green
    }
    catch {
        Write-Host "❌ 创建失败: $($Target.Path) - $($_.Exception.Message)" -ForegroundColor Red
    }
}
```

### 第 3 步：验证创建结果

```powershell
# 验证所有符号链接
Write-Host "`n📊 验证结果:" -ForegroundColor Cyan

$Results = @()
foreach ($Target in $Targets) {
    if (Test-Path $Target.Path) {
        $Item = Get-Item $Target.Path -Force -ErrorAction SilentlyContinue
        $Results += [PSCustomObject]@{
            '目标路径' = $Target.Path
            '状态' = if ($Item.LinkType -eq "SymbolicLink") { "✅ 成功" } else { "⚠️ 非符号链接" }
            '指向' = $Item.Target -join ', '
        }
    }
    else {
        $Results += [PSCustomObject]@{
            '目标路径' = $Target.Path
            '状态' = "❌ 不存在"
            '指向' = "N/A"
        }
    }
}

$Results | Format-Table -AutoSize
```

### 一键执行脚本（完整版）

```powershell
# ========================================
# AGENTS.md 符号链接批量创建脚本
# ========================================

$SourceFile = "$env:USERPROFILE\.agents\AGENTS.md"

# 检查源文件是否存在
if (-not (Test-Path $SourceFile)) {
    Write-Host "❌ 源文件不存在: $SourceFile" -ForegroundColor Red
    Write-Host "请先创建 AGENTS.md 文件" -ForegroundColor Yellow
    exit 1
}

Write-Host "📁 源文件: $SourceFile`n" -ForegroundColor Cyan

# 定义目标列表
$Targets = @(
    @{Path = "$env:USERPROFILE\.opencode\AGENTS.md"; Name = "AGENTS.md"; Tool = "OpenCode"},
    @{Path = "$env:USERPROFILE\.codex\AGENTS.md"; Name = "AGENTS.md"; Tool = "Codex"},
    @{Path = "$env:USERPROFILE\.pi\agent\AGENTS.md"; Name = "AGENTS.md"; Tool = "Pi Agent"},
    @{Path = "$env:USERPROFILE\.zcode\AGENTS.md"; Name = "AGENTS.md"; Tool = "ZCode"},
    @{Path = "$env:USERPROFILE\.claude\CLAUDE.md"; Name = "CLAUDE.md"; Tool = "Claude"},
    @{Path = "$env:USERPROFILE\.dsh\AGENTS.md"; Name = "AGENTS.md"; Tool = "DSH"}
)


$SuccessCount = 0
$SkipCount = 0
$FailCount = 0

# 批量创建
foreach ($Target in $Targets) {
    try {
        # 创建目标目录
        $TargetDir = Split-Path $Target.Path -Parent
        if (-not (Test-Path $TargetDir)) {
            New-Item -ItemType Directory -Path $TargetDir -Force | Out-Null
        }
        
        # 检查是否已存在
        if (Test-Path $Target.Path) {
            $ExistingItem = Get-Item $Target.Path -Force
            if ($ExistingItem.LinkType -eq "SymbolicLink") {
                Write-Host "⏭️  [$($Target.Tool)] 已存在: $($Target.Path)" -ForegroundColor Yellow
                $SkipCount++
                continue
            } else {
                Write-Host "⚠️  [$($Target.Tool)] 文件冲突: $($Target.Path)" -ForegroundColor Yellow
                $FailCount++
                continue
            }
        }
        
        # 创建符号链接
        New-Item -ItemType SymbolicLink -Path $Target.Path -Target $SourceFile -Force | Out-Null
        Write-Host "✅ [$($Target.Tool)] 创建成功: $($Target.Path)" -ForegroundColor Green
        $SuccessCount++
    }
    catch {
        Write-Host "❌ [$($Target.Tool)] 创建失败: $($_.Exception.Message)" -ForegroundColor Red
        $FailCount++
    }
}

# 显示统计
Write-Host "`n📊 执行结果:" -ForegroundColor Cyan
Write-Host "  ✅ 成功: $SuccessCount" -ForegroundColor Green
Write-Host "  ⏭️  跳过: $SkipCount" -ForegroundColor Yellow
Write-Host "  ❌ 失败: $FailCount" -ForegroundColor Red

# 验证所有链接
Write-Host "`n🔍 验证符号链接:" -ForegroundColor Cyan

$VerifyResults = @()
foreach ($Target in $Targets) {
    if (Test-Path $Target.Path) {
        $Item = Get-Item $Target.Path -Force -ErrorAction SilentlyContinue
        $VerifyResults += [PSCustomObject]@{
            '工具' = $Target.Tool
            '状态' = if ($Item.LinkType -eq "SymbolicLink") { "✅" } else { "⚠️" }
            '目标文件' = $Target.Name
            '指向' = if ($Item.LinkType -eq "SymbolicLink") { "AGENTS.md" } else { "非符号链接" }
        }
    }
    else {
        $VerifyResults += [PSCustomObject]@{
            '工具' = $Target.Tool
            '状态' = "❌"
            '目标文件' = $Target.Name
            '指向' = "不存在"
        }
    }
}

$VerifyResults | Format-Table -AutoSize

Write-Host "`n✨ 完成！现在所有工具都共享同一个 AGENTS.md 配置文件。" -ForegroundColor Green
```

---

## 🍎 macOS / Linux 执行方案

### 第 1 步：检测用户配置目录

```bash
# 获取用户配置目录
USER_HOME="$HOME"
echo "用户配置目录: $USER_HOME"
```

### 第 2 步：批量创建符号链接

使用 Bash 的 `ln -s` 命令批量创建符号链接：

```bash
#!/bin/bash

# ========================================
# AGENTS.md 符号链接批量创建脚本
# ========================================

SOURCE_FILE="$HOME/.agents/AGENTS.md"

# 检查源文件是否存在
if [ ! -f "$SOURCE_FILE" ]; then
    echo "❌ 源文件不存在: $SOURCE_FILE"
    echo "请先创建 AGENTS.md 文件"
    exit 1
fi

echo "📁 源文件: $SOURCE_FILE"
echo ""

# 定义目标列表
declare -A TARGETS=(
    ["$HOME/.opencode/AGENTS.md"]="OpenCode"
    ["$HOME/.codex/AGENTS.md"]="Codex"
    ["$HOME/.pi/agent/AGENTS.md"]="Pi Agent"
    ["$HOME/.zcode/AGENTS.md"]="ZCode"
    ["$HOME/.claude/CLAUDE.md"]="Claude"
    ["$HOME/.dsh/AGENTS.md"]="DSH"
)


SUCCESS_COUNT=0
SKIP_COUNT=0
FAIL_COUNT=0

# 批量创建
for TARGET_PATH in "${!TARGETS[@]}"; do
    TOOL_NAME="${TARGETS[$TARGET_PATH]}"
    TARGET_DIR=$(dirname "$TARGET_PATH")
    
    # 创建目标目录
    if [ ! -d "$TARGET_DIR" ]; then
        mkdir -p "$TARGET_DIR"
        echo "📁 创建目录: $TARGET_DIR"
    fi
    
    # 检查是否已存在
    if [ -L "$TARGET_PATH" ]; then
        echo "⏭️  [$TOOL_NAME] 符号链接已存在: $TARGET_PATH"
        ((SKIP_COUNT++))
        continue
    elif [ -e "$TARGET_PATH" ]; then
        echo "⚠️  [$TOOL_NAME] 文件冲突: $TARGET_PATH"
        ((FAIL_COUNT++))
        continue
    fi
    
    # 创建符号链接
    if ln -s "$SOURCE_FILE" "$TARGET_PATH"; then
        echo "✅ [$TOOL_NAME] 创建成功: $TARGET_PATH"
        ((SUCCESS_COUNT++))
    else
        echo "❌ [$TOOL_NAME] 创建失败: $TARGET_PATH"
        ((FAIL_COUNT++))
    fi
done

# 显示统计
echo ""
echo "📊 执行结果:"
echo "  ✅ 成功: $SUCCESS_COUNT"
echo "  ⏭️  跳过: $SKIP_COUNT"
echo "  ❌ 失败: $FAIL_COUNT"

# 验证所有链接
echo ""
echo "🔍 验证符号链接:"
echo ""

printf "%-15s %-6s %-15s %s\n" "工具" "状态" "目标文件" "指向"
printf "%-15s %-6s %-15s %s\n" "---" "---" "---" "---"

for TARGET_PATH in "${!TARGETS[@]}"; do
    TOOL_NAME="${TARGETS[$TARGET_PATH]}"
    TARGET_FILE=$(basename "$TARGET_PATH")
    
    if [ -L "$TARGET_PATH" ]; then
        LINK_TARGET=$(readlink "$TARGET_PATH")
        if [ "$LINK_TARGET" = "$SOURCE_FILE" ]; then
            printf "%-15s %-6s %-15s %s\n" "$TOOL_NAME" "✅" "$TARGET_FILE" "AGENTS.md"
        else
            printf "%-15s %-6s %-15s %s\n" "$TOOL_NAME" "⚠️" "$TARGET_FILE" "链接异常"
        fi
    elif [ -e "$TARGET_PATH" ]; then
        printf "%-15s %-6s %-15s %s\n" "$TOOL_NAME" "⚠️" "$TARGET_FILE" "非符号链接"
    else
        printf "%-15s %-6s %-15s %s\n" "$TOOL_NAME" "❌" "$TARGET_FILE" "不存在"
    fi
done

echo ""
echo "✨ 完成！现在所有工具都共享同一个 AGENTS.md 配置文件。"
```

---

## 🎨 执行流程图

```
用户触发技能
    ↓
检测操作系统 (Windows / macOS / Linux)
    ↓
检查源文件是否存在 (~/.agents/AGENTS.md)
    ├── 不存在 → 提示用户创建 → 结束
    └── 存在 → 继续
    ↓
批量创建符号链接
    ├── 检查目标目录是否存在
    │   └── 不存在 → 创建目录
    ├── 检查目标文件是否已存在
    │   ├── 已存在且为符号链接 → 跳过
    │   ├── 已存在但非符号链接 → 报告冲突
    │   └── 不存在 → 创建符号链接
    └── 记录结果（成功/跳过/失败）
    ↓
验证所有符号链接
    ↓
生成结果报告（表格形式）
    ↓
完成
```

---

## 📊 预期输出示例

### Windows (PowerShell)

```
📁 源文件: C:\Users\lifeng\.agents\AGENTS.md

✅ [OpenCode] 创建成功: C:\Users\lifeng\.opencode\AGENTS.md
✅ [Codex] 创建成功: C:\Users\lifeng\.codex\AGENTS.md
✅ [Pi Agent] 创建成功: C:\Users\lifeng\.pi\agent\AGENTS.md
✅ [ZCode] 创建成功: C:\Users\lifeng\.zcode\AGENTS.md
✅ [Claude] 创建成功: C:\Users\lifeng\.claude\CLAUDE.md
✅ [DSH] 创建成功: C:\Users\lifeng\.dsh\AGENTS.md

📊 执行结果:
  ✅ 成功: 6
  ⏭️  跳过: 0
  ❌ 失败: 0

🔍 验证符号链接:

工具      状态 目标文件    指向
----      ---- --------    ----
OpenCode  ✅   AGENTS.md   AGENTS.md
Codex     ✅   AGENTS.md   AGENTS.md
Pi Agent  ✅   AGENTS.md   AGENTS.md
ZCode     ✅   AGENTS.md   AGENTS.md
Claude    ✅   CLAUDE.md   AGENTS.md
DSH       ✅   AGENTS.md   AGENTS.md

✨ 完成！现在所有工具都共享同一个 AGENTS.md 配置文件。
```

### macOS / Linux (Bash)

```
📁 源文件: /Users/lifeng/.agents/AGENTS.md

✅ [OpenCode] 创建成功: /Users/lifeng/.opencode/AGENTS.md
✅ [Codex] 创建成功: /Users/lifeng/.codex/AGENTS.md
✅ [Pi Agent] 创建成功: /Users/lifeng/.pi/agent/AGENTS.md
✅ [ZCode] 创建成功: /Users/lifeng/.zcode/AGENTS.md
✅ [Claude] 创建成功: /Users/lifeng/.claude/CLAUDE.md
✅ [DSH] 创建成功: /Users/lifeng/.dsh/AGENTS.md

📊 执行结果:
  ✅ 成功: 6
  ⏭️  跳过: 0
  ❌ 失败: 0

🔍 验证符号链接:

工具            状态   目标文件        指向
---             ---    ---             ---
OpenCode        ✅     AGENTS.md       AGENTS.md
Codex           ✅     AGENTS.md       AGENTS.md
Pi Agent        ✅     AGENTS.md       AGENTS.md
ZCode           ✅     AGENTS.md       AGENTS.md
Claude          ✅     CLAUDE.md       AGENTS.md
DSH             ✅     AGENTS.md       AGENTS.md

✨ 完成！现在所有工具都共享同一个 AGENTS.md 配置文件。
```

---

## ⚠️ 注意事项

### 1. 源文件必须存在

如果 `~/.agents/AGENTS.md` 文件不存在，技能会提示用户先创建文件。

### 2. 文件冲突处理

如果目标位置已存在文件（非符号链接），技能会报告冲突并跳过，避免覆盖用户数据。

### 3. 符号链接已存在

如果目标位置已存在符号链接（指向正确的源文件），技能会跳过创建。

### 4. 权限要求

- **Windows**: 需要管理员权限或开发者模式才能创建符号链接
- **macOS/Linux**: 通常不需要特殊权限

### 5. 相对路径 vs 绝对路径

符号链接可以使用相对路径或绝对路径。本技能使用**绝对路径**，因为：

- ✅ 更加可靠，不受当前工作目录影响
- ✅ 跨平台兼容性更好
- ✅ 避免路径解析错误

---

## 🔍 故障排查

### 问题 1: Windows 提示"你没有足够的权限执行此操作"

**解决方案**:

1. 以管理员身份运行 PowerShell
2. 或在 Windows 设置中启用开发者模式：设置 → 更新和安全 → 开发者选项 → 开发者模式

### 问题 2: macOS/Linux 提示"Permission denied"

**解决方案**:

```bash
# 检查目录权限
ls -la ~/.agents/

# 如果需要，修改权限
chmod 755 ~/.agents/
```

### 问题 3: 符号链接创建成功但无法读取文件

**解决方案**:

```bash
# 检查源文件权限
ls -la ~/.agents/AGENTS.md

# 确保文件可读
chmod 644 ~/.agents/AGENTS.md
```

---

## 🎯 最佳实践

1. **定期验证**: 每次修改 AGENTS.md 后，验证所有符号链接是否正常工作
2. **备份源文件**: 在修改前备份 `~/.agents/AGENTS.md` 文件
3. **版本控制**: 将 AGENTS.md 文件放入 Git 仓库管理
4. **文档同步**: 在 AGENTS.md 中记录所有链接的目标位置

---

## 📝 示例 AGENTS.md 内容

```markdown
# AGENTS.md（用户级规则）

1. Do not act on it until the user confirms you have reached a shared understanding.
2. When replying, always use simplified Chinese.

## 代码提交

- **未经用户明确允许，不得执行任何 `git commit`（或其他形式的提交）。**
- 需要提交时（如一次任务完成、用户要求提交），先说明拟提交的内容与 commit message，经用户确认后再执行。
- 用户明确说"提交"、"commit"、"入库"等字眼，视为已授权本次提交。
- 不确定时，宁可先问，不要擅自提交。
```

---

## 🔗 相关技能

- `symlink-troubleshooting-yashu` - 符号链接故障排查与修复指南
- `link-type-detector-yashu` - Windows 软链接类型检测工具

---

## 📚 参考资料

- [Windows Symbolic Links](https://docs.microsoft.com/en-us/windows/win32/fileio/symbolic-links)
- [Linux ln Command](https://man7.org/linux/man-pages/man1/ln.1.html)
- [macOS Symbolic Links](https://developer.apple.com/library/archive/documentation/FileManagement/Conceptual/FileSystemProgrammingGuide/AccessingFilesandDirectories/AccessingFilesandDirectories.html)
