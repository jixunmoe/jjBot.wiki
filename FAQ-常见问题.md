# 前言
常见问题收录。

## Q: 不兼容 InnoDB 引擎
Q: 部署、启动机器人后报错，和这里的情况一样 [#2](../issues/2)
<br>A: 定位到 `config.yaml`，搜寻关键字 `engine`，将 `InnoDB` 改为 `MyISAM`。

## Q: 我不喜欢 MySQL 想换成 xxSQL
A: 你完全可以手动修改 `mod.d/1.db.js` 改造成兼容你的代码的数据库。

## Q: jj 前缀太囧了，怎么关闭/换成其他的
A: 请参见 [[配置 - cmdPrefix 选项|配置机器人#cmdprefix]]

## Q: 我想写插件
A: 请拖到页面底部，善用 Wiki 导航。

## Q: 后台登录密码是多少! 怎么改掉!
A: 请参见 [[配置 - web.auth 选项|配置机器人#web]]

## Q: 提示错误 50
A: 
```
Fetch friend list(50): ptWebQQ expired, reboot jjBot without --shareLogin.
```

一般是 ptwebqq 这个值过期或 tx 又改了哈希算法了。