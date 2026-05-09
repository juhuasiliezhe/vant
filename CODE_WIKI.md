# Vant Code Wiki

> Vant 移动端组件库完整代码文档

## 目录

- [项目概述](#项目概述)
- [项目架构](#项目架构)
- [核心模块](#核心模块)
- [组件体系](#组件体系)
- [工具函数](#工具函数)
- [混合系统](#混合系统)
- [国际化](#国际化)
- [样式系统](#样式系统)
- [构建系统](#构建系统)
- [类型定义](#类型定义)
- [依赖关系](#依赖关系)
- [项目运行](#项目运行)

---

## 项目概述

### 项目简介

**Vant** 是有赞前端团队开源的移动端组件库，基于 Vue 2.0 开发，专为移动端产品设计。

**核心特性：**
- 50+ 高质量移动端组件
- 90% 以上的单元测试覆盖率
- 完善的文档和演示
- 支持 babel-plugin-import 按需引入
- 支持自定义主题
- 支持国际化 (i18n)
- 支持 TypeScript
- 支持 SSR

### 项目信息

| 属性 | 值 |
|------|-----|
| 项目名称 | vant |
| 当前版本 | 1.6.16 |
| 技术栈 | Vue 2.6+ / JavaScript / TypeScript / LESS |
| 许可证 | MIT |
| 仓库地址 | git@github.com:youzan/vant.git |

---

## 项目架构

### 目录结构

```
/workspace/
├── build/                    # 构建脚本
│   ├── build-entry.js       # 生成入口文件
│   ├── build-components.js  # 构建组件
│   ├── build-lib.js         # 构建库文件
│   ├── build-style.js       # 构建样式
│   ├── webpack.dev.js       # 开发环境配置
│   ├── webpack.build.js     # 生产构建配置
│   └── webpack.doc.js       # 文档构建配置
├── docs/                     # 文档站点源码
│   ├── src/                 # 文档源码
│   └── markdown/            # Markdown 文档
├── packages/                 # 组件源码包
│   ├── utils/               # 工具函数
│   ├── mixins/              # Vue 混合
│   ├── style/               # 基础样式
│   ├── locale/              # 国际化
│   └── [component]/         # 各组件
│       ├── index.js/tsx     # 组件入口
│       ├── index.less       # 组件样式
│       ├── demo/            # 演示代码
│       ├── test/            # 单元测试
│       └── zh-CN.md/en-US.md # 文档
├── test/                     # 测试配置
├── types/                    # TypeScript 类型定义
├── package.json             # 项目配置
├── tsconfig.json            # TypeScript 配置
├── jest.config.js           # Jest 测试配置
└── babel.config.js          # Babel 配置
```

### 核心设计模式

1. **函数式组件模式**: 使用 `sfc()` 包装器创建统一接口
2. **BEM 命名规范**: 组件样式采用 BEM 方法论
3. **混合复用模式**: 通过 mixins 实现跨组件功能共享
4. **单例模式**: Overlay 等全局组件采用单例管理

---

## 核心模块

### 入口文件 (`packages/index.ts`)

入口文件通过 `build/build-entry.js` 自动生成，包含：

```typescript
// 导出所有组件
import { Button, Dialog, Toast, ... } from './packages';

// 全局安装
const install = (Vue: VueConstructor) => {
  components.forEach(Component => {
    Vue.use(Component);
  });
};

// CDN 使用
if (typeof window !== 'undefined' && window.Vue) {
  install(window.Vue);
}

export default {
  install,
  version: '1.6.16'
};
```

**导出内容：**
- `install` - Vue 插件安装函数
- `version` - 版本号
- 所有组件的独立导出

---

## 组件体系

### 组件分类

#### 表单组件

| 组件 | 文件路径 | 说明 |
|------|---------|------|
| Button | `packages/button/index.tsx` | 按钮组件 |
| Field | `packages/field/index.js` | 输入框组件 |
| Switch | `packages/switch/index.tsx` | 开关组件 |
| SwitchCell | `packages/switch-cell/index.tsx` | 开关单元格 |
| Stepper | `packages/stepper/index.js` | 步进器 |
| Slider | `packages/slider/index.js` | 滑块 |
| Picker | `packages/picker/index.js` | 选择器 |
| DatetimePicker | `packages/datetime-picker/index.js` | 日期时间选择器 |
| Search | `packages/search/index.tsx` | 搜索框 |
| Radio | `packages/radio/index.js` | 单选框 |
| Checkbox | `packages/checkbox/index.js` | 多选框 |
| Rate | `packages/rate/index.tsx` | 评分组件 |
| Uploader | `packages/uploader/index.js` | 文件上传 |
| PasswordInput | `packages/password-input/index.tsx` | 密码输入框 |
| NumberKeyboard | `packages/number-keyboard/index.js` | 数字键盘 |

#### 展示组件

| 组件 | 文件路径 | 说明 |
|------|---------|------|
| Cell | `packages/cell/index.tsx` | 单元格 |
| CellGroup | `packages/cell-group/index.tsx` | 单元格组 |
| Card | `packages/card/index.tsx` | 卡片 |
| Collapse | `packages/collapse/index.js` | 折叠面板 |
| CollapseItem | `packages/collapse-item/index.js` | 折叠项 |
| Progress | `packages/progress/index.js` | 进度条 |
| Circle | `packages/circle/index.js` | 环形进度 |
| Tag | `packages/tag/index.tsx` | 标签 |
| Badge | `packages/badge/index.js` | 徽标 |
| BadgeGroup | `packages/badge-group/index.js` | 徽标组 |
| NoticeBar | `packages/notice-bar/index.js` | 通知栏 |
| ImagePreview | `packages/image-preview/ImagePreview.js` | 图片预览 |
| Panel | `packages/panel/index.tsx` | 面板 |
| GoodsAction | `packages/goods-action/index.tsx` | 商品操作栏 |
| Tab | `packages/tab/index.js` | 标签页 |
| Tabs | `packages/tabs/index.js` | 标签页容器 |
| TreeSelect | `packages/tree-select/index.tsx` | 树形选择 |

#### 反馈组件

| 组件 | 文件路径 | 说明 |
|------|---------|------|
| Dialog | `packages/dialog/Dialog.js` | 对话框 |
| Toast | `packages/toast/Toast.js` | 轻提示 |
| Notify | `packages/notify/Notify.tsx` | 通知消息 |
| Loading | `packages/loading/index.tsx` | 加载指示器 |
| ActionSheet | `packages/actionsheet/index.tsx` | 底部动作面板 |

#### 业务组件

| 组件 | 文件路径 | 说明 |
|------|---------|------|
| Sku | `packages/sku/Sku.js` | SKU 选择器 |
| Area | `packages/area/index.js` | 地区选择 |
| AddressEdit | `packages/address-edit/index.js` | 地址编辑 |
| AddressList | `packages/address-list/index.tsx` | 地址列表 |
| ContactCard | `packages/contact-card/index.tsx` | 联系人卡片 |
| ContactEdit | `packages/contact-edit/index.js` | 联系人编辑 |
| ContactList | `packages/contact-list/index.tsx` | 联系人列表 |
| Coupon | `packages/coupon/index.js` | 优惠券 |
| CouponCell | `packages/coupon-cell/index.tsx` | 优惠券单元格 |
| CouponList | `packages/coupon-list/index.js` | 优惠券列表 |
| SubmitBar | `packages/submit-bar/index.tsx` | 提交栏 |

#### 导航组件

| 组件 | 文件路径 | 说明 |
|------|---------|------|
| NavBar | `packages/nav-bar/index.tsx` | 导航栏 |
| Tabbar | `packages/tabbar/index.js` | 标签栏 |
| TabbarItem | `packages/tabbar-item/index.js` | 标签栏项 |
| Sidebar | `packages/sidebar/index.js` | 侧边导航 |
| Pagination | `packages/pagination/index.js` | 分页 |
| Steps | `packages/steps/index.js` | 步骤条 |
| Step | `packages/step/index.js` | 步骤 |
| Swipe | `packages/swipe/index.js` | 轮播 |
| SwipeCell | `packages/swipe-cell/index.js` | 滑动单元格 |
| SwipeItem | `packages/swipe-item/index.js` | 轮播项 |

#### 布局组件

| 组件 | 文件路径 | 说明 |
|------|---------|------|
| Row | `packages/row/index.js` | 布局行 |
| Col | `packages/col/index.js` | 布局列 |
| Popup | `packages/popup/index.js` | 弹出层 |
| Overlay | `packages/overlay/index.tsx` | 遮罩层 |
| List | `packages/list/index.js` | 列表 |
| PullRefresh | `packages/pull-refresh/index.js` | 下拉刷新 |
| Waterfall | `packages/waterfall/index.js` | 瀑布流 |

#### 基础组件

| 组件 | 文件路径 | 说明 |
|------|---------|------|
| Icon | `packages/icon/index.tsx` | 图标 |
| Info | `packages/info/index.tsx` | 信息提示点 |
| Lazyload | `packages/lazyload/index.js` | 懒加载 |

### Button 组件详解

**文件位置**: `packages/button/index.tsx`

```typescript
// Props 类型定义
export type ButtonType = 'default' | 'primary' | 'info' | 'warning' | 'danger';
export type ButtonSize = 'large' | 'normal' | 'small' | 'mini';
export type ButtonProps = RouteProps & {
  tag: keyof HTMLElementTagNameMap | string;
  type: ButtonType;
  size: ButtonSize;
  text?: string;
  block?: boolean;
  plain?: boolean;
  round?: boolean;
  square?: boolean;
  loading?: boolean;
  hairline?: boolean;
  disabled?: boolean;
  nativeType?: string;
  loadingSize: string;
  loadingText?: string;
  bottomAction?: boolean;
};
```

**核心实现**:
- 使用函数式组件模式，通过 `sfc()` 包装器创建
- 支持 JSX 语法渲染
- 集成路由功能 (支持 `to` 属性跳转)
- 使用 BEM 规范生成类名: `van-button van-button--primary`

### Dialog 组件详解

**文件位置**: `packages/dialog/Dialog.js`

**核心特性**:
- 基于 `PopupMixin` 混合
- 支持自定义标题、消息内容
- 支持确认/取消按钮配置
- 支持 `beforeClose` 回调进行异步关闭控制
- 支持按钮 loading 状态

```javascript
// 使用示例
Dialog.confirm({
  title: '提示',
  message: '确定要删除吗?',
  beforeClose: (action, done) => {
    // 异步操作
    deleteItem().then(() => done());
  }
});
```

### Toast 组件详解

**文件位置**: `packages/toast/Toast.js`

**核心特性**:
- 支持多种类型: `text`, `success`, `fail`, `loading`, `html`
- 支持 `forbidClick` 禁止点击穿透
- 支持自定义位置: `middle`, `top`, `bottom`
- 基于 `PopupMixin` 混合实现

### Sku 组件详解

**文件位置**: `packages/sku/Sku.js`

**子组件**:
- `SkuHeader` - SKU 头部
- `SkuRow` - SKU 行
- `SkuRowItem` - SKU 选项
- `SkuStepper` - 数量选择器
- `SkuMessages` - 留言组件
- `SkuActions` - 操作按钮

**核心数据结构**:
```javascript
{
  sku: {
    tree: [{ k_s: 's1', v: [{ id, name, imgUrl }] }],
    list: [{ id, price, stock_num, s1: '1' }],
    price: '1.00-10.00',
    none_sku: false
  },
  goods: {
    picture: 'image-url'
  }
}
```

### Popup 组件详解

**文件位置**: `packages/popup/index.js`

**核心特性**:
- 基于 `PopupMixin` 混合
- 支持位置: `center`, `top`, `bottom`, `left`, `right`
- 支持懒渲染 (`lazyRender`)
- 支持自定义容器 (`getContainer`)
- 支持锁定滚动 (`lockScroll`)

---

## 工具函数

### 核心工具 (`packages/utils/index.ts`)

```typescript
// 工具函数导出
export { use } from './use';
export { isDef, isObj, isAndroid, isIOS, range, isInDocument, get, camelize, noop }
```

### BEM 工具 (`packages/utils/use/bem.ts`)

BEM 命名辅助工具，用于生成规范的 CSS 类名。

```typescript
import { useBEM } from './bem';

// 使用示例
const bem = useBEM('button');

// 生成类名
bem()                    // 'button'
bem('text')              // 'button__text'
bem({ disabled })        // 'button button--disabled'
bem('text', { disabled }) // 'button__text button__text--disabled'
```

### SFC 工具 (`packages/utils/use/sfc.ts`)

函数式组件包装器，统一组件创建方式。

```typescript
import { useSFC } from './sfc';

// 包装函数式组件
export default useSFC<Props, Events, Slots>(Component);
```

### i18n 工具 (`packages/utils/use/i18n.ts`)

国际化辅助工具。

```typescript
import { useI18N } from './i18n';

const t = useI18N('button');
t('cancel')  // 获取翻译文本
```

### 验证函数 (`packages/utils/validate/`)

| 文件 | 函数 | 说明 |
|------|------|------|
| `mobile.ts` | `isMobile(value)` | 验证手机号 |
| `email.ts` | `isEmail(value)` | 验证邮箱 |
| `number.ts` | `isNumber(value)` | 验证数字 |
| `src.ts` | `isSrc(value)` | 验证 URL |

### 功能性工具

| 文件 | 函数 | 说明 |
|------|------|------|
| `event.ts` | `on/off` | 事件绑定/解绑 |
| `scroll.ts` | `getScrollEventTarget` | 获取滚动事件目标 |
| `router.ts` | `functionalRoute` | 函数式路由处理 |
| `raf.ts` | ` raf / cancelRaf` | requestAnimationFrame 封装 |
| `deep-clone.ts` | `deepClone` | 深拷贝 |
| `deep-assign.ts` | `deepAssign` | 深合并 |
| `color.ts` | 颜色处理工具 | 颜色值处理 |

---

## 混合系统

### 混合目录结构

```
packages/mixins/
├── popup/           # 弹窗相关混合
│   ├── index.js     # PopupMixin
│   ├── context.ts   # 弹窗上下文
│   ├── overlay.ts   # 遮罩层管理
│   └── type.ts      # 类型定义
├── touch.js         # 触摸事件混合
├── click-outside.js # 点击外部混合
├── find-parent.js   # 查找父组件混合
├── checkbox.js      # 复选框混合
└── slots.js         # 插槽混合
```

### PopupMixin (`packages/mixins/popup/index.js`)

最核心的混合系统，为弹窗类组件提供通用功能。

**Props:**
```typescript
{
  value: Boolean,           // 控制显示/隐藏
  overlay: Boolean,         // 是否显示遮罩
  overlayStyle: Object,     // 遮罩样式
  overlayClass: String,     // 遮罩类名
  closeOnClickOverlay: Boolean, // 点击遮罩关闭
  zIndex: [String, Number], // 层级
  getContainer: [String, Function], // 挂载容器
  lockScroll: { type: Boolean, default: true }, // 锁定滚动
  lazyRender: { type: Boolean, default: true }  // 懒渲染
}
```

**核心方法:**
- `open()` - 打开弹窗
- `close()` - 关闭弹窗
- `move()` - 移动到指定容器
- `renderOverlay()` - 渲染遮罩
- `updateZIndex()` - 更新层级

### FindParentMixin (`packages/mixins/find-parent.js`)

用于查找并缓存父组件引用。

```javascript
{
  data() {
    return { parent: null }
  },
  methods: {
    findParent(name) {
      // 向上遍历查找指定名称的父组件
      let parent = this.$parent;
      while (parent) {
        if (parent.$options.name === name) {
          this.parent = parent;
          break;
        }
        parent = parent.$parent;
      }
    }
  }
}
```

### TouchMixin (`packages/mixins/touch.js`)

提供触摸事件处理能力。

```javascript
// 提供以下数据
{
  startX: Number,
  startY: Number,
  deltaX: Number,
  deltaY: Number,
  offsetX: Number,
  offsetY: Number,
  direction: String  // 'horizontal' | 'vertical'
}
```

---

## 国际化

### 目录结构

```
packages/locale/
├── index.ts              # 国际化主入口
└── lang/
    ├── zh-CN.ts          # 简体中文
    ├── zh-HK.ts          # 繁体中文(香港)
    ├── zh-TW.ts          # 繁体中文(台湾)
    ├── en-US.ts          # 英文
    └── tr-TR.ts          # 土耳其语
```

### 使用方式

```javascript
import Vue from 'vue';
import Locale from 'vant/packages/locale';

// 设置语言
Locale.use('en-US', enMessages);

// 添加语言包
Locale.add({
  'zh-CN': {
    cancel: '取消',
    confirm: '确认'
  }
});

// 获取当前语言文本
const messages = Locale.messages();
```

### 在组件中使用

```typescript
import { use } from '../utils';

const [sfc, bem, t] = use('button');

t('cancel')  // 返回当前语言的 '取消' 文本
```

---

## 样式系统

### 样式目录结构

```
packages/style/
├── var.less         # 主题变量
├── base.less        # 基础样式
├── reset.less       # 样式重置
├── normalize.less   # 标准化
├── animation.less   # 动画
├── mixins/
│   ├── clearfix.less    # 清除浮动
│   ├── ellipsis.less    # 文本省略
│   └── hairline.less    # 1px 边框
├── demo/
│   └── index.vue    # 样式演示
├── zh-CN.md
└── en-US.md
```

### 主题变量 (`packages/style/var.less`)

**颜色变量:**
```less
@black: #000;
@white: #fff;
@red: #f44;
@blue: #1989fa;
@orange: #ff976a;
@green: #07c160;
@gray: #c8c9cc;
```

**组件变量:** 每个组件都有对应的样式变量，如:
- `@button-default-height: 44px`
- `@dialog-width: 85%`
- `@toast-max-width: 70%`

### 动画 (`packages/style/animation.less`)

```less
.van-fade-enter-active,
.van-fade-leave-active {
  transition: opacity 0.3s;
}

.van-dialog-bounce-enter,
.van-dialog-bounce-leave {
  transition: transform 0.3s;
}
```

### Mixins

```less
// 单行文本省略
.ellipsis() {
  overflow: hidden;
  text-overflow: ellipsis;
  white-space: nowrap;
}

// 清除浮动
.clearfix() {
  &::after {
    content: "";
    display: table;
    clear: both;
  }
}

// 1px 边框
.hairline-bottom(@color: @border-color) {
  &::after {
    content: '';
    position: absolute;
    pointer-events: none;
    background-color: @color;
    transform: scaleY(0.5);
  }
}
```

---

## 构建系统

### 构建脚本 (`build/`)

#### build-entry.js

自动生成入口文件:
1. **构建 Vant 入口** (`packages/index.ts`)
   - 导入所有组件
   - 生成 `install` 函数
   - 导出所有组件

2. **构建演示入口** (`docs/src/demo-entry.js`)
   - 收集所有组件的 demo

3. **构建文档入口** (`docs/src/docs-entry.js`)
   - 收集所有 Markdown 文档

#### webpack.build.js

生产环境构建配置:

```javascript
{
  entry: { vant: './es/index.js' },
  output: {
    path: 'lib/',
    library: 'vant',
    libraryTarget: 'umd'
  },
  externals: {
    vue: { root: 'Vue', commonjs: 'vue', amd: 'vue' }
  }
}
```

### 构建命令

| 命令 | 说明 |
|------|------|
| `npm run dev` | 启动开发服务器 |
| `npm run build:vant` | 构建生产版本 |
| `npm run build:style` | 构建样式文件 |
| `npm run build:lib` | 构建库文件 |
| `npm run build:entry` | 生成入口文件 |
| `npm run build:components` | 构建所有组件 |
| `npm run build:site` | 构建文档站点 |
| `npm run build:changelog` | 生成更新日志 |

---

## 类型定义

### 目录结构

```
types/
├── index.d.ts            # 主类型文件
├── component.d.ts        # 组件类型
├── dialog.d.ts           # Dialog 类型
├── toast.d.ts            # Toast 类型
├── notify.d.ts           # Notify 类型
├── image-preview.d.ts    # ImagePreview 类型
├── locale.d.ts           # 国际化类型
├── lazyload.d.ts         # 懒加载类型
├── waterfall.d.ts        # 瀑布流类型
├── jsx.d.ts              # JSX 类型
└── mixins/
    └── popup.d.ts        # PopupMixin 类型
```

### 组件类型定义模式

```typescript
// 组件 Props 类型
export type ComponentNameProps = RouteProps & {
  prop1: Type;
  prop2?: Type;
};

// 组件 Events 类型
export type ComponentNameEvents = {
  onClick?(event: Event): void;
};

// 组件 Slots 类型
export type ComponentNameSlots = DefaultSlots & {
  icon?: ScopedSlot;
};
```

---

## 依赖关系

### 核心依赖

```json
{
  "dependencies": {
    "@vant/icons": "1.1.6",
    "vue-lazyload": "1.2.3"
  },
  "peerDependencies": {
    "vue": ">= 2.5.0"
  }
}
```

### 开发依赖

| 包 | 版本 | 用途 |
|---|---|---|
| vue | 2.6.10 | 核心框架 |
| vue-template-compiler | 2.6.10 | 模板编译 |
| webpack | 4.30.0 | 模块打包 |
| babel | 7.x | JavaScript 转译 |
| typescript | 3.4.4 | 类型支持 |
| jest | 24.7.1 | 单元测试 |
| less | 3.8.1 | 样式预处理器 |
| eslint | 5.16.0 | 代码检查 |
| stylelint | 10.0.1 | 样式检查 |
| @vant/doc | 1.0.25 | 文档工具 |
| @vant/eslint-config | 1.1.2 | ESLint 配置 |
| @vant/markdown-loader | 1.0.3 | Markdown 加载器 |

### 组件间依赖关系图

```
Dialog ──────> PopupMixin ──────> TouchMixin
Toast ───────> PopupMixin ──────> TouchMixin
Notify ───────> PopupMixin ──────> TouchMixin
Popup ────────> PopupMixin ──────> TouchMixin

Sku ──────────> Popup
    ├──────> Toast
    ├──────> ImagePreview
    ├──────> SkuHeader
    ├──────> SkuRow
    ├──────> SkuRowItem
    ├──────> SkuStepper
    ├──────> SkuMessages
    └──────> SkuActions

Cell ────────> Icon
Button ──────> Loading
Field ────────> Icon
```

---

## 项目运行

### 环境要求

- Node.js >= 10.0
- npm >= 6.0 或 yarn >= 1.0

### 安装依赖

```bash
npm install
# 或
yarn
```

### 开发模式

```bash
# 启动开发服务器
npm run dev

# 监听测试
npm run test:watch
```

### 构建

```bash
# 构建完整项目
npm run build:vant

# 构建样式
npm run build:style

# 构建库文件
npm run build:lib
```

### 代码检查

```bash
# 运行所有检查
npm run lint
```

### 发布流程

```bash
npm run release
```

---

## 附录

### 组件命名规范

- 组件目录: kebab-case (如 `address-edit`)
- 组件变量: PascalCase (如 `AddressEdit`)
- 组件类名: van-前缀 + kebab-case (如 `van-address-edit`)
- 组件块名: van-{name} (如 `van-button`)

### 开发规范

1. **代码风格**: 使用 ESLint + Prettier
2. **样式规范**: 使用 Stylelint + less
3. **测试要求**: 组件需要有对应的测试文件
4. **文档要求**: 组件需要中英文文档

### 文件模板

组件目录结构:
```
component-name/
├── index.js/tsx           # 组件入口
├── index.less             # 组件样式
├── demo/
│   └── index.vue          # 演示代码
├── test/
│   ├── index.spec.js      # 组件测试
│   └── __snapshots__/
│       └── index.spec.js.snap  # 快照
├── zh-CN.md               # 中文文档
└── en-US.md               # 英文文档
```

---

*本文档由 Code Wiki 自动生成*
