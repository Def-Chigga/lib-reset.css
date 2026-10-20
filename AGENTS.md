# Repository Guidelines

## 项目结构

`@defchigga/reset.css` 是零依赖的 CSS 重置库。唯一源文件是 `lib/index.css`，Rollup 读取后由 `rollup-plugin-postcss` 提取并压缩，生成根目录的 `reset.css`。`reset.css` 是发布产物但已提交，不要手工修改；改样式只改 `lib/index.css` 后重新构建。`lib/styles/` 下的拆分样式当前未被入口引用，改动前先确认引用关系。`reset.css.d.ts` 提供 TypeScript 声明，`test.html` 是手工验证页，`lib/index.js` 不在构建输入中。

## 命令

- `pnpm install`
- `pnpm dev`：监听源码并重新构建
- `pnpm build`：生成 `reset.css`
- `pnpm format` / `pnpm format:check`

没有自动化测试。修改后在浏览器打开 `test.html`，检查表单控件、焦点样式、图片、打印布局以及 `prefers-reduced-motion` 表现。

## 编码约定

所有选择器必须包在 `:where()` 中，保持零特异性，方便使用者覆盖；不要引入 `!important`，仅 `[hidden]` 与 reduced-motion 规则例外。源码保持多行可读格式和中文分区注释，产物保持单行压缩格式。Prettier 配置为单引号、无分号、2 空格、`printWidth: 100`。发布清单只含 `reset.css` 与 `reset.css.d.ts`，新增发布文件必须同步 `package.json` 的 `files` 与 `exports`；保留 `sideEffects: ["*.css"]`。

## 提交与发布

提交遵循 Conventional Commits（`style:`、`chore:`、`refactor:`），使用小写英文描述。发布前更新版本并推送 `v*` 标签，`publish.yml` 通过 `NPM_TOKEN` 和 provenance 发布到 npm。浏览器基线由 `:where()` 决定（Chrome 88+、Firefox 78+、Safari 14+、Edge 88+），不要加入超出该基线的语法。
