# 给附件预览增加删除入口

这是一个小型 JavaScript 项目的交接示例。下面的路径和符号来自示例项目，使用时由规划模型在目标仓库里重新查证。

## 第一轮 · 确认业务

用户希望有编辑权限的人能在预览区删除当前附件。详情页已有删除入口。两处的确认、取消和失败行为一致，详情页的原有删除入口和预览下载功能继续保留。

## 第二轮 · 讨论技术方案

规划模型从 `src/details.js` 的 `showAttachment(row, services)` 追到 `src/attachments.js` 的 `attachmentActions`。发现顶层对象已有 `onRemove`，但 `preview` 只提供文件名和下载动作。两个入口用的是同一份 `row` 和 `actions`，只差预览区的事件绑定。

建议在 `preview` 上直接绑定 `actions.discard(row)`，见下方 diff。这样能保留既有权限判断和删除顺序。用户确认该接法后，才把这段代码写进计划。

## 第三轮 · 交付计划

下面是可以单独交接的计划内容。假设文档位置为 `docs/plans/preview-delete.md`。

---

# 附件预览删除

新增功能 · v1 · 待审核 · 示例项目 `main@42941a5`，规划前工作区干净。

在 `showAttachment` 返回的 `preview` 中增加删除回调，沿用详情页的删除动作。

## 范围与 AC

| 编号 | 触发条件 | 预期结果 |
| --- | --- | --- |
| AC-1 | 可编辑，点击预览删除并确认 | 以当前文件名确认一次，按当前文件的 key 删除一次，成功后才从列表移除该行 |
| AC-2 | 取消确认，或删除请求失败 | 取消时不发请求。请求失败时交给现有 `notify` 提示。两种情况都保留列表行 |
| AC-3 | 无编辑权限，或使用原有操作 | 无权限时仍只返回 `{ editable: false }`。详情删除与预览下载行为保持不变 |

## 技术决定

`src/details.js` 的 `showAttachment` 在构造返回对象之前已检查 `row` 和 `services.mayEdit(row)`。预览回调在同一分支闭包中取得当前附件。新入口与原入口的唯一差异是调用者分别访问 `details.preview.onRemove()` 和 `details.onRemove()`。

`src/attachments.js` 的 `discard(row)` 已负责确认、删除、更新列表和失败通知。保留它返回的 Promise。预览层无需再查权限、判断文件存在、处理异常或调用底层 `files.delete`。`src/attachments.js` 仅供对照。

## 增量 1 · 绑定预览回调（AC-1 至 AC-3）

在 `src/details.js` 的 `showAttachment` 返回值内，保留顶层 `onRemove`，给 `preview` 增加同样的绑定。

```diff
     onRemove: () => actions.discard(row),
     preview: {
       name: row.name,
+      onRemove: () => actions.discard(row),
       onDownload: () => services.files.download(row.key)
     }
```

在 `test/details.test.js` 复用现有删除用例的输入和事件记录，分别从详情与预览调用。保持原入口的断言，在预览用例中用独立的初始数据执行以下两行。

```js
await details.preview.onRemove()
assert.deepEqual(log, ['Foo', 'foo.pdf', row])
```

若只调用 `details.onRemove()`，即使预览区忘了绑定回调，测试仍然会通过。验收时分别检查以下结果。

- 成功时记录依次为文件名 `Foo`、文件键 `foo.pdf` 和当前 `row` 对象。重复请求或提前移除都会改变记录。
- 取消时只记录确认。请求报错时记录确认、请求和一次原错误通知，不能出现移除动作。
- 复跑无权限用例。预览下载仍把 `row.key` 交给 `services.files.download`。

**Agent 局部验证**　在示例项目根目录使用 Node.js 运行 `node --test test/details.test.js`。该文件覆盖受影响的两个入口，沿用项目的 `node:test` 运行器。以上改动与断言均待实施。

## 交接

没有待定的业务或技术问题。批准 v1 并选定执行方式后，先让现有删除测试也从 `details.preview.onRemove()` 触发，核对当前缺失的回调，再补绑定。

## 全量测试（仅用户运行）

项目根目录执行 `npm test`。示例项目 `package.json` 中该脚本调用 `node --test`，会同时运行无关的主题测试。
