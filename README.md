# Conf Dates

> try a visual way displaying conf dates.
> Data from [chinese-tech-conf-schedule](https://github.com/hax/chinese-tech-conf-schedule/tree/master).

- Year 2023 http://r.tiye.me/b-conf/conf-dates/?year=2023
- Year 2022 http://r.tiye.me/b-conf/conf-dates/?year=2022
- Year 2021 http://r.tiye.me/b-conf/conf-dates/?year=2021

### Calcit 0.61.0 使用者影响

升级后请安装正式 Calcit 0.61.0 与同版 `@calcit/procs`，重新安装依赖并生成 JS；日程数据及交互保持原样。

### Calcit 0.60.1 使用者影响

升级后请安装正式 Calcit 0.60.1 与同版 `@calcit/procs`，重新安装依赖并生成 JS。使用已发布的 Reel 0.11.17、UI 0.16.12、Respo 0.20.7 和 JS FFI 0.2.34；日程数据及交互保持原样。

### 历史：Calcit 0.53.0 迁移

升级后请安装正式 Calcit 0.53.0 与同版 `@calcit/procs`，重新生成 JS 并刷新页面。依赖图使用 Reel 0.11.16、UI 0.16.11、Respo 0.20.5 和 JS FFI 0.2.31。日程字段始终是列表，移除原来不可达的 nil 加载分支；显示和 300ms 滚动行为保持。五个水平间距改用 `space-x`，沿用原宽度。

卡片样式复用 UI 的 `StyleValue = String | Number | Tag` union。移除三处 `Map Tag Dynamic` 强转后，官方 `query type-at` 对合并结果精确推断为 `Map Tag respo-ui.schema/StyleValue`，不新增本地样式类型或 cast。原样式值、重叠/远期条件及合并顺序保持。

日程 JSON 中非数字的天数字段仍按 0 处理。该转换以泛型接收原始值，通过受检解码收窄。旧状态树和 Store 解码保留明确的开放入口，原零弱类型门禁不变。

会议列表按原序号组织卡片，每项使用 Respo 的具名 `ChildPair`。开发模式直接将具名 Reel 状态交给调试组件，卡片仅在日期有正间隔时显示天数。

内部 `:load-confs` 载荷为 `ConfBatch(items: List<Conf>)`，不能热重放旧裸列表事件；
HTTP JSON、年份参数、Luxon 日期语义和 300ms 滚动延时不变。Reel 使用
`State<Op, Store>` 保留具名业务历史。应用派发使用 `Op | reel.typed/Control`，Respo 页面事件使用具名应用操作，Reel 面板走独立控制回调。渲染入口通过 `render-with!` 为面板提供 memo frame。Store 混合状态保留开放 Map 类型，unsafe 检查仍要求为 0。
旧 nominal Store 保持身份，Map 输入经过原 decoder 恢复，不新增兼容或 proof 规则。

此前 0.32.0 候选以公开 2023 年八场日程的本地只读副本验证 loader、卡片、
Reel 回溯/Run 和刷新，未出现新增 warning/error。原日程 URL 在 localhost
仍 fetch 失败；该本地副本验收不代表生产网络通过，本次未重新做浏览器验收。
相关宿主和公共类型边界已有上游反馈：
[Calcit #2153](https://github.com/calcit-lang/calcit/issues/2153)、
[Calcit #2154](https://github.com/calcit-lang/calcit/issues/2154)、
[Respo #194](https://github.com/Respo/respo.calcit/issues/194)。
本次未发现需要新 compiler fix/proof 支持的问题，不重复提交 issue。

只维护 `calcit.cirru` / `deps.cirru`，不恢复旧 compact/package 文件。

### 开发

```bash
caps --strict --ci
yarn install --immutable
calcit calcit.cirru --check-only --all-defs
calcit calcit.cirru fix --workflow strict --verify
yarn compile
```

调试网页

```bash
yarn dev
```

先生成初始 JS，再启动 Vite。需要修改 Calcit 代码时，在另一个终端运行 `yarn watch`，不额外引入进程管理依赖。

### Build page

```bash
VITE_BASE_URL=https://cos-sh.tiye.me/b-conf/conf-dates/ yarn build
node --test test/runtime.test.mjs
```

构建包含一次 Calcit 编译。未设置 `VITE_BASE_URL` 时，本地构建仍使用相对路径。每次 PR 上传使用独立的 `pr/<编号>/<run>/<attempt>/` 前缀，并发组按 PR 隔离。上传与公开访问校验使用 COS Action v1.2.0 内置 verify 配置，不添加额外 CDN 校验脚本。生产部署排队执行，并在上传前检查提交仍为当前 main，跳过已过期的构建。CI 保留全部定义/公共合同、完整 strict、弱类型零命中检查和日程业务测试。Action 使用核对过的精确正式 tag，接受 tag 可移动风险；只读权限和 HEAD 检查不防止恶意 Action 读取已传入的 secret。原协议相对字体 URL、日程数据 URL 和服务器部署路径不变。

### Workflow

Workflow https://github.com/calcit-lang/respo-calcit-workflow

### License

MIT
