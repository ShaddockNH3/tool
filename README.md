# tool-attilio

基于 Vue 3 + TypeScript + Vite 构建的纯前端本地工具箱（`tool.attilio.cc`），面向日常文本、编码与日期换算。

## 结构

```text
src/
├── components/    # 导航壳、品牌图标与通用 UI 组件（UiSelect / UiDatePicker 等）
├── composables/   # 主题切换、剪贴板反馈、工具状态处理
├── tools/         # 工具注册表（路由与分组元数据）
├── utils/         # 纯函数算法与 Vitest 单元测试
└── views/         # 主页与各独立工具页面
```

## 快速开始

```bash
git clone https://github.com/ShaddockNH3/tool.git
cd tool
pnpm install
pnpm dev
```

## 用法

| 路由              | 工具             | 能力说明                                          |
| :---------------- | :--------------- | :------------------------------------------------ |
| `/`               | 主页             | 分组展示全部工具，支持 `/` 快捷键搜索             |
| `/word-count`     | 字数统计         | 统计字素、汉字、词数、行数与 UTF-8 字节数         |
| `/json-format`    | JSON / HTML 整理 | JSON 与 HTML 美化（Prettier）、压缩及校验         |
| `/base64`         | Base64 转换      | UTF-8 文本与 Base64 双向编解码（标准 / URL 安全） |
| `/base-converter` | 进制转换         | 2–36 进制大整数互转，支持常用进制快捷切换         |
| `/date-diff`      | 日期计算         | 计算目标日期距今天数、周数、星期与闰年信息        |

## 配置

| 配置项                               | 默认值            | 说明                                          |
| :----------------------------------- | :---------------- | :-------------------------------------------- |
| `localStorage['tool-attilio-theme']` | `'light'`         | 主题模式（`'light'` / `'dark'` / `'system'`） |
| `--hue`（`src/styles.css`）          | `360`             | Firefly OKLCH 配色主色相                      |
| `.node-version`                      | `22.22.2`         | GitHub Actions 构建使用的 Node.js 版本        |
| `public/CNAME`                       | `tool.attilio.cc` | GitHub Pages 自定义域名配置                   |

## 测试命令

```bash
pnpm typecheck
pnpm test
pnpm build
```

## 已知问题

- 仓库当前保留 `package-lock.json` 且 GitHub Pages 工作流使用 `npm ci`；若切为 `pnpm-lock.yaml` 需同步调整 `.github/workflows/deploy-pages.yml`。
- HTML 美化会在切换到 HTML 模式时按需加载 `prettier` 独立分包；其余运算均在本地同步完成，无服务端请求。

## 致谢

- 使用 **Gemini 4 Hydrogen (High)** 完成本次结构梳理、响应式适配与视觉规范重构。
- 图标来自 [lucide-vue-next](https://lucide.dev/)，视觉 Token 对齐 Firefly 浅色体系。

## License

当前仓库 `package.json` 标记为 `private: true`，暂未附加独立开源许可证文件。
