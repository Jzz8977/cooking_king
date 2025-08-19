# 🔌 做饭助手 App - API 接口规范

## 1. API 设计原则

- **RESTful 设计**: 使用标准HTTP方法和状态码
- **版本控制**: URL路径版本控制 `/api/v1/`
- **统一响应格式**: 标准化的响应结构
- **认证授权**: JWT Token认证
- **速率限制**: API调用频率限制
- **错误处理**: 详细的错误码和错误信息

## 2. 通用响应格式

### 2.1 成功响应
```json
{
  "success": true,
  "data": {},
  "message": "操作成功",
  "timestamp": "2024-01-01T00:00:00Z",
  "request_id": "uuid"
}
```

### 2.2 错误响应
```json
{
  "success": false,
  "error": {
    "code": "RECIPE_NOT_FOUND",
    "message": "菜谱不存在",
    "details": {}
  },
  "timestamp": "2024-01-01T00:00:00Z",
  "request_id": "uuid"
}
```

### 2.3 分页响应
```json
{
  "success": true,
  "data": {
    "items": [],
    "pagination": {
      "page": 1,
      "limit": 20,
      "total": 100,
      "total_pages": 5,
      "has_next": true,
      "has_prev": false
    }
  }
}
```

## 3. 认证相关 API

### 3.1 用户注册
```http
POST /api/v1/auth/register
Content-Type: application/json

{
  "username": "user123",
  "email": "user@example.com",
  "password": "password123",
  "nickname": "美食爱好者"
}
```

**响应**:
```json
{
  "success": true,
  "data": {
    "user": {
      "id": "uuid",
      "username": "user123",
      "email": "user@example.com",
      "nickname": "美食爱好者",
      "avatar_url": null,
      "created_at": "2024-01-01T00:00:00Z"
    },
    "token": "jwt_token_here"
  }
}
```

### 3.2 用户登录
```http
POST /api/v1/auth/login
Content-Type: application/json

{
  "username": "user123",
  "password": "password123"
}
```

### 3.3 刷新Token
```http
POST /api/v1/auth/refresh
Authorization: Bearer {refresh_token}
```

### 3.4 退出登录
```http
POST /api/v1/auth/logout
Authorization: Bearer {access_token}
```

## 4. 用户相关 API

### 4.1 获取用户信息
```http
GET /api/v1/users/profile
Authorization: Bearer {access_token}
```

**响应**:
```json
{
  "success": true,
  "data": {
    "user": {
      "id": "uuid",
      "username": "user123",
      "nickname": "美食爱好者",
      "avatar_url": "https://cdn.example.com/avatar.jpg",
      "bio": "热爱烹饪的程序员",
      "cooking_level": 3,
      "total_recipes_completed": 25,
      "total_cooking_time": 1800,
      "consecutive_days": 7,
      "favorite_cuisines": ["川菜", "粤菜"],
      "dietary_restrictions": ["不吃辣"],
      "kitchen_equipment": {
        "oven": true,
        "microwave": true,
        "air_fryer": false
      }
    }
  }
}
```

### 4.2 更新用户信息
```http
PUT /api/v1/users/profile
Authorization: Bearer {access_token}
Content-Type: application/json

{
  "nickname": "新昵称",
  "bio": "更新的个人简介",
  "favorite_cuisines": ["川菜", "湘菜"],
  "kitchen_equipment": {
    "oven": true,
    "microwave": true,
    "air_fryer": true
  }
}
```

### 4.3 上传头像
```http
POST /api/v1/users/avatar
Authorization: Bearer {access_token}
Content-Type: multipart/form-data

avatar: [file]
```

## 5. 菜谱相关 API

### 5.1 获取菜谱列表
```http
GET /api/v1/recipes?page=1&limit=20&category=快手菜&difficulty=1,2&time_max=30&search=宫保鸡丁
Authorization: Bearer {access_token}
```

**查询参数**:
- `page`: 页码 (默认: 1)
- `limit`: 每页数量 (默认: 20, 最大: 100)
- `category`: 分类名称或ID
- `difficulty`: 难度等级 (1-5)，可多选用逗号分隔
- `time_max`: 最大烹饪时间(分钟)
- `search`: 搜索关键词
- `sort`: 排序方式 (popular, newest, quickest)
- `featured`: 是否只显示精选 (true/false)

**响应**:
```json
{
  "success": true,
  "data": {
    "items": [
      {
        "id": "uuid",
        "title": "宫保鸡丁",
        "description": "经典川菜，下饭神器",
        "cover_image_url": "https://cdn.example.com/recipe1.jpg",
        "difficulty_level": 2,
        "servings": 2,
        "prep_time": 15,
        "cook_time": 10,
        "total_time": 25,
        "calories_per_serving": 320,
        "category": {
          "id": "uuid",
          "name": "川菜",
          "color": "#FF5722"
        },
        "tags": ["下饭菜", "经典", "鸡肉"],
        "author": {
          "id": "uuid",
          "nickname": "官方主厨",
          "avatar_url": "https://cdn.example.com/chef.jpg"
        },
        "stats": {
          "view_count": 1250,
          "like_count": 89,
          "completed_count": 156,
          "avg_rating": 4.5
        },
        "user_interaction": {
          "is_liked": false,
          "is_favorited": true,
          "has_completed": false
        }
      }
    ],
    "pagination": {
      "page": 1,
      "limit": 20,
      "total": 150,
      "total_pages": 8,
      "has_next": true,
      "has_prev": false
    }
  }
}
```

### 5.2 获取菜谱详情
```http
GET /api/v1/recipes/{recipe_id}
Authorization: Bearer {access_token}
```

**响应**:
```json
{
  "success": true,
  "data": {
    "recipe": {
      "id": "uuid",
      "title": "宫保鸡丁",
      "description": "宫保鸡丁是四川省传统名菜...",
      "cover_image_url": "https://cdn.example.com/recipe1.jpg",
      "difficulty_level": 2,
      "servings": 2,
      "prep_time": 15,
      "cook_time": 10,
      "total_time": 25,
      "calories_per_serving": 320,
      "category": {
        "id": "uuid",
        "name": "川菜",
        "color": "#FF5722"
      },
      "ingredients": [
        {
          "id": "uuid",
          "name": "鸡胸肉",
          "amount": 300,
          "unit": "克",
          "category": "主料",
          "is_optional": false,
          "substitute": "鸡腿肉",
          "notes": "切丁备用"
        },
        {
          "id": "uuid",
          "name": "花生米",
          "amount": 50,
          "unit": "克",
          "category": "配菜",
          "is_optional": false
        }
      ],
      "steps": [
        {
          "id": "uuid",
          "step_number": 1,
          "title": "准备食材",
          "description": "将鸡胸肉切成1cm见方的小丁，用料酒和生抽腌制10分钟",
          "image_url": "https://cdn.example.com/step1.jpg",
          "estimated_time": 600,
          "temperature": "常温",
          "tips": "鸡肉切丁要均匀，腌制时间不要太长",
          "voice_script": "首先将鸡胸肉切成一厘米见方的小丁，然后用料酒和生抽腌制十分钟",
          "voice_audio_url": "https://cdn.example.com/voice/step1.mp3",
          "is_timer_step": true
        }
      ],
      "nutrition_info": {
        "calories": 320,
        "protein": 28,
        "carbs": 12,
        "fat": 18,
        "fiber": 3,
        "sodium": 800
      },
      "tags": ["下饭菜", "经典", "鸡肉"],
      "author": {
        "id": "uuid",
        "nickname": "官方主厨",
        "avatar_url": "https://cdn.example.com/chef.jpg"
      },
      "stats": {
        "view_count": 1250,
        "like_count": 89,
        "completed_count": 156,
        "avg_rating": 4.5
      },
      "user_interaction": {
        "is_liked": false,
        "is_favorited": true,
        "has_completed": false
      }
    }
  }
}
```

### 5.3 点赞/取消点赞菜谱
```http
POST /api/v1/recipes/{recipe_id}/like
Authorization: Bearer {access_token}
```

### 5.4 收藏/取消收藏菜谱
```http
POST /api/v1/recipes/{recipe_id}/favorite
Authorization: Bearer {access_token}
```

### 5.5 获取菜谱分类
```http
GET /api/v1/recipes/categories
```

**响应**:
```json
{
  "success": true,
  "data": {
    "categories": [
      {
        "id": "uuid",
        "name": "快手菜",
        "name_en": "quick",
        "description": "30分钟内完成",
        "icon_url": "https://cdn.example.com/icon_quick.svg",
        "color": "#FF5722",
        "recipe_count": 45
      }
    ]
  }
}
```

## 6. 烹饪相关 API

### 6.1 开始烹饪
```http
POST /api/v1/cooking/sessions
Authorization: Bearer {access_token}
Content-Type: application/json

{
  "recipe_id": "uuid",
  "servings": 2
}
```

**响应**:
```json
{
  "success": true,
  "data": {
    "session": {
      "id": "uuid",
      "recipe_id": "uuid",
      "user_id": "uuid",
      "status": "in_progress",
      "current_step": 1,
      "total_steps": 8,
      "start_time": "2024-01-01T10:00:00Z",
      "servings": 2
    }
  }
}
```

### 6.2 获取烹饪会话详情
```http
GET /api/v1/cooking/sessions/{session_id}
Authorization: Bearer {access_token}
```

### 6.3 更新烹饪进度
```http
PUT /api/v1/cooking/sessions/{session_id}
Authorization: Bearer {access_token}
Content-Type: application/json

{
  "current_step": 3,
  "action": "next_step", // next_step, prev_step, pause, resume
  "step_duration": 300, // 当前步骤实际耗时(秒)
  "notes": "这步骤挺简单的"
}
```

### 6.4 完成烹饪
```http
POST /api/v1/cooking/sessions/{session_id}/complete
Authorization: Bearer {access_token}
Content-Type: application/json

{
  "rating": 5,
  "notes": "味道很棒！",
  "photos": ["https://cdn.example.com/my_dish1.jpg"],
  "modifications": {
    "skip_steps": [2],
    "extra_ingredients": ["香菜"],
    "cooking_time_adjustment": 300
  }
}
```

**响应**:
```json
{
  "success": true,
  "data": {
    "session": {
      "id": "uuid",
      "status": "completed",
      "total_duration": 1800,
      "rating": 5,
      "photos": ["https://cdn.example.com/my_dish1.jpg"]
    },
    "achievements": [
      {
        "id": "uuid",
        "name": "初出茅庐",
        "description": "完成第1道菜谱",
        "badge_url": "https://cdn.example.com/badge1.png",
        "points": 100,
        "is_new": true
      }
    ],
    "share_card": {
      "id": "uuid",
      "image_url": "https://cdn.example.com/share_card.jpg",
      "title": "我完成了宫保鸡丁！",
      "subtitle": "用时30分钟，获得100积分"
    }
  }
}
```

### 6.5 获取烹饪历史
```http
GET /api/v1/cooking/sessions/history?page=1&limit=20&status=completed
Authorization: Bearer {access_token}
```

## 7. 语音相关 API

### 7.1 获取步骤语音
```http
GET /api/v1/voice/steps/{step_id}?style=default&speed=1.0
Authorization: Bearer {access_token}
```

**查询参数**:
- `style`: 语音风格 (default, energetic, humorous)
- `speed`: 语音速度 (0.5-2.0)

**响应**:
```json
{
  "success": true,
  "data": {
    "audio_url": "https://cdn.example.com/voice/step1_default_1.0.mp3",
    "duration": 15.5,
    "text": "首先将鸡胸肉切成一厘米见方的小丁...",
    "cache_expires": "2024-01-02T00:00:00Z"
  }
}
```

### 7.2 生成自定义语音
```http
POST /api/v1/voice/generate
Authorization: Bearer {access_token}
Content-Type: application/json

{
  "text": "自定义语音文本",
  "style": "default",
  "speed": 1.0
}
```

## 8. 成就相关 API

### 8.1 获取用户成就
```http
GET /api/v1/achievements/user?status=all
Authorization: Bearer {access_token}
```

**查询参数**:
- `status`: 成就状态 (all, completed, in_progress, locked)

**响应**:
```json
{
  "success": true,
  "data": {
    "achievements": [
      {
        "id": "uuid",
        "name": "初出茅庐",
        "description": "完成第1道菜谱",
        "icon_url": "https://cdn.example.com/icon.png",
        "badge_url": "https://cdn.example.com/badge.png",
        "type": "count",
        "points": 100,
        "rarity": "common",
        "progress": 1,
        "target": 1,
        "is_completed": true,
        "completed_at": "2024-01-01T10:30:00Z"
      }
    ],
    "summary": {
      "total_points": 500,
      "completed_count": 3,
      "total_count": 15,
      "next_achievement": {
        "id": "uuid",
        "name": "小有所成",
        "progress": 3,
        "target": 10
      }
    }
  }
}
```

### 8.2 获取成就排行榜
```http
GET /api/v1/achievements/leaderboard?type=points&period=month&limit=50
```

## 9. 文件上传 API

### 9.1 获取上传凭证
```http
POST /api/v1/upload/presign
Authorization: Bearer {access_token}
Content-Type: application/json

{
  "filename": "my_dish.jpg",
  "content_type": "image/jpeg",
  "purpose": "cooking_photo" // avatar, cooking_photo, recipe_cover
}
```

**响应**:
```json
{
  "success": true,
  "data": {
    "upload_url": "https://storage.example.com/presigned-url",
    "file_url": "https://cdn.example.com/files/uuid/my_dish.jpg",
    "expires_at": "2024-01-01T11:00:00Z",
    "fields": {
      "key": "files/uuid/my_dish.jpg",
      "policy": "base64_policy",
      "signature": "signature"
    }
  }
}
```

## 10. 搜索 API

### 10.1 全局搜索
```http
GET /api/v1/search?q=宫保鸡丁&type=recipes&page=1&limit=20
Authorization: Bearer {access_token}
```

**查询参数**:
- `q`: 搜索关键词
- `type`: 搜索类型 (recipes, users, all)
- `page`: 页码
- `limit`: 每页数量

### 10.2 搜索建议
```http
GET /api/v1/search/suggestions?q=宫保
Authorization: Bearer {access_token}
```

**响应**:
```json
{
  "success": true,
  "data": {
    "suggestions": [
      {
        "text": "宫保鸡丁",
        "type": "recipe",
        "count": 5
      },
      {
        "text": "宫保虾仁",
        "type": "recipe", 
        "count": 2
      }
    ]
  }
}
```

## 11. 系统 API

### 11.1 健康检查
```http
GET /api/v1/health
```

### 11.2 获取系统配置
```http
GET /api/v1/config
```

**响应**:
```json
{
  "success": true,
  "data": {
    "app_version": "1.0.0",
    "api_version": "v1",
    "voice_styles": ["default", "energetic", "humorous"],
    "max_upload_size": 10485760,
    "supported_languages": ["zh-CN", "en-US"],
    "features": {
      "voice_generation": true,
      "offline_mode": true,
      "achievement_system": true
    }
  }
}
```

## 12. 错误码定义

| 错误码 | HTTP状态码 | 说明 |
|--------|------------|------|
| SUCCESS | 200 | 成功 |
| INVALID_REQUEST | 400 | 请求参数错误 |
| UNAUTHORIZED | 401 | 未认证 |
| FORBIDDEN | 403 | 无权限 |
| NOT_FOUND | 404 | 资源不存在 |
| CONFLICT | 409 | 资源冲突 |
| RATE_LIMIT_EXCEEDED | 429 | 请求频率超限 |
| INTERNAL_ERROR | 500 | 服务器内部错误 |
| USER_NOT_FOUND | 404 | 用户不存在 |
| RECIPE_NOT_FOUND | 404 | 菜谱不存在 |
| SESSION_NOT_FOUND | 404 | 烹饪会话不存在 |
| SESSION_ALREADY_COMPLETED | 409 | 烹饪会话已完成 |
| INVALID_STEP | 400 | 无效的烹饪步骤 |
| VOICE_GENERATION_FAILED | 500 | 语音生成失败 |
| UPLOAD_FAILED | 500 | 文件上传失败 |
| ACHIEVEMENT_ALREADY_COMPLETED | 409 | 成就已完成 |

## 13. 速率限制

| 接口类型 | 限制 |
|----------|------|
| 认证相关 | 10次/分钟 |
| 搜索接口 | 60次/分钟 |
| 语音生成 | 30次/分钟 |
| 文件上传 | 20次/分钟 |
| 其他接口 | 100次/分钟 |

## 14. 认证说明

### 14.1 JWT Token结构
```json
{
  "header": {
    "alg": "HS256",
    "typ": "JWT"
  },
  "payload": {
    "user_id": "uuid",
    "username": "user123",
    "iat": 1640995200,
    "exp": 1640999800,
    "scope": "user"
  }
}
```

### 14.2 请求头格式
```http
Authorization: Bearer {access_token}
Content-Type: application/json
X-Client-Version: 1.0.0
X-Platform: ios
```