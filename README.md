# THE TEAM PRINCIPAL 2026

《气候变化与人类活动》课程交互项目：以虚构 F1 车队领队身份完成 2026 年 23 站赛季，在竞技表现、FIA 成本帽、现金预算和碳排放之间进行经营决策。

## 在线试玩

https://ysyansi.github.io/the-team-principal-2026/

入口 `index.html` 会加载 `assets/` 中的压缩分块，并在浏览器中还原完整应用。在线版使用 jsDelivr 加载 Three.js、Natural Earth 地图数据和 Google Fonts，因此首次打开需要联网。建议使用最新版 Chrome、Edge、Firefox 或 Safari。

赛季存档与最近成绩只保存在当前浏览器的 `localStorage`，不会跨设备同步；清除浏览器数据会删除这些记录。

## 玩法

选择赛站与运输方式，安排随队人员、舱位、远程协作和 SAF 覆盖比例，处理物流与气候风险事件，再投资研发、光伏储能、能效和区域仓储。第 8、16 站进行中期检查，第 23 站生成年度经营与碳减排报告。

赛车支持拖动、缩放和视角切换；首次打开有跑圈入场动画，可跳过。地图支持缩放，赛季可使用随机种子复现，并可导出 JSON 复盘。

## 规则与核算口径

- FIA 2026 Formula 1 Financial Regulations for F1 Teams，Issue 08：基础成本帽 215M 美元；比赛／测试人员的特定差旅属于排除项，但仍计现金支出和范围三排放。
- 碳排放按“活动数据 × 排放因子”估算，区分差旅、货运、工厂与研发，并设置全空运基准情景。
- 车队人员、成本率、库存、研发收益、比赛积分、天气和突发事件均为教学模拟参数；本工具不构成真实 FIA 合规或赛事碳核算工具。

## 主要公开资料

- Formula 1 2026 赛历：https://www.formula1.com/en/racing/2026
- FIA 2026 财务规则：https://www.fia.com/system/files/documents/fia_2026_f1_regulations_-_section_d_financial_-_f1_teams_-_iss_08_-_2026-10-01.pdf
- Natural Earth 地图数据：https://github.com/nvkelso/natural-earth-vector
- DHL F1 物流背景：https://www.dhl.com/global-en/delivered/global-trade/inside-f1-logistics.html

## 本地开发与部署

项目无构建步骤。修改完整应用后，重新生成 gzip/base64 分块并更新 `assets/c0.js` 至 `c5.js`；推送到 `main` 后通过 GitHub Pages 发布。

素材来源和第三方许可见 `CREDITS.md`、`LICENSE-three.txt` 与 `FONTS-LICENSES.txt`。
