# sticky note —— Rust/Tauri 重写设计（spec）

- 日期：2026-12-12
- 状态：已批准（待用户 review）

## 1. 目标与范围

把现有「sticky note」便签应用用 Rust 重写，作为 Windows 直接替代品。

已确认的决策：

| 项 | 决定 |
|---|---|
| 功能范围 | **完全对等**：现有全部功能都复刻 |
| 目标平台 | **仅 Windows x64**（首版；Linux/macOS 不做） |
| 数据 | **全新格式**，不兼容、不迁移旧 `%APPDATA%\todo-list\` 数据 |
| UI | **重新设计**（功能对等，外观更现代简洁） |
| 技术栈 | **Tauri 2 + Svelte 5 + TypeScript** |

### 非目标（明确不做）

- Linux（UOS/Deepin）、macOS 版本。
- 旧数据（`todo-list/data.json`、`settings.json`）读取或迁移。
- 原 Electron 应用的补丁/打包流水线（`patch-asar.sh` 等）——本设计不涉及，旧脚本保留不动。

## 2. 架构

```
sticky-note/
├─ src-tauri/              # Rust 后端（系统能力）
│  ├─ src/
│  │  ├─ main.rs           # 入口、窗口、托盘注册
│  │  ├─ commands.rs       # 对前端暴露的 Tauri 命令
│  │  ├─ store.rs          # 数据模型 + JSON 持久化
│  │  ├─ export.rs         # Excel 导出
│  │  └─ tray.rs           # 托盘菜单
│  ├─ Cargo.toml
│  └─ icons/
└─ src/                    # Svelte 5 前端（界面）
   ├─ lib/
   │  ├─ components/       # NoteItem / SettingsPanel / HistoryModal / ColorPicker 等
   │  ├─ stores.ts         # Svelte stores，与后端 sync
   │  └─ types.ts          # 与 Rust 侧对齐的 TS 类型
   └─ App.svelte
```

**职责划分**：

- **Rust 只做系统能力**：托盘、置顶、鼠标穿透、数据落盘、Excel 导出、开机自启、窗口位置/尺寸持久化。
- **Svelte 只做界面**：列表、拖拽排序、颜色、修改历史、设置面板、字体渲染。

前端通过 `invoke()` 调用后端命令；后端数据变更通过事件回推（或前端调用后主动刷新）。

## 3. 数据模型

存储位置：`%APPDATA%\sticky-note\data.json`（全新目录，不碰旧的 `todo-list`）。

```json
{
  "version": 1,
  "notes": [
    {
      "id": "uuid",
      "content": "…",
      "color": "#ffffff",
      "done": false,
      "createdAt": 1730000000000,
      "updatedAt": 1730000000000,
      "order": 0,
      "history": [
        {
          "at": 1730000000000,
          "oldContent": "…",
          "newContent": "…",
          "oldColor": "#…",
          "newColor": "#…"
        }
      ]
    }
  ],
  "settings": {
    "paperColor": "#2d2d2d",
    "textColor": "#ffffff",
    "uiColor": "#ffffff",
    "opacity": 1.0,
    "maxLines": 3,
    "backgroundImage": null,
    "backgroundColor": null,
    "alwaysOnTop": false,
    "locked": false,
    "autoLaunch": false,
    "window": { "x": 100, "y": 100, "width": 320, "height": 400 }
  }
}
```

约定：

- 排序用 `order`（拖拽只改相邻项的 `order`，不重排整个数组）。
- `done` 为 `true` 的便签进入「已完成」列表；恢复待办即 `done=false`。
- 时间统一存 Unix 毫秒时间戳（数字），前端负责展示格式。
- 写入用「临时文件 + 原子重命名」，避免写一半崩溃丢数据。

## 4. 功能映射（完全对等）

| 功能 | 实现方式 |
|---|---|
| 待办/已完成、颜色、历史、拖拽排序 | Svelte 组件 + store；编辑时追加 history |
| 置顶（图钉） | `window.set_always_on_top()` |
| 锁定（鼠标穿透） | `window.set_ignore_cursor_events()` |
| 隐藏到托盘 / 托盘菜单 | `TrayIcon`：单击显示/隐藏；右键「显示/隐藏、退出」 |
| 背景图/背景色/透明度/显示行数 | 透明无边框窗口 + CSS 控制（透明度用纸张 rgba，不做整窗透明，规避 Tauri 在 Windows 缺 `set_opacity`） |
| 便签纸/文字/界面颜色（各 9 预设 + 透明度） | `<input type=color>` + alpha 滑杆，存 settings |
| 导出 Excel | Rust `rust_xlsxwriter` |
| 开机自启 | `tauri-plugin-autostart` |
| 霞鹜文楷字体 | 随包 `@font-face` 加载 |
| 使用指南/关于 | 设置面板内一个 modal（不开独立窗口） |

## 5. UI 方向（重新设计）

- 无边框圆角卡片窗口，右上角一排极简线性图标按钮：**隐藏 → 锁定 → 置顶 → 设置**。
- 便签列表单行省略，显示行数由 `maxLines` 控制。
- 设置齿轮菜单：三组颜色（各 9 预设 + 透明度）+ 导出 Excel + 开机自启 + 关于。
- 拖拽排序用原生 HTML5 DnD，不引第三方库。
- 图标沿用现有 `sticky-note.svg` 风格（Apple 风极简线性）。

## 6. 错误处理与测试

- 后端命令统一返回 `Result<T, String>`；前端用 toast 提示，数据写失败不静默。
- Rust 单元测试：`store`（增删改/历史/排序）与 `export`（生成 xlsx）各一个最小 `#[test]`。
- 前端：关键纯逻辑（历史追加、order 计算）用轻量断言，不搭测试框架。
- 不引入 CI、不引入端到端测试框架（YAGNI）。

## 7. 分发

- 便携 zip：`sticky-note-<版本>-windows-x64.zip`，解压双击即用（与现在一致）。
- 图标：沿用 `sticky-note.svg`，构建时生成 `.ico` 写入 exe（沿用现有 resedit 流程或 Tauri 的 `tauri-build` 图标处理）。
- 不签名（与现状一致，SmartScreen 提示属正常）。

## 8. 风险与备注

- **鼠标穿透与拖拽区域冲突**：锁定后鼠标点不到窗口内任何按钮，因此解除锁定固定走**托盘右键菜单「解锁窗口」**（不依赖窗口内按钮）；锁定状态下窗口内按钮一律不可点。
- **无边框窗口拖拽**：自定义标题栏用 `data-tauri-drag-region`，按钮区域标记为不可拖。
- **WebView2 依赖**：Win10/11 自带；若用户系统缺失，首次运行需提示安装（Tauri 官方安装器可处理，首版先按「系统已带」处理，打包说明里注明）。
