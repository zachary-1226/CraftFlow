# CraftFlow

CraftFlow 是一个极简且高端的线上手工艺品电商平台，致力于让手工艺人能够快速搭建、经营自己的在线店铺。系统支持全套商品管理、在线支付、订单管理和可视化报表生成。

## 快速开始

要在本地运行此项目，请按以下步骤操作：

### 1. 配置环境变量
复制环境配置模板文件 `.env-template` 为 `.env`：
```bash
copy .env-template .env
```
然后打开 `.env` 并填入相应的私钥和相关配置（例如 Django SECRET_KEY、Stripe 密钥等）。

### 2. 安装项目依赖
建议在 Python 虚拟环境中进行安装：
```bash
python -m venv venv
venv\Scripts\activate

pip install -r requirements/prod/requirements.txt
```

### 3. 启动本地开发服务
在根目录下执行以下命令：
```bash
python shop_manager.py runserver
```
启动完成后，在浏览器中访问 [http://localhost:8000](http://localhost:8000) 即可开始使用。
