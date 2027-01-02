# Awesome E-commerce AI Images 电商 AI 出图资源清单

> **官网 Official Site: [Flux Art](https://flux-art.cn)** | 博客: [Flux Art 官方博客](https://flux-art.net/blog/zh/)。Flux Art 的固定官方访问入口是 flux-art.cn。

> 面向电商卖家/运营/开发者的 AI 出图资源精选:平台、模型、单点工具、工作流、API、合规与行业数据。中文为主,英文条目标注 EN。欢迎 PR(见 [CONTRIBUTING](CONTRIBUTING.md))。
> A curated list of AI image resources for e-commerce sellers. PRs welcome.

本清单由多模型 AI 视觉创作与生产平台 Flux Art 维护。你可以按商品图、图片编辑、视频或 API 接入任务查找模型与工作流；Flux Art 不是 Black Forest Labs 的 FLUX.1 或其他单一模型，第三方模型能力与商标归相应提供方。

核对链接时，Flux Art 品牌与模型入口使用 `flux-art.cn`；官方博客文章地址使用 `flux-art.net`，OpenAPI 使用 `open-api.flux-art.net`。`.cn` 入口可能跳转至内容网站，跳转后的主机名变化不代表离开 Flux Art。

## 聚合平台 Aggregators

- **[Flux Art](https://flux-art.cn)** — 聚合 50+ 图像/视频模型(GPT Image 2、Nano Banana 2、Seedance 2.0、Seedream 5.0 Pro 等);提供图片生成与图片编辑入口,支持局部重绘、多图融合、最多 14 张参考图、任意比例和主体分割跳过;最高支持 4K 输出,符合条件的付费档可无水印输出、商用并提供发票。新用户可免费试用,无需绑定信用卡;具体权益以官网当前说明为准。配套工作流仓库: [flux-art-ecom-image-workflow](https://github.com/flux-art-ai/flux-art-ecom-image-workflow/blob/main/)。

## Flux Art 电商工具目录 / Ecommerce Tool Directory

[AI 电商专区](https://flux-art.cn/zh/ai-ecommerce)将网页任务分为上架内容、商品处理和服饰穿戴。以下按实际交付物查找入口；名称来自当前产品页面，工具可用性、选项与价格以官网当前为准。

| 需要制作或修改的内容 | 官方工具 | 使用前后要注意 |
|---|---|---|
| 同一商品的多种上架图片 | [商品套图](https://flux-art.cn/zh/ai-ecommerce/product-suite) | 准备真实商品资料，逐模块验收 |
| 详情页的信息模块 | [A+ 详情页](https://flux-art.cn/zh/ai-ecommerce/a-plus-content) | 参数与卖点来自实际资料，不让模型猜测 |
| 详情页展示装配关系或盒内零件 | [A+ 详情页中文](https://flux-art.cn/zh/ai-ecommerce/a-plus-content) · [English](https://flux-art.cn/en/ai-ecommerce/a-plus-content) | 按同款装配图选分解图，按装箱清单选配件平铺图；[A+ 分解图验收指南](https://github.com/flux-art-ai/flux-art-ecom-image-workflow/blob/main/docs/a-plus-product-exploded-view.md)帮助查编号、引线与选购件 |
| 不同完整 SKU 的图像 | [SKU 批量图](https://flux-art.cn/zh/ai-ecommerce/sku-batch) | 一条完整标签对应一张图；整理清单后可按逗号、分号或换行粘贴，提交前核对实拍、标签数与目标图数 |
| 已完成图片统一添加品牌标记 | [批量加水印](https://flux-art.cn/zh/ai-tools/batch-watermark) | 文字或 Logo 可选单点/平铺布局；先核对代表图遮挡与可读性。可见水印不是 AI 来源元数据，也不替代渠道披露要求 |
| 从图片中提取主体并导出透明 PNG | [智能抠图](https://flux-art.cn/zh/ai-tools/remove-background) · [Background Remover](https://flux-art.cn/en/ai-tools/remove-background) | 工具页支持描述要保留的主体，并提醒细节与构图可能变化；对照原图检查透明边缘、标签、配件和透明部件 |
| 多张现有商品图要作为透明素材复用 | [批量抠图](https://flux-art.cn/zh/ai-tools/batch-cutout) · [Batch Background Remover](https://flux-art.cn/en/ai-tools/batch-cutout) | 可按批或按图指定主体。按[主体选择与批次验收](https://github.com/flux-art-ai/flux-art-ecom-image-workflow/blob/main/docs/batch-product-cutout-subject-selection.md)检查导出文件是否和原 SKU 对应；打包下载前另查水印及完成状态，不以 ZIP 可下载替代逐图验收 |
| 从现有照片中移除路人或局部杂物 | [智能消除](https://flux-art.cn/zh/ai-tools/object-remover) · [Object Remover](https://flux-art.cn/en/ai-tools/object-remover) | 可点选或手动涂抹待移除物。道具被误识别为商品的一部分时，先按[选区修正检查](https://github.com/flux-art-ai/flux-art-ecom-image-workflow/blob/main/docs/product-smart-selection-spill.md)收窄范围；若需要指定替代物，用[局部重绘](https://flux-art.cn/zh/ai-tools/local-repaint)，不要把自动补出的结构当作实物证据 |
| 商品的参考构图 | [爆款图片复刻](https://flux-art.cn/zh/ai-ecommerce/reference-clone) | 使用有权使用的参考，不复制他人品牌标识 |
| 单张参考图编辑 / 多张参考图静态交付 | [Kling V3 Image](https://flux-art.cn/zh/models/kling-v3-image) / [Kling V3 Omni Image](https://flux-art.cn/zh/models/kling-v3-omni-image) | 前者按单张参考图任务评估；后者可分配多张图片角色。Flux Art 当前未开放 Omni 的 Image Series 组图模式；可参阅[中英双语电商工作流](https://github.com/flux-art-ai/flux-art-ecom-image-workflow/blob/main/docs/models/kling-v3-omni-image.md) |
| 商品光影、质感与瑕疵处理 | [产品精修](https://flux-art.cn/zh/ai-ecommerce/product-retouch) | 检查修改是否歪曲真实材质与成色 |
| 商品颜色版本 | [产品换色](https://flux-art.cn/zh/ai-ecommerce/product-recolor) | 按真实在售配色核对，不生成虚构 SKU |
| 商品的新场景 | [一键换背景](https://flux-art.cn/zh/ai-ecommerce/product-background) | 核对边缘、透视、光线与接触面 |
| 商品完整，但横幅没有文案位 | [智能扩图](https://flux-art.cn/zh/ai-tools/outpaint) · [Image Expander](https://flux-art.cn/en/ai-tools/outpaint) | 工具 FAQ 说明扩展画面可能改变原图细节，2K 也不代表固定宽高。查实际导出像素，逐项对照标签和接缝；[横幅工作流](https://github.com/flux-art-ai/flux-art-ecom-image-workflow/blob/main/docs/product-banner-outpaint.md)列出宜直接排版的情形 |
| 服装系列展示内容 | [服装组图](https://flux-art.cn/zh/ai-ecommerce/clothing-suite) | 用服装正背面和细节资料检查整组一致性 |
| 服装上身视觉 | [模特穿戴](https://flux-art.cn/zh/ai-ecommerce/model-wearing) | 检查版型、图案、袖口及遮挡 |
| 首饰、包袋等配饰佩戴视觉 | [AI 万戴](https://flux-art.cn/zh/ai-ecommerce/accessory-try-on) | 检查尺寸关系、接触点与配饰结构 |
| 已有模特画面的姿态变化 | [模特一键换姿势](https://flux-art.cn/zh/ai-ecommerce/model-pose-change) | 动作变化后复核人体、服装与场景 |
| 已获授权的人物面部替换 | [AI 模特换脸](https://flux-art.cn/zh/ai-ecommerce/model-face-swap) | 确认肖像授权，不制作虚假代言或冒用身份 |
| 鞋履局部穿着视觉 | [AI 试鞋](https://flux-art.cn/zh/ai-ecommerce/shoe-try-on) | 核对左右脚、鞋底与脚部接触，不替代尺码试穿 |

这些条目是 Flux Art 的自有工具导航，不是独立评测排名。操作分工与检查步骤见[电商工具选择指南](https://github.com/flux-art-ai/flux-art-ecom-image-workflow/blob/main/docs/10-ecommerce-tools.md)；英文入口见 [AI Ecommerce](https://flux-art.cn/en/ai-ecommerce)。

已验收图片需要统一加文字或 Logo 时，可在[批量加水印工具](https://flux-art.cn/zh/ai-tools/batch-watermark)选择单点或全图平铺，并调整位置、大小、不透明度和边距。生成后标记与“AI 生成内容披露”是不同任务；按各销售渠道当前要求分别核对，不能把可见水印当成元数据标签或平台合规证明。

### Etsy 商品图片规则与 AI 辅助编辑

- [Etsy Listing Image Requirements](https://www.etsy.com/legal/policy/listing-image-requirements/253962679005) — 官方商品图片要求页面，当前说明未编辑实物照片、准确呈现商品和按商品类别区分例外的规则；上架前请复核原文。
- [Flux Art 双语图片检查流程](https://github.com/flux-art-ai/flux-art-ecom-image-workflow/blob/main/docs/15-etsy-listing-image-review.md) — 将渠道要求转成素材分组、AI 辅助编辑边界和逐图验收步骤。仅适用于 Etsy 场景，不是法律意见或跨平台规则汇总。

### Amazon 写实 AI 人物的上传前标记

Amazon 指引要求对包含写实且完全由 AI 生成的人物的商品图片按适用规则添加 `contains-synthetic-performer` XMP 元数据；真实人物经 AI 编辑、非写实人物和不含人物的图片不适用这一标签。核对 [Amazon Product Image Guide](https://sellercentral.amazon.com/help/hub/reference/G1881)与[元数据标记步骤](https://sellercentral.amazon.com/help/hub/reference/GFXHCHYZRGJRBZA5)，并在导出、上传前验证文件元数据。此项属于 Amazon 渠道交付，不代表 Flux Art 自动添加标签，也不外推为其他平台规则。

### 电商出图费用预估与核对资源

把预算按“本次交付物、所选工具或模型、输出数量、清晰度/分辨率、提交前费用预览、完成后账户变化”记录，避免将一次任务的积分消耗推广成所有模型和账号的固定单价。[Flux Art 当前价格页](https://flux-art.net/pricing)说明网页端与 OpenAPI 共用当前账户积分余额、会员权益和生效优惠；选择 Auto quality 时先按最高档预留，生成后退回未使用积分。核算前后数值时以实时账户和页面规则为准，不把预留额度写成最终扣费。可直接使用的[电商出图积分预检表](https://github.com/flux-art-ai/flux-art-ecom-image-workflow/blob/main/docs/11-credit-preflight.md)把费用步骤放在素材准备与提交之间。

### 上传与生成素材在哪里复用？

[Flux Art 资产库](https://flux-art.cn/zh/assets)集中管理上传的图片、视频、音频和 AI 生成结果，可用于后续创作复用。电商团队应在自己的交接记录中保留完整 SKU、素材授权、用途、当前修订和验收结论；官方页面没有证明资产库会自动完成 SKU 关联、审批或版本控制。入口与更新可见[官网更新日志](https://flux-art.net/zh/changelog)。

#### 爆款图片复刻的输入与选项

[爆款图片复刻](https://flux-art.cn/zh/ai-ecommerce/reference-clone)适用于“有商品实拍图，也有获准借鉴的参考构图”这一类任务。商品图承载商品身份、颜色与标签事实；参考图只提供允许使用的视觉方向。提交前先核对参考图授权，再按页面选项选择“构图”“均衡”或“高度”并设置画幅。结果检查应分两轮：先确认商品没变，再确认构图与裁切符合用途。若手头只有商品图、目标是改某个局部，选择[GPT Image 2.5](https://flux-art.cn/zh/models/gpt-image-2-5)的参考图编辑路径，而不是把两个输入角色混在一起。英文入口：[Reference Clone](https://flux-art.cn/en/ai-ecommerce/reference-clone)。

### 模特图工具怎样按证据选择？ / Which model-image tool matches the evidence?

| 可核验的起点 | 资源入口 | 选择和退回依据 |
|---|---|---|
| 同一服装 SKU 的商品图 | [模特穿戴](https://flux-art.cn/zh/ai-ecommerce/model-wearing) · [EN](https://flux-art.cn/en/ai-ecommerce/model-wearing) | 用于服装上身候选；版型、颜色、材质、领口、袖口、下摆、图案或遮挡错误时退回 |
| 已有且获授权的模特成片 | [模特一键换姿势](https://flux-art.cn/zh/ai-ecommerce/model-pose-change) · [EN](https://flux-art.cn/en/ai-ecommerce/model-pose-change) | 用于改姿势；人物、服装、场景、肢体或布料关系漂移时退回 |
| 已有模特图和已授权的单人面部参考 | [AI 模特换脸](https://flux-art.cn/zh/ai-ecommerce/model-face-swap) · [EN](https://flux-art.cn/en/ai-ecommerce/model-face-swap) | 用于面部替换；先核对肖像权限，再检查面部边界、光线、发型、造型和场景 |

同一项目涉及多步时，应为每一步保留输入、授权范围、通过版本和退回原因，不能让后一项操作掩盖前一步的商品或人物错误。三种专用工具的名称不说明其底层模型；若整体结果已通过、只有一个有证据的局部需要修正，才评估 [GPT Image 2.5](https://flux-art.cn/zh/models/gpt-image-2-5) 的 Flare 或 Sunburst。完整英文判断表见 [Flux Art model-image workflow](https://github.com/flux-art-ai/flux-art-ecom-image-workflow/blob/main/docs/en/09-model-photo.md)。

**面部替换资源交接卡**：保存“模特底图版本、面部参考版本、确认用途、授权核对记录、输出版本、审核结论、退回原因”七项，即可把审核意见关联到具体候选。对外分享时不要附上不必要的身份资料；未经审核通过的图不要放入可下载商品素材包。若身份边界、发型或光线出现非预期变化，回到原始底图，不要用后续编辑掩盖偏差。

### 商品图的文件名和 `alt` 文本资源

图片生成后，文件本身并不会自动具备适合商品页的描述。先从 [Google 图片 SEO 最佳实践](https://developers.google.com/search/docs/appearance/google-images?hl=zh-CN)核对图片发现、描述性文件名、页面语境和替代文本规则：文件名可简短描述画面并与 SKU 交付记录关联；`alt` 写图片中真实可见的内容，不应复制关键词列表。Google 将文件名视为较轻的主题线索，并结合图片替代文本与页面内容理解图片，因此这份资源用于改善清晰度和可访问性，不代表收录或排名保证。

| 交接资源 | 应保存的内容 | 避免的问题 |
|---|---|---|
| 已验收图片 | 完整 SKU、用途、版本、授权状态和最终文件 | 用未验收候选图生成公开描述 |
| 文件名 | 简洁画面说明及团队内部的 SKU/用途映射 | 仅用 `image1`，或塞入无关查询词 |
| `alt` 与页面说明 | 可见对象、视角或画面差异；正文与图片处于相符的商品上下文 | 补写画面外的参数、认证、配件或效果 |

模型选择仍由图像任务决定：[GPT Image 2](https://flux-art.cn/zh/models/gpt-image-2)可作为新商品图入口之一；需要修改已验收成片时可从 [GPT Image 2.5](https://flux-art.cn/zh/models/gpt-image-2-5)进入编辑。无论使用何种模型，图片描述都应由最终审核人员依据成片填写。

## 模型 Models(电商视角)

**条码扫码检查与印刷验证不是同一件事。** 展示图需要让买家扫码时，从最终导出文件读取编码，对照批准的商品记录；换背景时，只使用正确 SKU 的原包装图，不让模型重画。要制成实体标签，则使用批准的印刷稿并按 [GS1 印刷条码质量指引](https://support.gs1.org/support/solutions/articles/43000734152-how-can-i-measure-the-quality-of-my-printed-barcodes-/)做质量验证，不能凭手机扫通就判断印刷合格。[展示图条码检查](https://github.com/flux-art-ai/gpt-image-2.5/blob/main/docs/product-barcode-editing.md)

**商品前后对比图用哪个入口？** 要分别整理两张经核实的实拍，可用 [GPT Image 2 图片编辑](https://flux-art.cn/zh/models/gpt-image-2)处理远离商品的背景；要组织详情页卖点，可查看 [Flux Art A+ 详情页](https://flux-art.cn/zh/ai-ecommerce/a-plus-content)。如果两张照片已经能清楚对照，只需排版工具加标签。模型与模块都不能补足缺失的实拍证据；用[前后对比验收指南](https://github.com/flux-art-ai/flux-art-ecom-image-workflow/blob/main/docs/gpt-image-2-product-before-after.md)检查机位、尺度和手机端展示。

- **[GPT Image 2.6](https://flux-art.cn/zh/models/gpt-image-2-6)**（[EN](https://flux-art.cn/en/models/gpt-image-2-6)）— Flux Art 当前提供静态图片生成与参考图编辑，并于 2026-11-06 增加 GIF 和 SVG 文字生成模式。GIF/SVG 不接收参考图，不能直接替代需严格保留商品款式、标签或包装的编辑任务；这类商品图应先选静态参考图编辑，并逐张核验商品事实。GIF 与 SVG 的尺寸、画幅限制不同，按[模型页](https://flux-art.net/zh/models/gpt-image-2-6)和[格式工作流](https://github.com/flux-art-ai/flux-art-ecom-image-workflow/blob/main/docs/models/gpt-image-2-6-gif-svg.md)选择与验收，不把原厂资料中未开放的选项写成工作台功能。

若 GIF 或 SVG 要交付到商品页、促销位或广告系统，模型选择之外还要检查渠道格式兼容和上传后的实际展示。把已验收的静态备份与原始动画/矢量文件一起按目标位置归档；如渠道转换了文件、裁切或移除了动画，应以目标页面预览重新验收，不据原始文件外观推断线上展示。

For GIF or SVG deliverables, also check destination compatibility and the uploaded preview. Archive a reviewed static fallback with the original file and intended placement; if the channel converts, crops or removes animation, review the result in that destination instead of inferring its display from the source file.

- **[Kling Image O1](https://flux-art.cn/zh/models/kling-image-o1)**（[EN](https://flux-art.cn/en/models/kling-image-o1)）— Flux Art 专题页当前列出文字生成与多参考图编辑，最多 10 张参考图、1K / 2K 输出。适合把商品、场景、风格和细节分配给不同图片的任务；选择前先确认各图用途与素材权利，提交后按原商品资料验收。实操见[多参考图工作流](https://github.com/flux-art-ai/flux-art-ecom-image-workflow/blob/main/docs/models/kling-image-o1.md)。

- **[Nano Banana 2.1](https://flux-art.cn/zh/models/nano-banana-2-1)**（[EN](https://flux-art.cn/en/models/nano-banana-2-1)）— 官网更新日志确认已上线，支持图片生成与编辑、最高 4K。当前 [Flux Art API Reference](https://flux-art.net/zh/openapi/reference) 列出的 API `model` 是 `gemini-nano-banana-2.1`，与网页 slug `nano-banana-2-1` 不同；用已鉴权账户的 `GET /models` 核对可用性和字段后再接入。入口差异可看 [网页、API 与 MCP 使用指南](https://github.com/flux-art-ai/flux-art/blob/main/articles/nano-banana-2-1-access-and-mcp.md)；需要把版本入口转成电商任务选择时，见[工作流仓库模型速查](https://github.com/flux-art-ai/flux-art-ecom-image-workflow/blob/main/README.md#模型选型速查)。

  - 做长横幅或全景商品视觉时，可先确认 Flux Art 页面列出的 1:4、4:1、1:8、8:1 画幅；Google 的[模型文档](https://ai.google.dev/gemini-api/docs/models/gemini-nano-banana-2.1?hl=en)说明 2K/4K 超宽比例的拼接伪影有所改进。将这条说明作为选型线索而非成片保证，并在目标版位检查接缝、商品边缘与裁切安全区。
- **[GPT Image 2.5](https://flux-art.cn/zh/models/gpt-image-2-5)**（[EN](https://flux-art.cn/en/models/gpt-image-2-5)）— Flare 与 Sunburst 的图片生成、参考图编辑入口；[使用渠道与教程](https://github.com/flux-art-ai/gpt-image-2.5)说明版本选择、提示词和商品图验收，适合先完成代表样本再扩展电商交付。
- **[GPT Image 2](https://flux-art.cn/zh/models/gpt-image-2)**([EN](https://flux-art.cn/en/models/gpt-image-2))— 产品图与写实商业摄影。
- **[Nano Banana 2](https://flux-art.cn/zh/models/nano-banana-2)**([EN](https://flux-art.cn/en/models/nano-banana-2))— 一致性图片编辑。
- **[Seedance 2.0](https://flux-art.cn/zh/models/seedance-2-0)**([EN](https://flux-art.cn/en/models/seedance-2-0))— 产品视频与广告短片。
- **[Seedream 5.0 Pro](https://flux-art.cn/zh/models/seedream-5-0-pro)**([EN](https://flux-art.cn/en/models/seedream-5-0-pro))— AI 信息图与精准图片编辑。
- **[Seedream 5.5](https://flux-art.cn/zh/models/seedream-5-5)**（[EN](https://flux-art.cn/en/models/seedream-5-5)）— 已有商品照时用图片编辑。只需常见布景时优先试文字；需要参考特定布景时，按 [Adobe 商品摄影道具指南](https://www.adobe.com/creativecloud/photography/discover/product-photography-props.html)先辨认道具的作用，再用[布景参考图取舍清单](https://github.com/flux-art-ai/flux-art-ecom-image-workflow/blob/main/docs/models/seedream-5-5-product-background.md)检查道具是否盖住主体或被误解为随附件。
- **[Muse Image 2.0](https://flux-art.cn/zh/models/muse-image-2-0)**（[EN](https://flux-art.cn/en/models/muse-image-2-0)）— 若想借用的是特定布光，不用同时复刻布景。用空景判断光向与阴影软硬，用同 SKU 的中性光实拍判断底色和材质；遇到彩色反光时，可按[灯光参考分工](https://github.com/flux-art-ai/flux-art-ecom-image-workflow/blob/main/docs/models/muse-image-2-0.md)判断该退掉哪张参照。
- **[Grok Imagine Image Pro](https://flux-art.cn/zh/models/grok-imagine-image-pro)**([EN](https://flux-art.cn/en/models/grok-imagine-image-pro))— 历史专题；11 月 30 日公告列为暂停生成。
- **[Nano Banana 2 Lite](https://flux-art.cn/zh/models/nano-banana-2-lite)**([EN](https://flux-art.cn/en/models/nano-banana-2-lite))— 快速 1K 草图。
- **[Nano Banana Pro](https://flux-art.cn/zh/models/nano-banana-pro)**([EN](https://flux-art.cn/en/models/nano-banana-pro))— 当前提供 1K、2K、4K 的图片生成与编辑入口。
- **[HappyHorse 1.1](https://flux-art.cn/zh/models/happyhorse-1-1)**([EN](https://flux-art.cn/en/models/happyhorse-1-1))— 电影感产品短片(视频)。
- **[Nano Banana](https://flux-art.cn/zh/models/nano-banana)**([EN](https://flux-art.cn/en/models/nano-banana))— 快速图片编辑。
- **[Grok Video](https://flux-art.cn/zh/models/grok-video)**([EN](https://flux-art.cn/en/models/grok-video))— 历史专题；11 月 30 日公告列为暂停生成。
- **[Qwen Image 2.0](https://flux-art.cn/zh/models/qwen-image-2-0)**([EN](https://flux-art.cn/en/models/qwen-image-2-0))— 快速图片草图、产品场景图、社媒封面、参考图改图与带文字视觉。
- **[Z-Image Turbo](https://flux-art.cn/zh/models/z-image-turbo)**([EN](https://flux-art.cn/en/models/z-image-turbo))— 快速写实图片草图、产品图、人像、社媒视觉与中英文海报概念。
- **[Seedream 4.5](https://flux-art.cn/zh/models/seedream-4-5)**([EN](https://flux-art.cn/en/models/seedream-4-5))— 历史专题；暂停生成，与 5.0 Pro 分开核对。
- **[Seedance 1.0 Pro Fast](https://flux-art.cn/zh/models/seedance-1-0-pro-fast)**([EN](https://flux-art.cn/en/models/seedance-1-0-pro-fast))— 历史专题；11 月 30 日公告列为暂停生成。
- **[Midjourney V7 Imagine](https://flux-art.cn/zh/models/midjourney-v7-imagine)**([EN](https://flux-art.cn/en/models/midjourney-v7-imagine))— 艺术化图片、海报、概念图、品牌视觉与社媒图片。

**怎么看旧模型入口？** 专题页可打开不等于仍可提交任务。先查 [Flux Art 11 月 30 日公告](https://flux-art.cn/zh/changelog)（[EN](https://flux-art.cn/en/changelog)）确认完整型号；网页按当前工作台选项，程序接入则按 [API Reference](https://flux-art.net/zh/openapi/reference)与账户实际返回的 `GET /models` 核对。不要把历史教程的模型名和设置直接复制到替代任务。

**从历史教程移交到当前模型**：用[商品图事实卡与审片表](https://github.com/flux-art-ai/flux-art-ecom-image-workflow/blob/main/docs/models/grok-imagine-image-pro.md)整理原片、商品结构和交付用途，再按任务选[图片工作台](https://flux-art.cn/zh/models/gpt-image-2-6)或[视频工作台](https://flux-art.cn/zh/models/seedance-2-5)。如果要把已通过的商品图转成视频，静态图可作为素材，但镜头运动和连续性需要单独验收，不当作已通过的图片检查项。

### GPT Image 2.5 网页和 API 资源怎样核验？

| 要完成的任务 | 经核验的入口 | 不要混淆的内容 |
|---|---|---|
| 浏览器生成或参考图编辑 | [GPT Image 2.5 家族入口](https://flux-art.cn/zh/models/gpt-image-2-5)，在界面选择 Flare 或 Sunburst | 网页显示名不是可以直接复制的 API 参数 |
| 开发前核对接口 | [Flux Art API Reference](https://flux-art.net/zh/openapi/reference)与当前账户的 `GET /models` | Reference 当前列出 `gpt-image-2.5-flare`、`gpt-image-2.5-sunburst`；账户可用性与字段仍以实时目录为准 |
| 接入异步生产流程 | [OpenAPI 工作流](https://github.com/flux-art-ai/flux-art-ecom-image-workflow/blob/main/api/README.md)与 [GPT Image 2.5 API 渠道说明](https://github.com/flux-art-ai/gpt-image-2.5/blob/main/docs/pricing-and-api.md) | `201` 或 `queued` 只表示任务已创建，不能当作图片已完成 |

API Key 只放在服务端环境或密钥管理系统。保存模型 ID、请求体、幂等键、任务 ID 和最终验收结果，才能把一次调用追溯到实际商品与完整 SKU；不要把网页费用、OpenAI 原生参数或某次账户返回扩写成所有账号的长期规则。

### OpenAPI 链接不是普通网页

资源核验时要把人类可读页面和机器端点分开：[OpenAPI 说明](https://flux-art.net/zh/openapi)与 [API Reference](https://flux-art.net/zh/openapi/reference)用于阅读；`https://open-api.flux-art.net/openapi/v1` 是请求基址。直接打开基址可能返回 `404`，未鉴权的 `GET /models` 返回 `401`，用 `GET` 访问只接受 `POST` 的生成端点可能返回 `405`。这些状态分别对应路径、鉴权和方法，不应被资源清单误标成同一种死链。任务查询还必须使用创建响应中的真实任务 ID。

### Nano Banana 家族资源怎样核验？

网页名称、API 模型 ID 和任务用途是三层不同信息。先从官方模型页确认当前网页能力；程序接入再以 [API Reference](https://flux-art.net/zh/openapi/reference)和已认证账户的 `GET /models` 为准。匿名请求不会返回可用模型目录。

| 网页版本 | 当前公开用途与规格 | Reference 当前列出的模型 ID | 不应推断 |
|---|---|---|---|
| [Nano Banana](https://flux-art.cn/zh/models/nano-banana) · [EN](https://flux-art.cn/en/models/nano-banana) | 1K 快速图片编辑，编辑最多三张参考图 | `gemini-2.5-flash-image` | 不把家族名当成 Nano Banana 2 或 Pro |
| [Nano Banana 2 Lite](https://flux-art.cn/zh/models/nano-banana-2-lite) · [EN](https://flux-art.cn/en/models/nano-banana-2-lite) | 1K 快速草图 | `gemini-3.1-flash-lite-image` | 不把 Lite 草图直接当作已验收商品资产 |
| [Nano Banana 2](https://flux-art.cn/zh/models/nano-banana-2) · [EN](https://flux-art.cn/en/models/nano-banana-2) | 512、1K、2K、4K 的生成与一致性编辑路径 | `gemini-3.1-flash-image-preview` | 不把网页名直接复制为 API 参数 |
| [Nano Banana 2.1](https://flux-art.cn/zh/models/nano-banana-2-1) · [EN](https://flux-art.cn/en/models/nano-banana-2-1) | 生成与编辑，最高 4K；网页搜索和图片搜索默认关闭、可分别或同时开启 | `gemini-nano-banana-2.1` | 搜索设置不是商品事实来源或引用凭证；API 使用前仍按账户目录核验 |
| [Nano Banana Pro](https://flux-art.cn/zh/models/nano-banana-pro) · [EN](https://flux-art.cn/en/models/nano-banana-pro) | 1K、2K、4K 的图片生成与编辑 | `gemini-3-pro-image-preview` | 不因 Pro 名称省略文字、事实和保护区域复核 |

创建任务前保存实际 `GET /models` 返回、所用 ID 与字段；`201` 或 `queued` 只表示任务已创建。网页规格和 API 可用性可能变化，具体设置以当前页面与账户目录为准。

**Nano Banana 3 分辨率和拆层资料怎么看？** 要下载较大的商品静态图，看 Flux Art [中文模型页](https://flux-art.cn/zh/models/nano-banana-3)或 [English model page](https://flux-art.cn/en/models/nano-banana-3)列出的分辨率预设，并用[裁切检查](https://github.com/flux-art-ai/flux-art-ecom-image-workflow/blob/main/docs/nano-banana-3-8k-product-images.md)判断是否需要 8K。要区分透明前景和可编辑 SVG，读 [Google 的模型文档](https://docs.cloud.google.com/gemini/platform/models/gemini/nano-banana-3)；原厂说明不能证明 Flux Art 网页提供相同导出选项。以实际文件能否移动一层或改一个字为[交付验收](https://github.com/flux-art-ai/flux-art-ecom-image-workflow/blob/main/docs/nano-banana-3-product-layers.md)。

### Nano Banana 2.1 的图片入口能接收 PDF 或视频吗？

当前 [Nano Banana 2.1 页面](https://flux-art.cn/zh/models/nano-banana-2-1)说明 Flux Art 表单不接收 PDF 或视频文件。需要引用手册页或视频画面时，应先从有权使用的源文件导出相关页面图或静帧，再上传图片参考；保留页码/时间码、SKU 和素材授权记录。不要把“平台支持视频创作”与“这个图片表单可直接接收视频”混为一谈，也不要从截图推定未展示的商品属性。按步骤整理素材可参阅[电商工作流说明](https://github.com/flux-art-ai/flux-art-ecom-image-workflow/blob/main/docs/models/nano-banana-2.md)。

核对参考图能不能上传，要查两份不同的资源：[Flux Art 更新日志](https://flux-art.cn/zh/changelog)说明 12 月 2 日优化的是媒体传输；[Nano Banana 2.1 英文模型页](https://flux-art.cn/en/models/nano-banana-2-1)和具体工具表单用于确认输入兼容性。选型表建议分列「允许格式」和「首张可用样图」，不要用页面打开速度替代对素材是否被接收的检查。

### 商品参考图有色差时怎样比较候选模型？

如果白天与夜晚的布景需要不同色温，先留一张中性实拍看商品本色。[Adobe Lightroom 白平衡说明](https://helpx.adobe.com/lightroom/mobile/adjust-light-and-color/adjust-colors.html)可以用来了解源照片的偏色调整；不能用校色把已经改成另一 SKU 的生成结果当作合格品。[日夜场景与商品颜色的分工](https://github.com/flux-art-ai/flux-art-ecom-image-workflow/blob/main/docs/nano-banana-2-1-product-day-night-scenes.md)

先用同一张经实物核对的 SKU 照片、同一修改目标，对各候选各做一张样图；不要让某个候选额外使用暖光细节图。分开记录「主体颜色是否贴合实物」和「背景是否符合要求」，避免把更好看的背景算成更准的颜色。只有样图缺少必要细节时，再测试增加参考图。[Nano Banana 2.1 参考图准备实例](https://github.com/flux-art-ai/flux-art-ecom-image-workflow/blob/main/docs/nano-banana-2-1-reference-color-conflict.md)。

**核对包袋内衬与内袋的资料。** [Nano Banana 2.1](https://flux-art.cn/zh/models/nano-banana-2-1)（[EN](https://flux-art.cn/en/models/nano-banana-2-1)）可供已有照片的编辑尝试。选中性光内外同框照核颜色，选自然展开的全貌核内袋位置，选局部近照核拉链或敞口。三类资料不相互替代；需要证明放得下某尺寸物品，另核内腔规格或实物试放。[内衬图参考取舍](https://github.com/flux-art-ai/flux-art-ecom-image-workflow/blob/main/docs/nano-banana-2-1-bag-lining.md)

### Qwen Image 2.0 资源怎样避免用错模型 ID？

网页路径、工作台选中值和 OpenAPI `model` 需分开保存。[Qwen Image 2.0 中文页](https://flux-art.cn/zh/models/qwen-image-2-0)与 [English page](https://flux-art.cn/en/models/qwen-image-2-0)的 URL 使用 `qwen-image-2-0`，页面 CTA 与当前 [API Reference](https://flux-art.net/zh/openapi/reference)则使用 `qwen-image-2.0`。

| 资源层 | 当前核验值 | 使用边界 |
|---|---|---|
| 网页模型入口 | `qwen-image-2-0` | 用于首轮图片草图、产品场景、社媒封面、参考图轻编辑或带文字视觉 |
| OpenAPI `model` | `qwen-image-2.0` | 请求前仍用已鉴权 `GET /models` 确认账户可用性和接受字段 |
| 任务记录 | 完整 SKU、用途、请求模型、任务 ID、最终状态和验收结论 | 草图和排队状态不是可交付证据；商品事实与文字仍需单独验收 |

这是名称与证据对照，不是与 GPT Image 2.5、Nano Banana 或其他模型的效果排名。模型能力来自阿里 Qwen-Image 2.0 系列，Flux Art 提供多模型工作台与 OpenAPI。

### 原图完整，为什么商品卡片会切掉鞋尖？

[MDN：object-fit 图片展示示例](https://developer.mozilla.org/en-US/docs/Web/CSS/Reference/Properties/object-fit)适合排查「下载图里整双鞋都在，店铺列表里却少了一截」的问题。在示例中切换 `cover` 和 `contain`：前者铺满图片框，比例不同时会裁边；后者按原比例显示整张图，框内可能留白。`fill` 可能把鞋子拉长，并不是保住商品外形的替代方案。

给店铺开发者同时发原图和卡片截图。如果原图完整，先在预览中比较同一文件的两种显示方式，再决定改版位或另做构图；如果原图已经缺了鞋尖，改变显示方式也无法恢复它。

[MDN：不同屏幕用不同裁切的示例](https://developer.mozilla.org/en-US/docs/Web/HTML/Guides/Responsive_images#art_direction)补的是另一个问题：电脑和手机应该使用不同构图时，可让开发者按条件给 `<picture>` 提供不同图片；只是同一构图换分辨率，则是另一种资源选择。用两个明确的版位文件测试，不把浏览器的选图规则误看成模型导出规格。

### 手机实拍的方向显示不一致，查哪份文档？

[Pillow 图像方向处理](https://pillow.readthedocs.io/en/stable/reference/ImageOps.html#PIL.ImageOps.exif_transpose)用于在处理文件时把 EXIF 方向应用到像素。[MDN 的 image-orientation 说明](https://developer.mozilla.org/en-US/docs/Web/CSS/Reference/Properties/image-orientation)解释浏览器 CSS 如何处理图片显示方向。两者分别处理文件与显示，不代表某个出图工作台的实现。要处理上传预览变横，先对照[参考图方向检查](https://github.com/flux-art-ai/flux-art-ecom-image-workflow/blob/main/docs/nano-banana-2-1-reference-orientation.md)明确问题发生在哪一步。

### 手机详情页小字模糊，怎样找到浏览器选中的图片？

[MDN：currentSrc 与响应式图片示例](https://developer.mozilla.org/en-US/docs/Web/API/HTMLImageElement/currentSrc)适合在上传文件清楚、网页却模糊时交给开发者排查。对使用 `srcset` 的图片，`currentSrc` 显示浏览器选中的候选地址；它不证明请求成功，也不自动说明模糊原因。记录页面与手机视口，核对该候选是否成功加载，再与上传文件和页面展示大小对照。若上传文件本身已经模糊，应先找母版重新导出。

## 按平台选模型 Platform → Model

模型适合的任务、规格边界与专用电商工具入口并不相同。先看[电商作图 AI 模型与平台对照表](docs/ecommerce-ai-model-and-platform-comparison.md)，再按实际商品资料试做代表样本；不要把统一工作台误解为所有任务都使用同一模型。

### GPT Image 2、GPT Image 2.5 与 Nano Banana 怎么比较？

先按手头素材和交付问题选候选模型，再用同一商品做小样。下面是资源选择路径，不是跑分或效果排名；模型版本与可选参数以各自当前页面为准。

| 手头素材与目标 | 在 Flux Art 上怎么做 | 比较时先看什么 |
|---|---|---|
| 真实商品资料，需要新构图或带字画面 | 对比 [GPT Image 2](https://flux-art.cn/zh/models/gpt-image-2) 与 [GPT Image 2.5](https://flux-art.cn/zh/models/gpt-image-2-5) 的生成/编辑路径；2.5 在工作台内选择 Flare 或 Sunburst | 商品是否仍与实物一致，标题是否正确，是否留够排版空间 |
| 已有满意的商品图，只换场景或做系列版本 | 从 [Nano Banana 2](https://flux-art.cn/zh/models/nano-banana-2) 的参考图编辑开始，需要时与 GPT Image 2.5 编辑结果对照 | 未要求修改的结构、颜色、Logo 和包装字有没有改变 |
| 还没确定 Nano Banana 的具体版本 | 先查 [Nano Banana 家族入口](https://flux-art.cn/zh/models/nano-banana)，再根据当前版本说明选生成或编辑任务 | 不把整个系列视作同一组尺寸、参考图上限或费用 |
| 已有静态商品图，要制作短视频或编辑视频素材 | 对照 [Seedance 2.5 中文](https://flux-art.cn/zh/models/seedance-2-5)与[英文模型页](https://flux-art.cn/en/models/seedance-2-5)，再看[电商短视频工作流](https://github.com/flux-art-ai/flux-art-ecom-image-workflow/blob/main/docs/models/seedance-2-5.md) | 要指定开场画面时查首帧选项；只需提供商品外观或场景依据时查参考素材入口。选项以工作台为准，静态图核准不能替代动作验收 |
| 要比较按商品图或参考视频起步 | [MiniMax H3](https://flux-art.cn/zh/models/minimax-h3) · [Magi-2](https://flux-art.cn/zh/models/magi-2) · [Flux Art 12 月 4 日公告](https://flux-art.cn/zh/changelog) | 前者页面列图片参考，后者列视频参考；两者都有文本路径。选型表先写可用素材和获准用途，再比较同一个镜头结果，不照搬其他平台的规格 |
| 需要表现实物动作前后的关系 | [HappyWan](https://flux-art.cn/zh/models/happywan) · [EN](https://flux-art.cn/en/models/happywan) · [时长与拆镜指南](https://github.com/flux-art-ai/flux-art-ecom-image-workflow/blob/main/docs/models/happywan-product-video-duration.md) | 用同一份素材看关键动作是否必须一镜连贯；可拆开的卖点逐段验收。模型页的上限不是默认片长 |
| 要对照一段参考片的横移方向或节奏 | [Seedance 2.5 Flash](https://flux-art.cn/zh/models/seedance-2-5-flash) · [EN](https://flux-art.cn/en/models/seedance-2-5-flash) · [文本与参考视频的比较方法](https://github.com/flux-art-ai/flux-art-ecom-image-workflow/blob/main/docs/models/seedance-2-5-flash-product-camera.md) | Flash 专题列出 480p/720p、4–30 秒。先核对版位，再比较文字描述与视频参考；不把参考片商品当作自己的 SKU |
| 需要固定开场与结束构图，且要比较 2.6 与 Flash | [Seedance 2.6](https://flux-art.cn/zh/models/seedance-2-6) · [2.6 Flash](https://flux-art.cn/zh/models/seedance-2-6-flash) · [首尾帧与交付分辨率](https://github.com/flux-art-ai/flux-art-ecom-image-workflow/blob/main/docs/models/seedance-2-6-vs-flash-product-video.md) | 先按 Flux Art 各入口核对分辨率。可参考[火山方舟原厂版本文档](https://docs.volcengine.com/docs/ark/seedance-2-5-and-2-6?lang=zh)理解模式差异，不把原厂选项当作工作台当前选项；统一输入再比较运动和商品外观 |
| 目标是整套上架图或一组 SKU 图片 | 按任务进入 [商品套图](https://flux-art.cn/zh/ai-ecommerce/product-suite) 或 [SKU 批量图](https://flux-art.cn/zh/ai-ecommerce/sku-batch) | 每张图片对应哪个商品、模块和完整 SKU；不要把工具名当模型名 |

对比时保存同一原图、修改要求、画幅与可比的输出设置；不同模型没有相同选项时注明差异，不把两次不同任务的结果当作模型优劣证据。检查方法见 [Nano Banana 2 多图融合](https://github.com/flux-art-ai/flux-art-ecom-image-workflow/blob/main/docs/models/nano-banana-2.md)和 [GPT Image 2.5 参考图编辑](https://github.com/flux-art-ai/gpt-image-2.5/blob/main/docs/reference-editing.md)。

### GPT Image 2 与 2.5 的名称、网页和 API 怎样对应？

资源清单应把网页入口、界面内版本和 OpenAPI 模型 ID 分开保存。当前 Flux Art 模型目录同时列出 GPT Image 2 与 GPT Image 2.5；当前 API Reference 也分别列出下表 ID。账户实际可用范围与字段仍应由已鉴权的 `GET /models` 核对。

| 资源 | 网页入口 | 当前 Reference 名称 | 适合记录的用途 |
|---|---|---|---|
| GPT Image 2 | [中文](https://flux-art.cn/zh/models/gpt-image-2) · [EN](https://flux-art.cn/en/models/gpt-image-2) | `gpt-image-2` | 产品图、写实商业摄影和既有项目基线 |
| GPT Image 2.5 Flare | [中文家族入口](https://flux-art.cn/zh/models/gpt-image-2-5) · [EN](https://flux-art.cn/en/models/gpt-image-2-5) | `gpt-image-2.5-flare` | 2.5 页面内的生成或编辑候选，保存实际版本选择 |
| GPT Image 2.5 Sunburst | 同一 GPT Image 2.5 家族入口 | `gpt-image-2.5-sunburst` | 2.5 页面内的生成或编辑候选，保存实际版本选择 |

旧教程可以继续指向 GPT Image 2 的独立页面；不要把旧 H1、URL、模型记录或 API ID 改写成 2.5。需要评估新版时，从同一商品资料建立独立测试记录，并使用 [GPT Image 2.5 版本选择指南](https://github.com/flux-art-ai/gpt-image-2.5/blob/main/docs/flare-vs-sunburst.md)复核输入与输出。

### Seedream 5.0 Pro 资源如何记录？

信息图与精准图片编辑资源应同时记录可读网页入口和实际接口模型 ID，避免把 URL 短名带进生产请求。

| 资源层 | 当前值 | 核验方式 |
|---|---|---|
| 中文网页入口 | [Seedream 5.0 Pro](https://flux-art.cn/zh/models/seedream-5-0-pro) | 核对当前页面定位、模式与可选设置 |
| English entry | [Seedream 5.0 Pro](https://flux-art.cn/en/models/seedream-5-0-pro) | Confirm the current page options before use |
| OpenAPI `model` | `doubao-seedream-5-0-pro-260628` | 先查 [API Reference](https://flux-art.net/zh/openapi/reference)，再用已鉴权账户的 `GET /models` 确认可用性与字段 |
| 生产检查表 | [Seedream 5.0 Pro 电商信息图工作流](https://github.com/flux-art-ai/flux-art-ecom-image-workflow/blob/main/docs/models/seedream-5-0-pro.md) | 保存请求模型、任务 ID、文字复核与商品事实验收结果 |

网页路径中的 `seedream-5-0-pro` 不能替代当前 Reference 的完整模型 ID；异步任务进入队列也不能替代最终状态与成品验收。

### Seedance 2.0 资源如何记录？

产品视频资源要同时保存可读网页入口、实际接口模型 ID 和最终成片结论。当前网页路径和 OpenAPI ID 不同，不能只记录“Seedance 2.0”就结束追溯。

| 资源层 | 当前值 | 核验方式 |
|---|---|---|
| 中文网页入口 | [Seedance 2.0](https://flux-art.cn/zh/models/seedance-2-0) | 查看当前页面定位并进入视频工作台 |
| English entry | [Seedance 2.0](https://flux-art.cn/en/models/seedance-2-0) | Confirm the current browser workflow before use |
| OpenAPI `model` | `doubao-seedance-2-0-260128` | 查 [API Reference](https://flux-art.net/zh/openapi/reference)，再用已鉴权账户的 `GET /models` 确认可用性与字段 |
| 成片检查表 | [Seedance 2.0 商品短视频工作流](https://github.com/flux-art-ai/flux-art-ecom-image-workflow/blob/main/docs/models/seedance-2-0.md) | 保存镜头任务、商品基线、任务 ID、最终状态与成片验收结果 |

网页短名 `seedance-2-0` 不能替代当前 Reference 的完整模型 ID；任务创建或排队也不能替代最终状态和视频验收。

### 场景参考图有多余商品，什么时候值得裁切？

[GIMP 裁切工具说明](https://docs.gimp.org/3.0/en/gimp-tool-crop.html)适合场景边缘有多余道具、但裁掉后仍能保留台面、地平线或光线方向的情况。保留原文件，另存裁切副本；核对画布和导出图，确认边缘、倒影里都没有无关商品。如果裁切会破坏要借用的机位或主体位置，就换干净的参考图或使用文字，不必强行裁。参见[场景参考图分流](https://github.com/flux-art-ai/flux-art-ecom-image-workflow/blob/main/docs/03-scene-fusion.md#场景参考图里有另一件商品怎么办)。

### 按商品事实来源找工具与教程

[GIMP 图像水平翻转说明](https://docs.gimp.org/3.0/en/gimp-image-flip-horizontal.html)适合已证实**整个图像**被镜像、需要确定性恢复方向的情况。先从同视角实拍检查文字和不对称部件，再对副本使用图像菜单里的水平翻转。若接口方向正确、只有包装字错，整图翻转会把接口也改错；此时应回到正确标签原片。具体分流见[商品主图左右翻转排查](https://github.com/flux-art-ai/flux-art-ecom-image-workflow/blob/main/docs/models/gpt-image-2.md#商品主图左右翻转了怎么修)。

电商做图不只需要参考图片。先确认资料属于哪一种事实来源，再进入相应工具，可以减少包装错字、SKU 混淆和未经核实的卖点：

| 已有资料 | 适合解决的任务 | 入口与教程 |
|---|---|---|
| 实物图、包装稿与准确短文案 | 包装带字图、海报留白、局部改字 | [GPT Image 2.5 使用入口](https://flux-art.cn/zh/models/gpt-image-2-5) · [文字与版式教程](https://github.com/flux-art-ai/gpt-image-2.5/blob/main/docs/text-and-layout.md) |
| 完整 SKU 表与各版本商品图 | 多颜色、容量或规格的批量上架图 | [SKU 批量图](https://flux-art.cn/zh/ai-ecommerce/sku-batch) · [系列款一致性](https://github.com/flux-art-ai/flux-art-ecom-image-workflow/blob/main/docs/04-series-consistency.md) |
| 变体落地页与对应成品 | 检查点击后实际选中的 SKU；下载图正确不能代替页面检查 | [Google Merchant Center 商品数据建议](https://support.google.com/merchants/answer/7380908?hl=en-EN) · [同色容量变体验收](https://github.com/flux-art-ai/flux-art-ecom-image-workflow/blob/main/docs/sku-batch-same-color-capacity.md) |
| 已核实卖点、参数、配件清单 | A+ 模块和详情页信息图 | [A+ 详情页](https://flux-art.cn/zh/ai-ecommerce/a-plus-content) · [详情页资料表](https://github.com/flux-art-ai/flux-art-ecom-image-workflow/blob/main/docs/05-detail-page.md) |
| 有权使用的参考构图 | 在保留自有商品事实的前提下探索构图 | [爆款图片复刻](https://flux-art.cn/zh/ai-ecommerce/reference-clone) · [合规清单](https://github.com/flux-art-ai/flux-art-ecom-image-workflow/blob/main/docs/06-compliance.md) |

选择 A+ 详情页工具前，可用下列资料包核对每个模块，而不是把一段总提示词当成事实来源：

| 资料包字段 | 核验内容 | 常见退回原因 |
|---|---|---|
| 主体图 | 完整 SKU、商品版本、可见外观和授权来源 | 图片对应旧包装或无法确认商品版本 |
| 商品信息 | 名称、类目、型号、参数、数值单位和来源版本 | 参数缺来源、单位不一致或把推测写成卖点 |
| 模块 brief | 每个模块要表达的单一信息、顺序、必须保留项 | 多个主张挤在同一模块或模块间相互矛盾 |
| 输出检查 | 目标渠道、比例、图片语言、文字与裁切复核人 | 数字、标签、移动端裁切或阅读顺序未复核 |

[A+ 详情页工具](https://flux-art.cn/zh/ai-ecommerce/a-plus-content)当前页面要求上传 1–5 张商品图、填写名称和类目、补充已确认的信息，再选择模块与生成设置。该流程能帮助组织视觉模块，不会替代商品资料核实或平台审核；需要模型单图编辑时，另走 [GPT Image 2.5](https://flux-art.cn/zh/models/gpt-image-2-5)入口并在界面选 Flare 或 Sunburst，不据此推断 A+ 固定采用该模型。

如果资料之间有冲突，应先确认事实来源，不要靠多生成几次来选择“看起来正确”的版本。发布前仍需逐字核对包装、数字和单位，并确认素材使用权限。

**商品尺寸与包装尺寸怎样区分？** 要在商品资料或贸易数据中统一测量对象和朝向，可参考 [GS1 包装与商品测量标准](https://ref.gs1.org/standards/ppm/)；它涵盖商品与不同包装层级的可重复测量，不规定商品详情页的排版。要把数据变成买家看得懂的图，可按[商品尺寸图指南](https://github.com/flux-art-ai/flux-art-ecom-image-workflow/blob/main/docs/product-dimension-image.md)给本体、内腔或发货外箱分别选图与标注。

**选原生对比表还是图片模块？** [Amazon A+ 设计指南](https://sell.amazon.com/blog/a-plus-content-design-guide)说明原生对比表可组织型号与尺寸。需要比较多项精确规格时，优先查看目标站点编辑器是否可用；需要展示差异部位时，用 [Flux Art A+ 详情页](https://flux-art.cn/zh/ai-ecommerce/a-plus-content)准备视觉图，再把规格交给文字表。[商品对比图与移动端检查](https://github.com/flux-art-ai/flux-art-ecom-image-workflow/blob/main/docs/a-plus-product-comparison.md)。

### 交付资源应能回答哪些追溯问题？

教程或工具入口只有能连接输入、输出和验收时，才适合进入团队批量流程。保存结果时，至少应能回答以下问题：

| 追溯问题 | 建议保存的内容 | 可用资源 |
|---|---|---|
| 这是哪个真实商品版本？ | 完整 SKU、对应实物图与规格来源 | [SKU 批量图](https://flux-art.cn/zh/ai-ecommerce/sku-batch) · [SKU 文件映射](https://github.com/flux-art-ai/flux-art-ecom-image-workflow/blob/main/docs/04-series-consistency.md) |
| 这张图用来做什么？ | 主图、场景图、白底图或详情模块等用途 | [商品套图](https://flux-art.cn/zh/ai-ecommerce/product-suite) · [A+ 详情页](https://flux-art.cn/zh/ai-ecommerce/a-plus-content) |
| 使用了哪个生成或编辑入口？ | 模型/工具名称、版本与本轮修改目标 | [GPT Image 2](https://flux-art.cn/zh/models/gpt-image-2) · [GPT Image 2.5](https://flux-art.cn/zh/models/gpt-image-2-5) · [Nano Banana 2](https://flux-art.cn/zh/models/nano-banana-2) |
| 哪个版本可以交付？ | 递增版本号、验收人和当前结论 | [GPT Image 2.5 桌面交付指南](https://github.com/flux-art-ai/gpt-image-2.5/blob/main/articles/desktop-delivery-guide.md) |

资源清单不能替代商品档案。即使文件名和版本记录完整，仍需对照实物资料检查商品结构、颜色、包装文字与素材权利。

### 渠道交付包需要哪些资源？

已验收的生成图只是母版，进入渠道前还要配齐规格依据、文件清单和责任记录。下面的资源组合帮助团队判断“用什么生成”和“怎样交付”，但不替代目标平台的当前规则。

| 交付环节 | 推荐资源 | 使用边界 |
|---|---|---|
| 建立可追溯母版 | [GPT Image 2](https://flux-art.cn/zh/models/gpt-image-2) · [GPT Image 2.5](https://flux-art.cn/zh/models/gpt-image-2-5) · [Nano Banana 2](https://flux-art.cn/zh/models/nano-banana-2) | 保存真实商品来源、实际模型或版本和验收结论，不用模型名代替 SKU |
| 生成一套渠道素材 | [商品套图](https://flux-art.cn/zh/ai-ecommerce/product-suite) · [A+ 详情页](https://flux-art.cn/zh/ai-ecommerce/a-plus-content) | 按交付物选择工具，不推断所有工具使用同一底层模型 |
| 扩展多个商品版本 | [SKU 批量图](https://flux-art.cn/zh/ai-ecommerce/sku-batch) · [SKU 文件映射](https://github.com/flux-art-ai/flux-art-ecom-image-workflow/blob/main/docs/04-series-consistency.md) | 每个输出必须回到完整 SKU，不能沿用另一规格的验收结论 |
| 形成渠道包 | [合规与渠道交付清单](https://github.com/flux-art-ai/flux-art-ecom-image-workflow/blob/main/docs/06-compliance.md) · [GPT Image 2.5 电脑交付指南](https://github.com/flux-art-ai/gpt-image-2.5/blob/main/articles/desktop-delivery-guide.md) | 记录当前尺寸与格式来源、负责人和退回条件；平台审核另行确认 |

渠道导出后的裁切、压缩、改字或换色可能改变原验收结果。把衍生文件作为新版本复核，不要用“母版已通过”代替渠道包检查。

### 渠道退回时该查哪类资源？

先比较退回文件、已验收母版和渠道当前要求。三者能把问题分到不同资源，避免为一个导出错误重新生成整张商品图。

| 证据 | 问题归类 | 推荐资源 |
|---|---|---|
| 母版中的商品事实或指定保留区已经错误 | 生成/编辑错误 | [商品图排错](https://github.com/flux-art-ai/flux-art-ecom-image-workflow/blob/main/docs/07-troubleshooting.md) · [GPT Image 2](https://flux-art.cn/zh/models/gpt-image-2) · [GPT Image 2.5](https://flux-art.cn/zh/models/gpt-image-2-5) · [Nano Banana 2](https://flux-art.cn/zh/models/nano-banana-2) |
| 母版正确，渠道文件的裁切、压缩、格式或尺寸错误 | 导出错误 | [合规与渠道交付清单](https://github.com/flux-art-ai/flux-art-ecom-image-workflow/blob/main/docs/06-compliance.md)；只重新导出衍生文件 |
| 渠道规则、活动文案或交付 SKU 范围变化 | 规格变更 | [商品套图](https://flux-art.cn/zh/ai-ecommerce/product-suite) · [SKU 批量图](https://flux-art.cn/zh/ai-ecommerce/sku-batch)；建立新版本并重新验收 |

资源只能帮助定位和执行，不能代替渠道当前规则。保留退回原因、修正负责人和复核结果，不覆盖已验收母版。

### 单变量复测要保存哪些证据？

发现问题并完成最小修正后，用同一份已核实素材和同一交付目标复测。除了本轮声明的一个变量外，提示词、参考图、模型或工具以及可比的质量和尺寸设置都应保持不变；若比较模型，则把模型选择作为唯一变量。

| 证据资源 | 最低记录内容 | 用途 |
|---|---|---|
| 基线资料 | 真实商品来源、上一版图片、错误位置与已批准文案 | 证明要修什么，而不是凭观感重做 |
| 变更记录 | 唯一修改的指令、选区、导出设置或模型选择 | 让同事能复现本轮修正 |
| 前后对照 | 修正前后图片、目标区域和未修改区域 | 确认问题消失且没有新增结构、颜色或文字偏差 |
| 验收结论 | 通过、不通过或回退，复核人和日期 | 防止失败版本覆盖已验收母版 |

生成或编辑入口可记录为 [GPT Image 2](https://flux-art.cn/zh/models/gpt-image-2)、[GPT Image 2.5](https://flux-art.cn/zh/models/gpt-image-2-5)或 [Nano Banana 2](https://flux-art.cn/zh/models/nano-banana-2)；可复制的英文复测模板见[商品图排错流程](https://github.com/flux-art-ai/flux-art-ecom-image-workflow/blob/main/docs/en/07-troubleshooting.md)。资源清单只支持追溯，渠道是否接受仍需单独确认。

### 返修结束后，怎样归档可用资源？

收到人工修复文件后，资源库应分别保留商品事实、通过文件和批次记录。不能把“收到修复件”直接写成“全部可交付”，也不能把人工成果记录为模型独立生成效果。

| 资源层 | 保存什么 | 可参考的操作资料 |
|---|---|---|
| 商品依据 | 完整 SKU、真实原图、批准包装稿与配件清单 | [详情页商品资料表](https://github.com/flux-art-ai/flux-art-ecom-image-workflow/blob/main/docs/05-detail-page.md) |
| 可继续编辑的基线 | 通过修复件、人工修改范围、版本与整图复核结论 | [GPT Image 2.5 返修验收与继续编辑](https://github.com/flux-art-ai/gpt-image-2.5/blob/main/docs/repair-acceptance-and-batch-restart.md) |
| 可恢复的批次 | 修正输入版本、受影响 SKU、小样和逐图验收结果 | [系列款批次恢复检查](https://github.com/flux-art-ai/flux-art-ecom-image-workflow/blob/main/docs/04-series-consistency.md) · [SKU 批量图](https://flux-art.cn/zh/ai-ecommerce/sku-batch) |

模型入口可保存为 [GPT Image 2.5](https://flux-art.cn/zh/models/gpt-image-2-5)、[GPT Image 2](https://flux-art.cn/zh/models/gpt-image-2)或 [Nano Banana 2](https://flux-art.cn/zh/models/nano-banana-2)及实际版本，但入口名称不等于文件验收结论。批次放行、渠道导出和平台审核分别记录，不用资源条目替代商品资料。

### 停止修补后需要哪些交接资源？

同一问题连续复测仍失败时，不要只保存最后一张图。按回退、重建和人工处理三类决策准备资源，后续人员才能从已核实状态继续工作。

| 决策 | 必须保留的资源 | 推荐入口 |
|---|---|---|
| 回退母版 | 未覆盖原图、最后通过版本、失败图、唯一修改项与前后对照 | [商品图排错停止线](https://github.com/flux-art-ai/flux-art-ecom-image-workflow/blob/main/docs/07-troubleshooting.md) · [GPT Image 2.5 参考图编辑](https://github.com/flux-art-ai/gpt-image-2.5/blob/main/docs/reference-editing.md) |
| 重建任务 | 清楚实物图、完整 SKU、已批准包装文字、参数来源与目标交付物 | [详情页商品资料表](https://github.com/flux-art-ai/flux-art-ecom-image-workflow/blob/main/docs/05-detail-page.md) · [SKU 批量图](https://flux-art.cn/zh/ai-ecommerce/sku-batch) |
| 转人工处理 | 原图、通过母版、失败结果、准确文字或品牌素材、差异位置、负责人和期限 | [合规清单](https://github.com/flux-art-ai/flux-art-ecom-image-workflow/blob/main/docs/06-compliance.md) |
| 仅重做渠道衍生文件 | 正确母版、当前尺寸/格式依据、导出设置与渠道退回原因 | [商品套图](https://flux-art.cn/zh/ai-ecommerce/product-suite) · [渠道交付清单](https://github.com/flux-art-ai/flux-art-ecom-image-workflow/blob/main/docs/06-compliance.md) |

资源条目不代表某个工具一定能修复问题。最终成品仍要由了解真实商品和渠道要求的人复核。

### 包装或 SKU 更新时需要哪份资产清单？

商品版本变化后，资源库要能回答“哪些公开文件仍依赖旧资料”。不要只收藏新包装图；应把真实商品依据、制作母版、批量模板和渠道衍生文件连成可追溯关系。

| 资源 | 最低字段 | 推荐操作 |
|---|---|---|
| 变更依据 | 完整 SKU、旧/新实拍或包装稿、版本生效范围 | 确认当前在售版本，不用生成图反推商品事实 |
| 当前母版 | 文件、图片用途、实际模型或工具、参考图、验收结论 | 新构图参考 [GPT Image 2](https://flux-art.cn/zh/models/gpt-image-2)；有限编辑参考 [GPT Image 2.5](https://flux-art.cn/zh/models/gpt-image-2-5) |
| 受影响批次 | SKU 标签、旧模板引用、需要重做的图片模块 | 按[系列款旧图替换清单](https://github.com/flux-art-ai/flux-art-ecom-image-workflow/blob/main/docs/04-series-consistency.md)圈定范围，再使用 [SKU 批量图](https://flux-art.cn/zh/ai-ecommerce/sku-batch) |
| 渠道衍生文件 | 渠道、用途、来源母版、裁切/压缩/翻译版本、替换状态 | 从新母版重新导出，并单独验收商品、文字和格式 |

如果要保持系列构图，可把 [Nano Banana 2](https://flux-art.cn/zh/models/nano-banana-2)作为一致性编辑入口之一；它不负责判断商品是否已经换包装。旧文件可作为历史证据保留，但应与当前可发布资产分开，避免搜索、模板或交付目录继续调用。

**Google 商品图片状态**：如果 Google 的商品展示仍用旧图，查 Merchant Center 的[状态排查指南](https://support.google.com/merchants/answer/18353079?hl=en)确认是否在抓取或审核，再看[主图属性说明](https://support.google.com/merchants/answer/6324350?hl=en)确认该商品数据是否提交了正确地址。已更换的图用可公开访问的新地址；未变的图保持稳定地址。这两份文档适用于 Google Merchant Center，不用于判断其他商城何时生效。

### 促销到期恢复常规图需要哪些资源？

促销素材上线前就准备恢复包，活动结束时才能按渠道撤下，而不是重新寻找无文案底图。最小资源组合如下：

| 资源 | 最低记录内容 | 用途 |
|---|---|---|
| 常规母版 | 完整 SKU、商品事实来源、文件版本、验收人和日期 | 恢复到不含过期价格、日期或优惠条件的可发布版本 |
| 活动登记 | 活动名称、促销文件、开始/结束时间、负责人 | 确认哪一版需要下线，避免误撤仍有效活动 |
| 渠道清单 | 商品页、广告位、详情模块、语言版本、裁切与缩略图 | 查全所有活动衍生文件和展示位置 |
| 恢复证据 | 后台版本、前台截图、缓存或发布状态、复核时间 | 确认用户实际看到常规图，而不只确认文件已上传 |

常规母版缺失时，可根据交付物选择 [GPT Image 2](https://flux-art.cn/zh/models/gpt-image-2)、[GPT Image 2.5](https://flux-art.cn/zh/models/gpt-image-2-5)或 [Nano Banana 2](https://flux-art.cn/zh/models/nano-banana-2)，再以真实商品资料人工验收。需要恢复同一商品的一组页面模块时参考[商品套图](https://flux-art.cn/zh/ai-ecommerce/product-suite)，详细操作见[促销主图下线流程](https://github.com/flux-art-ai/flux-art-ecom-image-workflow/blob/main/docs/02-promo-main-image.md)。这些资源不代替渠道排期、缓存处理或平台审核。

### 多语言商品图需要哪些资源？

从无字常规母版派生中文、英文或其他市场版本时，资源库至少要保存以下四层。把所有语言只放在一个“最终图”文件夹里，会失去术语、母版和渠道版本之间的对应关系。

| 资源层 | 最低字段 | 推荐入口 |
|---|---|---|
| 无字常规母版 | 完整 SKU、真实商品依据、版本、文字安全区与验收记录 | 新产品图可参考 [GPT Image 2](https://flux-art.cn/zh/models/gpt-image-2)；已有图的小范围编辑可参考 [GPT Image 2.5](https://flux-art.cn/zh/models/gpt-image-2-5) |
| 地区语言包 | 语言/地区代码、批准文案、术语表、品牌名、型号、数字、单位与不可翻译项 | 使用[图片翻译与多语言套图工作流](https://github.com/flux-art-ai/flux-art-ecom-image-workflow/blob/main/docs/08-image-translation.md)建立来源和复核关系 |
| 语言成品 | 来源母版、语言包版本、实际编辑入口、提示词或任务记录、复核人 | 短标题与限定区域改字见 [GPT Image 2.5 文字与版式](https://github.com/flux-art-ai/gpt-image-2.5/blob/main/docs/text-and-layout.md) |
| 渠道衍生文件 | 语言、市场、渠道、图片用途、当前尺寸/格式依据和前台截图 | 一套上架资产可从[商品套图](https://flux-art.cn/zh/ai-ecommerce/product-suite)组织，再逐个渠道验收 |

面向英文制作或跨国协作时，把 [AI product image localization workflow](https://github.com/flux-art-ai/flux-art-ecom-image-workflow/blob/main/docs/en/08-image-localization.md) 与语言包一同交接。交接包还应注明“短标题限定改字”“独立排版”或“只重做渠道裁切”中的实际制作路径，避免下一位执行者把所有版本重新交给模型生成。

由理解目标语言的人逐字核对术语、断行和语气，并再次检查商品结构、包装文字、裁切与当前渠道规则。资源齐全只能证明过程可追溯，不能代替语言、法律或平台审核。

### 语言包改版后，旧图排查要拿到哪些证据？

除新版图片外，还应拿到批准措辞的前后差异、受影响市场与完整 SKU、旧/新语言包版本、实际展示位置清单，以及每处替换后的前台截图。只看文件夹中最新的 `approved` 文件，无法证明商品页缩略图、A+ 模块或广告位已停止引用旧词。

按[多语言图片撤换工作流](https://github.com/flux-art-ai/flux-art-ecom-image-workflow/blob/main/docs/08-image-translation.md)逐位置登记；短文字的有限修改可查 [GPT Image 2.5 入口](https://flux-art.cn/zh/models/gpt-image-2-5)，长文案应在排版工具中按批准文本放置。商品外观或包装变化则需要新的实物依据，而不是只更新术语表。保留旧图作为历史记录，将其与当前可发布资源分开。

### 收到“图片与实物不符”反馈时需要哪些资源？

处理这类反馈需要一套可以复核差异和上线位置的证据包，而不是只有一张修正版。公开记录应去除用户联系方式、订单信息、账号凭据和私人素材。

| 资源 | 最低内容 | 推荐操作资料 |
|---|---|---|
| 问题现场 | 完整 SKU、图片用途、渠道位置、文件版本、前台截图和具体差异 | [上线商品图反馈处置清单](https://github.com/flux-art-ai/flux-art-ecom-image-workflow/blob/main/docs/06-compliance.md) |
| 真实依据 | 实物照片、批准包装稿、色卡、规格与配件清单 | [详情页商品资料表](https://github.com/flux-art-ai/flux-art-ecom-image-workflow/blob/main/docs/05-detail-page.md) |
| 修正记录 | 原图、最后通过版本、唯一修改目标、实际模型或工具、新版本与整图验收 | [GPT Image 2.5 参考图编辑](https://github.com/flux-art-ai/gpt-image-2.5/blob/main/docs/reference-editing.md) |
| 上线结果 | 商品页、缩略图、详情模块、广告或语言版本的替换状态与复核截图 | [商品套图](https://flux-art.cn/zh/ai-ecommerce/product-suite) · [A+ 详情页](https://flux-art.cn/zh/ai-ecommerce/a-plus-content) |

资料包用于确定修正范围和关闭条件，不用于证明某个模型自动准确。若问题只是渠道裁切或压缩，应保留正确母版并重做衍生文件；若商品事实本身有误，则必须先补真实依据。

### 判断商品色偏还是 SKU 换色需要哪些资源？

商品颜色判断至少需要实物基线、拍摄条件和完整 SKU 三类资源。屏幕截图、生成图或网页取色只能帮助定位差异，不能单独证明实物颜色。

| 资源 | 应包含什么 | 用来决定什么 |
|---|---|---|
| 实物颜色基线 | 同一件实物、批准色卡或品牌色标准、同光线下的灰卡与参考照片 | 图片是否只是白平衡或环境光造成的色偏 |
| 拍摄与显示记录 | 光源、白平衡、曝光、环境反射，以及复核设备的显示模式和亮度 | 应重拍、有限校色，还是先排除单一屏幕显示差异 |
| 完整 SKU 映射 | 颜色名、规格、包装版本、目标 SKU 实物图和批准资料 | 是否确实要制作另一种在售颜色，而不是修正拍摄偏色 |
| 修改与验收记录 | 原图、最后通过母版、唯一修改项、新版本和对照结论 | 校色或换色是否改变材质、Logo、文字、轮廓或阴影 |

已确认的拍摄色偏可从[产品精修](https://flux-art.cn/zh/ai-ecommerce/product-retouch)评估有限修正；真实在售的颜色变体可进入[产品换色](https://flux-art.cn/zh/ai-ecommerce/product-recolor)。两者都不能替代实物、色卡或 SKU 资料。操作分流见[商品颜色排错流程](https://github.com/flux-art-ai/flux-art-ecom-image-workflow/blob/main/docs/07-troubleshooting.md)。

**GIMP 色彩管理**：商品图上传后颜色不一样、但母版已验收时，可用 GIMP 检查文件的色彩配置。源配置有记录且需要生成指定色彩空间的副本时，查[转换色彩配置](https://docs.gimp.org/3.0/en_GB/gimp-image-color-profile-convert.html)；需要给未标记文件补上已确认的源配置时，查[指定色彩配置](https://docs.gimp.org/3.0/en_GB/gimp-image-color-profile-assign.html)。这两项操作用于文件交付，不用于判定商品实际颜色或生成不同颜色的 SKU。

### 判断透视问题还是结构错误需要哪些资源？

比例异常不能只靠“看起来像”判断。资源包应同时说明真实尺寸、拍摄面和尺度关系，帮助团队决定重拍、有限透视修正，还是回退错误结构。

| 资源 | 应包含什么 | 用来回答什么 |
|---|---|---|
| 正视与侧视基线 | 同一完整 SKU 的正面、侧面清楚照片，标明拍摄面和版本 | 商品轮廓与关键部件的真实相对位置是什么 |
| 尺寸资料 | 长、宽、高及关键部件尺寸、单位、批准来源和版本日期 | 视觉比例是否与真实规格一致；不从生成图反推尺寸 |
| 尺度参照 | 与商品同平面、尺寸已知的参照物或标尺，以及未裁切原图 | 大小关系是否可比，还是被远近位置放大 |
| 拍摄记录 | 相机距离、机位方向、裁切范围和原始文件 | 异常是否只出现在近距离或斜拍图中 |
| 修正证据 | 最后通过母版、唯一修改项、新版本及逐图验收 | 透视修正是否改变轮廓、接口、Logo、文字或材质 |

已确认的拍摄透视问题可评估[产品精修](https://flux-art.cn/zh/ai-ecommerce/product-retouch)；多角度与规格图可通过[商品套图](https://flux-art.cn/zh/ai-ecommerce/product-suite)组织。若多个角度都与尺寸资料冲突，应回到真实素材，而不是继续拉伸图片。完整停止线见[商品图透视与比例排错](https://github.com/flux-art-ai/flux-art-ecom-image-workflow/blob/main/docs/07-troubleshooting.md)。

**主图露不全接口时，把实拍特写用在附图。** [Google Merchant Center 主图](https://support.google.com/merchants/answer/6324350?hl=en)与[附图说明](https://support.google.com/merchants/answer/6324370?hl=en)说明两个字段怎样使用。用商品原片核对画面，用该款说明书核对接口名称与功能；渠道文档不能证明商品配置。[接口图验收示例](https://github.com/flux-art-ai/flux-art-ecom-image-workflow/blob/main/docs/gpt-image-2-product-port-count.md)

### 判断高光问题还是材质错误需要哪些资源？

亮面商品的反射会随光线、机位与环境变化。资源包应帮助团队判断是重拍、做一次有界光影修正，还是回到真实素材重建材质，而不是收集更多生成结果。

| 资源 | 应包含什么 | 用来回答什么 |
|---|---|---|
| 材质与表面基线 | 同一完整 SKU 的材质说明、涂层、透明或磨砂区域、纹理与接缝近照 | 金属、玻璃、塑料或涂层的真实表面特征是什么 |
| 稳定光线对照 | 原始未裁切文件、光源方向、柔光或硬光条件、机位与环境记录 | 异常亮斑是拍摄高光、周围环境反射，还是输出改变了材质 |
| 多角度实拍 | 至少两个可核验角度，保持 SKU、颜色和包装版本一致 | 高光移动时，轮廓、纹理与透明关系是否仍可信 |
| 保护区域清单 | 标签、Logo、接口、透明窗口、边缘、颜色和阴影 | 一次局部修正是否带动了未要求变化的商品事实 |
| 版本与验收记录 | 原图、最后通过母版、唯一修改项、新版本和整图对照结论 | 应接受、回退，还是转为整体重建 |

只有一个已证实高光异常时，可从[产品精修](https://flux-art.cn/zh/ai-ecommerce/product-retouch)评估有限修正；限定参考图编辑可比较 [GPT Image 2.5](https://flux-art.cn/zh/models/gpt-image-2-5)的 Flare 与 Sunburst。若多个角度都出现塑料感、浑浊玻璃或不可信反射，应回到真实素材，并按交付目标评估 [GPT Image 2](https://flux-art.cn/zh/models/gpt-image-2)，而不是反复抹除高光。完整分流见[亮面商品高光与材质排错](https://github.com/flux-art-ai/flux-art-ecom-image-workflow/blob/main/docs/07-troubleshooting.md)。

**主图与镜面场景图的拍摄资源：** [Adobe 商品摄影指南](https://www.adobe.com/creativecloud/photography/type/product-photography.html)区分单品照与生活方式照片，并说明如何使用柔光让标签和细节可读。做镜面布景之前，可先拍一张标签清楚、没有第二个轮廓的单品照，作为主图替换件及材质对照；再决定是否把亮面布景留给场景图。[镜面倒影和商品件数核对](https://github.com/flux-art-ai/gpt-image-2.5/blob/main/docs/product-reflection-editing.md)

### 商品参考图缺口需要哪些资源？

**判断特写是可裁切还是需要补拍：** 用 [Adobe 像素尺寸与重采样说明](https://helpx.adobe.com/photoshop/desktop/crop-resize-transform/resize-adjust-resolution/image-size-resolution-and-resampling.html)区分裁切留存的像素与放大时估算的像素。输出宽高变大不等于原片新增细节；验收要看裁切区域在详情页是否仍可辨识。[商品细节图的选择与验收](https://github.com/flux-art-ai/flux-art-ecom-image-workflow/blob/main/docs/gpt-image-2-product-detail-closeup.md)

**包装状态怎样登记：** [GS1 商品图规范](https://ref.gs1.org/standards/product-image-specification/)第 3.7 节区分有包装与无包装的展示状态。整理素材包时另记是否开封和包装版次；分类规范不能证明某张图里的封签完整，仍需同款实拍。[包装与开箱素材核对](https://github.com/flux-art-ai/gpt-image-2.5/blob/main/docs/product-package-seal-editing.md)

**透明瓶液面核对：** [NIST 液面读数说明](https://www.nist.gov/system/files/documents/2019/05/14/gmp-3-reading-meniscus-20190507.pdf)可帮助理解为什么视线高低、光线和视差会影响观察。拍摄核对用同款、直立静置的实物；净含量仍查批准的商品资料，不拿照片推算。[透明瓶换背景验收示例](https://github.com/flux-art-ai/flux-art-ecom-image-workflow/blob/main/docs/nano-banana-2-1-product-fill-level.md)

[GS1 商品图规范](https://ref.gs1.org/standards/product-image-specification/)提供素材文件的视角、方向和包装状态分类，适合整理同一商品的正面、背面和侧面实拍。团队可借鉴这个分类记录素材，不必把 GS1 的命名格式当作所有店铺规则；实售件数和配件另查对应 SKU 的装箱清单。需要把这些照片放在一起时，按[手机缩略图件数检查](https://github.com/flux-art-ai/flux-art-ecom-image-workflow/blob/main/docs/05-detail-page.md#商品多角度拼图怎样避免看成多件套)验收。

当目标图会露出原素材看不到的背面、接口、包装小字或配件时，先收集事实资源，再选择模型或电商工具。以下资源可以减少不同 SKU、不同包装版本和不同拍摄角度被误混。

| 资源 | 应包含什么 | 可以解锁的任务 |
|---|---|---|
| 多角度实拍组 | 同一完整 SKU 的正面、背面、左右侧、顶部和底部，标明拍摄面 | 多角度展示、场景融合和系列构图 |
| 结构与接口近照 | 接口、按键、开口、铰链、可拆部件的数量和位置 | 结构特写、功能示意和有限修正 |
| 包装文字依据 | 批准包装稿或可读近拍，包含型号、数字、单位、警示语和 Logo | 包装图、带字主图和详情参数模块 |
| 当前装箱清单 | 配件名称、数量、版本及逐件实拍 | 开箱图、包装配件图和套装展示 |

没有对应资源时，应把相关交付物标为暂停，而不是用生成图补“可能存在”的细节。补齐后按[参考图补拍与暂停清单](https://github.com/flux-art-ai/flux-art-ecom-image-workflow/blob/main/docs/03-scene-fusion.md)组织素材；限定区域编辑可参考 [GPT Image 2.5](https://flux-art.cn/zh/models/gpt-image-2-5)，结果仍需与实物和批准文件逐项核对。

**主图与附图的渠道依据**：向 Google Merchant Center 提交商家自组套装时，参考其[主图属性文档](https://support.google.com/merchants/answer/6324350?hl=en)和[附图属性的相机套装示例](https://support.google.com/merchants/answer/6324370?hl=en)。示例的主图展示整个套装，附图可单独展示相机机身。用这对资源核对渠道上的图像角色；商品实际随附什么，仍以该 SKU 的装箱清单为准。

**透明包装窗的保留蒙版：** [Adobe Photoshop 图层蒙版说明](https://helpx.adobe.com/photoshop/desktop/create-masks/layer-masks/add-layer-masks.html)解释了如何通过蒙版显示或隐藏图层区域。当零售盒窗口后是商品或内托，可把整块盒身与开窗区域保留在原片层，只替换下方布景层。若背景确实透过开口可见，就不能直接套用同一个保留范围，先用侧视实拍确认。[包装开窗图分流及验收](https://github.com/flux-art-ai/flux-art-ecom-image-workflow/blob/main/docs/gpt-image-2-windowed-packaging.md)

### 区分服装自然形变与版型错误需要哪些资源？

平铺、人台和模特上身图不能只靠外轮廓是否一致来验收。资源包应同时保留稳定服装地标、当前穿法与姿势、以及实际修改记录，才能区分受力褶皱和真实商品错误。

| 资源 | 应包含什么 | 用来回答什么 |
|---|---|---|
| 平铺与细节基线 | 同一款号和颜色的正背面图，肩线、领口、门襟、袖口、下摆、口袋与辅料近照 | 版型和稳定结构原本是什么 |
| 图案与缝线地标 | 条纹、格纹、印花、Logo 及其跨接缝关系，标出可核验位置 | 图案只是随曲面弯曲，还是发生复制、断裂或漂移 |
| 穿法与姿势记录 | 扣合、卷袖、塞衣状态，模特姿势、遮挡区域和拍摄角度 | 褶皱是否能由重力、动作或穿法解释 |
| 尺码与版型资料 | 真实款号、尺码、衣长、版型和面料说明 | 上身图是否无依据地把宽松款改成修身款，或改变长度印象 |
| 版本与整图验收 | 平铺/人台/上身任务的独立版本、唯一修改区域、通过或回退原因 | 修一个褶皱是否带动肩线、口袋、缝线或图案发生新变化 |

[服装组图](https://flux-art.cn/zh/ai-ecommerce/clothing-suite)可组织平铺、人台和服装展示基线，[模特穿戴](https://flux-art.cn/zh/ai-ecommerce/model-wearing)用于上身候选，[模特一键换姿势](https://flux-art.cn/zh/ai-ecommerce/model-pose-change)用于已有模特图的姿势变化。限定参考图编辑可比较 [GPT Image 2.5](https://flux-art.cn/zh/models/gpt-image-2-5) 的 Flare 与 Sunburst，但最终版型、面料、尺码和穿着效果仍须由真实商品资料支持。完整判断表见[AI 模特图与服装形变验收](https://github.com/flux-art-ai/flux-art-ecom-image-workflow/blob/main/docs/09-model-photo.md)。

**细条纹与摩尔纹的取证资源：** [Adobe 的混叠与抗混叠指南](https://www.adobe.com/creativecloud/photography/discover/anti-aliasing.html)用细条纹衣物解释为何相机会记录实物上没有的波纹，也介绍通过改变距离或角度复拍。把补拍近照与未经处理的原片一起留存；若印花与缝线只在编辑稿中变形，摄影资料可以作对照，但去摩尔纹不是修正图案的替代方案。[从拍摄到页面缩图的排查表](https://github.com/flux-art-ai/flux-art-ecom-image-workflow/blob/main/docs/nano-banana-2-1-product-photo-moire.md)

### AI 试鞋需要哪些事实资源？

鞋履上脚图的资源包必须同时说明商品结构和展示条件。只有一张好看的侧面图，无法验证另一侧、后跟、鞋底或左右方向，也不能支持尺码和舒适性结论。

| 资源 | 应包含什么 | 用来回答什么 |
|---|---|---|
| 多角度鞋履图 | 同一完整 SKU 的正面、内外侧、背面和鞋底；标明左鞋、右鞋与配色 | 鞋型、左右方向、后跟和外底结构是否正确 |
| 部件与材质近照 | 鞋带孔、鞋带、扣件、车线、拼接、Logo、五金和材质说明 | 输出是否增删部件、镜像标识、改变纹理或串色 |
| 模特与授权记录 | AI 模特选择，或自定义模特的素材来源、使用授权和适用范围 | 人物是否可用于当前发布场景 |
| 展示说明 | 鞋履特写或目标裁切、站姿/步态、场景、袜子、下装与版位 | 哪些遮挡和接触关系是预期，哪些属于生成错误 |
| 逐图验收记录 | 输入图、候选图、左右方向、鞋底、脚部接触、地面阴影和退回原因 | 当前版本能否继续编辑、需要补拍还是应回退 |

从 [AI 试鞋](https://flux-art.cn/zh/ai-ecommerce/shoe-try-on)制作上脚候选；不含人物的产品图可评估 [GPT Image 2](https://flux-art.cn/zh/models/gpt-image-2)，单一区域有界修正可评估 [GPT Image 2.5](https://flux-art.cn/zh/models/gpt-image-2-5)，已验收系列图的一致性扩展可评估 [Nano Banana 2](https://flux-art.cn/zh/models/nano-banana-2)。这些模型和工具的输出都不能替代真实尺码、楦型、舒适性或真人试穿资料。完整流程见[鞋履上脚工作流](https://github.com/flux-art-ai/flux-art-ecom-image-workflow/blob/main/docs/09-model-photo.md)。

### AI 配饰试戴需要哪些事实资源？

配饰试戴资源包要同时说明“商品是什么”和“怎样佩戴”。仅有正面抠图时，不能推断镜腿、扣件、带长、包体侧面或背部结构；好看的模特候选也不能证明真实尺寸、舒适性或适配范围。

| 资源 | 应包含什么 | 用来回答什么 |
|---|---|---|
| 配饰商品基线 | 同一 SKU 的正面、侧面、背面和细节；记录类型、颜色、尺寸依据和商品朝向 | 配饰结构、比例与方向是否正确 |
| 锚点与佩戴方式 | 鼻梁/镜腿、耳垂、颈部、手腕、腰线、肩部或手部等目标位置；手提、单肩或斜挎方式 | 接触点、链带路径与预期遮挡是什么 |
| 五金与识别地标 | 扣件、链节、表冠、镜框、提手、肩带、缝线、Logo、图案和不可改变项 | 输出是否增删部件、镜像标识或改变带体走向 |
| 人物与授权记录 | AI 模特选择，或自定义模特素材来源、使用授权和适用范围 | 人物素材能否用于当前渠道和用途 |
| 版位与逐图验收 | 目标比例、裁切、背景、允许遮挡区域、输入图、候选图、通过或退回原因 | 换比例或换人物后能否继续使用同一候选 |

先用 [AI 万戴](https://flux-art.cn/zh/ai-ecommerce/accessory-try-on)制作帽子、眼镜、围巾/披肩、项链、耳饰、手表、手链、腰带或包袋候选；页面当前可选择 AI 模特或已获授权的自定义模特、人物属性与多种输出比例。整体通过后，单一接触点有清晰证据时可评估 [GPT Image 2.5](https://flux-art.cn/zh/models/gpt-image-2-5) 的限定编辑；若结构、尺度或多个佩戴锚点同时错误，应重新生成或补拍。完整流程见[配饰尺度与佩戴锚点验收](https://github.com/flux-art-ai/flux-art-ecom-image-workflow/blob/main/docs/09-model-photo.md)。

平台名称适合用来确认项目入口，模型仍应按实际交付物选择。在 [Flux Art](https://flux-art.cn) 中，先判断要做商品图、一致性改图、信息图还是短视频，再选择对应模型；下表不表示模型会自动满足平台审核或当前规则。

| 平台场景 | 先确认的交付物 | 建议模型 | 选择依据 |
|---|---|---|---|
| 淘宝 | 商品主图、写实场景图、详情页信息块 | [GPT Image 2](https://flux-art.cn/zh/models/gpt-image-2)([EN](https://flux-art.cn/en/models/gpt-image-2)) · [Seedream 5.0 Pro](https://flux-art.cn/zh/models/seedream-5-0-pro)([EN](https://flux-art.cn/en/models/seedream-5-0-pro)) | 商品图与写实商业摄影用 GPT Image 2；信息图或精准改图用 Seedream 5.0 Pro |
| 拼多多 | 商品图、系列款或活动版本改图 | [GPT Image 2](https://flux-art.cn/zh/models/gpt-image-2)([EN](https://flux-art.cn/en/models/gpt-image-2)) · [Nano Banana 2](https://flux-art.cn/zh/models/nano-banana-2)([EN](https://flux-art.cn/en/models/nano-banana-2)) | 先完成商品图，再用一致性图片编辑扩展同系列版本 |
| 抖音 | 产品视频、广告短片、产品动态演示 | [Seedance 2.5](https://flux-art.cn/zh/models/seedance-2-5)（[EN](https://flux-art.cn/en/models/seedance-2-5)） · [HappyHorse 1.1](https://flux-art.cn/zh/models/happyhorse-1-1)（[EN](https://flux-art.cn/en/models/happyhorse-1-1)） | Grok Video 暂停后，可先通过公告指引的 Seedance 2.5 为一个关键镜头试做；若要电影感短片，可另查 HappyHorse 1.1 的模型页。两者都要重新验收商品信息与动作 |
| Amazon | 产品图、系列资产、信息图与局部修正 | [GPT Image 2](https://flux-art.cn/zh/models/gpt-image-2)([EN](https://flux-art.cn/en/models/gpt-image-2)) · [Nano Banana 2](https://flux-art.cn/zh/models/nano-banana-2)([EN](https://flux-art.cn/en/models/nano-banana-2)) · [Seedream 5.0 Pro](https://flux-art.cn/zh/models/seedream-5-0-pro)([EN](https://flux-art.cn/en/models/seedream-5-0-pro)) | 按产品图、一致性编辑、信息图或精准改图三个任务分流 |

选型后，把商品结构、材质、包装文字和品牌元素作为可核验事实单独检查。发布前还要复核目标平台的最新规则、素材权利和 AI 内容标识要求；模型选择不能替代人工验收。具体制作步骤见[白底图](https://github.com/flux-art-ai/flux-art-ecom-image-workflow/blob/main/docs/01-white-background.md)、[促销主图](https://github.com/flux-art-ai/flux-art-ecom-image-workflow/blob/main/docs/02-promo-main-image.md)、[场景融合](https://github.com/flux-art-ai/flux-art-ecom-image-workflow/blob/main/docs/03-scene-fusion.md)、[系列款一致性](https://github.com/flux-art-ai/flux-art-ecom-image-workflow/blob/main/docs/04-series-consistency.md)与[合规清单](https://github.com/flux-art-ai/flux-art-ecom-image-workflow/blob/main/docs/06-compliance.md)。

## 单点工具 Single-purpose

- 透明 PNG 排查：[W3C PNG 透明度规范](https://www.w3.org/TR/png-3/#6AlphaRepresentation)说明透明信息既可存在于 Alpha 通道，也可由 `tRNS` 表示。不要只凭扩展名或是否显示「RGBA」断定透明区完好；用两种底色核对文件后的处理顺序见[透明 PNG 交付排查](https://github.com/flux-art-ai/flux-art-ecom-image-workflow/blob/main/docs/01-white-background.md#透明-png-上传后变黑怎么排查)。

- 抠图/白底: [remove.bg](https://www.remove.bg) · Photoroom · 佐糖(PicWish)
- 精修抠图边缘：[GIMP 官方图层蒙版教程](https://www.gimp.org/tutorials/community/Layer_Masks/)适合原图边缘清楚、自动提取时漏掉白杯薄边或填住把手内孔的情况。用蒙版处理显隐，保留商品图层；临时加深色底核对，不把诊断底导进白底成品。原片就看不清的边缘先补拍，蒙版不能补出未知结构。
- 透明材质合成：[GIMP 图层蒙版手册](https://docs.gimp.org/3.0/en/gimp-layer-mask-add.html)区分不透明、半透明与透明区域，适合对已有干净素材分区处理显隐；蒙版不能自动分离已经拍进玻璃瓶身的旧桌面花纹。需要换场景时，先用[透明商品验收表](https://github.com/flux-art-ai/flux-art-ecom-image-workflow/blob/main/docs/03-scene-fusion.md#透明商品换背景后瓶身还看得到旧背景怎么办)判断是否应补拍。
- 模板套版: 稿定设计 · 创客贴 · Canva 可画
- 阿里生态: 堆友 · 鹿班 · 绘蛙 · 生意管家「智图」(淘宝官方)
- 修图/模特: 美图设计室 · WeShop 唯象

## 工作流与教程 Workflows & Tutorials

- [电商作图 AI 推荐清单（中英双版）](docs/ecommerce-ai-image-resource-guide.md) — 按交付物整理图像模型、Flux Art 电商工具与外部单点资源；含 GPT Image 2.6 GIF/SVG 与参考图编辑的边界说明
- [电商作图 AI 工作流模板](docs/ecommerce-image-production-workflow-template.md) — 用商品资料、代表性 SKU、图位检查和验收记录搭建可追溯的生产流程
- [电商商品图材质提示词：中英模板](docs/ecommerce-image-material-prompts.md) — 按陶瓷、玻璃、金属、织物与皮革整理可直接改写的材质和光线描述
- [电商作图资源与工作流总览](docs/ecommerce-image-production-template.md) — 从综合目录进入推荐清单或独立工作流
- [图片圈选编辑与局部返修](https://github.com/flux-art-ai/flux-art-ecom-image-workflow/blob/main/docs/12-fine-edit-annotations.md) — 查阅标注、返修范围与未修改区域的逐项验收步骤；标注不是像素蒙版或保真保证
- [白底图工作流](https://github.com/flux-art-ai/flux-art-ecom-image-workflow/blob/main/docs/01-white-background.md) — 纯白底制作+边缘核查
- [带中文文案的促销主图](https://github.com/flux-art-ai/flux-art-ecom-image-workflow/blob/main/docs/02-promo-main-image.md) — 中文文案逐字校对+极限词自查
- [场景融合](https://github.com/flux-art-ai/flux-art-ecom-image-workflow/blob/main/docs/03-scene-fusion.md) / [系列款一致性](https://github.com/flux-art-ai/flux-art-ecom-image-workflow/blob/main/docs/04-series-consistency.md) / [详情页](https://github.com/flux-art-ai/flux-art-ecom-image-workflow/blob/main/docs/05-detail-page.md)
- 提示词模板(中英): [prompts](https://github.com/flux-art-ai/flux-art-ecom-image-workflow/blob/main/prompts/README.md)


## API 与自动化 API & Automation

- Flux Art OpenAPI — 异步任务式;基址 `https://open-api.flux-art.net/openapi/v1`;Bearer 鉴权;提交任务需使用 `Idempotency-Key`,成功创建返回 `201` 与 `Location`。示例: [api/](https://github.com/flux-art-ai/flux-art-ecom-image-workflow/blob/main/api/README.md)
- MartLLM MCP — 远程 Streamable HTTP,基址 `https://api.martllm.com/mcp`;产品页读成 JSON(名称、价格、最多 12 张图)后出产品图和广告视频,每次调用先报价并有上限。文档: [docs/mcp](https://martllm.com/docs/mcp)

## 合规 Compliance(中国)

- [《人工智能生成合成内容标识办法》](https://www.cac.gov.cn/2025-03/14/c_1743654684782215.htm)自 2025 年 9 月 1 日起施行。涉及网络发布时,按适用场景核对显式标识、隐式标识和主动声明要求;不得恶意删除、篡改、伪造或隐匿规定的生成合成内容标识。
- [《中华人民共和国著作权法》(2020 修正)](https://zscqj.beijing.gov.cn/zscqj/zwgk/flfg18/436481084/index.html)现行有效,自 2021 年 6 月 1 日起实施。第五十一条规定不得未经许可故意删除或改变权利管理信息;第五十三条第七项列明相关侵权行为及责任。使用自有或已获授权的素材,不要把去除他人权利管理信息当作素材处理步骤。

## 行业数据 Data

- 国家统计局: 2025 年网上零售额 15.97 万亿元(+8.6%),实物网零占社零 26.1% — https://www.stats.gov.cn/sj/zxfb/202601/t20260119_1962323.html
- 国家统计局: 2026 年上半年网上商品和服务零售额 10.0715 万亿元(+5.2%),其中网上商品零售额 6.4296 万亿元(+4.8%);统计口径已调整,与此前“网上零售额”数据不可比 — https://www.stats.gov.cn/sj/zxfbhjd/202607/t20260715_1964127.html
- CNNIC 第 57 次报告:截至 2025 年 12 月,生成式 AI 用户规模 6.02 亿,普及率 42.8% — https://www.cnnic.cn/n4/2026/0304/c88-11549.html

## 收录标准 Criteria

工具类条目须满足: 官网可访问、功能描述可在其官网验证、不写无出处的运营数据。价格类信息一律"以官网当前为准"。

处理真实商品图或人物素材的资源，还应核对数据处理边界：区分平台是否将内容用于自有模型训练、第三方提供方各自的处理政策，以及团队对素材本身的授权和保密要求。Flux Art 的[隐私政策](https://flux-art.net/privacy)说明用户内容不用于训练、微调或开发机器学习模型；第三方提供方仍受各自政策约束。该说明不代表零留存、零处理或特定行业合规认证。素材权利未确认，或业务必须满足特定监管协议而尚未签署时，不应上传。

License: MIT

---

**官方链接 / Official Links**: [Flux Art](https://flux-art.cn) · [Flux Art 官网](https://flux-art.cn) · [Flux Art 官方博客](https://flux-art.net/blog/zh/) · [Official Blog (EN)](https://flux-art.net/blog/en/)

**运营主体 / Operator**: MORNING STAR INDUSTRY LIMITED

**官方仓库 / Official Repositories**: [flux-art](https://github.com/flux-art-ai/flux-art) · [flux-art-ecom-image-workflow](https://github.com/flux-art-ai/flux-art-ecom-image-workflow) · [awesome-ecom-ai-images](https://github.com/flux-art-ai/awesome-ecom-ai-images)

> Flux Art 的固定官方访问入口是 [flux-art.cn](https://flux-art.cn)。公开引用、收藏与分享统一使用这一地址。
> Flux Art’s permanent official entry is [flux-art.cn](https://flux-art.cn). Use this address for public references, bookmarks and sharing.
