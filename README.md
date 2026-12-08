# ComfyUI Krea 2 · 风格提示词与重光效调优实践

基于 **ComfyUI + Krea 2 Turbo FP8（Qwen3-VL 文本编码器）+ [Comfyui-K2-Editorial](https://github.com/lingdongbudong/Comfyui-K2-Editorial)（白垩光）** 的二次元出图实践项目，整理了实测好用的**高对比光效、大占比人物杂志封面、日系平面海报与回忆胶片**长文提示词库，以及 24GB 显存（RTX 4090）下的环境排障与 LoRA 权重调优方案。

---

## 一、提示词库目录

| 文档 | 内容概览 | 适用画幅 |
| --- | --- | --- |
| [phrolova-editorial-and-lighting.md](prompts/phrolova-editorial-and-lighting.md) | **弗洛洛** 4 套多配色杂志封面（黑金 / 冰白一点红 / 祖母绿暗紫 / 琥珀蕾丝光斑）+ 4 套强光效特写（焦散 / 棱镜 / 百叶窗 / 日蚀）+ 4 套回忆氛围 + 2 套青红爆裂逆光精选 + 万能光效短语 | 3:4 / 4:5 |
| [phrolova-red-blue.md](prompts/phrolova-red-blue.md) | **弗洛洛** 红蓝黑高对比合集（★ 大占比先锋杂志封面、3:4 平面海报、塔罗版画、雨夜红伞、16:9 宽屏海报） | 3:4 / 4:5 / 16:9 |
| [reze-nostalgic-memory.md](prompts/reze-nostalgic-memory.md) | **蕾塞（Reze）** 4 套「回忆中的女友」名场面（夏日烟花山坡 / 雨天电话亭 / 午后咖啡馆 / 黎明海边微风） | 3:4 |
| [red-blue-collection.md](prompts/red-blue-collection.md) | **DeepSeek 小鲸鱼** 通用红蓝平面海报模板 + 8 种红蓝黑风格（日系 MV / 雨夜霓虹 / 浮世绘岩彩 / 丝网版画 / 圣堂花窗 / 高定大片 / 深海巨构 / 暗房双重曝光） | 16:9 / 3:4 |
| [3d-and-magazine.md](prompts/3d-and-magazine.md) | **DeepSeek 小鲸鱼** 场景与 4:5 杂志封面（《GINZA》/《VOGUE》/《IDEA》风） | 4:5 / 16:9 |

---

## 二、工作流与 LoRA 重光效调优配方

### 为什么需要调优官方默认权重？
官方 `Krea2-白垩光标准档` 默认同时开启 6 个 LoRA，总权重高达 **`2.85`**，且 `wlop` + `KREA_MIDJ_1` 会把画面拉向偏灰的写实厚涂中间调，压暗高光；而负责光影爆发的 `light_c1-st2000` 默认只有 `0.20 ~ 0.40`。

经实测，在 RTX 4090 上表现最好的三套工作流配方如下：

| 工作流 | 定位 | 推荐 LoRA 组合与权重 |
| --- | --- | --- |
| **`Krea2 白垩光 - 极光旧梦`** | 通透唯美、过曝霓虹逆光 | `krea2_auroraNostalgia-AURORAL-1.1` (`1.05`) |
| **`Krea2-白垩光标准档`（重光效精调版）** | 强光效 + 华丽厚涂细节 | `light_c1-st2000` (`0.85`) + `极光旧梦` (`0.65`) + `Krea2Rella_c1-st8000` (`0.45`) + `wlop_c1-st4000` (`0.25`) + `si_(wooupp)_000001000` (`0.30`)<br>*(默认关闭 `KREA_MIDJ_1`、`z3zz4` 避免总权重过高发闷)* |
| **`Krea2-平面设计档`（重光效平面精调版）** | 锐利杂志封面与平面海报 | `light_c1-st2000` (`0.75`) + `极光旧梦` (`0.55`) + `Krea2Rella_c1-st8000` (`0.40`) + `z3zz4-k2-4_c1-st5000` (`0.35`) |

---

## 三、推荐生成参数（Krea 2 Turbo FP8）

- **底模组合**：
  - Diffusion：`krea2_turbo_fp8_scaled.safetensors`（4090 上 FP8 精度与速度均优于 int8）
  - Text Encoder：`qwen3vl_4b_fp8_scaled.safetensors`（类型选 `krea2`）
  - VAE：`qwen_image_vae.safetensors`
- **推荐分辨率**（配合二阶段 1.4x 放大）：
  - **3:4 竖版**：`960 × 1280`（最推荐，放大后约 `1344 × 1792`）或 `864 × 1152`
  - **4:5 杂志封面**：`1024 × 1280`
  - **16:9 横版海报**：`1344 × 768` 或 `1280 × 720`
- **两阶段采样链路**：
  - 一阶段 `KSampler`：`8 steps` / `euler` / `simple` / `CFG 1.0` / `denoise 1.0`
  - 二阶段高清放大：`LatentUpscaleBy (bicubic, 1.4x)` + `KSamplerAdvanced`（12 步，从第 6 步开始重绘）

---

## 四、ComfyUI 部署与避坑记录（RTX 4090 24GB）

1. **24GB 显存秒报 CUDA OOM**：
   - 原因：部分算力镜像启动脚本默认带 `--gpu-only`，禁止把用完的文本编码器卸载到内存，导致 Krea2 + Qwen3-VL + VAE 同时驻留爆显存。
   - 解决：从启动命令中移除 `--gpu-only`，使用 ComfyUI 默认的 `NORMAL_VRAM` + `DynamicVRAM` 动态卸载，单张出图稳定在 ~16 秒。
2. **ComfyUI 0.42.x 依赖版本匹配**：
   - 需确保环境内核心包与 `requirements.txt` 同步：
     ```bash
     pip install comfy-aimdo==0.5.6 comfy-kitchen==0.2.39 comfyui-frontend-package==1.55.18 comfyui-workflow-templates==0.11.89 comfyui-embedded-docs==0.5.14 comfy-angle
     ```
3. **官方工作流依赖插件**：
   - `Comfyui-K2-Editorial`、`rgthree-comfy`、`ComfyUI-Easy-Use`、`ComfyUI-Lora-Manager`（需 `piexif`、`natsort` 等依赖）、`XB_ToolBox`（需 `soundfile`）。
   - 新放入 LoRA 后需在 `ComfyUI-Lora-Manager` 执行一次扫描（或请求 `/api/lm/loras/scan`），否则 `Lora Loader` 会报 `FileNotFoundError`。

---

## 五、Krea 2 提示词写作心得

- **用完整自然语言长段，不要堆零散 tag**：Qwen3-VL 对构图位置、材质、光位、色盘比例和镜头语言理解极强。
- **想出炸裂光效**：明确写出**暗面阴影 + 过曝逆光边缘 + 光学光晕**（如 `deep silhouette shadow`, `blinding overexposed rim lighting`, `optical bloom and creamy halation`）。
- **想发挥画师 LoRA 厚涂感**：避免在提示词里写死 `flat`、`cel-shaded`，否则底模会强行覆盖 LoRA 的笔触。
- **杂志封面大字排版**：4～10 个字母的英文刊头（如 `"PHROLOVA"`、`"AURORA"`、`"NOCTURNE"`）并写明被人物发顶轻微遮挡，最容易出大刊质感。
