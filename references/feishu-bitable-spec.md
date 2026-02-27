# 飞书多维表格 - API 调用规范

本文件定义了将产业链 JSON 数据写入飞书多维表格的完整规范。在 STEP 5 执行前，请加载本文件。

---

## 认证流程

### 获取 tenant_access_token

```bash
# 通过环境变量读取飞书应用凭证
FEISHU_APP_ID="${FEISHU_APP_ID}"
FEISHU_APP_SECRET="${FEISHU_APP_SECRET}"
```

```javascript
// Node.js 获取 token
const tokenRes = await fetch('https://open.feishu.cn/open-apis/auth/v3/tenant_access_token/internal', {
  method: 'POST',
  headers: { 'Content-Type': 'application/json' },
  body: JSON.stringify({
    app_id: process.env.FEISHU_APP_ID,
    app_secret: process.env.FEISHU_APP_SECRET
  })
});
const { tenant_access_token } = await tokenRes.json();
```

**注意**：Token 有效期 2 小时（7200 秒），整个流程通常几分钟内完成，无需刷新。

---

## 多维表格创建流程

### 第一步：创建多维表格 App

```javascript
const createAppRes = await fetch('https://open.feishu.cn/open-apis/bitable/v1/apps', {
  method: 'POST',
  headers: {
    'Authorization': `Bearer ${tenant_access_token}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    name: `${chainName}全景图谱`  // 如 "半导体产业链全景图谱"
  })
});
const { data: { app } } = await createAppRes.json();
const appToken = app.app_token;
const appUrl = app.url;  // 多维表格访问链接，最终返回给用户
```

### 第二步：创建数据表 + 字段定义

```javascript
const createTableRes = await fetch(`https://open.feishu.cn/open-apis/bitable/v1/apps/${appToken}/tables`, {
  method: 'POST',
  headers: {
    'Authorization': `Bearer ${tenant_access_token}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    table: {
      name: '产业链公司数据',
      default_view_name: '全部公司',
      fields: [
        {
          field_name: '公司名称',
          field_type: 1  // 多行文本
        },
        {
          field_name: '产业环节',
          field_type: 3, // 单选
          property: {
            options: [
              { name: '上游', color: 0 },   // 蓝色系
              { name: '中游', color: 1 },   // 青色系
              { name: '下游', color: 2 }    // 橙色系
            ]
          }
        },
        {
          field_name: '子环节',
          field_type: 3, // 单选（选项动态生成）
          property: {
            options: []  // 从 JSON 数据中提取所有子环节名称动态填充
          }
        },
        {
          field_name: '细分领域',
          field_type: 3, // 单选（选项动态生成）
          property: {
            options: []  // 从 JSON 数据中提取所有子-子环节名称动态填充
          }
        },
        {
          field_name: '领域概述',
          field_type: 1  // 多行文本
        },
        {
          field_name: '产业链',
          field_type: 1  // 多行文本
        }
      ]
    }
  })
});
const { data: { table_id: tableId } } = await createTableRes.json();
```

### 字段说明

| 字段名 | 类型 | 说明 | 数据来源 |
|--------|------|------|----------|
| 公司名称 | 多行文本(1) | 代表公司名称 | `子-子环节.代表公司[i]` |
| 产业环节 | 单选(3) | 上游/中游/下游 | 根据 `环节.layer` 映射 |
| 子环节 | 单选(3) | 如"芯片设计" | `子环节.子环节名称` |
| 细分领域 | 单选(3) | 如"GPU设计" | `子-子环节.子-子环节名称` |
| 领域概述 | 多行文本(1) | 该细分领域描述 | `子-子环节.环节概述` |
| 产业链 | 多行文本(1) | 产业链名称 | `data.产业链` |

---

## 数据转换逻辑

### JSON 展平算法

将嵌套的产业链 JSON 展平为一维记录数组，每家公司一条记录：

```javascript
/**
 * 将产业链 JSON 展平为飞书多维表格记录
 * @param {Object} data - STEP 2 生成的产业链 JSON
 * @returns {Array} 扁平化的记录数组
 */
function flattenChainData(data) {
  const records = [];
  const chainName = data['产业链'];

  for (const section of data['环节']) {
    // 映射产业环节名称（去掉前缀，只保留"上游/中游/下游"）
    const layer = section.layer || 'upstream';
    const layerName = {
      upstream: '上游',
      midstream: '中游',
      downstream: '下游'
    }[layer] || '上游';

    for (const sub of section['子环节'] || []) {
      const subName = sub['子环节名称'];

      for (const subSub of sub['子-子环节'] || []) {
        const subSubName = subSub['子-子环节名称'];
        const description = subSub['环节概述'] || '';

        for (const company of subSub['代表公司'] || []) {
          records.push({
            fields: {
              '公司名称': company,
              '产业环节': layerName,
              '子环节': subName,
              '细分领域': subSubName,
              '领域概述': description,
              '产业链': chainName
            }
          });
        }
      }
    }
  }

  return records;
}
```

### 单选字段选项动态生成

创建数据表时，`子环节` 和 `细分领域` 的选项需要从 JSON 数据中动态提取：

```javascript
/**
 * 从 JSON 数据中提取所有唯一的子环节和细分领域名称
 */
function extractOptions(data) {
  const subSections = new Set();
  const subSubSections = new Set();

  for (const section of data['环节']) {
    for (const sub of section['子环节'] || []) {
      subSections.add(sub['子环节名称']);
      for (const subSub of sub['子-子环节'] || []) {
        subSubSections.add(subSub['子-子环节名称']);
      }
    }
  }

  return {
    subSectionOptions: [...subSections].map((name, i) => ({ name, color: i % 54 })),
    subSubSectionOptions: [...subSubSections].map((name, i) => ({ name, color: i % 54 }))
  };
}
```

**注意**：飞书单选字段支持 54 种颜色（0-53），循环使用即可。

---

## 批量写入记录

### 分批策略

飞书 API 限制每次最多插入 500 条记录（官方建议值），实现分批写入：

```javascript
/**
 * 分批写入记录到飞书多维表格
 * @param {string} appToken - 多维表格 App Token
 * @param {string} tableId - 数据表 ID
 * @param {Array} records - 展平后的记录数组
 * @param {string} token - tenant_access_token
 */
async function batchInsertRecords(appToken, tableId, records, token) {
  const BATCH_SIZE = 500;
  let inserted = 0;

  for (let i = 0; i < records.length; i += BATCH_SIZE) {
    const batch = records.slice(i, i + BATCH_SIZE);

    const res = await fetch(
      `https://open.feishu.cn/open-apis/bitable/v1/apps/${appToken}/tables/${tableId}/records/batch_create`,
      {
        method: 'POST',
        headers: {
          'Authorization': `Bearer ${token}`,
          'Content-Type': 'application/json'
        },
        body: JSON.stringify({ records: batch })
      }
    );

    const result = await res.json();
    if (result.code !== 0) {
      throw new Error(`飞书 API 错误: ${result.msg} (code: ${result.code})`);
    }

    inserted += batch.length;
    console.log(`已写入 ${inserted}/${records.length} 条记录`);

    // 避免频率限制，每批次间隔 200ms
    if (i + BATCH_SIZE < records.length) {
      await new Promise(resolve => setTimeout(resolve, 200));
    }
  }

  return inserted;
}
```

---

## 完整 STEP 5 执行脚本模板

将以下脚本作为 STEP 5 的执行模板，替换占位符后通过 Bash 工具运行：

```javascript
// ============ STEP 5: 飞书多维表格创建 ============
// 占位符说明：
//   ${CHAIN_DATA_JSON} — STEP 2 生成的 JSON 数据（字符串化）
//   ${CHAIN_NAME}      — 产业链名称（如"半导体产业链"）

const DATA = ${CHAIN_DATA_JSON};
const CHAIN_NAME = '${CHAIN_NAME}';

async function main() {
  // 1. 获取 Token
  const appId = process.env.FEISHU_APP_ID;
  const appSecret = process.env.FEISHU_APP_SECRET;

  if (!appId || !appSecret) {
    console.error('错误：请设置环境变量 FEISHU_APP_ID 和 FEISHU_APP_SECRET');
    process.exit(1);
  }

  const tokenRes = await fetch('https://open.feishu.cn/open-apis/auth/v3/tenant_access_token/internal', {
    method: 'POST',
    headers: { 'Content-Type': 'application/json' },
    body: JSON.stringify({ app_id: appId, app_secret: appSecret })
  });
  const { tenant_access_token: token } = await tokenRes.json();
  console.log('Token 获取成功');

  // 2. 提取选项
  const { subSectionOptions, subSubSectionOptions } = extractOptions(DATA);

  // 3. 创建多维表格
  const createAppRes = await fetch('https://open.feishu.cn/open-apis/bitable/v1/apps', {
    method: 'POST',
    headers: { 'Authorization': `Bearer ${token}`, 'Content-Type': 'application/json' },
    body: JSON.stringify({ name: `${CHAIN_NAME}全景图谱` })
  });
  const appResult = await createAppRes.json();
  if (appResult.code !== 0) throw new Error(`创建多维表格失败: ${appResult.msg}`);
  const appToken = appResult.data.app.app_token;
  const appUrl = appResult.data.app.url;
  console.log(`多维表格已创建: ${appUrl}`);

  // 4. 创建数据表
  const createTableRes = await fetch(`https://open.feishu.cn/open-apis/bitable/v1/apps/${appToken}/tables`, {
    method: 'POST',
    headers: { 'Authorization': `Bearer ${token}`, 'Content-Type': 'application/json' },
    body: JSON.stringify({
      table: {
        name: '产业链公司数据',
        default_view_name: '全部公司',
        fields: [
          { field_name: '公司名称', field_type: 1 },
          { field_name: '产业环节', field_type: 3, property: { options: [{ name: '上游', color: 0 }, { name: '中游', color: 1 }, { name: '下游', color: 2 }] } },
          { field_name: '子环节', field_type: 3, property: { options: subSectionOptions } },
          { field_name: '细分领域', field_type: 3, property: { options: subSubSectionOptions } },
          { field_name: '领域概述', field_type: 1 },
          { field_name: '产业链', field_type: 1 }
        ]
      }
    })
  });
  const tableResult = await createTableRes.json();
  if (tableResult.code !== 0) throw new Error(`创建数据表失败: ${tableResult.msg}`);
  const tableId = tableResult.data.table_id;
  console.log(`数据表已创建: ${tableId}`);

  // 5. 展平数据 + 批量写入
  const records = flattenChainData(DATA);
  console.log(`共 ${records.length} 条记录待写入...`);
  const inserted = await batchInsertRecords(appToken, tableId, records, token);

  // 6. 输出结果
  console.log('===== 飞书多维表格创建完成 =====');
  console.log(`URL: ${appUrl}`);
  console.log(`记录数: ${inserted}`);
}

// --- 工具函数 ---

function extractOptions(data) {
  const subSections = new Set();
  const subSubSections = new Set();
  for (const section of data['环节']) {
    for (const sub of section['子环节'] || []) {
      subSections.add(sub['子环节名称']);
      for (const subSub of sub['子-子环节'] || []) {
        subSubSections.add(subSub['子-子环节名称']);
      }
    }
  }
  return {
    subSectionOptions: [...subSections].map((name, i) => ({ name, color: i % 54 })),
    subSubSectionOptions: [...subSubSections].map((name, i) => ({ name, color: i % 54 }))
  };
}

function flattenChainData(data) {
  const records = [];
  const chainName = data['产业链'];
  for (const section of data['环节']) {
    const layer = section.layer || 'upstream';
    const layerName = { upstream: '上游', midstream: '中游', downstream: '下游' }[layer] || '上游';
    for (const sub of section['子环节'] || []) {
      const subName = sub['子环节名称'];
      for (const subSub of sub['子-子环节'] || []) {
        const subSubName = subSub['子-子环节名称'];
        const description = subSub['环节概述'] || '';
        for (const company of subSub['代表公司'] || []) {
          records.push({ fields: { '公司名称': company, '产业环节': layerName, '子环节': subName, '细分领域': subSubName, '领域概述': description, '产业链': chainName } });
        }
      }
    }
  }
  return records;
}

async function batchInsertRecords(appToken, tableId, records, token) {
  const BATCH_SIZE = 500;
  let inserted = 0;
  for (let i = 0; i < records.length; i += BATCH_SIZE) {
    const batch = records.slice(i, i + BATCH_SIZE);
    const res = await fetch(`https://open.feishu.cn/open-apis/bitable/v1/apps/${appToken}/tables/${tableId}/records/batch_create`, {
      method: 'POST',
      headers: { 'Authorization': `Bearer ${token}`, 'Content-Type': 'application/json' },
      body: JSON.stringify({ records: batch })
    });
    const result = await res.json();
    if (result.code !== 0) throw new Error(`写入失败: ${result.msg}`);
    inserted += batch.length;
    console.log(`已写入 ${inserted}/${records.length} 条记录`);
    if (i + BATCH_SIZE < records.length) await new Promise(r => setTimeout(r, 200));
  }
  return inserted;
}

main().catch(err => { console.error('执行失败:', err.message); process.exit(1); });
```

---

## 所需飞书应用权限

在飞书开放平台的自建应用中，需要开启以下权限：

| 权限 | 说明 |
|------|------|
| `bitable:app` | 读写多维表格（必需） |

---

## API 频率限制

| 接口 | 限制 |
|------|------|
| 创建多维表格 | 5 QPS |
| 创建数据表 | 10 QPS |
| 批量写入记录 | 10 QPS，每次 ≤ 500 条 |

脚本中已内置 200ms 间隔，正常不会触发限流。
