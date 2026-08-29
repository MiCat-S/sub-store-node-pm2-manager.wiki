# ⚙️ Env 管理

Env 是 Sub-Store 的环境变量，保存在：

```text
<部署目录>/.env
```

文件权限为 `600`，只有 root 可以读取。

## 打开 Env 菜单

```bash
sudo substore env
```

```text
1. 查看当前 Env
2. 修改 Env
3. 新增自定义 Env
4. 删除 Env
5. 恢复默认值
0. 返回
```

## 常用官方变量

| 变量 | 用途 |
| --- | --- |
| `SUB_STORE_BACKEND_API_PORT` | 后端监听端口 |
| `SUB_STORE_BACKEND_API_HOST` | 后端监听地址 |
| `SUB_STORE_DATA_BASE_PATH` | 持久化数据目录 |
| `SUB_STORE_FRONTEND_PATH` | 前端文件目录 |
| `SUB_STORE_BACKEND_MERGE` | 前后端合并运行 |
| `SUB_STORE_FRONTEND_BACKEND_PATH` | 后端路径前缀 |
| `SUB_STORE_CORS_ALLOWED_ORIGINS` | CORS allowlist |
| `SUB_STORE_BACKEND_DEFAULT_PROXY` | 后端默认代理 |
| `SUB_STORE_BACKEND_SYNC_CRON` | 定时同步 |
| `SUB_STORE_MMDB_*` | MMDB 文件与更新设置 |

完整示例：[`.env.example`](https://github.com/MiCat-S/sub-store-node-pm2-manager/blob/main/.env.example)

## 修改前端目录

选择 `SUB_STORE_FRONTEND_PATH`，输入存在 `index.html` 的绝对路径：

```text
/www/wwwroot/sub-store.example.com
```

如果旧部署的后端路径只保存在 PM2 环境，管理器会尝试自动读取并补写到 `.env`。

## 修改数据目录

选择 `SUB_STORE_DATA_BASE_PATH` 后输入新的绝对路径。脚本会询问是否复制旧数据。

不要把数据目录恢复为源码默认的 `.`，因为这依赖当前工作目录，不适合作为稳定的持久化配置。

## 修改失败怎么办

管理器会保存修改前的 `.env`。重启或健康检查失败时会自动恢复旧配置并重新启动。

## 不要使用这些通用变量

Node 版 Sub-Store 不使用下面这些名称：

```text
PORT
HOST
DATA_DIR
```

应使用真实的 `SUB_STORE_*` 变量。
