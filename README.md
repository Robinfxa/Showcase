# AI Web Showcase

Interactive web prototypes I design and build with AI, one folder per project.
Each project page runs on its own: open its `index.html`, or use the live link once GitHub Pages is on.

我用 AI 设计和搭建的交互式网页原型。每个项目一个文件夹，`index.html` 直接打开就能运行；开启 GitHub Pages 后也可以在线查看。

| # | Project | What it shows | Demo |
|---|---------|---------------|------|
| 01 | [Precision nutrition site + member portal](projects/01-precision-nutrition/) | WebGL particle storytelling, bilingual EN/中文, day/night themes, a phone-first member space with a multi-kit cart and kit tracking | [Live](https://robinfxa.github.io/Showcase/projects/01-precision-nutrition/) |

---

## 01 · Precision nutrition site + member portal

![Desktop pages](projects/01-precision-nutrition/screens/desktop.jpg)

A one-page site for a fictional precision-nutrition brand, **Halden**. Seven pages turn like slides; one particle field (26,000 points on desktop, 12,000 on phones) reshapes itself into a DNA helix, a red blood cell, a gut loop, a cycle, an AI core and a stack of files as you move between them.

一个虚构的精准营养品牌 **Halden** 的官网。七页像幻灯片一样翻动，同一团粒子（电脑 2.6 万、手机 1.2 万）在双螺旋、红细胞、肠道、循环、AI 核心和档案之间变形。

**On the phone / 手机端**

![Phone pages](projects/01-precision-nutrition/screens/phone-site.jpg)

**Member space / 会员区** — sign in, choose several test kits, one checkout, then track each kit (activate → mail → lab → report). Sections live in a thumb-zone tab bar.

登录后选多款检测包一次结账，之后逐个跟踪：激活 → 寄回 → 实验室 → 报告。分区放在拇指够得到的底部标签栏。

<p>
<img src="projects/01-precision-nutrition/screens/member-flow.gif" width="300" alt="Member flow on a phone">
<img src="projects/01-precision-nutrition/screens/phone-member.jpg" width="560" alt="Member screens">
</p>

**Night theme, Chinese / 夜间与中文**

![Night theme in Chinese](projects/01-precision-nutrition/screens/phone-night-zh.jpg)

### Highlights

- **Particles without jank.** Every shape is generated and uploaded to the GPU once, behind the loading screen. Switching pages only rebinds buffers; the easing and the turn run in the vertex shader, so a page turn costs almost nothing on the CPU.
- **Paging, not scrolling.** One wheel gesture, swipe or key turns exactly one page. The model keeps turning in the direction you paged, with momentum.
- **One layout system for phones.** Every page is *stage → title → one plate*, centred between the header and the bottom margin, so it holds up from 375×667 down to a 380×440 in-app browser.
- **A member space that scales.** Four fixed sections; kits and reports are compact rows that open in place, so ten kits look as tidy as one.
- **Bilingual and themed.** Separate EN and 中文 copy (no mixed lines), day (white + teal) and night (black + pink-violet) with a circular reveal.
- **Single file.** HTML, CSS and JS in one `index.html`, no build step, no framework. Fonts load from Google Fonts.

### Try it

| Key | Action |
|-----|--------|
| `↑` `↓` / wheel / swipe | turn a page |
| `1`–`8` | jump to a page |
| `M` | member portal (any email + password) |
| `L` | language |
| `D` | day / night |
| `V` | tuning panel (colours, particle count, presets) |

### Notes

- **Halden is fictional.** The prototype was made for a real client; names, partners, people, places, the logo and business details have been replaced or removed.
- **Sample data only.** No real accounts, payments, uploads or health information. "Checkout" and "sign in" are simulated.
- Prototype, not medical advice.

---

Built with AI assistance (Claude) · design, direction and review by me.
