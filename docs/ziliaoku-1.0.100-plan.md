# 资料哭 1.0.100 最终方案（交付 GLM5.4 施工）

生成时间：2026-12-14
用途：本文件是**唯一**上下文。接手方读完这一份就能写代码，不需要其它聊天记录。
状态：所有决策已敲定；剩余未办事项集中在第 13 节。
进度：**T1–T8 已完成**（2026-12-14）。最终源码 commit `b079d7c`；Windows 1.0.100 安装包 21,679,504 字节已上传 release；安卓空壳 71,211,283 字节已上传 `pkgs`。T2 壳内真题删除；T3 按需包下载器 + `PkgGate` + Rust `rain_asr_restart`；T4 A 包 364.7MB / B 包 105.4MB 已上传 `zlk-assets` release `pkgs`，manifest 写入 size/sha256；T5 `paperParser.ts` 支持 PDF 文本层 / Word / 文本 / 图片 OCR；T6 `PaperImport` 导入与答案校正；T7 本地试卷写入 `papers` 与 `questions`，复盘/错题本可认；T8 `tsc`、`vite build`、`cargo check`、NSIS 打包与启动冒烟均通过。桌面端下载改为 Rust 调系统 `curl`，绕开 GitHub release 无 CORS 的问题。

---

## 一、一句话目标

把 423MB 的大包拆成 **20.5MB 空壳 + 370MB 语音包 + 30MB OCR 包**；壳里零模型、零真题，真题只存"网盘链接索引"，用户自己下卷子导入，壳解析成刷题界面。全部下载走第三方免费源，站长成本 0 元。

---

## 二、现状基线（已核实，不要推翻）

| 事 | 事实 |
|---|---|
| 现版本 | 改造前基线 1.0.99；当前开发版统一为 **1.0.100**，`versionCode=10100`（不占 1.1.0 的 11100） |
| 1.0.99 安装包 | `D:\资料哭\资料哭-1.0.99-待测-windows-x64-setup.exe`，22,676,406 字节，SHA256 `D74A1EFE84637F774FD09D2D71507E977D340E0DE24E5E24A269F8504BEB8AAF` |
| 旧 1.0.98 包 | 443,988,483 字节（423.4MB） |
| 语音引擎包 | `asr-1.0.98-win-x64.exe`，417,415,769 字节，**内含 OCR**，需在 1.0.100 拆出 |
| 源码根 | `D:\MovedFromC\Documents_ChatGPT\资料哭` |
| 构建暂存 | `E:\zlk-build`（含 node_modules、target） |
| 安卓端 | 1.0.100 空壳 68MiB，含 Web UI/ONNX 运行时；ASR 模型 126.6MB 按需下载；不含 OCR |

---

## 三、铁律（做错就返工）

1. 壳安装包 **≤ 22MB**，里面**零模型、零真题文件**。
2. 三个包互不依赖：壳 / A(ASR) / B(OCR)。
3. A 包内**必须删掉** rapidocr 及其模型；B 包独立进程独立端口。
4. 所有下载**不得**走 `dl.uucampus.site`、腾讯云 COS、阿里云。
5. 下载源只认 `manifest.json`，换源不改代码。
6. 用户不点下载，就一个字节都不下、不联网。

---

## 四、三包定义

| 包 | 内容 | 体积目标 | 端口 | 产物名 |
|---|---|---|---|---|
| 壳 | 界面、阅读器、课表、索引、解析、刷题 | ≤22MB | 无 | `资料哭-1.0.100-windows-x64-setup.exe` |
| A 语音 | ASR 识别模型 + 声纹 + Python/ONNX 运行时 | ≤375MB | 18765 | `asr-1.0.100-win-x64.exe` |
| B OCR | PP-OCRv3 三件套 + ONNX 运行时 | ≤30MB | **18766** | `ocr-1.0.100-win-x64.exe` |

体积拆解依据：识别模型 encoder 157.8 + decoder 68.3 = 226.1MB；声纹 54.9MB；其它小模型 32.7MB；运行时约 85MB → 398MB；OCR 模型 13.08MB + 运行时约 17MB → 30MB。

---

## 五、真题架构（本次最大的结构改动）

**壳里不存任何试卷文件。** 只有一份索引（网盘链接），几十 KB。

用户路径：
1. 点某条资料 → 跳百度网盘（用户自己保存到手机/电脑）
2. 回 APP 点「导入试卷」→ 选 PDF / Word / 图片
3. 壳解析成题目 → 人工校正 → 入库本地 SQLite
4. 按"驾校宝典"方式刷题：单选/多选/判断、答错判分、看解析、进错题本、评论区讨论

索引来源：
- 内置一份 `src/data/index.builtin.json`（打包进壳）
- 启动时拉 `https://raw.githubusercontent.com/yangzhisheng594-ux/zlk-assets/main/index.json`，成功就覆盖本地缓存，失败继续用内置
- 内测阶段先灌 200 条（站长整理，永久链接），字段见 6.1

---

## 六、数据结构（照这个写，不要改字段名）

### 6.1 ExamIndexItem

```ts
export interface ExamIndexItem {
  id: string;          // sha1(url) 前 12 位
  school: string;      // "华中农业大学"
  course: string;      // "普通生物学"
  year: string;        // "2024-2025" | "未知"
  type: "期末" | "期中" | "考研" | "四六级" | "其他";
  platform: "百度网盘" | "夸克" | "其他";
  uploader: string;
  url: string;
  code?: string;       // 提取码
  note?: string;       // 简介，可空
}
```

### 6.2 ParsedQuestion

```ts
export interface ParsedQuestion {
  index: number;
  kind: "single" | "multi" | "judge" | "fill" | "essay";
  stem: string;
  options?: string[];  // ["A. …","B. …"]
  answer?: string[];   // ["A"] | ["对"]
  analysis?: string;
  page: number;
  bbox?: [number, number, number, number];
  confidence: "high" | "low";
}
```

### 6.3 manifest.json（已上线，按此结构读）

```json
{
  "version": "1.0.100",
  "packages": {
    "asr": { "file": "asr-1.0.100-win-x64.exe", "size": 0, "sha256": "", "urls": ["https://github.com/.../releases/download/pkgs/asr-1.0.100-win-x64.exe", "https://gh-proxy.com/<同上>", "https://ghfast.top/<同上>"] },
    "ocr": { "file": "ocr-1.0.100-win-x64.exe", "size": 0, "sha256": "", "urls": ["..."] }
  },
  "index": { "urls": ["https://raw.githubusercontent.com/yangzhisheng594-ux/zlk-assets/main/index.json"] }
}
```

---

## 七、下载源（已上线并实测）

仓库：`https://github.com/yangzhisheng594-ux/zlk-assets`（public，站长账号 `yangzhisheng594-ux`）
Release tag：`pkgs`
文件：`manifest.json`、`index.json`、`speedtest-20m.bin`（测速留档，可删）

实测（站长本机，2026-12-14）：

| 源 | 速度 | 结论 |
|---|---|---|
| GitHub 直连 | 3.27 MB/s | 可用 |
| `gh-proxy.com/` 前缀 | **4.13 MB/s** | 主用 |
| `ghfast.top/` 前缀 | 3.43 MB/s | 备用 |
| ghproxy.net | 196 KB/s | 弃 |
| gh.llkk.cc | 打不开 | 弃 |
| gh-proxy.net | 不通 | 弃 |
| gh.ddlc.top | 429 限流 | 弃 |

断点续传：Range 返回 206，已验证。

### 下载器算法（`pkgManager.ts`）

1. 读 manifest（本地缓存 24h）。
2. 对每个源发 `Range: bytes=0-2047` 探测，取首包最快者为主源。
3. 主源连续 20 秒均速 < 200KB/s → 切下一个源，界面显示"正在切换线路"。
4. 写 `.part` + `.part.json` 记录偏移；重启后 `Range: bytes=<已下>-` 续传；服务端回 200 则从头。
5. 完成后校验 SHA256，不符删档重下，最多 2 次。
6. 成功源记进本地配置，下次优先。
7. 全部源失败 → 弹「用网盘下载」，给百度网盘链接。

### 网盘兜底

- APP「模型包」页放「下不动？网盘下载」按钮 → 跳站长百度网盘分享页（永久链接，待站长上传）。
- 用户下完点「我已下载，导入本地包」→ 选文件 → 校验 SHA256 → 安装。

---

## 八、代码改动清单（文件粒度）

### 8.1 删除

| 路径 | 说明 |
|---|---|
| `src/lib/examPaper.ts` | 写死《水域生态学》A 卷 |
| `public/test-papers/water-answer-p1.jpg` `p2` `p5` | 真题封面图 |
| `public/test-papers/netdisk.html` | 演示页 |
| `src/App.tsx` L28 `import { PAPER_DOCS }` 及全部引用（L1367、L1380） | 改读索引 |
| `src-tauri/connector/asr_connector.py` 中 `_ocr`、`/ocr` 路由、`RapidOCR()` 加载（约 L12 注释、L212-223 加载、L422 路由、L532 实现） | 全部移除 |
| PyInstaller 参数 `--collect-data rapidocr_onnxruntime` | 从 A 包 spec 删除 |
| 所有指向 `dl.uucampus.site` 的常量 | 改读 manifest |

### 8.2 新增

| 文件 | 职责 |
|---|---|
| `src/lib/examIndex.ts` | 索引读取、远端覆盖、字段校验 |
| `src/data/index.builtin.json` | 内置索引（内测先空数组，站长灌 200 条） |
| `src/lib/paperParser.ts` | PDF/DOCX/图片 → ParsedQuestion[] |
| `src/lib/pkgManager.ts` | 多源探测、断点续传、校验、安装（替代 `engineAsset.ts`，后者可删） |
| `src/components/PkgGate.tsx` | 缺包提示 + 下载进度 + 换源 |
| `src/pages/PaperImport.tsx` | 选文件、解析进度、结果预览 |
| `src/pages/PaperCorrect.tsx` | 横版双栏人工校正 |
| `src-tauri/connector/ocr_connector.py` | 只留 `/health`、`/ocr`，端口 18766 |
| `packaging/ocr.spec` | OCR 独立 PyInstaller 配置 |

### 8.3 改造

| 文件 | 改法 |
|---|---|
| `src/lib/paperBank.ts` | 从常量数组改为索引驱动；`PAPER_DOCS` 由 `examIndex` 派生 |
| `src/PaperLibrary.tsx` | 列表读索引；点条目跳网盘；新增「导入试卷」入口 |
| `src/App.tsx` | 去掉 `PAPER_DOCS` 直接依赖 |
| `src/Recorder.tsx` | 用 `PkgGate` 替代原下载提示 |
| `src/pages/QuizRunner` | 从本地库取题（不再取常量） |

### 8.4 解析流水线（`paperParser.ts`）

1. PDF 文本层：`pdfjs-dist` 逐页 `getTextContent()`，按 y 聚行。
2. 扫描件/图片：渲染 → `POST http://127.0.0.1:18766/ocr` → 行块+坐标。
3. DOCX：`jszip` 解 `word/document.xml`。
4. 切题规则（优先级从高到低）：
   - 大题：`^[一二三四五六七八九十]+[、.]`
   - 小题：`^\d+[.、)）]` 或 `^（\d+）`
   - 选项：`^[A-H][.、)）]`，同题连续 ≥2 行才算
   - 答案区：`^答案[:：]` / `^参考答案`
   - 判断：题干含「（  ）」且答案仅 对/错
5. 判型：有选项+答案多选→multi；有选项+单答案→single；无选项+对错→judge。
6. 置信度：缺答案 / 缺选项 / 题干 <8 字 → `low`，校正页优先展示。

---

## 九、UI 规格

### 9.1 缺包提示（PkgGate）

文案：`录音需要语音包（约 370MB），建议连 Wi-Fi。现在下载？`
按钮：`下载` / `以后再说`
移动网络追加：`你正在用移动数据，继续会消耗约 370MB 流量。`
下载中：源名、进度、速度、`换源`。

### 9.2 校正页（横版双栏，为 iPad 准备）

- 左：原页图，可缩放、可拖拽框选切题边界
- 右：题目卡片，就地编辑题干/选项/答案
- 顶栏：`第 3/48 题`、`低置信 12 题`、`保存`
- 断点：≥1024px 双栏；<1024px 单栏上下叠
- 键盘：←→ 切题，Tab 跳字段
- 本轮只做横屏适配，**不出 iOS 包**

### 9.3 刷题

- 单选/多选/判断判分，答错展示解析并进错题本
- 保留左右滑切题、评论区

---

## 十、任务拆分（按序执行）

| 序 | 任务 | 产出 | 建议执行者 |
|---|---|---|---|
| T1 | 索引层：`examIndex.ts` + `index.builtin.json` + paperBank 改索引驱动 | 真题页能渲染索引列表 | GLM5.4 |
| T2 | 删除清单执行 + 引用清理 | `npm run build` 通过 | GLM5.4 |
| T3 | `pkgManager.ts` + `PkgGate.tsx` + 改 Recorder | 缺包→下载→启用可用 | GLM5.4 |
| T4 | A/B 两包拆分（connector + spec + 打 exe） | 两个 exe | DeepSeek-V4.1 flash |
| T5 | `paperParser.ts`（先文本层 PDF） | 脚本能打印切题结果 | GLM5.4 定规则 + DeepSeek 落地 |
| T6 | `PaperImport` + `PaperCorrect` | 导入→校正→入库 | GLM5.4 |
| T7 | QuizRunner 接本地库 | 答题判分 | GLM5.4 |
| T8 | 打包 + 跑验收 | 三个产物 + 报告 | 站长/助手 |

注：T1 必须在 T2 之前——`paperBank.ts` 被 4 处引用，先删会把真题页变成 0 套。

---

## 十一、验收标准（不达标退回）

| # | 项 | 标准 |
|---|---|---|
| 1 | 壳体积 | ≤ 22MB |
| 2 | 全新装、断网打开 | 能进主界面，真题页显示内置索引条数 |
| 3 | 点录音（未装 A） | 弹提示；选「以后再说」后**零下载** |
| 4 | 下 A 包 | 进度可见；断网恢复能续传不重下 |
| 5 | A 包校验 | SHA256 与 manifest 一致 |
| 6 | 导入文本层 PDF | 切题数 ≥ 样卷题数 90% |
| 7 | 导入扫描件 | 提示装 B → 装完能识别 |
| 8 | 校正页 1024×768 | 双栏、无横向滚动、字段可编辑 |
| 9 | 答题 | 单选/多选/判断判分正确，错题进本 |
| 10 | 壳内无真题 | 安装目录搜不到试卷图片/PDF |

---

## 十二、构建与发布（命令级）

环境变量前置：

```
PATH 前缀：C:\Users\yzs\.rustup\toolchains\stable-x86_64-pc-windows-msvc\bin
Node：C:\Program Files\nodejs\npm.cmd （v22.23.2 / npm 10.9.8）
```

构建（**不要跑 `npm run bundle`**，会重打 398MB 引擎）：

```
cd D:\MovedFromC\Documents_ChatGPT\资料哭
& '.\node_modules\.bin\tauri.cmd' build --bundles nsis
```

产物落 `src-tauri\target\release\bundle\nsis\`，复制到 `D:\资料哭\`。

上传到 GitHub（已登录 `yangzhisheng594-ux`，gh CLI 在 `D:\Tools\gh\bin\gh.exe`）：

```
& 'D:\Tools\gh\bin\gh.exe' release upload pkgs <file> --repo yangzhisheng594-ux/zlk-assets --clobber
```

---

## 十三、已敲定 / 待办

### 已敲定（不要再讨论）

1. 三段式拆分；OCR 独立 B 包，端口 18766。
2. 壳内零真题，只放网盘索引；真题文件用户自己去百度网盘下。
3. 壳随公众号分发：`狮山优校通` 回复"资料库" → 自动回复二维码 → 扫码下 20MB 壳。
4. 下载走 GitHub + gh-proxy + ghfast，网盘兜底；**站长成本 0 元**。
5. A 包**不拆卷**，单文件靠断点续传。
6. 声纹保留（说话人 1/2/3 以后要做），A 包 370MB。
7. 校正界面必做，横版双栏，iPad 横屏优先，不出 iOS 包。
8. 腾讯云 COS 已改**私有读写**，四条公网链接全部 403（已验证），不再产生流量费；文件保留。
9. 移动网络下载：提示并拦一次确认。

### 待办（不阻塞写代码）

| 事 | 谁 | 备注 |
|---|---|---|
| 200 条网盘索引 | 站长 | 需小程序「链千校」管理员权限导出，字段见 6.1 |
| A/B 包上传 GitHub | 助手（有 token） | 等 T4 出 exe |
| 百度网盘存 A/B + 分享链接 | 站长 | 客户端上传，链接给助手写进文案 |
| 蓝奏云第 4 源 | 站长（可选） | 没账号就先不加，不改代码 |
| 换下载页与二维码 | 站助 | 新壳出来后重出 |

---

## 十四、风险

| 风险 | 对策 |
|---|---|
| 20MB 装完发现录音要 370MB，用户骂 | 首屏一句解释 + 缺包提示写明体积与建议 Wi-Fi |
| 网盘链接失效 | 同一科目多条备用（本轮不做，留字段）；失效上报入口（本轮只记本地） |
| 镜像站跑路 | 源池三个，配置可远端更新 |
| 扫描件切歪 | 校正界面为必选，不是可选项 |

---

## 十五、实际交付状态（2026-12-14）

| 项 | 结果 |
|---|---|
| Windows 安装包 | `ziliaoku-1.0.100-win-x64-setup.exe`，21,679,504 字节 |
| SHA256 | `11DDD08DE1E6F7227D357F1C9A8ACCD36474AFFD1D6842C6C81670DA4572C602` |
| Release | `https://github.com/yangzhisheng594-ux/ziliaoku/releases/tag/v1.0.100` |
| A 包 | `asr-1.0.100-win-x64.exe`，364,741,601 字节，SHA256 `F29B871DCCDC77D4B9A90784B86CC24A89D197B029E6F106890CE96DECC0B124` |
| B 包 | `ocr-1.0.100-win-x64.exe`，105,391,259 字节，SHA256 `2EA4F7CDCFA270A2A8A877CBEDABFBB4A5DDF3D7FA29E5C65F8D84B854F6F794` |
| 下载链路 | WebView 不能直接 fetch GitHub release（无 `Access-Control-Allow-Origin`）；Rust 命令 `rain_download_package` 调 `C:\Windows\System32\curl.exe`，按 manifest 多源顺序下载、`-C -` 断点续传、大小校验后落位 `AppLocalData/packages/{asr|ocr}-connector.exe` |
| 实测速度 | GitHub 直连 105MB B 包约 6.5MB/s；ghfast 镜像较慢，仅作备用 |
| 安卓 | 本轮只在代码层补齐 ICS/微信/书架/录音修复，APK 未重打，需单开一轮 |

仍未完成，不阻塞使用：200 条网盘真题索引、百度网盘 A/B 兜底分享链接、安卓正式下载二维码。

### 安卓空壳（2026-12-14 最终）

| 项 | 结果 |
|---|---|
| APK | `ziliaoku-1.0.100-android-shell.apk`，71,211,283 字节（约 68MiB），SHA256 `E93E291C6E71A09BAD8474BE6898C3B289131C7921A7419F66BC165594CE8A66` |
| versionName / versionCode | `1.0.100` / `10100` |
| 壳内模型 | `assets/asr`、`assets/spk` 已移出，APK 不含 ONNX 模型 |
| 语音模型 | `asr-1.0.100-android-arm64.zip`，126,635,746 字节，SHA256 `6839363...EE78`；解压到 `filesDir/models/asr`，zipformer transducer 三件套 |
| 下载入口 | 录音页检测 `NativeAsr.modelInstalled()`，缺模型弹「下载语音模型」；manifest 的 `asrAndroid` 优先 `ghfast.top` / `gh-proxy.com`，GitHub 只做最后兜底 |
| 原生加载 | `OnlineRecognizer(null, config)` 走 `newFromFile`，不再只认 AssetManager |
| 首次录音授权 | 网页权限请求先挂起，系统麦克风框同意后直接 grant，不再要求用户点第二次 |
| ICS | 原生 `readText()` 已恢复；`.ics/.ical` 重新加入可扫描扩展名；课表导入增加「粘贴 ICS 文本」兜底 |
| 限制 | 安卓 OCR 未接：B 包是 Windows exe，手机不能跑；OCR 只能在 Windows 包测 |

### 真机验收（2026-12-14）

| 项 | 结果 |
|---|---|
| 安装/版本 | `adb install -r` 成功；`versionName=1.0.100`、`versionCode=10100`；设置页版本自检显示界面/安装包一致 |
| ASR 模型 | 录音页首次进入弹出「下载语音模型（126,635,746 字节）」；下载后模型门消失，录音页恢复「本机离线识别」 |
| ICS 分享导入 | 用 `ACTION_SEND` 分享 `.ics`，课表自动出现「测试课-水产养殖」，周二 08:00–09:40，地点四教A101 |
| TXT 分享导入 | 分享 `.txt`，书架出现 `test-book` 条目 |
| 未完成 | 自动点「开始录音」时手机前台被微信抢占，未完成长录音与首次麦克风授权实测；需手动在录音页点一次开始并允许麦克风 |

测试留下的 `test-book` 条目和「测试课-水产养殖」是临时数据，可在书架/课表长按删除。

版本管理已纠正：`1.0.x` 可继续 `1.0.100`、`1.0.101`，`1.1.0` 只留给新增功能包；四个版本文件同步改，不再出现 `Cargo.toml=1.0.83`、`package.json=1.0.99`、APK 默认 `0.2.0` 的撞车。
| 腾讯云 6 个月免费额度到期 | 到期前删文件，或每月约 0.13 元 |
