# AGENTS.md — 本仓库的开发约定

> 本文件是硬性约定，优先级高于其他文档；与 `site/LAB_SPEC.md` 冲突时以本文件为准。
> 面向在本仓库工作的 AI 智能体与人类协作者。改代码之前先读完。

## 0. 先搞清楚仓库长什么样

- **源码在 `site/`**（Vite + TypeScript），整个 `site/` 目录被 `.gitignore` 忽略，**不会推到远端**。
- **仓库根目录才是发布物**：`index.html`、`assets/`、`effects/`、`cesium/`、`models/` 由 `site/dist` 同步过来，再由 git 推到 GitHub Pages。
  根目录的 `libs/`、`explode.html` 是手工维护的独立演示，不经 `site` 构建。
- 效果实验室源码：
  - `site/src/lab/catalog/catalog.ts` —— 效果元数据 + 分类树，**列表页唯一数据源**
  - `site/src/lab/effects/classes/<id>.js` —— 效果本体（可复用的 JS 类）
  - `site/src/lab/effects/impl/<id>.ts` —— 薄适配层，把类接到实验室的 `create(ctx)` 契约上
  - `site/src/lab/effects/lib/` —— 效果之间共用的工具（曲线、材质、贴图、舞台等）
- 本地预览：
  - 首页 <http://127.0.0.1:5173/>
  - 实验室 <http://127.0.0.1:5173/effects/>
  - 单个效果 `http://127.0.0.1:5173/effects/#/e/<id>`

## 1. 三条硬规矩

### 规矩一 · 先本地预览，用户确认之后再推 Git

新增或修改效果后，**默认动作是把本地预览地址发给用户、然后停下来等回复**，不是提交代码。

- 用户明确说"没问题 / 可以 / 推吧"之前，**不要** `git add`、`git commit`、`git push`。
- 一次改多屏/多效果时，一次给全预览链接和截图，不要一边改一边催确认。
- 用户反馈要改，就继续改、继续给预览，**不要**先推一个中间版本。
- 只有三类操作会碰 git：用户明确要求 resets/回滚、用户明确要求提交、用户明确要求推送。

### 规矩二 · 新效果默认加到"效果实验室"的列表里

"新增一个效果" = 在 `/effects/` 列表里多一张卡片，不是新建一个独立 HTML 演示页。

- 必须同时落地三处：`catalog.ts` 的元数据、`effects/impl/<id>.ts`、`effects/classes/<id>.js`。
- 必须挂进一个已有的二级分类（`catalog.ts` 的分类树）；确实开新分类时同步改 `site/LAB_SPEC.md` 的效果清单。
- 缩略图键要同步到三处：`ui/thumbs.ts` 的 `THUMB_KEYS`、`styles/thumbs.css` 的样式、`scripts/validate-catalog.mjs` 的 `THUMBS`/`EXPECTED_IDS`。
- 例外：用户点名要独立页面/单文件 demo 时照办；此时仍然要有一个能被实验室列表引用的入口。

### 规矩三 · 每个效果都封装成一个 JS 类

效果本体是**一个不依赖任何库、单文件、可以直接拷进别的 Cesium 项目里用的 ES 类**，不是一堆嵌在 `create(ctx)` 里的逻辑。

- 类的源码：`site/src/lab/effects/classes/<id>.js`
- `impl/<id>.ts` 只做转发（见 §3 的模板，约 15 行），不许把效果逻辑写回适配层。
- 类要真的能独立用：`new SomeEffect(viewer, { Cesium, ... })` + `mount()` 就能跑，不依赖 Vite、不依赖实验室的 `ctx`、不依赖站点样式。
- 需要在站点上公开给别人拷的类，另存一份到仓库根目录 `libs/<Name>.js`，并在 `libs/README.md` 登记（参照 `CesiumModelExploder`）。
- 存量 16 个效果目前还是 `create(ctx)` + `lib/` 的写法：**改到哪个就迁哪个**，新增的一律按类写，迁移单独成批并走规矩一的预览流程。

## 2. 新增一个效果：标准流程

1. **定 id**：小写连字符，例如 `flow-line`；类名用大驼峰 `FlowLineEffect`；`class 里 static id` 与 catalog 的 id 必须一致。
2. **写类**：`effects/classes/<id>.js`，按 §3 的契约。
3. **写适配层**：`effects/impl/<id>.ts`，`new` 类、`mount()`，返回 `EffectInstance`。
4. **注册元数据**：`catalog.ts` 的 `effects` 加一项，并把 id 挂进某个二级分类的 `effectIds`。
5. **缩略图**：`thumbs.ts` / `thumbs.css` / `validate-catalog.mjs` 三处加键；同时把 id 加进 `EXPECTED_IDS`。
6. **自检**：`cd site && npm run typecheck && npm run validate:catalog`。
7. **预览**：起 dev server，把 `/effects/#/e/<id>` 发给用户，**停下等确认**（规矩一）。
8. **发布**（仅用户确认后）：`npm run build` → 把 `site/dist` 同步到仓库根目录 → `git status` 核对 → commit → push。

## 3. 效果类契约

```js
/**
 * 脉冲定位点：扩散光环 + 垂直光柱。
 * @example
 * const fx = new PulsePointEffect(viewer, { Cesium, points: [...] });
 * fx.mount();
 */
export class PulsePointEffect {
  /** 与 catalog / 实现文件名一致。 */
  static id = 'pulse-point';

  /**
   * @param {object} viewer Cesium.Viewer 实例（宿主的，不归这个类所有）
   * @param {object} [options]
   * @param {object} [options.Cesium] 没有全局 Cesium 时显式传入
   * @param {HTMLElement} [options.container] 需要放 HUD 时传入
   * @param {string} [options.baseUrl] 模型/资源的 base，默认 './'
   */
  constructor(viewer, options = {}) {
    this.viewer = viewer;
    this.Cesium = options.Cesium || globalThis.Cesium;
    this.options = { /* 默认参数 */ ...options };
    this._disposers = [];
  }

  /** 建对象、挂监听。重复调用无副作用。 */
  mount() {}

  /** 解绑并移除自己创建的一切；幂等，不调用 viewer.destroy()。 */
  destroy() {}

  pause() {}
  resume() {}
  resize() {}
  /** 运行中改参数，立即生效。 */
  setOptions(patch = {}) {}
}

export default PulsePointEffect;
```

硬性要求：

- **零依赖、零 import**：包括 `cesium`。Cesium 走 `options.Cesium ?? globalThis.Cesium`，所以既能 `<script>` 直接引入，也能在打包项目里 `import`。
- **只动自己的东西**：不读写 `document.body` 的全局类名、不改 `window` 上的共享状态、不调用 `viewer.destroy()`、不假设场景里只有自己。
- **清理干净**：Entity、Primitive、PostProcessStage、事件监听、`requestAnimationFrame`、定时器全部登记在实例上，`destroy()` 一次清完且可重复调用。
- **不新增二进制资源**：贴图用 Canvas 程序化生成；模型只用 `options.baseUrl + 'models/...'`。
- **动画自己驱动**：类内部用 `scene.preRender` 或 `requestAnimationFrame` 累加时间，可被 `pause()`/`resume()` 冻结；不要依赖实验室的 `onFrame`（否则拷到别的项目就动不了）。
- **参数从 `options` 进**：颜色、半径、速度之类都放在构造函数参数里并给默认值，别写死在代码深处。

## 4. 预览与发布命令

```bash
cd site

# 日常预览（先重建混淆效果包，再起 Vite）
npm run dev

# 迭代时更快：终端 A 监听重建，终端 B 只跑 Vite
npm run effects:watch:raw
npm run dev:fast
```

发布（**只有用户明确同意后才执行**）：

```bash
cd site
npm run build          # 校验 catalog + 混淆效果包 + vite build + 产物审计

# 把 site/dist 同步到仓库根目录。
# assets/、effects/、cesium/ 每次先清空再拷（带哈希的文件名会变，留着旧的会越堆越多）；
# models/ 只覆盖 dist/models 里的同名文件，不要删 models/satellite.glb（explode.html 在用）。

git status             # 必须只列出构建产物和本批预期文件
git add index.html assets effects cesium models
# 这次动了 libs/ 或 explode.html 时才一起加：
# git add libs explode.html tools
git commit -m "publish: <这次改了什么>"
git push
```

`.gitignore` 里已经忽略了 `.chrome-profile/`、`.tmp/`、`.artifacts/`、`site/`；`git status` 里再看到它们就是忽略规则被改坏了，先修规则，别手滑 `git add -f`。

## 5. 不要做的事

- 用户没点头就 `git add` / `commit` / `push`，包括"顺手提交一下"。
- 把 `.chrome-profile/`、`.tmp/`、`.artifacts/`、`node_modules/`、`site/` 加进 git。
- 直接改仓库根目录的 `assets/`、`effects/`、`index.html`（它们是构建产物，改了下一次构建就没了）。
- `git push -f`、改远端地址、动 CI/Pages 配置。
- 效果源码里写 `import 'cesium'`；运行时统一由宿主注入。
- 用 `viewer.entities.removeAll()` 清场景（会连别人的对象一起清掉）。
