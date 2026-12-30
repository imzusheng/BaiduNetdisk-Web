> 历史归档项目：旧域名 `*.zusheng.club`（原图床）已下线，仅保留源码参考。最新项目见 [zusheng.cc](https://zusheng.cc)。

### 这是
* 百度网盘开放 API + Vue3 + Element Plus + express 搭建的百度网盘 web 页面（没广告）
* 本地 nodejs 服务器做代理，不需要服务器和数据库
* 实时下载进度条，可以开始/暂停。支持断点续传，不限制多任务。
* 贴心引导页，第一次用百度 OAuth 还是折腾了一会；用 Authorization Code 方式登录，会玩的可以在 `server/auth.json` 改其他的授权方式
* 众生平等（该限速仍然限速）

### 使用
```bash
cd baidu_netdisk && npm i
npm run serve

cd baidu_netdisk/server && npm i
nodemon index 或 node index
```

占了两个端口: 3101(http), 3102(websocket)

### 功能
- 多任务同时下载（不限制数量）且支持断点续传
- 离线下载
- 文件管理
