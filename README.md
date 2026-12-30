# MAYC 变异猿 · 全量 10000 只（以太坊原版）

Mutant Ape Yacht Club（MAYC，以太坊主网 `0x60e4d786628fea6478f785a6d7e704777c86a7c6`）全部 10000 只，编号 0–9999。

## 目录

- `jpg/0000.jpg` … `jpg/9999.jpg` —— 512×512 JPG（q88，平均 ~53KB/张，共约 531MB）
- `traits.json` —— 每只的完整属性（Background / Fur / Eyes / Mouth / Clothes / Hat / Earring / Name），外加 `image_cid` 和 `rarity_score` / `rarity_rank`

## 来源

- 元数据：链上 `tokenURI(id)` → `https://boredapeyachtclub.com/api/mutants/<id>`（官方 API，10000 条全部取到，image CID 无重复）
- 原图：元数据里的 `image` CID，经 4 个 IPFS 网关（ipfs/apac/eu/latam.orbitor.dev）拉取，1262×1262 RGBA PNG
- 本仓库 jpg 从 1262 PNG 缩到 512

## 属性分布

- 槽位：Background 16 / Fur 38 / Eyes 46 / Mouth 66 / Clothes 86 / Hat 72 / Earring 12 / Name 5
- 变异等级：M1（44,070 次）、M2（14,746 次）、Mega（5 只，仅 1 条 Name 属性，没有其他槽位）

## 注意

- Yuga Labs 官方美术资产，版权归 Yuga Labs。仅作内部参考 / 机制研究，不要当自家原创对外发行或宣传。
- `rarity_rank` 是按「各属性出现频率倒数求和」算的展示用稀有度，与官方 rarity 口径可能略有差异；5 只 Mega 因为是单属性（10000 分）排在最前。
