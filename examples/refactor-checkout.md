# 重构示例 · 一条运费规则只维护一次

这是一个 JavaScript 示例项目。预览和提交订单用同一套定价规则。一次调整免运门槛，开发者要在预览里改 `total >= 9900`，还得去提交代码里找反向判断 `total < 9900`。漏改一处，用户可能在下单时看到不同的金额。

## 先讨论哪种改法值得做

| 方案 | 下次改门槛时 | 代价 |
| --- | --- | --- |
| 提交直接调用现有 `preview(cart)` | 只改 `src/quotes.js` | 提交依赖预览现有的金额对象 |
| 抽出独立的计价模块 | 只改新模块 | 增加一个文件，原来的预览入口只剩转发 |
| 每种配送方式建立一个策略 | 找到普通配送对应的策略 | 需要维护策略选择与调用方式 |

示例里 `preview` 只读取购物车，同步返回 `{ total, shipping }`。它不访问界面、不读取账户，也不写入订单。直接复用足以消除重复判断。退货虽然也有快递和偏远地区的价格，但由售后独立定价，保持原样。

如果预览还会记录曝光、翻译金额或请求用户确认，直接调用就会让提交多做这些事。遇到这种情况，值得把共同的计价逻辑单独提取，展示与提交各自负责原有副作用。

## 可以交接的计划节选

**保持行为的重构 · v1 · 待审核**

将 `src/orders.js` 的 `submit` 接到 `src/quotes.js` 已导出的 `preview`。保留 `src/index.js` 的公开接口。输入按示例项目的购物车契约，每件单价为非负整数分，件数为正整数。

### AC · 通过原入口验证行为

| 编号 | 操作和输入 | 重构前后都应观察到 |
| --- | --- | --- |
| AC1 | 普通配送，商品小计 9899 分，本地 | 预览运费 600 分，提交保存 10499 分 |
| AC2 | 普通配送，商品小计 9900 分，偏远 | 免基础运费，仍收 400 分附加费，提交保存 10300 分 |
| AC3 | 停用账户提交空车 | 优先返回 `ACCOUNT_DISABLED`，不保存也不通知 |
| AC4 | 启用账户提交有效订单 | 保存成功后才通知，通知完成后返回原回执。保存失败不通知，通知失败不重复保存 |

在 `test/quotes.test.js` 和 `test/orders.test.js` 复用相邻用例，补足缺少的场景。下面是 AC2 的特征测试，放在 `test/orders.test.js`，将现有的 `submit` 导入扩展为 `import { preview, submit } from '../src/index.js'`。用同一份购物车数据先验证预览运费，再检查提交保存的金额。使用固定预期可以发现两个入口恰好一起算错的情况。

```js
test('偏远订单达到普通配送免运门槛后仍收附加费', async () => {
  const cart = { items: [{ cents: 4950, count: 2 }], method: 'standard', remote: true }
  assert.deepEqual(preview(cart), { total: 9900, shipping: 400 })
  const events = []
  const receipt = { id: 'r1' }
  const result = await submit(cart, { id: 'A', active: true }, {
    save: async record => { events.push(record); return receipt },
    publish: async (name, id) => events.push([name, id])
  })
  assert.deepEqual(events, [{ accountId: 'A', amount: 10300 }, ['placed', 'r1']])
  assert.equal(result, receipt)
})
```

### D1 · 两个入口共同使用一处计价定义

检查 `submit` 的校验和保存之间只调用一次 `preview(cart)`。小计、配送分支、免运门槛和偏远附加费只由 `preview` 计算。沿两个入口追踪门槛判断，确认旧的独立分支已经移除。修改普通免运门槛时，生产代码中只需调整 `src/quotes.js`，退货逻辑不受影响。

### 增量 1 · 替换提交中的计价段

先在旧实现上运行局部测试。基线通过后，在 `src/orders.js` 顶部导入 `preview`，删去原有小计与运费分支。完整目标代码如下。

```js
import { preview } from './quotes.js'

export async function submit(cart, account, services) {
  if (!account.active) throw new Error('ACCOUNT_DISABLED')
  if (cart.items.length === 0) throw new Error('EMPTY_CART')

  const { total, shipping } = preview(cart)
  const receipt = await services.save({ accountId: account.id, amount: total + shipping })
  await services.publish('placed', receipt.id)
  return receipt
}
```

在示例项目根目录使用支持 `node:test` 的 Node.js，前后均运行 `node --test test/quotes.test.js test/orders.test.js`。核对 AC1 至 AC4 的结果，再读实际调用方核实 D1。若行为发生偏差，只撤回本次计价替换，保留在旧实现上已通过的特征测试。

全量 `npm test` 由用户在示例项目根目录运行，包含独立的售后用例。
