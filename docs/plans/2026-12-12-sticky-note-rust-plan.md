# sticky note Rust/Tauri 重写 —— 实现计划

- 日期：2026-12-12
- 前置 spec：`docs/superpowers/specs/2026-12-12-sticky-note-rust-design.md`
- 技术栈：Tauri 2 + Svelte 5 + TypeScript，仅 Windows x64

## Phase 0 — 骨架

- [ ] 0.1 定仓库位置（见下方「待定」）
- [ ] 0.2 初始化 Tauri 2 + Svelte 5 + TS 项目，`dev` 能跑起来
- [ ] 0.3 配无边框透明窗口（`decorations:false` + `transparent:true`）
- [ ] 0.4 图标：`sticky-note.svg` → 多尺寸 `.ico`，构建时写入 exe

## Phase 1 — Rust 后端

- [ ] 1.1 数据模型：`Note` / `HistoryEntry` / `Settings`（serde，字段与 spec 一致）
- [ ] 1.2 `store.rs`：load/save（临时文件 + 原子重命名），`#[test]` 覆盖增删改/历史/排序
- [ ] 1.3 `commands.rs`：notes CRUD、settings get/set、窗口控制（置顶/锁定/隐藏）、托盘
- [ ] 1.4 `export.rs`：`rust_xlsxwriter` 导出 Excel，`#[test]` 生成一个最小 xlsx
- [ ] 1.5 `tauri-plugin-autostart` 接入（自启开关）

## Phase 2 — Svelte 前端

- [ ] 2.1 App 骨架：无边框圆角卡片 + 右上角按钮排（隐藏/锁定/置顶/设置）
- [ ] 2.2 便签列表：新增/编辑/完成/删除/颜色标记
- [ ] 2.3 拖拽排序（原生 HTML5 DnD，改 `order`）
- [ ] 2.4 颜色系统：7 预设 + 取色板 + 透明度滑杆（纸/文字/界面三组）
- [ ] 2.5 修改历史 modal（内容+颜色 before/after）
- [ ] 2.6 设置面板：背景图/背景色/透明度/显示行数 + 导出 + 自启 + 关于
- [ ] 2.7 霞鹜文楷字体 `@font-face` 加载
- [ ] 2.8 锁定/解锁流程：托盘右键「解锁窗口」；锁定态窗口内按钮不可点

## Phase 3 — 打磨

- [ ] 3.1 窗口位置/尺寸持久化（启动恢复，move/resize 时保存）
- [ ] 3.2 键盘可访问性（Esc 关闭弹层、Enter 保存，对齐原版 v1.0.4 行为）
- [ ] 3.3 拖拽区域：标题栏 `data-tauri-drag-region`，按钮区域不可拖

## Phase 4 — 打包发布

- [ ] 4.1 便携 zip：`sticky-note-<版本>-windows-x64.zip`
- [ ] 4.2 版本号统一 + 发布说明 + GitHub release

## 贯穿

- 前端关键纯逻辑（历史追加、order 计算）用轻量断言，不引测试框架
- 后端命令统一 `Result<T,String>`，前端 toast 提示

## 待定

- **仓库位置**：建议新建 `sticky-note-rs` 仓库（与现有补丁项目 `sticky-note` 分离，两个代码库互不干扰）；也可放现有仓库子目录。待确认后开始 0.2。
