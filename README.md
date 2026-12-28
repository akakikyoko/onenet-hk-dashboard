# OneNET 香港节点 · 设备数据面板

单页静态看板：在浏览器内用 Web Crypto API 现场生成 OneNET token，直接调用 OneNET 香港节点 ThingModel HTTP API，展示**最新属性卡片**与**历史数据折线图**，并定时自动刷新。

页面地址：https://akakikyoko.github.io/onenet-hk-dashboard/

## 功能

- 配置表单：`product_id`、`device_name`、`access_key`（Base64，与平台一致）、`API 端点`（默认 `https://www.onenet.hk.chinamobile.com:2616`）、可选属性 `identifier` 列表、刷新间隔（默认 30 秒）。
- 所有配置只保存在浏览器 `localStorage`，不写入仓库、不上传任何第三方。
- Token：`version=2018-10-31&method=sha256&res=products/{product_id}`，`et` 为过期时间戳；access_key 先 Base64 解码 → HMAC-SHA256(et\nmethod\nres\nversion) → Base64 → URL 编码。过期前自动重算。
- 最新属性：`GET /thingmodel/query-device-property?product_id=&device_name=`
- 历史数据：`GET /thingmodel/query-device-property-history?product_id=&device_name=&identifier=&start_time=&end_time=&limit=`
- 功能点定义（名称/单位）：`GET /thingmodel/query-thing-model?product_id=`
- 折线图：纯 SVG 自绘，无 CDN 依赖，CDN 挂了页面也能用。
- 错误提示：参数缺失、token/鉴权失败、OneNET 业务错误码、CORS/网络失败都会在页面上显示明确中文提示。
- 时间范围：近 1 小时 / 24 小时 / 7 天。

## 关于 CORS

浏览器直连 OneNET HK 需要服务端返回 `Access-Control-Allow-Origin` 并放行 `Authorization` 预检请求。若页面提示「无法访问端点」，把「API 端点」改成你自己的反向代理地址即可，例如：

```
https://your-proxy.example.com/onenet  ->  https://www.onenet.hk.chinamobile.com:2616
```

## 备注

- 用 `https://`（GitHub Pages 本身就是 https）访问页面，否则浏览器不提供 `crypto.subtle`。
- access_key 只存在访问者自己的浏览器里，仓库内不含任何凭据。
