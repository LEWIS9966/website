# 企业展示网站

一个现代化的企业展示型网站，用于对外展示公司产品、企业背景及联系方式。

## 功能特性

- ✅ 响应式设计，支持PC端、平板和手机端
- ✅ 简洁专业的UI设计
- ✅ 产品展示页面，支持网格布局
- ✅ 公司简介页面，包含发展历程、团队介绍等
- ✅ 联系表单，支持数据提交和验证
- ✅ 后端API，数据存储到SQLite数据库
- ✅ 前端表单验证
- ✅ 数据库查询功能（支持按时间、联系方式、关键词查询）

## 项目结构

```
company_website/
├── app.py                 # Flask应用主文件
├── templates/             # HTML模板
│   ├── base.html         # 基础模板
│   ├── index.html        # 首页
│   ├── about.html        # 公司简介
│   ├── contact.html      # 联系我们
│   └── products.html     # 产品中心
├── static/               # 静态资源
│   ├── css/
│   │   └── style.css     # 样式文件
│   ├── js/
│   │   ├── main.js       # 主JavaScript文件
│   │   └── contact.js    # 联系表单处理
│   └── images/           # 图片资源（需自行添加）
├── contacts.db           # SQLite数据库（运行后自动生成）
└── requirements_website.txt  # Python依赖
```

## 安装与运行

### 1. 安装依赖

```bash
pip install -r requirements_website.txt
```

### 2. 运行应用

```bash
cd company_website
python app.py
```

### 3. 访问网站

打开浏览器访问：http://localhost:5000

## 数据库

网站使用SQLite数据库存储联系表单数据。数据库文件 `contacts.db` 会在首次运行时自动创建。

### 数据模型

- `id`: 主键
- `name`: 客户称呼
- `gender`: 性别（男/女/其他）
- `phone`: 手机号
- `email`: 邮箱
- `requirements`: 具体需求
- `submit_time`: 提交时间

### 查询API

访问 `/api/contacts` 可以查询所有联系表单数据，支持以下查询参数：

- `page`: 页码（默认1）
- `per_page`: 每页数量（默认20）
- `search`: 搜索关键词（支持姓名、手机、邮箱、需求内容）
- `sort_by`: 排序字段（submit_time或name）

示例：
```
GET /api/contacts?page=1&per_page=10&search=张&sort_by=submit_time
```

## 页面说明

### 首页
- 公司主营业务展示
- 产品展示区域
- 公司亮点统计

### 产品中心
- 产品列表展示
- 产品详情和特点
- 咨询按钮

### 公司简介
- 公司概述
- 发展历程时间线
- 核心团队介绍
- 价值观与使命
- 荣誉资质

### 联系我们
- 联系方式展示
- 联系表单
- 表单验证
- 提交成功提示

## 自定义配置

### 修改公司信息

1. 编辑 `templates/base.html` 修改页脚信息
2. 编辑 `templates/index.html` 修改主页内容
3. 编辑 `templates/about.html` 修改公司简介
4. 编辑 `templates/contact.html` 修改联系方式

### 修改颜色主题

编辑 `static/css/style.css` 中的 CSS 变量：

```css
:root {
    --primary-color: #2563eb;    /* 主色调 */
    --primary-dark: #1e40af;     /* 主色调深色 */
    --secondary-color: #64748b;  /* 次要颜色 */
    /* ... 其他颜色变量 */
}
```

### 添加产品图片

将产品图片放入 `static/images/` 目录，命名为：
- `product1.jpg`
- `product2.jpg`
- `product3.jpg`
- `product4.jpg`

### 添加团队照片

将团队照片放入 `static/images/` 目录，命名为：
- `team1.jpg`
- `team2.jpg`
- `team3.jpg`

### 添加二维码

将微信公众号二维码放入 `static/images/` 目录，命名为 `qrcode.png`

## 部署说明

### 生产环境配置

1. 修改 `app.py` 中的 `SECRET_KEY`
2. 将 `debug=True` 改为 `debug=False`
3. 使用生产级WSGI服务器（如Gunicorn）
4. 配置反向代理（如Nginx）

### 使用MySQL数据库

如需使用MySQL，修改 `app.py` 中的数据库配置：

```python
app.config['SQLALCHEMY_DATABASE_URI'] = 'mysql+pymysql://user:password@localhost/dbname'
```

并安装MySQL驱动：
```bash
pip install pymysql
```

## 浏览器支持

- Chrome (最新版)
- Firefox (最新版)
- Safari (最新版)
- Edge (最新版)
- 移动端浏览器

## 许可证

MIT License

## 联系方式

如有问题或建议，请联系开发团队。

