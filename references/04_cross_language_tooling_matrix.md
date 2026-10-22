# 跨语言排障武器库对接字典 (Cross-Language Tooling)

| 目标技术栈 | 协同专业 Skill | 重点排障方向与武器库 |
| :--- | :--- | :--- |
| **Go 语言 / 微服务** | `go-zero-development` / `golang-base` | Goroutine 泄漏、未捕获 Panic、Data Race 竞态检测 (`go test -race`)、慢查与连接池饱和。 |
| **FastAPI / Python Web** | `python-fastapi` | 事件循环防阻塞检测 (`PYTHONASYNCIODEBUG=1`)、SQLAlchemy 连接泄漏、统一业务异常未拦截。 |
| **Python 爬虫与逆向** | `python-crawler` | 429 频控封禁、TLS/JA3 指纹识别拦截、Playwright 内存膨胀、页面 DOM 结构突变。 |
| **Python 脚本与 CLI** | `python-scripting` | 外部命令挂死 (无超时)、标准退出码异常、流式大文件内存溢出 (OOM 137)。 |
| **PHP / Hyperf** | `hyperf-framework` | Swoole 协程上下文穿透污染、单例静态变量逃逸、长连接失活与队列堆积。 |
| **MySQL 数据库** | `mysql-mastery` | `EXPLAIN` 索引失效分析、`SHOW ENGINE INNODB STATUS` 死锁日志排查。 |
| **Redis 缓存** | `redis-mastery` | `SLOWLOG GET` 慢查询诊断、BigKey 拆分、Lua 脚本原子加锁排障。 |
