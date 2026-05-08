# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

> Repo: Element UI (Vue 2 component library)
> OS note: contributors may be on Windows; some scripts require a POSIX shell (Git Bash/WSL).

## 常用命令 (package.json / Makefile)

### 安装依赖
- `npm run bootstrap` (脚本为 `yarn || npm i`)
- 或直接 `yarn` / `npm install`

Makefile 便捷命令:
- `make install` -> `npm install`
- `make install-cn` -> `npm install --registry=http://registry.npm.taobao.org`

### 本地开发 (文档站点 / demo)
- `npm run dev`
  - 先执行 `bootstrap` + `build:file`
  - 启动 `webpack-dev-server --config build/webpack.demo.js` (端口 8085)
  - 同时运行 `node build/bin/template.js`
- `npm run dev:play` (PLAY_ENV=true，更偏组件验证)

Makefile:
- `make dev` -> `npm run dev`
- `make play` -> `npm run dev:play`

### Lint
- `npm run lint`

### 测试
- 单次跑完: `npm test` (=`npm run test`)
  - 会先 `lint`，再 `build:theme`，然后 `karma start test/unit/karma.conf.js --single-run`
- Watch: `npm run test:watch`

聚焦单个用例/文件:
- 本项目测试框架为 Mocha (Karma runner)。通常用 `describe.only(...)` / `it.only(...)` 来只跑某个用例；配合 `npm run test:watch` 效果最好。

### 构建
- 生成构建前置文件 (会写入/生成文件):
  - `npm run build:file`
    - `build/bin/build-entry.js` 生成 `src/index.js`
    - `build/bin/i18n.js` 生成 `examples/pages/<lang>/*.vue`
    - `build/bin/version.js` 生成 `examples/versions.json`
    - `build/bin/iconInit.js` 初始化 icon 相关内容
- 完整构建 (发布用): `npm run dist`
  - `clean` -> `build:file` -> `lint` -> webpack(umd/common/component) -> `build:utils` -> `build:umd` -> `build:theme`
- 仅主题: `npm run build:theme` (gulp 编译 `packages/theme-chalk`，并复制到 `lib/theme-chalk`)

### 文档站点构建 (CI/预览同款)
- `npm run deploy:build`
  - `build:file` + 生产模式 webpack demo 构建到 `examples/element-ui/`

### 发布/部署脚本 (副作用很大，且依赖 sh)
- `npm run pub` 会执行:
  - `sh build/git-release.sh`
  - `sh build/release.sh`
  - `node build/bin/gen-indices.js`

注意: `build/deploy-ci.sh` 会进行 git clone/push 到外部仓库 (CI 用)，不要在本地随意运行。

## 代码结构与大图

### 包入口与产物
- 源码总入口: `src/index.js` (由 `build/bin/build-entry.js` 自动生成)
- npm main: `lib/element-ui.common.js` (CommonJS)
- UMD: `lib/index.js` (library 名称 `ELEMENT`)
- typings: `types/index.d.ts`
- style: `lib/theme-chalk/index.css`

### 组件组织
- 组件源码: `packages/<component>/...`
- 组件列表/构建入口映射: `components.json`
  - `build/webpack.component.js` 直接以该 JSON 作为 entry，输出到 `lib/[name].js`

### 共享源码 (src)
- `src/utils/` 通用工具
- `src/mixins/` mixins
- `src/directives/` directives
- `src/locale/` i18n 运行时与语言包 (`src/locale/lang/*.js`)

### 主题 (theme-chalk)
- `packages/theme-chalk/src/` SCSS 源码
- `packages/theme-chalk/gulpfile.js` 负责编译到 `packages/theme-chalk/lib/`
- `npm run build:theme` 会把 `packages/theme-chalk/lib` 复制到 `lib/theme-chalk`
- `build/bin/gen-cssfile.js` 会生成 `packages/theme-chalk/src/index.scss`，并可能创建缺失的组件 scss 文件

### 文档站点 / 示例
- 入口: `examples/entry.js`
- 多语言文档: `examples/docs/<lang>/*.md`
- 站点构建输出目录: `examples/element-ui/` (gitignored)
- i18n 页面生成: `build/bin/i18n.js` 写入 `examples/pages/<lang>/*.vue`

### 构建系统 (webpack)
- `build/webpack.demo.js`: docs/dev-server (8085)，md-loader，生产构建输出到 `examples/element-ui/`
- `build/webpack.conf.js`: UMD 构建 -> `lib/index.js`
- `build/webpack.common.js`: CommonJS 构建 -> `lib/element-ui.common.js`
- `build/webpack.component.js`: 按组件输出 -> `lib/[name].js`
- `build/webpack.test.js`: Karma 测试用 webpack 配置

### 测试体系
- 测试文件: `test/unit/specs/*.spec.js`
- Karma 配置: `test/unit/karma.conf.js` (ChromeHeadless + mocha + sinon-chai)
- 测试入口: `test/unit/index.js` (会 require `packages/theme-chalk/lib/index.css`)

## CI 线索
- GitHub Actions PR 预览:
  - `.github/workflows/preview-build.yml`: `npm run bootstrap && npm run deploy:build`，上传 `examples/element-ui/` artifact
  - `.github/workflows/preview-deploy.yml`: 下载 artifact 后用 Surge 部署
- 旧 Travis: `.travis.yml` 会 `sh build/deploy-ci.sh` 并上报 coveralls
