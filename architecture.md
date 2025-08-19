# 🍳 做饭助手 App - 系统架构文档

## 1. 系统概览

### 1.1 架构原则
- **移动端优先**: 基于移动设备的厨房使用场景设计
- **实时性**: 语音播报和倒计时的低延迟要求
- **离线能力**: 支持离线烹饪模式
- **可扩展性**: 支持后续功能扩展（UGC、AI等）

### 1.2 技术栈选择
```
Frontend (移动端)
├── Framework: React Native / Flutter
├── State Management: Redux/MobX (React Native) / Provider (Flutter)
├── Voice: React-Native-TTS / flutter_tts
├── Storage: AsyncStorage / SharedPreferences
└── Navigation: React Navigation / Flutter Navigator

Backend
├── Runtime: Node.js / Python Django
├── Database: PostgreSQL (主库) + Redis (缓存)
├── File Storage: AWS S3 / Aliyun OSS
├── Voice Service: 阿里云/腾讯云 TTS
└── API: RESTful + GraphQL (可选)

Infrastructure
├── Deployment: Docker + K8s
├── CI/CD: GitHub Actions
├── Monitoring: Prometheus + Grafana
└── CDN: CloudFlare / Aliyun CDN
```

## 2. 系统架构图

```
┌─────────────────┐    ┌─────────────────┐    ┌─────────────────┐
│   Mobile App    │    │   Web Admin     │    │  Content CMS    │
│  (React Native) │    │     Panel       │    │    (Optional)   │
└─────┬───────────┘    └─────┬───────────┘    └─────┬───────────┘
      │                      │                      │
      └──────────────────────┼──────────────────────┘
                             │
                    ┌────────▼────────┐
                    │   API Gateway   │
                    │   (Load Balancer) │
                    └────────┬────────┘
                             │
        ┌────────────────────┼────────────────────┐
        │                    │                    │
┌───────▼───────┐    ┌───────▼───────┐    ┌───────▼───────┐
│ Recipe Service │    │ User Service  │    │ Voice Service │
│               │    │               │    │               │
└───────┬───────┘    └───────┬───────┘    └───────┬───────┘
        │                    │                    │
        └────────────────────┼────────────────────┘
                             │
                    ┌────────▼────────┐
                    │   PostgreSQL    │
                    │   (Main DB)     │
                    └─────────────────┘
                             │
                    ┌────────▼────────┐
                    │     Redis       │
                    │   (Cache/Queue) │
                    └─────────────────┘
```

## 3. 核心模块设计

### 3.1 前端模块架构

```
src/
├── components/           # 通用组件
│   ├── CookingTimer/    # 倒计时组件
│   ├── VoiceControl/    # 语音控制
│   ├── RecipeCard/      # 菜谱卡片
│   └── AchievementBadge/ # 成就徽章
├── screens/             # 页面组件
│   ├── RecipeList/      # 菜谱列表
│   ├── CookingMode/     # 烹饪模式（核心）
│   ├── Achievement/     # 成就页面
│   └── Profile/         # 个人中心
├── services/            # 业务服务层
│   ├── api.js          # API 调用
│   ├── voice.js        # 语音服务
│   ├── timer.js        # 计时器服务
│   └── storage.js      # 本地存储
├── store/              # 状态管理
│   ├── recipe/         # 菜谱状态
│   ├── cooking/        # 烹饪状态
│   └── user/           # 用户状态
└── utils/              # 工具函数
    ├── constants.js    # 常量定义
    └── helpers.js      # 辅助函数
```

### 3.2 后端服务架构

```
services/
├── recipe-service/      # 菜谱服务
│   ├── models/         # 数据模型
│   ├── controllers/    # 控制器
│   ├── routes/         # 路由定义
│   └── validators/     # 数据验证
├── user-service/       # 用户服务
│   ├── auth/          # 认证逻辑
│   ├── profile/       # 用户资料
│   └── achievements/  # 成就系统
├── voice-service/      # 语音服务
│   ├── tts/           # 文本转语音
│   ├── scripts/       # 语音脚本生成
│   └── styles/        # 语音风格
└── shared/             # 共享模块
    ├── database/      # 数据库连接
    ├── cache/         # 缓存服务
    └── utils/         # 工具函数
```

## 4. 数据流设计

### 4.1 烹饪模式数据流
```
用户选择菜谱 → 加载菜谱数据 → 初始化烹饪状态
     ↓
开始烹饪 → 播放当前步骤语音 → 启动倒计时
     ↓
倒计时结束 → 自动播放下一步骤 → 更新UI状态
     ↓
完成烹饪 → 生成成就数据 → 保存烹饪记录 → 展示分享卡片
```

### 4.2 离线数据同步策略
```
在线模式: API → 本地缓存 → UI展示
离线模式: 本地缓存 → UI展示
同步策略: 网络恢复时自动同步用户行为数据
```

## 5. 性能优化策略

### 5.1 前端优化
- **懒加载**: 菜谱图片和音频文件按需加载
- **预加载**: 当前步骤的下一步语音提前加载
- **内存管理**: 及时释放不用的音频资源
- **UI优化**: 使用虚拟列表优化长列表性能

### 5.2 后端优化
- **缓存策略**: 热门菜谱数据Redis缓存
- **CDN加速**: 静态资源（图片、音频）CDN分发
- **数据库优化**: 索引优化，读写分离
- **API优化**: GraphQL减少过度获取，分页加载

## 6. 安全性设计

### 6.1 数据安全
- **API认证**: JWT token认证
- **数据加密**: 敏感数据库内容加密
- **输入验证**: 所有用户输入严格验证
- **权限控制**: 基于角色的访问控制

### 6.2 业务安全
- **防刷机制**: API调用频率限制
- **内容审核**: UGC内容机器+人工审核
- **隐私保护**: 用户数据匿名化处理

## 7. 监控与运维

### 7.1 应用监控
- **性能监控**: 语音播报延迟、页面加载时间
- **错误监控**: 崩溃率、API错误率
- **用户行为**: 烹饪完成率、功能使用统计
- **业务指标**: DAU、留存率、分享率

### 7.2 基础设施监控
- **服务监控**: CPU、内存、磁盘使用率
- **数据库监控**: 查询性能、连接数
- **网络监控**: API响应时间、CDN命中率

## 8. 扩展性考虑

### 8.1 水平扩展
- **微服务架构**: 服务间解耦，独立扩展
- **数据库分片**: 按用户ID或地域分片
- **缓存集群**: Redis Cluster支持高并发

### 8.2 功能扩展
- **插件化设计**: 语音风格、UI主题可插拔
- **国际化支持**: 多语言、多地区适配
- **平台扩展**: 支持Web端、智能音箱等