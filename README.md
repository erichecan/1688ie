# 1688.ie 旺铺计划

![1688.ie 旺铺计划品牌视觉](assets/readme/1688ie-hero.svg)

> 为爱尔兰华人小生意整合网站、会员积分与线上获客服务。

1688.ie 旺铺计划的品牌站介绍面向爱尔兰华人商家的定制开发服务。仓库包含品牌首页、服务说明、帮助页面和多个行业演示页面。

## 站点内容

- `index.html`：品牌首页
- `help.html`、`flow.html`：帮助与服务流程
- `demos.html`、`sales-demo*.html`：行业销售演示
- `nail-salon*.html`、`nail-owner-demo.html`：美业演示
- `warehouse-demo/`、`local-warehouse-demo/`：仓储演示

## 本地预览

这是一个静态 HTML 站点。可直接在浏览器打开 `index.html`，或使用任意静态文件服务器预览。仓库也包含 Docker 与 Nginx 配置。

## 工程方法

我做复杂系统坚持架构先行：先定边界与契约，再用类型检查、单元测试和 CI 持续验证规则；每一步都可检查，最后由人审阅实际结果。
