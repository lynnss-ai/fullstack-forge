# Component Spec — {组件名}

## 概述
- **用途**：一句话说明这个组件做什么
- **使用场景**：在哪些页面/场景下使用
- **设计参考**：Figma / Pencil 链接

## Props
| 名称 | 类型 | 必填 | 默认值 | 说明 |
|---|---|---|---|---|
| variant | `'primary' \| 'secondary'` | ✗ | `'primary'` | 视觉变体 |
| size | `'sm' \| 'md' \| 'lg'` | ✗ | `'md'` | 尺寸 |
| disabled | `boolean` | ✗ | `false` | 禁用态 |
| onClick | `() => void` | ✗ | — | 点击回调 |
| children | `ReactNode` | ✓ | — | 内容 |

## 状态
- 默认（default）
- Hover
- Active / Pressed
- Disabled
- Loading
- Focus（键盘）

## 交互
- 点击 / 长按 / 悬停 / 键盘

## 无障碍（a11y）
- ARIA 角色
- 键盘可达
- 焦点样式

## 响应式
- 移动端表现
- 平板表现
- 桌面端表现

## 示例
```tsx
<Button variant="primary" size="md" onClick={handleClick}>
  Submit
</Button>
```

## 边界情况
- 内容超长怎么办
- 异步加载怎么办
- 错误态怎么办
