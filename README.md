# TS Playground · TypeScript 在线运行器

一个开箱即用的 **TypeScript 在线运行器**：Monaco 编辑器打字，浏览器里直接编译 + 沙箱执行，打开 `index.html` 就能用，**不需要 npm、不需要构建、不需要后端**。

> 参考 JS Playground 的交互与界面，补上了浏览器端 TS → JS 的编译环节。

## 功能

- **Monaco 编辑器**：深色主题、语法高亮、minimap、行号、`Ctrl + 滚轮` 缩放
- **真实 TS 编译**：内置 `typescript@5.4.5`，运行前 `transpileModule` 转译；语法错误会标出行号、列号并停止执行
- **沙箱执行**：执行发生在 `sandbox="allow-scripts"` 的隐藏 iframe 内，不污染页面作用域
- **控制台**：捕获 `console.log / warn / error`，并带回显值（对象、数组格式化输出）
- **超时保护**：超过 2 秒未结束（比如死循环）直接销毁 iframe 强制终止
- **可拖拽分割条**：编辑器 / 控制台高度自由调整
- **代码管理**：保存到浏览器 `localStorage`、导出 `.ts`、导入本地文件、一键复制、恢复示例
- **TS 代码片段补全**：`interface`、`type`、`enum`、泛型函数、带类型注解的函数等
- **字号调节**：A+ / A- / 恢复默认，偏好会持久化
- **CDN 降级**：Monaco 与 TypeScript 编译器均按 jsDelivr → cdnjs → jsDelivr 顺序自动重试

## 使用

直接双击 `index.html`，或把它托管到任意静态站点（GitHub Pages、Netlify、Vercel 都可以，无需构建命令）。

```bash
git clone https://github.com/dxiangwiki/ts-playground.git
cd ts-playground
# 打开 index.html 即可
```

## 快捷键

| 快捷键 | 作用 |
| --- | --- |
| `Ctrl + S` | 保存代码到浏览器 |
| `Ctrl + Shift + S` | 导出 `.ts` 文件 |
| `Ctrl + 滚轮` / `Ctrl + +` `-` | 缩放字体 |

## 说明

- 编译使用 `transpileModule`（转译模式）：只做语法转换与语法级报错，**不做完整类型检查**；类型错误不会拦住运行。
- 数字枚举在运行时会输出对应序号，例如 `Color.Green` 为 `1`，这是 TypeScript 枚举的正常行为。
- 首次点击「运行」时需要下载约 7 MB 的 TypeScript 编译器，之后走浏览器缓存。

## 技术栈

纯原生 HTML + CSS + JavaScript，无框架、无依赖安装。

- [Monaco Editor 0.45.0](https://github.com/microsoft/monaco-editor)
- [TypeScript 5.4.5](https://www.typescriptlang.org/)（浏览器版编译器）

## License

[MIT](./LICENSE) © dxiangwiki
