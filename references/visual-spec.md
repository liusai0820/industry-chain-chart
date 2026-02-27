# 产业链图谱 - HTML/CSS 渲染规范

本文件定义了将产业链 JSON 渲染为独立 HTML 文件的完整视觉规范。在 STEP 3 渲染 HTML 前，请加载本文件。

---

## HTML 模板结构

以下是完整的 HTML 模板。将 `{{JSON_DATA}}` 替换为 STEP 2 生成的 JSON 数据。

```html
<!DOCTYPE html>
<html lang="zh-CN">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=1500">
  <title>{{CHAIN_NAME}}全景图谱</title>
  <style>
    /* === 基础重置 === */
    * { margin: 0; padding: 0; box-sizing: border-box; }

    body {
      font-family: -apple-system, BlinkMacSystemFont, "Segoe UI", Roboto,
                   "Helvetica Neue", "PingFang SC", "Microsoft YaHei", sans-serif;
      background-color: #f8f7f4;
      color: #1a1a1a;
      -webkit-font-smoothing: antialiased;
      -moz-osx-font-smoothing: grayscale;
    }

    /* === 外层容器 === */
    .page-wrapper {
      width: 1400px;
      margin: 0 auto;
      padding: 60px 40px 60px 40px;
      position: relative;
    }

    /* === 标题区 === */
    .chart-title {
      text-align: center;
      font-size: 40px;
      font-weight: 800;
      color: #1e293b;
      margin-bottom: 8px;
      letter-spacing: 3px;
    }
    .chart-subtitle {
      text-align: center;
      font-size: 14px;
      color: #94a3b8;
      margin-bottom: 36px;
      letter-spacing: 6px;
      text-transform: uppercase;
    }

    /* === 右上角品牌 === */
    .top-logo {
      position: absolute;
      top: 24px;
      right: 40px;
      display: flex;
      align-items: center;
      gap: 8px;
    }
    .top-logo .icon {
      width: 22px;
      height: 22px;
      background: linear-gradient(135deg, #4f46e5, #7c3aed);
      border-radius: 6px;
      display: flex;
      align-items: center;
      justify-content: center;
    }
    .top-logo .icon svg {
      width: 13px;
      height: 13px;
      color: white;
    }
    .top-logo .text {
      font-size: 13px;
      font-weight: 600;
      color: #64748b;
      letter-spacing: 0.5px;
    }

    /* === 底部品牌 === */
    .footer {
      text-align: center;
      margin-top: 36px;
      padding-top: 20px;
      border-top: 1px solid #e2e0dc;
      font-size: 13px;
      color: #94a3b8;
      font-weight: 400;
      letter-spacing: 0.5px;
    }
    .footer .brand { color: #475569; font-weight: 600; }
    .footer .sep { margin: 0 8px; color: #cbd5e1; }
    .footer .url { font-family: "SF Mono", Monaco, "Cascadia Code", monospace; font-size: 12px; color: #64748b; }

    /* === 流向指示器（上游→中游→下游） === */
    .flow-indicator {
      text-align: center;
      padding: 10px 0;
      color: #cbd5e1;
      font-size: 18px;
      letter-spacing: 8px;
    }

    /* === 主要环节卡片 === */
    .main-section {
      margin-bottom: 0;
      border-radius: 12px;
      overflow: hidden;
      box-shadow: 0 1px 3px rgba(0,0,0,0.04), 0 4px 16px rgba(0,0,0,0.06);
      border: 1px solid rgba(0,0,0,0.06);
    }
    .main-section-header {
      padding: 16px 28px;
      font-size: 18px;
      font-weight: 700;
      color: white;
      letter-spacing: 1.5px;
      display: flex;
      align-items: center;
      gap: 10px;
    }
    .main-section-header .layer-tag {
      font-size: 11px;
      font-weight: 500;
      padding: 2px 8px;
      border-radius: 4px;
      background: rgba(255,255,255,0.2);
      letter-spacing: 2px;
    }
    .main-section-body {
      display: grid;
      gap: 14px;
      padding: 16px;
      background: #ffffff;
      align-items: stretch;
    }

    /* === 配色方案 === */

    /* 上游 - 靛蓝 */
    .section-upstream { border-color: #4338ca; }
    .section-upstream .main-section-header { background: linear-gradient(135deg, #3730a3, #4f46e5); }
    .section-upstream .sub-section-header { background: #4f46e5; }
    .section-upstream .sub-sub-title .dot { background: #6366f1; }
    .section-upstream .company-tag { color: #6366f1; }

    /* 中游 - 青色 */
    .section-midstream { border-color: #0f766e; }
    .section-midstream .main-section-header { background: linear-gradient(135deg, #115e59, #0d9488); }
    .section-midstream .sub-section-header { background: #0f766e; }
    .section-midstream .sub-sub-title .dot { background: #14b8a6; }
    .section-midstream .company-tag { color: #0d9488; }

    /* 下游 - 琥珀 */
    .section-downstream { border-color: #b45309; }
    .section-downstream .main-section-header { background: linear-gradient(135deg, #92400e, #d97706); }
    .section-downstream .sub-section-header { background: #b45309; }
    .section-downstream .sub-sub-title .dot { background: #f59e0b; }
    .section-downstream .company-tag { color: #b45309; }

    /* === 子环节列 === */
    .sub-section {
      display: flex;
      flex-direction: column;
      min-height: 100px;
    }
    .sub-section-header {
      text-align: center;
      padding: 10px 12px;
      font-size: 14px;
      font-weight: 600;
      color: white;
      border-radius: 8px 8px 0 0;
      letter-spacing: 0.5px;
    }
    .sub-section-body {
      flex-grow: 1;
      padding: 10px;
      background: #fefefe;
      border: 1px solid #eee;
      border-top: none;
      border-radius: 0 0 8px 8px;
    }

    /* === 子-子环节 === */
    .sub-sub-section {
      padding-bottom: 8px;
      margin-bottom: 8px;
      border-bottom: 1px solid #f1f1ef;
    }
    .sub-sub-section:last-child {
      border-bottom: none;
      margin-bottom: 0;
      padding-bottom: 0;
    }
    .sub-sub-title {
      font-size: 13px;
      font-weight: 700;
      color: #1e293b;
      margin-bottom: 5px;
      display: flex;
      align-items: center;
    }
    .sub-sub-title .dot {
      display: inline-block;
      width: 7px;
      height: 7px;
      border-radius: 50%;
      margin-right: 8px;
      flex-shrink: 0;
    }

    /* === 公司标签 === */
    .company-list {
      padding-left: 15px;
      display: flex;
      flex-wrap: wrap;
      gap: 3px 4px;
    }
    .company-tag {
      font-size: 11.5px;
      line-height: 1.7;
      white-space: nowrap;
      font-weight: 500;
    }
    /* 公司之间用 · 分隔 */
    .company-tag:not(:last-child)::after {
      content: "·";
      margin-left: 4px;
      color: #d1d5db;
      font-weight: 300;
    }
  </style>
</head>
<body>
  <div class="page-wrapper">

    <!-- 右上角 Logo -->
    <div class="top-logo">
      <div class="icon">
        <svg fill="none" stroke="currentColor" viewBox="0 0 24 24" stroke-width="2.5">
          <path stroke-linecap="round" stroke-linejoin="round"
                d="M13.828 10.172a4 4 0 00-5.656 0l-4 4a4 4 0 105.656 5.656l1.102-1.101M10.172 13.828a4 4 0 005.656 0l4-4a4 4 0 00-5.656-5.656l-1.1 1.1" />
        </svg>
      </div>
      <span class="text">Created by lius</span>
    </div>

    <!-- 标题 -->
    <h1 class="chart-title">{{CHART_TITLE}}</h1>
    <div class="chart-subtitle">{{CHART_SUBTITLE}}</div>

    <!-- 图谱内容（由 JS 动态生成） -->
    <main id="chart-content"></main>

    <!-- 底部品牌 -->
    <div class="footer">
      Created by <span class="brand">lius</span><span class="sep">|</span><span class="url">github.com/liusai0820</span>
    </div>

  </div>

  <script>
    // ============ 数据注入点 ============
    const DATA = {{JSON_DATA}};
    // ====================================

    /**
     * 根据环节名称推断层级（upstream/midstream/downstream）
     */
    function getLayer(section) {
      if (section.layer) return section.layer;
      const name = section['环节名称'] || '';
      if (name.includes('上游')) return 'upstream';
      if (name.includes('中游')) return 'midstream';
      if (name.includes('下游')) return 'downstream';
      return 'default';
    }

    /**
     * 计算最优网格列数，避免最后一行只有一个孤立项
     */
    function getOptimalCols(n) {
      if (n <= 1) return 1;
      if (n <= 5) return n;
      if (n % 4 !== 1) return 4;
      if (n % 3 !== 1) return 3;
      return 4;
    }

    /**
     * 渲染整个图谱
     */
    function render() {
      const container = document.getElementById('chart-content');
      const sections = DATA['环节'] || [];

      sections.forEach((section, idx) => {
        const layer = getLayer(section);
        const subs = section['子环节'] || [];
        const cols = getOptimalCols(subs.length);

        // 流向指示器（上游→中游→下游之间）
        if (idx > 0) {
          const flow = document.createElement('div');
          flow.className = 'flow-indicator';
          flow.textContent = '▼';
          container.appendChild(flow);
        }

        // 主要环节容器
        const sectionEl = document.createElement('section');
        sectionEl.className = `main-section section-${layer}`;

        // 主要环节标题
        const headerEl = document.createElement('div');
        headerEl.className = 'main-section-header';
        headerEl.textContent = section['环节名称'];
        sectionEl.appendChild(headerEl);

        // 网格容器
        const bodyEl = document.createElement('div');
        bodyEl.className = 'main-section-body';
        bodyEl.style.gridTemplateColumns = `repeat(${cols}, 1fr)`;

        subs.forEach(sub => {
          const subEl = document.createElement('div');
          subEl.className = 'sub-section';

          // 子环节标题
          const subHeader = document.createElement('div');
          subHeader.className = 'sub-section-header';
          subHeader.textContent = sub['子环节名称'];
          subEl.appendChild(subHeader);

          // 子环节内容
          const subBody = document.createElement('div');
          subBody.className = 'sub-section-body';

          const subSubs = sub['子-子环节'] || [];
          subSubs.forEach(subSub => {
            const entryEl = document.createElement('div');
            entryEl.className = 'sub-sub-section';

            // 子-子环节标题
            const titleEl = document.createElement('div');
            titleEl.className = 'sub-sub-title';
            titleEl.innerHTML = '<span class="dot"></span>' + (subSub['子-子环节名称'] || '');
            entryEl.appendChild(titleEl);

            // 公司列表
            const companies = subSub['代表公司'] || [];
            if (companies.length > 0) {
              const listEl = document.createElement('div');
              listEl.className = 'company-list';
              companies.forEach(name => {
                const tag = document.createElement('span');
                tag.className = 'company-tag';
                tag.textContent = name;
                listEl.appendChild(tag);
              });
              entryEl.appendChild(listEl);
            }

            subBody.appendChild(entryEl);
          });

          subEl.appendChild(subBody);
          bodyEl.appendChild(subEl);
        });

        sectionEl.appendChild(bodyEl);
        container.appendChild(sectionEl);
      });
    }

    render();
  </script>
</body>
</html>
```

---

## 设计规范速查

| 属性 | 值 | 说明 |
|------|----|------|
| 页面宽度 | 1400px | 固定宽度，适配截图 |
| 背景色 | #f8f7f4 | 米白色，高级感 |
| 上游主色 | #4f46e5（靛蓝） | 渐变 #3730a3 → #4f46e5 |
| 中游主色 | #0f766e（青色） | 渐变 #115e59 → #0d9488 |
| 下游主色 | #b45309（琥珀） | 渐变 #92400e → #d97706 |
| 标题字号 | 40px / 800 weight | 大标题，居中 |
| 英文副标题 | 14px uppercase | 灰色，letter-spacing 6px |
| 子环节标题 | 14px / 600 weight | 白字深色块 |
| 子-子环节标题 | 13px / 700 weight | 深灰文字 + 彩色圆点 |
| 公司标签 | 11.5px / 500 weight | 按环节配色，· 分隔 |
| 卡片圆角 | 12px / 8px | 外层/内层 |
| 卡片阴影 | 双层阴影 | 0 1px 3px + 0 4px 16px |
| 流向指示 | ▼ 符号 | 环节之间的视觉连接 |

---

## 使用方式

在 STEP 3 中，你需要：

1. 将上面的 HTML 模板复制为字符串
2. 将 `{{CHART_TITLE}}` 替换为图谱标题（如"半导体产业链全景图谱"）
3. 将 `{{CHART_SUBTITLE}}` 替换为英文副标题（如"SEMICONDUCTOR INDUSTRY CHAIN"）
4. 将 `{{JSON_DATA}}` 替换为 STEP 2 生成的 JSON 数据（直接内联为 JS 对象）
5. 使用 Write 工具写入 `~/Desktop/{产业链名称}全景图谱.html`

### 副标题生成规则

根据产业链名称自动生成英文副标题：
- "人工智能产业链" → "ARTIFICIAL INTELLIGENCE INDUSTRY CHAIN"
- "半导体产业链" → "SEMICONDUCTOR INDUSTRY CHAIN"
- "新能源汽车产业链" → "NEW ENERGY VEHICLE INDUSTRY CHAIN"

副标题必须全大写，用 letter-spacing 展开。

### 注意事项

- `{{JSON_DATA}}` 直接是 JS 对象字面量，不需要 JSON.parse
- 确保 JSON 中的特殊字符（如 `</script>`）被正确转义
- 标题逻辑：如果产业链名称已包含"产业链"三字，标题为 `{name}全景图谱`；否则为 `{name}产业链全景图谱`
