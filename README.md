# ipagency（旧实现，已停止维护）

2017 年的 Scrapy 代理 IP 池采集项目：抓取西刺 / goubanjia / 66ip / mimvp 的免费代理，存入 MongoDB，
中间件按请求随机取用。

已知问题：

- 依赖 `Scrapy==1.4.0`、`scrapy-redis==0.6.8`，现代 Python 无法安装；
- 含 Python 2 语法（`print`、`reload(sys)`、`urllib2`）；
- 中间件里 `time.sleep()` 阻塞 reactor，且每个请求都查一次 Mongo。

**新的异步实现（FastAPI + httpx + SQLite）见 [proxy-pool](https://github.com/arachno-spider/proxy-pool)**，
本仓库仅作历史参考。
