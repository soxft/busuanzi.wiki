## 快捷使用

```html
<script defer src="https://busuanzi.9420.ltd/js"></script>
本文总阅读量 <span id="busuanzi_page_pv"></span> 次
本文总访客量 <span id="busuanzi_page_uv"></span> 人
本站总访问量 <span id="busuanzi_site_pv"></span> 次
本站总访客数 <span id="busuanzi_site_uv"></span> 人
```

如使用我部署的 Demo, 直接在站点中引入 `https://busuanzi.9420.ltd/js`

> 相对于原版的不蒜子, 您可以需要修改指定的标签 ID. 如将 `busuanzi_value_page_uv` 修改为 `busuanzi_page_uv`

## 可选参数

| 属性    | 默认值   | 释义    |
| ------ | ------  | ------ |
| data-api | http://127.0.0.1:8080/api | 不蒜子的API地址 |
| pjax | 无 | 是否监听 pjax 变化 |

Ex:

在一些启用了 pjax 技术的网站中, 可以在 js 标签中加入 pjax 属性, 来实现当网站切换页面时自动更新页面计数的效果. 

```html
<script defer pjax src="https://busuanzi.9420.ltd/js"></script>
```

可以使用 data-api 属性, 指定后端API的接口:

```html
<script defer data-api="https://busuanzi.9420.ltd/api" src="https://busuanzi.9420.ltd/js"></script>
```

## 统计方式

对于 page_view 网站访问量, 每访问一次加一.

对于 user_view 访客量, 会通过用户浏览器的 UserAgent 以及用户的IP地址 进行判断.

> 为了防止访客重复统计, 当用户第一次访问网站后, 我们会将一段带有签名的密钥写入浏览器的 localstorage 中, 以此标注用户身份.

## 其他

不同于原版的 不蒜子, 我没有选择使用 jsonp 这种形式. 因为貌似有部分浏览器已经使用了更为严格的同源策略, 所以部分浏览器貌似会出现问题.

我选用的是 通过 POST 请求后端, 同时携带一个 `x-bsz-referer` 请求头 来判断当前网址.

所有信息在后端均使用 MD5 存储
