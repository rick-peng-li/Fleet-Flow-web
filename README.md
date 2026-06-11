<!-- Git Repository: git@github.com:rick-peng-li/Fleet-Flow-web.git -->

# FleetFlow 运输与物流协同管理系统

FleetFlow 是一个面向运输调度场景的前后端分离项目，覆盖登录鉴权、运输单管理、车辆与司机管理、可视化大盘、实时轨迹追踪、司机门户、通知提醒与签收回传等核心流程。项目采用 React + Vite 构建前端，Node.js + Express 提供后端接口，并通过 Socket.IO 实现实时消息与轨迹模拟。

## 项目定位

- 面向运输调度、仓储协同、司机执行三类业务角色
- 支持 RBAC 角色权限控制，覆盖 Admin、Dispatcher、Warehouse Manager、Driver
- 支持 MongoDB 持久化，并在本地数据库不可用时自动回退到 Mock 数据模式
- 支持 Proof of Delivery 回单上传、轨迹追踪、看板视图与运营分析

## 应用技术与架构

### 前端技术栈

- React 18
- Vite 5
- React Router 6
- Axios
- Tailwind CSS
- Recharts
- Leaflet + React Leaflet
- Socket.IO Client
- Lucide React

### 后端技术栈

- Node.js 18+
- Express 4
- Mongoose
- MongoDB
- JWT
- Multer
- Socket.IO
- bcryptjs
- cors / dotenv / nodemon

### 架构设计

```text
Frontend (React + Vite)
  ├─ layouts：登录壳层、后台壳层
  ├─ routes：路由守卫、角色访问控制
  ├─ context：认证、主题、Socket 全局状态
  ├─ pages：仪表盘、运单、看板、车辆、司机、轨迹、司机门户
  └─ services：按业务模块封装 API 调用

Backend (Express)
  ├─ routes：按业务域拆分接口入口
  ├─ controllers：请求处理与业务编排
  ├─ models：用户、运单、车辆、司机、通知等数据模型
  ├─ middleware：鉴权、权限、错误处理、上传处理
  ├─ services：通知分发、轨迹模拟
  ├─ sockets：实时连接与房间管理
  └─ utils：统一响应、种子数据、Mock DB 能力
```

### 核心架构特性

- 前后端分离：前端通过 `VITE_API_URL` 与后端 REST API 通信
- 统一鉴权：前端通过 Axios 拦截器自动附带 Access Token，并在 401 时尝试刷新 Token
- 角色隔离：前端路由守卫与后端接口权限双层校验
- 实时协同：Socket.IO 用于通知推送、运单追踪房间订阅与轨迹模拟广播
- 数据降级：MongoDB 不可用时自动切换到 Mock 数据，便于演示与本地调试

## 功能模块说明

### 1. 认证与权限模块

- 账号密码登录
- Google 登录与演示模式 Google SSO 模拟
- Access Token / Refresh Token 刷新机制
- 登录后按角色跳转到不同工作台
- 路由级与接口级 RBAC 控制

### 2. 运营分析模块

- KPI 总览：总运单、成功率、延迟数、车辆维修状态
- 图表分析：状态分布、优先级分布、车辆占用、交付趋势
- 为调度与运营管理提供可视化决策依据

### 3. 运单管理模块

- 运单列表查询、筛选、分页与搜索
- 新建运输任务
- 运单详情查看
- 司机与车辆分配
- 运单状态更新
- 评论/讨论区记录协作信息
- 签收回单上传与交付完成

### 4. 调度看板模块

- 以 Kanban 方式展示运单所处阶段
- 支持调度视角快速识别待分配、运输中、已完成等流程状态
- 适合运营团队做进度推进与异常跟踪

### 5. 车辆管理模块

- 车辆资产登记
- 车辆类型、容量、状态与维修状态维护
- 调度车辆资源占用情况可视化

### 6. 司机管理模块

- 司机资料与联系方式查看
- 值班状态切换
- 司机任务分配入口联动

### 7. 实时轨迹模块

- 地图展示运输路线与车辆位置
- 支持加入指定运单的实时追踪房间
- 展示速度、燃油、进度等运行态信息

### 8. 司机工作台模块

- 司机仅查看本人任务
- 查看装载信息、路线、时间线与评论区
- 上报运输状态
- 上传签收回单
- 上报延迟异常

### 9. 通知与消息模块

- 后端按角色或用户推送通知
- 前端右下角 Toast 弹窗即时提醒
- 适用于分配运单、交付完成、延迟预警、维护提醒等事件

## 页面与路由功能

| 路由 | 页面 | 角色 | 功能说明 |
| --- | --- | --- | --- |
| `/login` | 登录页 | 全部 | 账号登录、Google 登录、演示账号快捷进入 |
| `/` | 运营仪表盘 | Admin / Dispatcher / Warehouse Manager | 查看 KPI、交付趋势、状态分布、车辆利用率 |
| `/shipments` | 运单管理 | Admin / Dispatcher / Warehouse Manager | 运单列表、创建、筛选、分配、评论、状态维护 |
| `/kanban` | 调度看板 | Admin / Dispatcher / Warehouse Manager | 按状态查看运单流转与调度进度 |
| `/vehicles` | 车辆管理 | Admin / Dispatcher | 车辆登记、状态维护、维修标记 |
| `/drivers` | 司机管理 | Admin / Dispatcher | 查看司机资源、联系方式与值班状态 |
| `/tracking` | 实时追踪 | Admin / Dispatcher / Warehouse Manager / Driver | 地图轨迹、速度燃油信息、运单追踪 |
| `/driver-portal` | 司机门户 | Driver | 我的任务、状态更新、延迟上报、签收上传 |

## 接口设计

### 统一响应结构

后端统一返回以下结构：

```json
{
  "success": true,
  "message": "Success",
  "data": {}
}
```

失败时返回：

```json
{
  "success": false,
  "message": "Error occurred",
  "errors": null
}
```

### 认证接口 `/api/auth`

| 方法 | 路径 | 功能 |
| --- | --- | --- |
| POST | `/register` | 注册用户或司机账号 |
| POST | `/login` | 登录并获取 Access Token / Refresh Token |
| POST | `/google-login` | Google 登录或演示模式登录 |
| POST | `/logout` | 退出登录 |
| POST | `/refresh` | 刷新 Access Token |
| GET | `/me` | 获取当前登录用户信息 |

### 运单接口 `/api/shipments`

| 方法 | 路径 | 功能 |
| --- | --- | --- |
| GET | `/` | 获取运单列表，支持状态、优先级、司机、车辆、搜索、分页过滤 |
| POST | `/` | 创建新运单 |
| GET | `/:id` | 获取运单详情、时间线、评论等信息 |
| PUT | `/:id` | 更新运单基础信息 |
| DELETE | `/:id` | 删除运单 |
| PUT | `/:id/assign` | 分配司机与车辆 |
| PUT | `/:id/status` | 更新运单状态 |
| POST | `/:id/comments` | 添加协作评论 |
| POST | `/:id/deliver` | 上传签收图片并完成交付 |

### 车辆接口 `/api/vehicles`

| 方法 | 路径 | 功能 |
| --- | --- | --- |
| GET | `/` | 获取车辆列表 |
| POST | `/` | 新建车辆 |
| PUT | `/:id` | 更新车辆信息与维修状态 |
| DELETE | `/:id` | 删除车辆 |

### 司机接口 `/api/drivers`

| 方法 | 路径 | 功能 |
| --- | --- | --- |
| GET | `/` | 获取司机列表 |
| GET | `/tasks` | 获取当前司机任务清单 |
| PUT | `/:id` | 更新司机状态 |

### 分析接口 `/api/analytics`

| 方法 | 路径 | 功能 |
| --- | --- | --- |
| GET | `/kpis` | 获取仪表盘 KPI 数据 |
| GET | `/charts` | 获取图表数据源 |

### 健康检查接口

| 方法 | 路径 | 功能 |
| --- | --- | --- |
| GET | `/api/health` | 服务状态探活 |

### Socket 事件设计

| 事件 | 方向 | 功能 |
| --- | --- | --- |
| `join:shipment` | Client -> Server | 订阅指定运单追踪房间 |
| `leave:shipment` | Client -> Server | 退出指定运单追踪房间 |
| `notification:new` | Server -> Client | 推送新通知 |

## 目录结构

```text
Fleet-Flow-web/
├─ backend/
│  ├─ src/
│  │  ├─ config/
│  │  ├─ controllers/
│  │  ├─ middleware/
│  │  ├─ models/
│  │  ├─ routes/
│  │  ├─ services/
│  │  ├─ sockets/
│  │  └─ utils/
│  ├─ package.json
│  └─ server.js
├─ frontend/
│  ├─ public/
│  ├─ src/
│  │  ├─ components/
│  │  ├─ context/
│  │  ├─ hooks/
│  │  ├─ layouts/
│  │  ├─ pages/
│  │  ├─ routes/
│  │  └─ services/
│  └─ package.json
├─ .gitignore
└─ README.md
```

## 本地开发

### 环境要求

- Node.js >= 18
- MongoDB（可选，本地未启动时项目可退回 Mock 数据模式）

### 后端环境变量 `backend/.env`

```env
PORT=5000
MONGODB_URI=mongodb://localhost:27017/fleetflow
JWT_SECRET=fleetflow_jwt_secret_key_2026_super_secure
JWT_REFRESH_SECRET=fleetflow_jwt_refresh_secret_key_2026_super_secure
NODE_ENV=development
CLIENT_URL=http://localhost:5173
```

### 前端环境变量 `frontend/.env`

```env
VITE_API_URL=http://localhost:5000/api
VITE_SOCKET_URL=http://localhost:5000
VITE_GOOGLE_CLIENT_ID=your_google_client_id
```

### 安装与启动

```bash
cd backend
npm install
npm run seed
npm run dev
```

```bash
cd frontend
npm install
npm run dev
```

默认访问地址：`http://localhost:5173`

## 演示账号

| 角色 | 邮箱 | 密码 |
| --- | --- | --- |
| Admin | `admin@fleetflow.com` | `password123` |
| Dispatcher | `dispatcher@fleetflow.com` | `password123` |
| Warehouse Manager | `warehouse@fleetflow.com` | `password123` |
| Driver | `driver@fleetflow.com` | `password123` |

## 部署说明

- 前端可部署到 Vercel
- 后端可部署到支持 Node.js 的服务平台
- 生产环境需正确配置 `VITE_API_URL`、`VITE_SOCKET_URL` 与后端 `CLIENT_URL`
- 若启用 Google 登录，需要配置真实的 Google Client ID
