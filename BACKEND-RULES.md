# 可复用规则集 - 后端 Express 项目

## 1. 目录结构规范
```
server/
├── bin/              # 服务入口（www）
├── routes/           # 路由挂载，不写业务逻辑
├── modules/          # 业务逻辑处理（*.module.js）
├── middleware/        # Express 中间件（auth、cors、rate-limit 等）
├── utils/            # 工具函数（logger、const、common 等）
├── db/               # 数据库相关
├── public/           # 静态文件
├── test/             # 测试文件（*.test.js）
└── script/           # 脚本
```

## 2. 路由与逻辑分离模式
- `routes/*.js`：仅挂载路由，不写业务逻辑
- `modules/*.module.js`：所有请求处理逻辑放在这里

## 3. 异步错误处理模式（await-to-js）
```js
const [err, result] = await to(promise)
if (result?.code === 200) { /* success */ }
// 失败返回 null / false，绝不 throw
```

## 4. Logger 模块模式

### 4a. 业务日志（winston + daily rotate）
- 使用 `winston` + `winston-daily-rotate-file`
- 日志目录 `logs/`，按日切割：`%DATE%.log` + `error-%DATE%.log`
- 生产环境只写文件，非生产环境额外输出控制台（带颜色）
- 格式：`YYYY-MM-DD HH:mm:ss [LEVEL] message {meta}`
- 文件保留：普通日志 7天，错误日志 14天，单文件上限 20MB
- 日志前缀规范：统一用 `[模块名]`，如 `[Auth] User logged in`
- 导出方式：CommonJS `module.exports`

### 4b. HTTP 请求日志（Morgan）
- 使用 `morgan` 记录 HTTP 请求日志
- 自定义时间格式 token：`logger.token('custom-date', (req, res) => { ... })`
- 通过 `app.use(logger(...))` 挂载到 Express 中间件
- 独立配置在 `log.config.js` 中，与业务 Logger 解耦

## 5. 数据库规则（node:sqlite）

### 5a. 数据库连接
- 使用 `node:sqlite` 内置模块：`const { DatabaseSync } = require('node:sqlite')`
- 数据库文件路径从配置文件读取
- 初始化时确保父目录存在：`fs.mkdirSync(dataDir, { recursive: true })`
- 启用 WAL 模式：`PRAGMA journal_mode = WAL;`
- 设置超时：`PRAGMA busy_timeout = 5000;`
- 导出单例 `db` 实例供全局使用

### 5b. 表命名规范
- 全小写 + 下划线（snake_case）
- 复数形式（`users`、`companies`、`announcements`、`services`、`orders`）
- 关联表用 `{a}_{b}` 格式

### 5c. 字段命名规范
| 规则 | 示例 |
|------|------|
| 全小写 snake_case | `username`, `openid`, `legal_person` |
| 主键 | `id INTEGER PRIMARY KEY AUTOINCREMENT` |
| 手动主键 | `id TEXT PRIMARY KEY` |
| 外键 | `{table}_id INTEGER NOT NULL REFERENCES {table}(id)` |
| 时间字段 | `created_at` / `updated_at` |
| 时间默认值 | `DEFAULT (datetime('now','localtime'))` |
| 状态字段 | `status TEXT NOT NULL DEFAULT '...'` |
| 金额字段 | `amount INTEGER NOT NULL`（单位：分） |
| JSON 字段 | `services TEXT`（存 JSON 字符串） |

### 5d. 返回字段命名
- API 返回的字段名统一使用 **camelCase**（`outTradeNo`、`createdAt`、`userId`）
- 数据库查询结果如需直接返回，做一层字段映射转换

### 5e. Schema 管理
- 所有建表 SQL 集中在 `schema.js` 的 `TABLES` 对象中
- 通过 `db.exec(sql)` 执行建表
- 种子数据集中在 `seed.js` 中，通过 `db.prepare(sql).run(...)` 插入

### 5f. 数据库备份
- 备份目录：`{dbDir}/backups/`
- 备份文件名：`database_{timestamp}.sqlite`，时间戳格式 `YYYY-MM-DDTHH-MM-SS`
- 备份前执行 WAL checkpoint：`PRAGMA wal_checkpoint(TRUNCATE);`
- 通过 `fs.copyFileSync()` 复制数据库文件完成备份
- 保留数量：默认最多 7 份，通过环境变量 `BACKUP_MAX_FILES` 配置
- 定时备份：使用 `node-cron`，每日 00:00 执行
- 恢复：通过 `fs.copyFileSync(backupPath, dbPath)` 覆盖恢复
- 列出备份：按 mtime 降序排列，返回文件名、路径、大小等信息
- 所有操作包裹 try/catch，日志前缀 `[Backup]`

### 5g. 数据库操作封装（dbUtils）
- 统一封装 `run` / `insert` / `update` / `del` 四个方法
- 所有操作包裹 try/catch，失败时 `logger.logError()` 记录 **SQL 语句**和**参数**
- 参数中长字符串（>100 字符）自动截断：`p.length > 100 ? p.slice(0, 100) + '...' : p`
- `insert` 额外校验 `result.lastInsertRowid`，无返回值时记录错误并 throw
- `update` / `del` 额外检查 `result.changes === 0`，用 `logger.warn` 记录无影响行数的情况
- 所有操作均**重新 throw 错误**，不静默吞掉异常

## 6. 文件权限规则
- 新建/修改文件 → `chmod 777 && chown lhai`
- 新建目录 → `chmod 777 && chown lhai`

## 7. 测试模式（Node.js 原生 + supertest）
- 测试框架：Node.js 内置 `node:test`（`describe` / `it` / `before` / `beforeEach`）
- 断言库：`node:assert`（`assert.equal` / `assert.ok`）
- HTTP 测试：`supertest`，请求 Express app 实例
- 测试文件命名：`*.test.js`
- 组织结构：`describe('产品名 API')` → `describe('接口分组')` → `it('应该...')`
- 认证测试：覆盖无 Token、无效 Token、过期 Token、有效 Token 四种场景
- before 钩子中如需等待服务就绪，可加短延迟：`await new Promise(resolve => setTimeout(resolve, 500))`

## 8. 模块化约定
- 后端：CommonJS（`require` / `module.exports`）
