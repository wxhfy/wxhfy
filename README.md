## 你好，我是 YueYi

我在燕山大学读计算机硕士，预计 2027 年毕业。平时用 Python 和 FastAPI 写后端，也做 AI Agent 和开发工具。

### 我用狼人杀研究 Agent 怎么做决定

最近在做 [**月隐村**](https://github.com/wxhfy/AIwerewolf)。有一局，5 号本来要投 2 号，听了 1 号的劝，改投了 4 号。

> 如果 4 号最后翻出一张好人牌，5 号当时的判断就一定错了吗？

我想把牌局倒回 5 号投票的那一刻。1 号究竟说了什么，5 号又凭什么信他？为了解答这类问题，我在模型对局的后端用 PostgreSQL 记录每次决策和玩家当时能看到的线索，方便复盘时逐条核对。

[玩一局单机版](https://wxhfy.github.io/AIwerewolf/) · [看 45 秒实机演示](https://wxhfy.github.io/AIwerewolf/demo/?film=council) · [评分与跨局学习](https://github.com/wxhfy/AIwerewolf/blob/main/docs/architecture/track-b-c.md)

### 还写过两个小工具

- [**小说地理信息提取**](https://github.com/wxhfy/novel-geo-extraction)　从仙侠小说里找地名和方位，保留卷、章和段落编号，方便翻回原文核对。
- [**OpenClaw Auto Skills**](https://github.com/wxhfy/openclaw-auto-skills)　把反复做的文件读写、网页搜索等操作整理成可复用的技能。
