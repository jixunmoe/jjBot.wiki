# 前言
常见问题收录。

## Q: 不兼容 InnoDB 引擎
Q: 部署、启动机器人后报错，和这里的情况一样 [#2](../issues/2)
<br>A: 定位到 `config.yaml`，搜寻关键字 `engine`，将 `InnoDB` 改为 `MyISAM`。

## Q: 我不喜欢 MySQL 想换成 xxSQL
A: 你完全可以手动修改 `mod.d/1.db.js` 改造成兼容你的代码的数据库。

## Q: jj 前缀太囧了，怎么关闭/换成其他的
A: 定位到 `config.yaml`，搜寻关键字 `cmdPrefix` 自己更改。

## Q: 我想写插件
A: 看底部或右侧导航

## Q: 后台登录密码是多少! 怎么改掉!
A: 定位到 `config.yaml`，搜寻关键字 `web`、`auth`，格式为：
```yaml
web:
    auth:
      '用户名': '登陆密码'
```
如果有需求的话以后可以改成哈希后的密码 :3