# Meta 广告表现 · Meta Ads Performance
**每天把你的 Meta 广告数据同步进自己的 Lark Base，每周告诉你这周的问题出在谁身上、该做哪一件事。**
**Syncs your Meta ad data into your own Lark Base every day, and each week tells you whose problem the numbers point to and the one thing to do.**

> Saysheji Saysheji OS · saysheji-os-meta-performance-skills

## 中文
### 它帮你做什么
一次安装，两个 skill：
- **一次性设置**（`/saysheji-os-performance-db-setup`）：把广告表现 Base 模板复制到你自己的 Lark，接上每天的 Meta 同步，和 Ads Manager 对数，再在 vault 留一张指路笔记。
- **每周分析**（`/saysheji-os-performance-analysis`）：读你的 Base，先做五项检查，资料撑不起结论就直说不给建议；撑得起就点名问题、给数字、给比较，只给一个行动。
- 你不用再自己拉报表、猜哪支广告该关、该加钱。

### 适合谁 / 不适合谁
- 适合：自己跑 Meta 广告、成交能追溯到广告的老板（例如从广告进来的对话）。
- 不适合：广告户口在代理商手上的人；客人多数是走进店或打共用电话、追不回是哪支广告带来的生意。

### 装之前要有
- 用 Boss PA 主程序（`boss-pa-second-brain`）建好的 vault。没有的话设置会停下，请你先装。
- `lark-cli` 已安装，并用你自己的身份登录；你的 Lark 要允许你建 app（公司 Lark 可能不允许）。
- 你自己拥有的 Meta Business Manager，而且你是那个广告户口的 admin。
- **Saysheji 提供的模板 Base 链接。** 目前 Saysheji 还没发布自己的模板，所以设置的「复制模板」这一步，要等 Saysheji 先给你 Base 链接才能做。

### 怎么装
最简单：打开 Boss PA 训练网站 bosspa.saysheji.my 的「安装」页，复制那段 prompt 贴进 Claude Code。

想自己打指令的话（一个指令装两个）：

```bash
npx skills add -g Say-Sheji-Group-Sdn-Bhd/saysheji-os-meta-performance-skills
```

### 装好之后怎么开始
这两个 skill 只能用斜线指令叫，平常讲话不会触发。在 vault 里开一个新的 Claude Code session，打：

```
/saysheji-os-performance-db-setup
```

设置完成后，每周打 `/saysheji-os-performance-analysis` 看分析。

### 它不会做的事
- 不承诺要多久装好，也不承诺结果。卡在哪一关，就说是哪一关，然后停下。
- 不用 Saysheji 或别人的登录帮你复制 Base，只用你自己的身份；只改你那一份，绝不动模板本身。
- Meta token 不会写进 vault 的任何笔记。
- 资料有缺口时不会用「看起来合理」的数字补上；同步不新鲜或对数不符，就不给本周结论。
- 不会改你的 vault 宪法，也不会在 vault 不认得的地方随便写笔记。
- 不会叫你「多留意某某」：要嘛是一个行动，要嘛不说。

### 更新
跟其他 Boss PA skill 一起，用 boss-pa-update 更新。已经复制好的 Base 是一份快照，模板之后的修改不会自动跟进；skill 每次都先检查你那一份的实际样子再动手。

技术细节看 `saysheji-os-performance-db-setup/references/` · Technical detail: `saysheji-os-performance-db-setup/references/`

## English
### What it does for you
One install, two skills:
- **One time setup** (`/saysheji-os-performance-db-setup`): copies the ad performance Base template into your own Lark, wires the daily Meta sync, reconciles it against Ads Manager, and leaves a pointer note in your vault.
- **Weekly read** (`/saysheji-os-performance-analysis`): reads your Base and runs five checks first. If the data cannot carry a conclusion, it says so and gives no advice; if it can, it names the problem, the number, the comparison, and one action.
- No more pulling reports by hand or guessing which ad to kill or scale.

### Who it is for
- For: owners running their own Meta ads whose sales can be traced back to an ad (for example, conversations started from an ad).
- Not for: anyone whose ad account is owned by an agency, or businesses where most customers walk in or call a shared number, so the ad behind the sale cannot be traced.

### Before you install
- A vault built by the Boss PA core (`boss-pa-second-brain`). Without one, setup stops and asks you to install it first.
- `lark-cli` installed and logged in as you, on a Lark that lets you create an app (a company Lark may refuse).
- Your own Meta Business Manager, with you as admin on the ad account.
- **The template Base link from Saysheji.** Saysheji has not published its own template yet, so the "copy the template" step of setup needs Saysheji to supply the Base link first.

### Install
Simplest: open the Install page on the Boss PA training site bosspa.saysheji.my, copy the prompt, and paste it into Claude Code.

If you prefer the command (one command installs both):

```bash
npx skills add -g Say-Sheji-Group-Sdn-Bhd/saysheji-os-meta-performance-skills
```

### Start using it
Both skills run only from their slash commands; ordinary phrasing will not start them. Open a new Claude Code session in your vault and type:

```
/saysheji-os-performance-db-setup
```

Once setup is done, type `/saysheji-os-performance-analysis` each week for the read.

### What it never does
- It promises no install time and no outcome. When a step cannot be passed, it names that step and stops.
- It copies the Base under your own identity only, never Saysheji's or anyone else's, and changes only your copy, never the template.
- Your Meta token never goes into any vault note.
- It never fills a gap with a plausible number; when the sync is stale or the reconciliation disagrees, there is no verdict that week.
- It never edits your vault's law, and never writes a note in a shape your vault does not recognise.
- It never says "keep an eye on X": either one action, or nothing.

### Updates
Update with boss-pa-update together with your other Boss PA skills. A copied Base is a snapshot, so later template fixes do not reach it by themselves; the skills inspect your copy's actual shape before changing anything.

---
MIT License. Derived from an MIT-licensed original; see LICENSE. © 2026 Say Sheji Group Sdn Bhd for the changes.
Saysheji · 说清楚，做到底。
