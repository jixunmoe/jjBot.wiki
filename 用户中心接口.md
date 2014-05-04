# 前言
用户中心本体位于 `plug.d/07.uc.js`。
为方便调用，已集成至事件接口。

## 调用
```js
that.on('uc-get-userByNum', 'QQ 号', function (user) {
	// user: 包含有数据库的各种属性，如果不存在则创建，并标记 newUser 为 true。
});

that.on('uc-get-user', 'uin', function (user) {
	// 首先和上面的数据一样，但是不通过 QQ 号获取 - 会事先请求核心的 API 转换到 QQ 号。
});
```