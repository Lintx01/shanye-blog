---
title: "用 TypeScript 写出更可靠的代码"
day: "2026-12-08"
summary: "从一个请求状态的例子出发，聊聊如何利用联合类型和类型收窄，减少代码中容易被忽略的错误。"
topics: ["TypeScript","前端开发"]
cover: "code"
---

## 请求什么时候有数据？

如果分别用三个变量表示加载中、错误和数据，组件就有可能同时显示错误和加载动画。把状态放在同一个联合类型里，能让每个分支需要的信息更清楚。

~~~typescript
type Result<T> =
  | { state: 'loading' }
  | { state: 'error', message: string }
  | { state: 'ready', data: T }

function label(result: Result<string>) {
  switch (result.state) {
    case 'loading': return '加载中'
    case 'error': return result.message
    case 'ready': return result.data
  }
}
~~~

进入 ready 分支后，编译器已经知道 data 存在。下次再增加一个空状态，可以给函数加上明确的 string 返回类型，并开启严格检查，帮助发现遗漏的分支。
