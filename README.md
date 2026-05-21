# 晗宝小学科学工具库

给晗宝准备的小学科学课堂小工具合集。打开浏览器就能用：配置参数、导出图片，方便做课件、学案和学具。全部在本地运行，不上传任何数据。

**首页入口：** 打开 [`index.html`](index.html) 即可进入工具库。

## 能做什么

- **课堂即用**：无需安装 App，教室电脑或自己的笔记本打开链接就行。
- **按课标分领域**：工具按小学科学四大领域归类，侧栏可筛选。
- **可导出图片**：已上线工具支持下载 PNG，直接插入 PPT 或打印。

## 已上线工具

| 工具 | 领域 | 说明 |
|------|------|------|
| [遗传性状转轮图](pages/trait-wheel/level-1.html) | 生命科学 | 「生物的遗传现象」单元用：多层同心圆组合耳垂、发际、舌形等性状，帮助学生理解性状组合与编号规律。共 6 个难度级别，由易到难逐级增加性状环。 |
| [孵蛋互动模拟器](pages/egg-incubator/index.html) | 生命科学 | 组装孵蛋器、调节温湿度，模拟 21 天孵化过程，观察胚胎发育与孵化成功率。 |

**遗传性状转轮图 · 各级别**

| 级别 | 新增性状 | 页面 |
|------|----------|------|
| 一级 · 入门 | 耳垂 | [level-1.html](pages/trait-wheel/level-1.html) |
| 二级 | + 发际 | [level-2.html](pages/trait-wheel/level-2.html) |
| 三级 | + 舌向内弯 | [level-3.html](pages/trait-wheel/level-3.html) |
| 四级 | + 下颌沟 | [level-4.html](pages/trait-wheel/level-4.html) |
| 五级 | + 大拇指背屈 | [level-5.html](pages/trait-wheel/level-5.html) |
| 六级 · 完整 | + 直发 / 卷发 | [level-6.html](pages/trait-wheel/level-6.html) |

建议从一级教起，再逐级说明「每多一环，组合数如何变化」。工具页内可改弧上文字和配色，点「下载图片」保存。

## 筹备中（首页已有占位）

- **物质科学** — 物态变化示意图
- **地球与宇宙** — 月相观测记录表
- **技术与工程** — 简单电路连线图

有新想法可以直接说，按领域加进对应区块就行。

## 目录结构

```
hanbao-sci-kit/
├── index.html              # 工具库首页（学科导航 + 工具目录）
├── pages/
│   ├── _template.html      # 新页面模板（简单页可复制使用）
│   ├── example.html        # 示例页
│   ├── trait-wheel/        # 遗传性状转轮图（6 个级别）
│   │   ├── level-1.html … level-6.html
│   └── egg-incubator/      # 孵蛋互动模拟器
│       └── index.html
└── assets/
    ├── css/main.css        # 公共样式（模板页引用）
    ├── js/
    └── images/
        └── egg-embryo/     # 孵蛋模拟器 · 第 1–21 天胚胎示意图（day-1.png … day-21.png）
```

首页和转轮图工具页样式写在各自 HTML 里；后续若多个页面共用样式，可逐步抽到 `assets/css/`。

## 本地预览

在项目根目录启动静态服务器，例如：

```bash
# Python 3
python3 -m http.server 8080
```

浏览器打开 http://localhost:8080 ，点进首页即可。  
也可以直接把 `index.html` 拖进浏览器打开，但部分功能在 `file://` 下可能受限，建议用上面的方式。

## 添加新工具（给维护的人）

1. 在 `pages/` 下新建 HTML（可复制 `_template.html`，或参考 `trait-wheel/` 里完整工具页的结构）。
2. 在 [`index.html`](index.html) 对应学科区块增加工具卡片和链接；筹备中的可先标「筹备中」。
3. 同一主题多个页面可放在 `pages/主题名/` 子目录。
4. 文件命名建议英文或拼音小写、连字符：`photosynthesis-lab.html`。

## Git 版本管理

远程仓库：`git@github.com:danielyongye/hanbao-sci-kit.git`

```bash
git status
git diff

git add pages/新页面.html index.html
git commit -m "添加：某某工具页"
git push
```

每次新增或改内容单独提交，方便以后找回某一版。

---

*晗宝科学资源 · hanbao-sci-kit*
