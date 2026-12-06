# dsh-session-prompts 项目记忆

## 关键决策

### 槽位选择
- 原使用 `conversation.input.dock`（输入框上方全宽条）
- 改为 `conversation.input.left`（输入框内工具栏行，与权限按钮同排）
- 原因：用户要求放到输入框里面，且放在权限选择按钮旁边

### 不使用 `conversation.composer.dock`
- 该槽渲染在 `InputBar` 的 `div.dock` 中，但该容器在 `.card` 外部（输入框卡片下方），无法真正放进输入框内部

### 不使用 CSS overlay 方案
- 依赖宿主 DOM 结构，脆弱，不如 slot 方案稳定

## 样式策略
- Dock 组件以 `inline-flex` 行内渲染，紧凑适应 24px 工具栏高度
- popup 从组按钮向上展开（因为工具栏在输入框底部）
- 字体 12px，圆角 6px，与工具栏其他控件一致
