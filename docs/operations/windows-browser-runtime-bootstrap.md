# SlideStudio 首次启动：browser runtime 修补处理方式

适用版本：`dsh-slidestudio@0.3.5`（pinned Playwright `1.61.1` / Chromium headless shell `1228`）
适用宿主：DSH desktop profile（Windows），`~/.dsh/profiles/desktop`
作者记录时间：2026-12-06

---

## 0. 一句话结论

`npm run setup:browser` **不是**这个插件的安装脚本——它是**源码仓**（`scripts/setup-browser-runtime.mjs`）里的脚本，
装进 profile 之后 `package.json` 里根本没有这个 script，所以在
`~/.dsh/profiles/desktop` 下执行 `npm run setup:browser` 必然报
`Missing script: "setup:browser"` / `ERR_PNPM_NO_SCRIPT`。

插件在**运行时自己**把 Playwright 运行时 provision 到
`~/.dsh/data/dsh-slidestudio/playwright-runtime/`，不依赖任何 npm script。
首次启动卡住/失败的真实原因，以及四条处理路径，见下文。

---

## 1. 运行时到底落在哪

解析顺序（`packages/presentation-run/dist/domain/playwright-runtime.js`）：

| 优先级 | 路径 | 说明 |
|---|---|---|
| 1 | `$SLIDESTUDIO_PLAYWRIGHT_RUNTIME` | 显式覆盖，独占 |
| 2 | `<repo>/.runtime/playwright/runtime.mjs` | 源码 checkout（`setup:browser` 产物） |
| 3 | `~/.dsh/data/dsh-slidestudio/playwright-runtime/runtime.mjs` | **managed 目录，插件自己写** |
| 4 | `~/.codex/playwright-runtime/runtime.mjs` | 旧 seed，需自洽 |
| 5 | 机器发现 | 任意已装 playwright + 浏览器，materialize 到 managed |
| 6 | 都没有 | `ready:false`，等 `provisionManagedRuntime()` |

`runtime.mjs` 是一个**自包含契约文件**：内部烘焙 `PINNED_PLAYWRIGHT_VERSION`、
`PINNED_CHROMIUM_REVISION`、`MODULE_DIR`、`BROWSERS_DIR`、`BROWSER_DIR_NAME`，
对外只暴露 `verifyPinnedRuntime()` / `launchPinnedChromium()` / `loadPinnedPlaywright()`。

managed 目录的期望布局：

```
~/.dsh/data/dsh-slidestudio/playwright-runtime/
├── runtime.mjs
├── package.json                      # { type: "module" }
├── node_modules/
│   ├── playwright/                   # 1.61.1，必须带 index.mjs
│   └── playwright-core/              # 1.61.1
└── browsers/
    └── chromium_headless_shell-1228/
        └── chrome-headless-shell-win64/
            └── chrome-headless-shell.exe
```

---

## 2. 首次启动到底卡在哪（两个独立故障）

### 故障 A：Chromium 下载极慢，被误判为「卡死」

`provisionManagedRuntime()` 依次尝试
`registry.npmjs.org` → `registry.npmmirror.com` 拉 playwright 包（这步很快），
然后调 `playwright install chromium-headless-shell` 拉浏览器（**113.6 MiB**）。

真实下载地址是 `cdn.playwright.dev/builds/cft/...`，国内实测 **≈67 KB/s**，
113 MB 需要 ~30 分钟。安装器把进度条用 `\r` 覆盖输出，日志里看不到，
所以表现就是「长时间零输出」。

**判定方法**：看 staging 目录有没有在长

```bash
ls -la ~/.dsh/data/dsh-slidestudio/ | grep playwright-runtime.tmp
# 反复看 size 是否变化；不变才是真卡死，缓慢增长就是在下载
```

### 故障 B：managed 目录里 node_modules 不完整

`installPlaywrightPackages()` 用 `execFileAsync("tar", ...)` 解 tgz。
在 Windows + 某些 tar/长路径组合下会**静默漏文件**，
表现为运行时 `ready:true` 但 import 时报
`Cannot find module .../playwright/index.mjs` 之类。

**判定方法**：

```bash
R=~/.dsh/data/dsh-slidestudio/playwright-runtime
test -f "$R/node_modules/playwright/index.mjs" && echo playwright-ok
test -f "$R/node_modules/playwright-core/browsers.json" && echo core-ok
test -f "$R/browsers/chromium_headless_shell-1228/chrome-headless-shell-win64/chrome-headless-shell.exe" && echo browser-ok
```

---

## 3. 四条处理路径（按推荐度排序）

### 路径 1（推荐）：用 npmmirror 镜像手工铺好运行时

国内镜像实测 **59 MB/s**，113 MB 约 2 秒。**不要**去改 `PLAYWRIGHT_DOWNLOAD_HOST`
猜路径——直接下 zip 解压到期望布局最稳。

```bash
R="$HOME/.dsh/data/dsh-slidestudio/playwright-runtime"
V=149.0.7827.55        # 必须与 playwright-core/browsers.json 里的 revision 对应
mkdir -p "$R/browsers/chromium_headless_shell-1228"

# 1) 浏览器（走镜像，秒级）
curl -L -o /tmp/shell.zip \
  "https://cdn.npmmirror.com/binaries/chrome-for-testing/$V/win64/chrome-headless-shell-win64.zip"
unzip -q -o /tmp/shell.zip -d "$R/browsers/chromium_headless_shell-1228/"

# 2) playwright 模块：从任意已装副本整体复制（比重新 npm i 稳）
SRC=<一个已有 playwright 1.61.1 的 node_modules>
mkdir -p "$R/node_modules"
cp -r "$SRC/playwright" "$SRC/playwright-core" "$R/node_modules/"
```

> `V` 的取法：读 `$R/node_modules/playwright-core/browsers.json` 里
> `name === "chromium-headless-shell"` 的 `revision`，再到
> `https://cdn.npmmirror.com/binaries/chrome-for-testing/` 下找对应版本。
> 本机已验证组合：playwright `1.61.1` ↔ revision `1228` ↔ CFT `149.0.7827.55`。

`runtime.mjs` 可以用插件自带的生成器写，保证 stamp 格式一致：

```bash
node -e "
const m = await import('file:///<插件>/packages/presentation-run/dist/domain/playwright-runtime.js');
" # 或直接用 playwrightRuntimeSource() 生成，见源码 362 行
```

本机实际做法：复制已有 `runtime.mjs` 后确认 stamp 指向新目录即可
（`runtimeFileReady()` 只检查文件里是否同时出现
`launchPinnedChromium` 与 `verifyPinnedRuntime` 两个标识符）。

### 路径 2：`SLIDESTUDIO_PLAYWRIGHT_RUNTIME` 指向一个已就绪的运行时

如果你在别的机器/别的 checkout 已经有一份自洽运行时（`runtime.mjs` + `node_modules`
+ `browsers/` 三件齐全），直接指过去，插件第 1 优先级就会命中：

```bash
export SLIDESTUDIO_PLAYWRIGHT_RUNTIME="D:/somewhere/playwright-runtime/runtime.mjs"
```

**注意**：`resolvePlaywrightRuntime()` 返回 `source:"env"` 就说明命中的是环境变量，
不是插件自己的查找链。排查时先 `echo $SLIDESTUDIO_PLAYWRIGHT_RUNTIME` 排除干扰。

### 路径 3：复用机器上已有的 Chromium（跳过下载）

`discoverMachinePlaywright()` 会扫
`PLAYWRIGHT_BROWSERS_PATH`、`%LOCALAPPDATA%\ms-playwright`、
`npm root -g`、`NODE_PATH`、`process.cwd()`。
只要存在 **playwright 模块 + 匹配 revision 的浏览器**，就会自动 materialize 到 managed 目录。

所以最省事的做法是先在系统里装好一次：

```bash
npm i -g playwright@1.61.1
PLAYWRIGHT_DOWNLOAD_HOST=https://cdn.npmmirror.com/binaries/playwright \
  npx playwright install chromium-headless-shell
```

（镜像路径若不通就走路径 1 的 zip 直下。）

### 路径 4：让插件自己 provision，但**耐心等**

不改任何东西，首次渲染时插件自己下载。前提是你能接受 ~30 分钟，
并且用路径 2-A 的方法确认它在长而不是死了。

---

## 4. 验证清单（必须逐条过）

```bash
R="$HOME/.dsh/data/dsh-slidestudio/playwright-runtime"

# 1) 布局自洽
test -f "$R/runtime.mjs" && test -f "$R/node_modules/playwright/index.mjs" \
  && test -f "$R/browsers/chromium_headless_shell-1228/chrome-headless-shell-win64/chrome-headless-shell.exe" \
  && echo LAYOUT-OK

# 2) 插件自己的判定函数认它（不要只看文件存在）
node --input-type=module -e "
import { runtimeLayoutUsable, resolvePlaywrightRuntime } from 'file:///<插件>/packages/presentation-run/dist/domain/playwright-runtime.js';
const r = resolvePlaywrightRuntime();
console.log('resolved', r);
console.log('usable', runtimeLayoutUsable(r.path));
"

# 3) 真能起浏览器并截图（最终证据）
node --input-type=module -e "
import { pathToFileURL } from 'node:url';
const rt = await import(pathToFileURL(process.env.R + '/runtime.mjs').href);
const b = await rt.launchPinnedChromium({ headless: true });
const p = await b.newPage();
await p.setContent('<h1>ok</h1>');
console.log('content', await p.evaluate(() => document.querySelector('h1').textContent));
await b.close();
console.log('RUNTIME-OK');
"
```

`runtimeLayoutUsable()` 会校验三件事：`runtime.mjs` 契约标识、`playwright/package.json`
的 `version` 与 stamp 一致、`browsers/<BROWSER_DIR_NAME>/` 下能找到可执行文件
（含 `chrome-headless-shell.exe` / `headless_shell.exe` 等 Windows 名字）。

---

## 5. 已知坑位清单

| 现象 | 真实原因 | 处理 |
|---|---|---|
| `ERR_PNPM_NO_SCRIPT` / `Missing script: "setup:browser"` | 该 script 只在源码仓，profile 里没有 | 不要用 npm script 修运行时，见路径 1/2 |
| 首次渲染长时间无输出 | 浏览器 113 MB、~67 KB/s | 看 staging 目录是否在长；换镜像 |
| `ready:true` 但 import 失败 | tar 解包漏文件 | 从已有副本整体 `cp -r` |
| 报错提到 `playwright-runtime.tmp-*` | 上次 provision 中断留下的 staging | 直接删 `playwright-runtime.tmp-*` 与 `.old-*` |
| `source:"env"` 且路径诡异 | 环境变量覆盖 | `unset SLIDESTUDIO_PLAYWRIGHT_RUNTIME` 后重测 |
| 编辑 `runtime.mjs` 后不生效 | 插件缓存或进程未重启 | 重启 DSH 宿主 |

---

## 6. Windows 专项：切幻灯片时闪控制台窗口

**症状**：PPT 类视图每切换一页，闪一下终端窗口然后消失。

**根因**（本机已实证）：

1. `chrome-headless-shell.exe` 是 **CONSOLE 子系统** PE
   （`dumpbin`/PE header 检查：Subsystem = 3）。
2. Playwright `1.61.1` 的 `launchProcess()`
   （`playwright-core/lib/coreBundle.js:8751`）构造 `spawnOptions` 时
   **没有传 `windowsHide`**：
   ```js
   const spawnOptions = {
     detached: process.platform !== "win32",
     env: options.env,
     cwd: options.cwd,
     shell: options.shell,
     stdio,
   };
   ```
3. DSH 桌面版是 GUI 进程，自身没有控制台；子进程一旦是 console 类型，
   Windows 就必须为它分配一个控制台窗口 → 每渲染一页闪一次。

注意：Playwright 自己的 `spawnAsync()`（`utilsBundle`）和
`chrome-extension` 启动路径**都传了** `windowsHide: true`，唯独浏览器启动这条没传，
所以这不是「Playwright 不支持」，而是这一条路径的遗漏。

**修法**：在 `runtime.mjs` **import playwright 之前**给 `child_process.spawn`
打上默认 `windowsHide` 的补丁。因为 playwright 通过
`__toESM(require("child_process"))` 拿到的是同一个 exports 对象，
改模块对象即可覆盖它的调用点（ESM 命名空间是 sealed 的，改不了，但 CJS exports 可以）。

补丁（已同时落在源码模板 `packages/presentation-run/src/domain/playwright-runtime.ts`、
`scripts/setup-browser-runtime.mjs`、以及已装 dist 与现存 `runtime.mjs`）：

```js
import { createRequire } from "node:module";

if (process.platform === "win32") {
  const __cp = createRequire(import.meta.url)("node:child_process");
  if (typeof __cp.spawn === "function" && !__cp.spawn.__slideStudioHidden) {
    const __orig = __cp.spawn;
    const __hidden = function hiddenSpawn(command, args, options) {
      const base = options === undefined || options === null ? {} : options;
      if (base.windowsHide !== undefined) return __orig.call(this, command, args, base);
      return __orig.call(this, command, args, { ...base, windowsHide: true });
    };
    __hidden.__slideStudioHidden = true;
    __cp.spawn = __hidden;
  }
}
```

设计要点：

- **只补默认值**：调用方显式传了 `windowsHide`（哪怕 `false`）就不覆盖，
  保留 Playwright 未来可能自己修好的空间。
- **幂等**：用 `__slideStudioHidden` 标记，重复 import 不会层层包裹。
- **非 Windows 直接跳过**：`detached` 在 POSIX 上是进程组语义，不能动。

**验证方式**：拦截 `child_process.spawn` 记录实参，确认浏览器启动那一次是
`windowsHide: true`，并同时确认浏览器真的起来了（标题/内容取得到）：

```js
// 本机实测输出
// spawn calls 1
// [ { "cmd": "ss-shell-win64/chrome-headless-shell.exe", "windowsHide": true } ]
// content patched-ok
```

**为什么不改成 `headless: "new"` 或换 `chromium`（非 shell）**：
两者都是 CONSOLE 子系统，闪窗照旧；问题在 spawn 选项，不在浏览器种类。

---

## 7. 文件改动清单（本机已落地）

| 文件 | 改动 |
|---|---|
| `packages/presentation-run/src/domain/playwright-runtime.ts` | `playwrightRuntimeSource()` 模板加 spawn 补丁 |
| `scripts/setup-browser-runtime.mjs` | 同上（镜像模板，必须保持同步） |
| `<profile>/node_modules/dsh-slidestudio/packages/presentation-run/dist/domain/playwright-runtime.js` | 已编译产物打补丁（与 nested `@open-slidestudio/presentation-run` 同 inode，改一处即两处） |
| `~/.dsh/data/dsh-slidestudio/playwright-runtime/runtime.mjs` | 现存运行时打补丁（立即生效，无需重装） |

> 源码模板与 `scripts/` 镜像**必须同步改**，否则下次 `setup:browser` 或
> `provisionManagedRuntime()` 重新生成 `runtime.mjs` 时补丁会丢失。
