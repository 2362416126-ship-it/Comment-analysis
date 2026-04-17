# 评论数据分析平台 V1

## 已实现范围
- 账号体系：注册、登录、忘记密码、重置密码、个人信息。
- 任务管理：任务创建、列表、详情、删除。
- 数据导入：CSV/XLSX 上传，一任务一文件，基础格式校验。
- 数据分析：自动清洗、去重、情感分析（本地推理优先，失败降级词典法）、TF-IDF主题词。
- 可视化数据接口：趋势、性别、情感分布、情感得分分布、词云、主题词。
- 导出中心：CSV、XLSX、词云 PNG、PDF 报告（依赖 `reportlab`）。
- 前端：React + MUI + ECharts，包含登录页、任务中心、任务详情页。

## 后端运行
```bash
python manage.py migrate
python manage.py runserver
```

默认使用 SQLite。若要使用 MySQL，请设置环境变量：
- `DB_ENGINE=mysql`
- 并在 `config.py` 中配置连接信息。

## 前端运行
```bash
cd frontend
npm install
npm run dev
```

默认 API 地址为 `http://127.0.0.1:8000/api/v1`。
可通过 `frontend/.env` 覆盖：
```bash
VITE_API_BASE=http://127.0.0.1:8000/api/v1
```

## Celery 说明
- 如果安装并启动 Celery + Redis，会异步执行分析和导出。
- 未安装 Celery 时，项目会自动降级为同步执行（便于本地调试）。

## 测试
```bash
python manage.py test accounts analyzer
```

