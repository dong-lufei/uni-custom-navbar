# CustomNav - uni-app 自定义导航栏组件

基于 uni-app + Vue 3 构建的**微信小程序自定义导航栏**解决方案，通过精确计算状态栏高度与胶囊按钮尺寸，实现全机型完美适配的渐变色自定义导航栏。

## 技术栈

| 技术 | 说明 |
|------|------|
| uni-app | 跨平台框架，支持小程序 / App / H5 多端发布 |
| Vue 3 | 采用 Composition API + `<script setup>` 语法 |
| SCSS | 样式预处理器，支持变量与嵌套 |
| rpx | 响应式像素单位，基于 750rpx 设计稿自动适配 |
| easycom | uni-app 自动组件导入机制 |

## 核心特性

### 精确的胶囊按钮适配算法

通过 `uni.getWindowInfo()` 与 `uni.getMenuButtonBoundingClientRect()` 获取系统参数，精确计算导航栏各区域尺寸：

```
导航内容高度 = 胶囊高度 + (胶囊上边界 - 状态栏高度) × 2
导航栏总高度 = 状态栏高度 + 导航内容高度
胶囊右侧空间 = 屏幕宽度 - 胶囊左边距
```

确保自定义导航栏与原生胶囊按钮在任意机型上视觉对齐，解决了微信小程序自定义导航栏的**核心适配难点**。

### 作用域插槽（Scoped Slot）组件化设计

CustomNav 组件通过作用域插槽将胶囊按钮尺寸参数暴露给父组件：

```vue
<CustomNav>
  <template #default="{ menuHeight, menuRightSpace }">
    <!-- 自由定制导航栏内容，尺寸自动适配 -->
  </template>
</CustomNav>
```

实现**组件复用性**与**布局灵活性**的平衡，父组件可自由组合标题、搜索框、按钮等元素。

### CSS 变量驱动的主题系统

全局定义 CSS 变量，组件内通过 `var(--xxx)` 引用，支持一键切换主题：

```css
page {
  --status-bar-bg-gradient: linear-gradient(90deg, #667eea 0%, #764ba2 100%);
  --nav-bg-gradient: linear-gradient(135deg, #667eea 0%, #764ba2 50%, #f093fb 100%);
  --nav-text-color: #ffffff;
  --nav-input-bg: rgba(255, 255, 255, 0.25);
}
```

可轻松扩展为暗色模式或多主题切换方案。

### 一次性计算 + 全局缓存策略

导航栏参数在 `App.vue` 的 `onLaunch` 生命周期中计算一次并缓存至 `Storage`，各页面组件挂载时直接读取，避免每次渲染重复调用系统 API，提升性能。

### px → rpx 智能转换

组件内基于 `750 / screenWidth` 比率将系统 API 返回的 px 值转换为 rpx，保证跨机型一致性。

## UI 亮点

- **渐变导航栏**：状态栏紫蓝横向渐变 + 导航内容紫蓝粉立体渐变
- **毛玻璃搜索框**：半透明白色背景 + 半透明边框，视觉层次丰富
- **胶囊避让**：搜索框右侧间距等于胶囊区域右侧空间，内容不被胶囊遮挡
- **响应式布局**：全部使用 rpx 单位，基于 750rpx 设计稿自动适配不同屏幕

## 项目结构

```
custom-nav/
├── App.vue                    # 应用入口，初始化导航栏配置 + 全局主题变量
├── main.js                    # Vue 3 应用创建入口
├── pages.json                 # 页面路由 + easycom 自动扫描配置
├── manifest.json              # uni-app 应用配置（平台、权限等）
├── uni.scss                   # 全局 SCSS 变量
├── components/
│   └── CustomNav/
│       └── CustomNav.vue      # 自定义导航栏核心组件
├── pages/
│   └── index/
│       └── index.vue          # 首页：标题 + 搜索框导航栏示例
└── static/                    # 静态资源
```

## 技术亮点总结

1. **精确适配算法**：解决微信小程序自定义导航栏全机型适配的核心痛点
2. **Scoped Slot 设计**：高度可复用组件，支持任意内容组合
3. **CSS 变量主题化**：全局定义、组件引用，可扩展暗色/多主题
4. **计算一次全局复用**：onLaunch 缓存策略，避免重复系统 API 调用
5. **跨平台条件编译**：`#ifdef` / `#ifndef` 同时兼容 Vue 2/3，支持多端发布

## 运行方式

1. 使用 [HBuilderX](https://www.dcloud.io/hbuilderx.html) 打开项目
2. 运行 → 运行到小程序模拟器 → 微信开发者工具
3. 确保已安装并配置微信开发者工具路径