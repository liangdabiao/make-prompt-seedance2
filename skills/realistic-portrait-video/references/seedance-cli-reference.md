# 即梦 CLI 实测参考（dreamina-canvas）

> 本文件内容全部来自 2026-12-03 实测（Windows / `C:\Users\49707\bin\dreamina-canvas.exe`）。
> 规格可能随平台更新变动——**动手前用下面两条命令复核**，不要凭本文档的记载硬编码。

```bash
dreamina-canvas model list --type video --format json   # 视频模型与 mode 规格
dreamina-canvas model list --type image --format json   # 生图模型规格
dreamina-canvas auth account --format json              # 查余额
```

---

## 一、核心概念：role 决定身份

**同一张图，当首帧和当参考图是两件完全不同的事。**

| role | CLI 写法 | 模型行为 |
|---|---|---|
| 首帧 | `first_last_frame` 传 1 张 | **构图被钉死**在这张图上，只能做小幅运动 |
| 尾帧 | `first_last_frame` 传第 2 张 | 从首帧插值到尾帧 |
| 参考图 | `m2v` 传任意张 | **只约束"是谁/有什么"**，构图与运镜由模型决定 |

官方文档原话（大意）：一张图当首帧 ≠ 当参考图，**role 决定身份**。

**给叙事/多镜头任务选首帧模式 = 把场景锁死在原始照片上。** 这是史湘云梦蝶项目翻车的直接原因。

---

## 二、视频模型规格（Seedance 2.5 Flash）

| mode | refs | duration | 用途 |
|---|---|---|---|
| `t2v` | 0–4 | 4–30s | 纯文生视频 |
| `first_last_frame` | 变体 A：**1**／变体 B：**2** | 4–30s | 模式 A/B（单条图生视频） |
| **`m2v`** | **1–20**（image ≤10 / video ≤5 / audio ≤5） | 4–30s | **多镜头短片** |

- 分辨率：`480p`（≈7 积分/秒）、`720p`（≈19 积分/秒）。
- 参考图按 `--ref` 传入顺序编号，模型按序理解。
- 实测价格（`node quote` 为准）：5s/480p = 35 分；15s/480p = 105 分；30s/480p = 210 分。
  **成本只跟总时长走，跟切几段无关。**

---

## 三、生图模型规格（Seedream 5.5）

| mode | refs | resolution | prompt 上限 |
|---|---|---|---|
| `t2i` | 0–14 | 1.5K / 2K / 3K | 5000 |
| `i2i` | 1–10 | 1.5K / 2K / 3K | 5000 |

- 角色资产用 **i2i**（锁脸）；场景资产用 **t2i 且无人**。
- 实测 2K PNG 约 4.8MB，上传视频模型会超时 → 转 `1080×1920 JPEG(q88)`。

### 3.1 生图必写的两个参数（漏了会多扣积分）

| 参数 | 必须显式写 | 原因 |
|---|---|---|
| `--count 1` | 每次只出 1 张 | CLI 默认一次出 **4 张**，且**按张计费**——不写就多扣 3 倍积分 |
| `--resolution 1.5K` | 默认用 1.5K，不要默认 2K | 2K PNG 约 4.8MB，上传视频模型超时；1.5K 兼顾清晰度与体积 |

> 这两条是 2026-12-03 实测踩出来的：漏写 `--count` 时一次生图扣了 4 张的积分。**任何生图调用都要显式带上 `--count 1`。**

---

## 四、标准命令序列

### 4.1 上传素材为画布资源

```bash
dreamina-canvas resource upload \
  --file "D:\\path\\to\\image.png" \
  --project-id <PID> --name "名称" --format json
```

返回 `data.resourceId`，之后用 `res:<resourceId>` 引用。

### 4.2 生图（角色 i2i / 场景 t2i）

```bash
# 角色：i2i 锁脸
dreamina-canvas node create image --model seedream_5.5 --mode i2i \
  --ratio 3:4 --resolution 2K --count 1 \
  --ref res:<原图resourceId> \
  --project-id <PID> --title "C01-角色白底" --prompt "$(cat C01.txt)"

# 场景：t2i 无人
dreamina-canvas node create image --model seedream_5.5 --mode t2i \
  --ratio 9:16 --resolution 2K --count 1 \
  --project-id <PID> --title "S01-场景正打" --prompt "$(cat S01.txt)"
```

### 4.3 生视频（m2v 多参考）

```bash
dreamina-canvas node create video --model seedance_2.5_flash --mode m2v \
  --ratio 9:16 --resolution 480p --duration 15 --count 1 \
  --ref res:<C01的resourceId> \
  --ref res:<S01的resourceId> \
  --project-id <PID> --title "E01-标题" --prompt "$(cat E01_prompt.txt)"
```

`--ref` 可重复传多次，按传入顺序编号。**场景图排在人物图之后不影响结果**——模型靠提示词里的"人物与空间"描述自己对号，不必在正文里写参考图清单。

### 4.4 报价 → 确认 → 运行（付费铁律）

```bash
# ① 报价（权威价格）
dreamina-canvas node quote --node-id <n1> --node-id <n2> \
  --project-id <PID> --format json
# → data.totalMaxCredits

# ② 把预算与条数报给用户，**等用户明确说"确认"**

# ③ 取 credit token（确认积分上限）
dreamina-canvas node confirm --node-id <n1> --node-id <n2> \
  --credit-ceiling <总额> --project-id <PID> --format json
# → data.creditConfirmationToken

# ④ 运行
dreamina-canvas node run --node-id <n1> --node-id <n2> \
  --credit-token "<token>" --project-id <PID> --format json
```

### 4.5 等待与下载

```bash
# 等待（返回 submitId）
dreamina-canvas operation wait <submitId> \
  --project-id <PID> --timeout 8m --interval 12s --format json

# 下载
dreamina-canvas resource download <resourceId> \
  --project-id <PID> -o output.mp4 --format json
```

### 4.6 删除误建节点

```bash
dreamina-canvas node delete --node-id <nodeId> --project-id <PID> --format json
```

---

## 五、踩坑记录

| 现象 | 原因 | 解决 |
|---|---|---|
| `node run` 报 `code=7 conflict` | 复用了旧的 credit token | **重新调用 `confirm` 取新 token** 再 run |
| 上传首帧超时 | 2K PNG 约 4.8MB | `magick <图> -resize 1080x1920 -quality 88 <out>.jpg` |
| `node quote` 返回 `totalMaxCredits` 与预期不符 | 参考图数量/模式影响计价 | **以 quote 为准**，不要靠估算 |
| `node find` / `node list` 在某些版本不可用 | CLI 版本差异 | 用 `node show --node-id <id>` 看单个节点参数 |
| `--dry-run` 可用于验证命令形状 | — | 零成本验证参数组合是否被接受 |

---

## 六、正文里能不能写参考图标记

CLI 支持在正文里写 `{{res:<resourceId>}}` 引用参考图。但**不建议写**——skill 铁律要求参考图清单不进正文，靠提示词里的"人物与空间"段描述让模型自己对号。写了反而增加模型解析负担。

---

## 七、成片自检命令

```bash
# 音视频流信息
ffprobe -v error -select_streams v:0 \
  -show_entries stream=width,height,r_frame_rate,nb_frames:format=duration,size \
  -of default=noprint_wrappers=1 output.mp4

# 是否有音轨
ffprobe -v error -show_entries stream=index,codec_type,codec_name,channels \
  -of default=noprint_wrappers=1 output.mp4

# 音量
ffmpeg -v error -i output.mp4 -af volumedetect -f null /dev/null 2>&1 \
  | grep -E "mean_volume|max_volume"

# 抽帧拼图（5 段式抽帧查一致性）
ffmpeg -y -v error -i output.mp4 \
  -vf "select='eq(n\,15)+eq(n\,105)+eq(n\,195)+eq(n\,285)+eq(n\,350)',scale=200:-1,tile=5x1" \
  -frames:v 1 grid.png
```

**注意**：分段 RMS 分析比 `volumedetect` 更能定位"台词在哪一秒"。若平台/环境不支持 `/dev/null`，用 `-f null -` 或先把音频导出为 WAV 再逐段测 RMS。

---

## 八、剪切成片

```bash
printf "file 'seg1.mp4'\nfile 'seg2.mp4'\n" > concat.txt
ffmpeg -y -v error -f concat -safe 0 -i concat.txt -c copy final.mp4
```

拼接多条独立视频时，**环境声会在接点突变**——一次生成一条视频可从根本上避免这个问题；若必须拼接，需额外做音频交叉淡化。
