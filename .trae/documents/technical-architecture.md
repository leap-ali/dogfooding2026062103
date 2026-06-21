## 1. 架构设计

纯前端单页应用，数据持久化通过浏览器 LocalStorage 实现，无后端服务。

```mermaid
graph TD
    A["React UI层"] --> B["状态管理层 (Zustand)"]
    B --> C["LocalStorage 工具层"]
    C --> D["浏览器本地存储"]
```

## 2. 技术描述

- **前端框架**：React 18 + TypeScript
- **构建工具**：Vite
- **样式方案**：Tailwind CSS 3
- **状态管理**：Zustand
- **图标库**：Lucide React
- **数据存储**：浏览器 LocalStorage
- **初始化工具**：vite-init

## 3. 目录结构

```
src/
├── components/          # 组件目录
│   ├── ProfileForm.tsx  # 档案表单组件（新增/编辑共用）
│   ├── ProfileCard.tsx  # 档案卡片组件
│   ├── ProfileList.tsx  # 档案列表组件
│   ├── Modal.tsx        # 弹窗组件
│   └── ProfileDetail.tsx # 档案详情组件
├── hooks/               # 自定义 Hooks
│   └── useLocalStorage.ts # LocalStorage Hook
├── store/               # 状态管理
│   └── useProfileStore.ts # 档案状态 Store
├── types/               # 类型定义
│   └── profile.ts       # 档案类型定义
├── utils/               # 工具函数
│   └── storage.ts       # LocalStorage 工具函数
├── App.tsx              # 主应用组件
├── main.tsx             # 入口文件
└── index.css            # 全局样式
```

## 4. 数据模型

### 4.1 档案实体 Interface

```typescript
interface Profile {
  id: string;
  name: string;
  gender: string;
  phone: string;
  email: string;
  intro: string;
  createTime: number;
}
```

### 4.2 数据操作方法

| 方法名 | 参数 | 返回值 | 描述 |
|-------|------|--------|------|
| getProfiles | 无 | Profile[] | 获取所有档案 |
| addProfile | Omit<Profile, 'id' \| 'createTime'> | Profile | 新增档案 |
| updateProfile | id: string, data: Partial<Profile> | Profile \| null | 更新档案 |
| deleteProfile | id: string | boolean | 删除档案 |
| getProfileById | id: string | Profile \| null | 根据ID获取档案 |

## 5. 核心模块说明

### 5.1 LocalStorage 工具层
- 封装统一的存储读写方法
- 提供类型安全的存取操作
- 处理序列化/反序列化逻辑
- 错误处理与降级方案

### 5.2 状态管理层 (Zustand)
- 管理档案列表状态
- 提供增删改查的 action 方法
- 状态变更自动同步到 LocalStorage
- 支持中间件持久化

### 5.3 UI 组件层
- 表单组件：负责数据录入与校验
- 列表组件：负责数据展示与分页
- 弹窗组件：负责详情查看与编辑
- 卡片组件：单条档案的展示单元
