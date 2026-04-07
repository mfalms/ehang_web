# 校园轻量化论坛系统 - PC 端前端设计文档

> 技术栈：Next.js 16.2.2 + React 19.2.4 + TypeScript + Tailwind CSS v4
> 路由模式：App Router
> 对接后端：Java Spring Boot，API 前缀 `/api/v1`

---

## 一、项目定位

PC 端是面向高校学生的**论坛前台**，提供浏览、发帖、互动、私信等功能。

### 用户角色（前台视角）

| 角色 | 可执行操作 |
|------|-----------|
| 游客（未登录） | 浏览帖子列表、帖子详情、板块列表、搜索、查看用户主页 |
| 登录用户 | 游客的所有操作 + 发帖、评论、点赞、收藏、举报、私信、通知、个人设置 |

---

## 二、技术选型

### 已有依赖（脚手架自带）

| 依赖 | 版本 | 用途 |
|------|------|------|
| next | 16.2.2 | 全栈 React 框架，App Router |
| react / react-dom | 19.2.4 | UI 渲染 |
| tailwindcss | v4 | 原子化 CSS |
| typescript | ^5 | 类型安全 |
| eslint + eslint-config-next | ^9 | 代码规范 |

### 需新增的依赖

| 依赖 | 用途 | 说明 |
|------|------|------|
| `axios` | HTTP 请求 | 封装拦截器，自动携带 JWT、统一错误处理 |
| `zustand` | 全局状态管理 | 轻量级，管理用户登录态、未读通知数等 |
| `@tanstack/react-query` | 服务端状态管理 | 管理帖子列表、评论等服务端数据的缓存和刷新 |
| `react-hot-toast` | 消息提示 | 操作成功/失败的 toast 提示 |
| `lucide-react` | 图标库 | 轻量、风格统一的 SVG 图标 |
| `dayjs` | 日期处理 | 格式化发帖时间、相对时间（"3 分钟前"） |
| `@bytemd/react` + `@bytemd/plugin-gfm` | Markdown 编辑器 | 发帖/编辑帖子时使用 |

---

## 三、页面与路由设计

基于 Next.js App Router 的文件系统路由，使用 Route Group 分离认证页面和主框架页面。

### 路由总览

```mermaid
flowchart TB
    subgraph authGroup ["(auth) 认证页面组"]
        login["/login 登录"]
        register["/register 注册"]
    end

    subgraph mainGroup ["(main) 主框架页面组"]
        home["/ 首页"]
        boards["/boards 板块列表"]
        boardDetail["/boards/id 板块详情"]
        postDetail["/posts/id 帖子详情"]
        postCreate["/posts/create 发帖"]
        postEdit["/posts/id/edit 编辑帖子"]
        userProfile["/user/id 用户主页"]
        searchPage["/search 搜索结果"]
        settings["/settings 个人设置"]
        settingsProfile["/settings/profile 资料编辑"]
        settingsPassword["/settings/password 修改密码"]
        notifications["/notifications 通知中心"]
        messages["/messages 私信列表"]
        messageChat["/messages/userId 私信详情"]
    end

    authGroup -.- |"无顶栏/侧栏"| authLayout["独立布局"]
    mainGroup -.- |"共享 Header + Sidebar"| mainLayout["主布局"]
```

### 路由详细说明

| 路由 | 页面名称 | 登录要求 | 对接后端 API | 说明 |
|------|---------|---------|-------------|------|
| `/` | 首页 | 否 | `GET /posts/hot`、`GET /boards` | 热门帖子信息流 + 板块快捷导航 |
| `/login` | 登录页 | 否 | `POST /auth/login` | 账号密码登录，获取 JWT token |
| `/register` | 注册页 | 否 | `POST /auth/register` | 账号密码注册 |
| `/boards` | 板块列表 | 否 | `GET /boards` | 展示所有板块卡片 |
| `/boards/[id]` | 板块详情 | 否 | `GET /posts?boardId=xx` | 该板块下的帖子列表，支持分页和排序 |
| `/posts/[id]` | 帖子详情 | 否 | `GET /posts/{id}`、`GET /posts/{postId}/comments` | 帖子内容 + 评论列表 + 点赞收藏操作 |
| `/posts/create` | 发帖 | **是** | `POST /posts`、`POST /files/upload` | Markdown 编辑器 + 图片上传 |
| `/posts/[id]/edit` | 编辑帖子 | **是**（仅作者） | `PUT /posts/{id}` | 编辑已有帖子 |
| `/user/[id]` | 用户主页 | 否 | `GET /users/{id}`、`GET /users/{id}/posts` | 用户公开资料 + 发帖列表 |
| `/settings` | 个人设置 | **是** | `GET /users/me` | 设置入口，重定向到 profile |
| `/settings/profile` | 资料编辑 | **是** | `PUT /users/me`、`POST /users/me/avatar` | 修改昵称、签名、头像等 |
| `/settings/password` | 修改密码 | **是** | `PUT /users/me/password` | 修改密码 |
| `/notifications` | 通知中心 | **是** | `GET /notifications` | 回复、点赞、系统通知列表 |
| `/messages` | 私信列表 | **是** | `GET /messages/conversations` | 会话列表 |
| `/messages/[userId]` | 私信详情 | **是** | `GET /messages/{userId}`、`POST /messages/{userId}` | 与某用户的聊天记录 |
| `/search` | 搜索结果 | 否 | `GET /posts/search?keyword=xxx` | 关键词搜索帖子 |

---

## 四、目录结构设计

```
ehang_web/
├── app/                            # Next.js App Router 页面
│   ├── globals.css                 # 全局样式 + Tailwind
│   ├── layout.tsx                  # 根布局（字体、全局 Provider）
│   │
│   ├── (auth)/                     # 认证页面组（无顶栏侧栏）
│   │   ├── layout.tsx              # 认证页面专用布局（居中卡片样式）
│   │   ├── login/
│   │   │   └── page.tsx            # 登录页
│   │   └── register/
│   │       └── page.tsx            # 注册页
│   │
│   └── (main)/                     # 主框架页面组（共享 Header + Sidebar）
│       ├── layout.tsx              # 主布局（Header + Sidebar + 内容区）
│       ├── page.tsx                # 首页
│       ├── boards/
│       │   ├── page.tsx            # 板块列表
│       │   └── [id]/
│       │       └── page.tsx        # 板块详情（帖子列表）
│       ├── posts/
│       │   ├── create/
│       │   │   └── page.tsx        # 发帖页
│       │   └── [id]/
│       │       ├── page.tsx        # 帖子详情
│       │       └── edit/
│       │           └── page.tsx    # 编辑帖子
│       ├── user/
│       │   └── [id]/
│       │       └── page.tsx        # 用户主页
│       ├── search/
│       │   └── page.tsx            # 搜索结果
│       ├── settings/
│       │   ├── layout.tsx          # 设置页专用布局（侧栏切换 tab）
│       │   ├── page.tsx            # 设置入口（重定向到 profile）
│       │   ├── profile/
│       │   │   └── page.tsx        # 资料编辑
│       │   └── password/
│       │       └── page.tsx        # 修改密码
│       ├── notifications/
│       │   └── page.tsx            # 通知中心
│       └── messages/
│           ├── page.tsx            # 私信会话列表
│           └── [userId]/
│               └── page.tsx        # 私信详情
│
├── components/                     # 可复用组件
│   ├── ui/                         # 基础 UI 组件
│   │   ├── Button.tsx
│   │   ├── Input.tsx
│   │   ├── Modal.tsx
│   │   ├── Dropdown.tsx
│   │   ├── Pagination.tsx
│   │   ├── Avatar.tsx
│   │   ├── Badge.tsx
│   │   ├── Skeleton.tsx            # 加载骨架屏
│   │   ├── Empty.tsx               # 空状态占位
│   │   └── Spinner.tsx             # 加载动画
│   ├── layout/                     # 布局组件
│   │   ├── Header.tsx              # 顶部导航栏
│   │   ├── Sidebar.tsx             # 侧边栏（板块导航）
│   │   └── Footer.tsx              # 页脚
│   ├── post/                       # 帖子相关
│   │   ├── PostCard.tsx            # 帖子列表卡片
│   │   ├── PostList.tsx            # 帖子列表容器
│   │   ├── PostContent.tsx         # 帖子详情内容渲染
│   │   ├── PostEditor.tsx          # Markdown 编辑器
│   │   └── PostActions.tsx         # 点赞、收藏、举报按钮组
│   ├── comment/                    # 评论相关
│   │   ├── CommentItem.tsx         # 单条评论
│   │   ├── CommentList.tsx         # 评论列表（支持楼中楼展开）
│   │   └── CommentForm.tsx         # 评论输入框
│   ├── user/                       # 用户相关
│   │   ├── UserCard.tsx            # 用户信息卡片（用于侧栏/帖子中）
│   │   └── UserAvatar.tsx          # 用户头像组件
│   ├── notification/               # 通知相关
│   │   └── NotificationItem.tsx    # 通知条目
│   └── message/                    # 私信相关
│       ├── ConversationItem.tsx    # 会话列表项
│       └── MessageBubble.tsx       # 聊天气泡
│
├── lib/                            # 工具库
│   ├── api/                        # API 请求层
│   │   ├── client.ts               # axios 实例（baseURL、拦截器）
│   │   ├── auth.ts                 # 认证 API（登录、注册、刷新 token）
│   │   ├── posts.ts                # 帖子 API
│   │   ├── boards.ts               # 板块 API
│   │   ├── comments.ts             # 评论 API
│   │   ├── users.ts                # 用户 API
│   │   ├── notifications.ts        # 通知 API
│   │   ├── messages.ts             # 私信 API
│   │   └── files.ts                # 文件上传 API
│   ├── hooks/                      # 自定义 Hooks
│   │   ├── useAuth.ts              # 获取当前用户、登录状态判断
│   │   ├── usePosts.ts             # 帖子相关 React Query hooks
│   │   ├── useBoards.ts            # 板块相关 hooks
│   │   └── useNotifications.ts     # 通知相关 hooks
│   ├── types/                      # TypeScript 类型定义
│   │   ├── user.ts                 # User、LoginVO 等
│   │   ├── post.ts                 # Post、PostVO、PostListVO 等
│   │   ├── comment.ts              # Comment、CommentVO 等
│   │   ├── board.ts                # Board
│   │   ├── notification.ts         # Notification
│   │   ├── message.ts              # Message
│   │   └── api.ts                  # ApiResult 通用响应类型
│   └── utils/                      # 工具函数
│       ├── format.ts               # 日期格式化、数字简写（1.2k）
│       └── storage.ts              # localStorage 封装（token 存取）
│
├── store/                          # Zustand 全局状态
│   ├── useAuthStore.ts             # 用户信息、token、登录/登出
│   └── useNotificationStore.ts     # 未读通知数
│
├── providers/                      # React Context Providers
│   └── AppProviders.tsx            # 组合 QueryClientProvider + Toaster 等
│
├── public/                         # 静态资源
│   ├── logo.svg                    # 网站 Logo
│   └── default-avatar.png          # 默认头像
│
├── next.config.ts                  # Next.js 配置
├── tsconfig.json                   # TypeScript 配置
├── postcss.config.mjs              # PostCSS 配置
├── eslint.config.mjs               # ESLint 配置
└── package.json
```

---

## 五、核心组件设计

### 5.1 布局组件

#### Header（顶部导航栏）

```
┌──────────────────────────────────────────────────────────────────────────┐
│  [Logo] 校园论坛    [────── 搜索框 ──────]    [🔔 通知]  [头像 ▼ 菜单] │
└──────────────────────────────────────────────────────────────────────────┘
```

| 区域 | 功能 | 说明 |
|------|------|------|
| Logo | 点击跳转首页 | 显示站点名称 |
| 搜索框 | 输入关键词回车跳转 `/search?keyword=xxx` | 支持回车搜索 |
| 通知铃铛 | 显示未读数红点，点击跳转 `/notifications` | 未登录时隐藏 |
| 用户菜单 | 头像下拉：我的主页、个人设置、退出登录 | 未登录时显示"登录/注册"按钮 |

#### Sidebar（侧边栏）

```
┌─────────────────┐
│  📋 全部板块      │
│  ─────────────── │
│  📚 学习交流      │
│  💬 生活闲聊      │
│  🛒 二手闲置      │
│  📦 失物招领      │
│  💌 表白墙        │
│  📖 考研考公      │
│  ─────────────── │
│  🔥 热门帖子      │
│  ⭐ 我的收藏      │
│  📝 我的帖子      │
└─────────────────┘
```

- 从 `GET /boards` 动态加载板块列表
- 点击板块跳转 `/boards/{id}`
- "我的收藏""我的帖子"仅登录后显示

#### 主布局组合

```
┌─────────────────────────────────────────────┐
│                  Header                      │
├──────────┬──────────────────────────────────┤
│          │                                   │
│ Sidebar  │         页面内容区                 │
│  220px   │        (children)                 │
│          │                                   │
│          │                                   │
├──────────┴──────────────────────────────────┤
│                  Footer                      │
└─────────────────────────────────────────────┘
```

### 5.2 帖子组件

#### PostCard（帖子卡片）

用于帖子列表页展示，一行一个卡片。

```
┌──────────────────────────────────────────────────────┐
│  [置顶] [精华]                                        │
│  帖子标题                                             │
│  帖子内容摘要（最多显示两行）...                          │
│  ──────────────────────────────────────────────────── │
│  [头像] 用户名  ·  3 小时前  ·  学习交流                │
│  👁 1234   👍 56   💬 12   ⭐ 8                       │
└──────────────────────────────────────────────────────┘
```

Props 定义：

```typescript
interface PostCardProps {
  id: number
  title: string
  content: string          // 纯文本摘要，前端截取前 100 字
  author: {
    id: number
    nickname: string
    avatar: string
  }
  board: {
    id: number
    name: string
  }
  viewCount: number
  likeCount: number
  commentCount: number
  favoriteCount: number
  isTop: boolean
  isEssence: boolean
  createdAt: string
}
```

#### PostEditor（Markdown 编辑器）

- 基于 `@bytemd/react` 封装
- 支持 Markdown 实时预览
- 工具栏：加粗、斜体、标题、列表、代码块、链接、图片上传
- 图片上传调用 `POST /files/upload`，插入返回的 URL

#### PostActions（操作按钮组）

```
┌────────────────────────────────────────┐
│  [👍 点赞 56]  [⭐ 收藏 8]  [⚠ 举报]  │
└────────────────────────────────────────┘
```

- 点赞/收藏为 toggle 操作，调用 `POST /posts/{id}/like` 和 `POST /posts/{id}/favorite`
- 已点赞/已收藏状态高亮显示
- 举报弹出 Modal 填写原因

### 5.3 评论组件

#### CommentList + CommentItem（楼中楼评论）

```
┌──────────────────────────────────────────────────────┐
│  [头像] 张三    2 小时前                              │
│  这个帖子写得太好了！                                  │
│                                    [回复]             │
│  ┌─────────────────────────────────────────────────┐ │
│  │  [头像] 李四 回复 张三    1 小时前                │ │
│  │  确实很有帮助                                    │ │
│  │                                    [回复]        │ │
│  └─────────────────────────────────────────────────┘ │
│  ┌─────────────────────────────────────────────────┐ │
│  │  [头像] 王五 回复 张三    30 分钟前               │ │
│  │  收藏了                                         │ │
│  └─────────────────────────────────────────────────┘ │
└──────────────────────────────────────────────────────┘
```

- 一级评论直接展示，子评论缩进展示
- 子评论超过 3 条时折叠，点击"展开更多回复"
- 回复时 `parent_id` 指向一级评论，`reply_to_user_id` 指向被回复人

#### CommentForm（评论输入框）

- 固定在帖子详情底部
- 回复某人时显示"回复 @张三"，可取消
- 提交调用 `POST /posts/{postId}/comments`

### 5.4 认证相关

#### AuthGuard（路由保护）

在需要登录的页面中使用，检测用户是否已登录：
- 已登录：正常渲染子组件
- 未登录：重定向到 `/login?redirect=当前路径`

实现方式：在 `(main)/layout.tsx` 中不做强制拦截（允许游客浏览），在各个需要登录的 `page.tsx` 中使用 `AuthGuard` 包裹内容。

---

## 六、API 对接方案

### 6.1 Axios 实例配置

```typescript
// lib/api/client.ts 核心逻辑
const apiClient = axios.create({
  baseURL: process.env.NEXT_PUBLIC_API_BASE_URL || 'http://localhost:8080/api/v1',
  timeout: 10000,
})

// 请求拦截器：自动附加 JWT token
apiClient.interceptors.request.use((config) => {
  const token = useAuthStore.getState().token
  if (token) {
    config.headers.Authorization = `Bearer ${token}`
  }
  return config
})

// 响应拦截器：统一解包 ApiResult + 错误处理
apiClient.interceptors.response.use(
  (response) => {
    const result = response.data as ApiResult
    if (result.code === 0) {
      return result.data
    }
    // 业务错误
    return Promise.reject(new BizError(result.code, result.message))
  },
  (error) => {
    if (error.response?.status === 401) {
      // token 过期，尝试刷新或跳转登录
      useAuthStore.getState().logout()
      window.location.href = '/login'
    }
    return Promise.reject(error)
  }
)
```

### 6.2 后端 ApiResult 对应的前端类型

```typescript
// lib/types/api.ts
interface ApiResult<T = any> {
  code: number       // 0 表示成功，其他为错误码
  message: string    // 提示信息
  data: T           // 业务数据
}

interface PageData<T> {
  list: T[]          // 当前页数据
  total: number      // 总记录数
  page: number       // 当前页码
  size: number       // 每页条数
}
```

### 6.3 API 模块划分

每个后端 Controller 对应一个前端 API 文件：

| 前端文件 | 对应后端 Controller | 包含方法 |
|---------|-------------------|---------|
| `lib/api/auth.ts` | AuthController | `login()`, `register()`, `refreshToken()` |
| `lib/api/posts.ts` | PostController | `getPosts()`, `getHotPosts()`, `getPostById()`, `createPost()`, `updatePost()`, `deletePost()`, `toggleLike()`, `toggleFavorite()`, `searchPosts()` |
| `lib/api/boards.ts` | BoardController | `getBoards()`, `getBoardById()` |
| `lib/api/comments.ts` | CommentController | `getComments()`, `createComment()`, `deleteComment()` |
| `lib/api/users.ts` | UserController | `getMe()`, `updateProfile()`, `changePassword()`, `uploadAvatar()`, `getUserById()`, `getUserPosts()`, `getMyFavorites()` |
| `lib/api/notifications.ts` | NotificationController | `getNotifications()`, `getUnreadCount()`, `markAsRead()`, `markAllAsRead()` |
| `lib/api/messages.ts` | MessageController | `getConversations()`, `getMessages()`, `sendMessage()` |
| `lib/api/files.ts` | FileController | `uploadFile()` |

### 6.4 React Query 使用模式

```typescript
// lib/hooks/usePosts.ts 示例
import { useQuery, useMutation, useQueryClient } from '@tanstack/react-query'
import { getPosts, toggleLike } from '@/lib/api/posts'

// 查询帖子列表
export function usePosts(boardId?: number, page = 1) {
  return useQuery({
    queryKey: ['posts', { boardId, page }],
    queryFn: () => getPosts({ boardId, page }),
  })
}

// 点赞操作
export function useToggleLike() {
  const queryClient = useQueryClient()
  return useMutation({
    mutationFn: (postId: number) => toggleLike(postId),
    onSuccess: () => {
      queryClient.invalidateQueries({ queryKey: ['posts'] })
    },
  })
}
```

---

## 七、状态管理方案

### 7.1 状态分层

```mermaid
flowchart LR
    subgraph globalState ["全局状态 Zustand"]
        authStore["useAuthStore\ntoken / 用户信息 / 登录登出"]
        notifStore["useNotificationStore\n未读通知数"]
    end

    subgraph serverState ["服务端状态 React Query"]
        postQuery["帖子列表 / 详情"]
        boardQuery["板块列表"]
        commentQuery["评论列表"]
        notifQuery["通知列表"]
        msgQuery["私信列表"]
    end

    subgraph localState ["本地状态 useState"]
        formState["表单输入"]
        uiState["Modal 开关 / 下拉菜单"]
        editorState["编辑器内容"]
    end
```

### 7.2 Zustand Store 设计

#### useAuthStore

```typescript
interface AuthState {
  token: string | null
  user: UserVO | null
  isLoggedIn: boolean

  login: (token: string, user: UserVO) => void
  logout: () => void
  updateUser: (user: Partial<UserVO>) => void
  initFromStorage: () => void       // 页面刷新时从 localStorage 恢复
}
```

- `login()`：存 token 到 localStorage + 更新 state
- `logout()`：清空 localStorage + 重置 state
- `initFromStorage()`：在 `AppProviders` 中调用，页面刷新时自动恢复登录态

#### useNotificationStore

```typescript
interface NotificationState {
  unreadCount: number
  setUnreadCount: (count: number) => void
  decrement: () => void
}
```

- Header 组件挂载时调用 `GET /notifications/unread-count` 获取未读数
- 标记已读后调用 `decrement()` 更新红点

---

## 八、TypeScript 类型定义

### 8.1 用户相关

```typescript
// lib/types/user.ts
interface UserVO {
  id: number
  username: string | null
  nickname: string
  avatar: string
  gender: number          // 0 未知 / 1 男 / 2 女
  signature: string
  studentNo: string
  status: number          // 0 正常 / 1 禁言 / 2 封禁
  role: number            // 0 普通 / 1 版主 / 2 管理员
  points: number
  createdAt: string
}

interface LoginVO {
  token: string
  user: UserVO
}

interface LoginRequest {
  username: string
  password: string
}

interface RegisterRequest {
  username: string
  password: string
  nickname: string
  studentNo?: string
}

interface UpdateProfileRequest {
  nickname?: string
  gender?: number
  signature?: string
}
```

### 8.2 帖子相关

```typescript
// lib/types/post.ts
interface PostVO {
  id: number
  title: string
  content: string         // Markdown 原文
  images: string          // 逗号分隔的图片 URL
  author: UserVO
  board: BoardVO
  viewCount: number
  likeCount: number
  commentCount: number
  favoriteCount: number
  isTop: boolean
  isEssence: boolean
  status: number
  createdAt: string
  updatedAt: string
}

interface PostListVO {
  id: number
  title: string
  content: string         // 摘要（前 200 字纯文本）
  author: Pick<UserVO, 'id' | 'nickname' | 'avatar'>
  board: Pick<BoardVO, 'id' | 'name'>
  viewCount: number
  likeCount: number
  commentCount: number
  favoriteCount: number
  isTop: boolean
  isEssence: boolean
  createdAt: string
}

interface PostRequest {
  title: string
  content: string
  boardId: number
  images?: string
}
```

### 8.3 评论相关

```typescript
// lib/types/comment.ts
interface CommentVO {
  id: number
  postId: number
  user: Pick<UserVO, 'id' | 'nickname' | 'avatar'>
  parentId: number        // 0 表示一级评论
  replyToUser: Pick<UserVO, 'id' | 'nickname'> | null
  content: string
  createdAt: string
}

interface CommentRequest {
  content: string
  parentId?: number
  replyToUserId?: number
}
```

### 8.4 板块相关

```typescript
// lib/types/board.ts
interface BoardVO {
  id: number
  name: string
  description: string
  icon: string
  sortOrder: number
  postCount: number
}
```

### 8.5 通知与私信

```typescript
// lib/types/notification.ts
interface NotificationVO {
  id: number
  type: number            // 1 回复 / 2 点赞 / 3 系统 / 4 @提醒
  title: string
  content: string
  relatedId: number       // 关联帖子/评论 ID
  isRead: boolean
  createdAt: string
}

// lib/types/message.ts
interface ConversationVO {
  userId: number
  nickname: string
  avatar: string
  lastMessage: string
  lastMessageTime: string
  unreadCount: number
}

interface MessageVO {
  id: number
  fromUserId: number
  toUserId: number
  content: string
  isRead: boolean
  createdAt: string
}
```

---

## 九、页面设计详述

### 9.1 首页 `/`

```
┌──────────────────────────────────────────────────────┐
│                     Header                            │
├──────────┬───────────────────────────────────────────┤
│          │  [最新] [最热] [精华]        [🔽 选择板块] │
│ Sidebar  │  ─────────────────────────────────────── │
│          │  PostCard 1（置顶）                        │
│          │  PostCard 2（精华）                        │
│          │  PostCard 3                                │
│          │  PostCard 4                                │
│          │  PostCard 5                                │
│          │  ...                                       │
│          │  [« 上一页] [1] [2] [3] [下一页 »]         │
├──────────┴───────────────────────────────────────────┤
│                     Footer                            │
└──────────────────────────────────────────────────────┘
```

- 默认展示热门帖子（`GET /posts/hot`）
- 切换 tab 时改变排序方式（最新 = 按时间、最热 = 按热度、精华 = 筛选 `isEssence`）
- 右上角可切换板块筛选

### 9.2 登录页 `/login`

```
┌──────────────────────────────────────────────────────┐
│                                                       │
│              ┌─────────────────────┐                  │
│              │   🏫 校园论坛         │                 │
│              │                     │                  │
│              │   用户名             │                  │
│              │   [________________]│                  │
│              │                     │                  │
│              │   密码              │                  │
│              │   [________________]│                  │
│              │                     │                  │
│              │   [    登  录     ]  │                  │
│              │                     │                  │
│              │   还没有账号？去注册  │                  │
│              └─────────────────────┘                  │
│                                                       │
└──────────────────────────────────────────────────────┘
```

- 居中卡片式布局
- 登录成功后跳转到 `redirect` 参数指定的页面，默认跳首页

### 9.3 帖子详情 `/posts/[id]`

```
┌──────────────────────────────────────────────────────┐
│                     Header                            │
├──────────┬───────────────────────────────────────────┤
│          │  [学习交流] > 帖子详情                      │
│ Sidebar  │                                           │
│          │  帖子标题                                   │
│          │  ──────────────────────────────────────── │
│          │  [头像] 张三 · 2 小时前 · 浏览 1234         │
│          │                                           │
│          │  帖子正文内容（Markdown 渲染）                │
│          │  ...                                       │
│          │  [图片]                                    │
│          │                                           │
│          │  [👍 点赞 56] [⭐ 收藏 8] [⚠ 举报]        │
│          │  ──────────────────────────────────────── │
│          │  评论区（12 条评论）                         │
│          │                                           │
│          │  CommentItem 1                             │
│          │    └─ 子评论 1                              │
│          │    └─ 子评论 2                              │
│          │  CommentItem 2                             │
│          │  ...                                       │
│          │  ──────────────────────────────────────── │
│          │  [________________ 写评论... ___] [发送]    │
├──────────┴───────────────────────────────────────────┤
│                     Footer                            │
└──────────────────────────────────────────────────────┘
```

### 9.4 发帖页 `/posts/create`

```
┌──────────────────────────────────────────────────────┐
│                     Header                            │
├──────────┬───────────────────────────────────────────┤
│          │  发布新帖子                                 │
│ Sidebar  │                                           │
│          │  选择板块：[▼ 学习交流        ]              │
│          │                                           │
│          │  帖子标题：                                 │
│          │  [____________________________________]   │
│          │                                           │
│          │  帖子内容：                                 │
│          │  ┌────────────────────────────────────┐   │
│          │  │ Markdown 编辑器                      │  │
│          │  │ [B] [I] [H] [列表] [代码] [图片]     │  │
│          │  │ ──────────────────────────────────  │  │
│          │  │ 编辑区       │  预览区               │  │
│          │  │              │                      │  │
│          │  └────────────────────────────────────┘   │
│          │                                           │
│          │                    [取消]  [发布帖子]       │
├──────────┴───────────────────────────────────────────┤
│                     Footer                            │
└──────────────────────────────────────────────────────┘
```

### 9.5 用户主页 `/user/[id]`

```
┌──────────────────────────────────────────────────────┐
│                     Header                            │
├──────────┬───────────────────────────────────────────┤
│          │  ┌─────────────────────────────────────┐  │
│ Sidebar  │  │ [大头像]                              │ │
│          │  │ 昵称                                  │ │
│          │  │ 个人签名                               │ │
│          │  │ 积分：120  帖子：45  加入于：2026-01-01 │ │
│          │  │                        [发私信]       │ │
│          │  └─────────────────────────────────────┘  │
│          │                                           │
│          │  TA 的帖子                                 │
│          │  ──────────────────────────────────────── │
│          │  PostCard 1                                │
│          │  PostCard 2                                │
│          │  ...                                       │
├──────────┴───────────────────────────────────────────┤
│                     Footer                            │
└──────────────────────────────────────────────────────┘
```

### 9.6 通知中心 `/notifications`

```
┌──────────────────────────────────────────────────────┐
│                     Header                            │
├──────────┬───────────────────────────────────────────┤
│          │  通知中心              [全部标记为已读]      │
│ Sidebar  │  ──────────────────────────────────────── │
│          │  [全部] [回复] [点赞] [系统]               │
│          │                                           │
│          │  🔴 张三 回复了你的帖子《...》   3 分钟前   │
│          │  🔴 李四 点赞了你的帖子《...》   1 小时前   │
│          │     系统公告：论坛升级通知        昨天       │
│          │  ...                                       │
├──────────┴───────────────────────────────────────────┤
│                     Footer                            │
└──────────────────────────────────────────────────────┘
```

### 9.7 私信页 `/messages`

```
┌──────────────────────────────────────────────────────┐
│                     Header                            │
├──────────┬──────────────┬────────────────────────────┤
│          │  会话列表      │  与 张三 的对话             │
│ Sidebar  │  ──────────  │  ────────────────────────  │
│          │  [头像] 张三   │                            │
│          │  最后一条消息.. │      你好啊            [我] │
│          │  ──────────  │  [张三] 你好，有什么事吗？   │
│          │  [头像] 李四   │      想问一下作业...    [我] │
│          │  最后一条消息.. │                            │
│          │              │  ────────────────────────  │
│          │              │  [________________] [发送]  │
├──────────┴──────────────┴────────────────────────────┤
│                     Footer                            │
└──────────────────────────────────────────────────────┘
```

---

## 十、UI 设计规范

### 10.1 色彩体系

| 用途 | 变量名 | 浅色模式 | 暗色模式 |
|------|--------|---------|---------|
| 主色 | `--color-primary` | `#2563EB`（蓝色 600） | `#3B82F6`（蓝色 500） |
| 主色悬停 | `--color-primary-hover` | `#1D4ED8` | `#2563EB` |
| 成功 | `--color-success` | `#16A34A` | `#22C55E` |
| 警告 | `--color-warning` | `#D97706` | `#F59E0B` |
| 错误 | `--color-error` | `#DC2626` | `#EF4444` |
| 背景 | `--color-bg` | `#F9FAFB` | `#111827` |
| 卡片背景 | `--color-card` | `#FFFFFF` | `#1F2937` |
| 文字主色 | `--color-text` | `#111827` | `#F9FAFB` |
| 文字次要 | `--color-text-secondary` | `#6B7280` | `#9CA3AF` |
| 边框 | `--color-border` | `#E5E7EB` | `#374151` |

### 10.2 字体

- 正文字体：Geist Sans（已配置 `--font-geist-sans`）
- 代码字体：Geist Mono（已配置 `--font-geist-mono`）
- 正文字号：14px
- 标题字号：18px / 20px / 24px

### 10.3 间距规范

| 场景 | 间距 |
|------|------|
| 页面内边距 | 24px |
| 卡片内边距 | 16px |
| 卡片间距 | 12px |
| 组件内元素间距 | 8px |
| 紧凑间距 | 4px |

### 10.4 圆角与阴影

| 元素 | 圆角 | 阴影 |
|------|------|------|
| 卡片 | 8px (`rounded-lg`) | `shadow-sm` |
| 按钮 | 6px (`rounded-md`) | 无 |
| 输入框 | 6px (`rounded-md`) | 无 |
| 头像 | 圆形 (`rounded-full`) | 无 |
| Modal | 12px (`rounded-xl`) | `shadow-lg` |

### 10.5 响应式断点

| 断点 | 宽度 | 布局变化 |
|------|------|---------|
| `sm` | >= 640px | 基础移动端适配 |
| `md` | >= 768px | 隐藏 Sidebar，改为汉堡菜单 |
| `lg` | >= 1024px | 标准 PC 布局（Sidebar + 内容区） |
| `xl` | >= 1280px | 内容区最大宽度 960px，居中 |

---

## 十一、数据流转示意

### 11.1 用户登录流程

```mermaid
sequenceDiagram
    participant User as 用户
    participant Page as 登录页
    participant Store as AuthStore
    participant API as lib/api/auth
    participant Backend as 后端

    User->>Page: 输入用户名 + 密码
    Page->>API: login({ username, password })
    API->>Backend: POST /api/v1/auth/login
    Backend-->>API: ApiResult { code: 0, data: LoginVO }
    API-->>Page: LoginVO { token, user }
    Page->>Store: login(token, user)
    Store->>Store: 存入 localStorage + 更新 state
    Page->>Page: 跳转到首页或 redirect 地址
```

### 11.2 帖子列表加载流程

```mermaid
sequenceDiagram
    participant Page as 首页
    participant Hook as usePosts hook
    participant RQ as React Query
    participant API as lib/api/posts
    participant Backend as 后端

    Page->>Hook: usePosts(boardId, page)
    Hook->>RQ: useQuery(['posts', params])
    RQ->>API: getPosts(params)
    API->>Backend: GET /api/v1/posts?boardId=1&page=1
    Backend-->>API: ApiResult { data: PageData }
    API-->>RQ: PageData { list, total, page, size }
    RQ-->>Hook: { data, isLoading, error }
    Hook-->>Page: 渲染 PostCard 列表 + 分页
```

### 11.3 发帖流程

```mermaid
sequenceDiagram
    participant User as 用户
    participant Editor as 发帖页
    participant FileAPI as lib/api/files
    participant PostAPI as lib/api/posts
    participant Backend as 后端

    User->>Editor: 编写 Markdown 内容
    User->>Editor: 插入图片
    Editor->>FileAPI: uploadFile(file)
    FileAPI->>Backend: POST /api/v1/files/upload
    Backend-->>FileAPI: 图片 URL
    FileAPI-->>Editor: 插入 Markdown 图片语法
    User->>Editor: 点击发布
    Editor->>PostAPI: createPost({ title, content, boardId })
    PostAPI->>Backend: POST /api/v1/posts
    Backend-->>PostAPI: PostVO
    PostAPI-->>Editor: 成功
    Editor->>Editor: 跳转到帖子详情页
```

---

## 十二、开发路线图

与后端开发阶段对齐，前端分阶段实现。

```mermaid
gantt
    title PC 端前端开发路线图
    dateFormat YYYY-MM-DD
    axisFormat %m月%d日

    section 第一阶段_基础框架
    项目初始化_安装依赖              :f1, 2026-04-10, 1d
    目录结构搭建                     :f2, after f1, 1d
    axios封装_API层基础               :f3, after f2, 2d
    Zustand_AuthStore                :f4, after f2, 1d
    登录页_注册页                     :f5, after f3, 3d
    Header_Sidebar_主布局             :f6, after f3, 3d

    section 第二阶段_核心内容
    板块列表页                       :f7, after f6, 2d
    帖子列表页_分页排序               :f8, after f7, 3d
    帖子详情页                       :f9, after f8, 2d
    发帖页_Markdown编辑器             :f10, after f9, 3d
    编辑帖子页                       :f11, after f10, 1d
    搜索功能                         :f12, after f11, 1d

    section 第三阶段_互动功能
    评论组件_楼中楼                   :f13, after f12, 3d
    点赞_收藏功能                     :f14, after f13, 2d
    举报功能                         :f15, after f14, 1d
    用户主页                         :f16, after f15, 2d
    个人设置页                       :f17, after f16, 2d

    section 第四阶段_社交功能
    通知中心                         :f18, after f17, 2d
    私信功能                         :f19, after f18, 3d
    UI打磨_暗色模式                   :f20, after f19, 2d
```

### 第一阶段：基础框架（约 1.5 周）

**目标：** 搭建项目骨架，能登录/注册，看到主布局

1. 安装依赖：`axios`、`zustand`、`@tanstack/react-query`、`react-hot-toast`、`lucide-react`、`dayjs`
2. 创建目录结构：`components/`、`lib/`、`store/`、`providers/`
3. 封装 `lib/api/client.ts`（axios 实例 + 拦截器）
4. 实现 `store/useAuthStore.ts`（token 管理 + localStorage 持久化）
5. 创建 `providers/AppProviders.tsx`（QueryClientProvider + Toaster）
6. 实现登录页、注册页（`(auth)` 路由组）
7. 实现 Header、Sidebar、Footer 布局组件
8. 实现 `(main)/layout.tsx` 主布局

### 第二阶段：核心内容（约 2 周）

**目标：** 论坛核心浏览和发帖功能可用

1. 板块列表页（卡片网格展示）
2. 帖子列表页（支持分页、按板块筛选、多种排序）
3. 帖子详情页（Markdown 渲染 + 浏览量统计）
4. 发帖页（Markdown 编辑器 + 图片上传 + 选择板块）
5. 编辑帖子页（预填充原有内容）
6. 搜索结果页

### 第三阶段：互动功能（约 1.5 周）

**目标：** 完善用户互动体验

1. 评论列表 + 楼中楼展开
2. 评论输入框（支持回复某人）
3. 点赞/收藏 toggle
4. 举报 Modal
5. 用户主页（公开资料 + 帖子列表）
6. 个人设置（资料编辑 + 修改密码 + 头像上传）

### 第四阶段：社交功能（约 1 周）

**目标：** 通知和私信功能完善

1. 通知列表（按类型筛选 + 标记已读）
2. Header 未读通知红点
3. 私信会话列表
4. 私信聊天页
5. UI 整体打磨 + 暗色模式适配

---

## 十三、环境变量

在项目根目录创建 `.env.local` 文件：

```
# 后端 API 地址
NEXT_PUBLIC_API_BASE_URL=http://localhost:8080/api/v1
```

- `NEXT_PUBLIC_` 前缀的变量会暴露给浏览器端代码
- 生产环境部署时修改为实际后端域名
