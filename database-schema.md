# 🗄️ 做饭助手 App - 数据库设计

## 1. 数据库设计原则

- **标准化**: 减少数据冗余，保持数据一致性
- **性能优化**: 针对查询模式设计索引
- **可扩展性**: 支持后续功能扩展
- **数据完整性**: 外键约束和数据验证

## 2. 核心表结构

### 2.1 用户相关表

#### users (用户表)
```sql
CREATE TABLE users (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    username VARCHAR(50) UNIQUE NOT NULL,
    email VARCHAR(100) UNIQUE,
    phone VARCHAR(20),
    avatar_url TEXT,
    nickname VARCHAR(100),
    bio TEXT,
    preference JSONB, -- 饮食偏好：{vegetarian: true, spicy_level: 3}
    created_at TIMESTAMP WITH TIME ZONE DEFAULT NOW(),
    updated_at TIMESTAMP WITH TIME ZONE DEFAULT NOW(),
    last_login_at TIMESTAMP WITH TIME ZONE,
    is_active BOOLEAN DEFAULT true
);

-- 索引
CREATE INDEX idx_users_email ON users(email);
CREATE INDEX idx_users_phone ON users(phone);
CREATE INDEX idx_users_created_at ON users(created_at);
```

#### user_profiles (用户扩展信息)
```sql
CREATE TABLE user_profiles (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    user_id UUID NOT NULL REFERENCES users(id) ON DELETE CASCADE,
    cooking_level INTEGER DEFAULT 1, -- 烹饪等级 1-5
    total_recipes_completed INTEGER DEFAULT 0,
    total_cooking_time INTEGER DEFAULT 0, -- 总烹饪时间(分钟)
    consecutive_days INTEGER DEFAULT 0, -- 连续做饭天数
    favorite_cuisines TEXT[], -- 喜欢的菜系
    dietary_restrictions TEXT[], -- 饮食限制
    kitchen_equipment JSONB, -- 厨房设备: {oven: true, microwave: false}
    created_at TIMESTAMP WITH TIME ZONE DEFAULT NOW(),
    updated_at TIMESTAMP WITH TIME ZONE DEFAULT NOW()
);

CREATE UNIQUE INDEX idx_user_profiles_user_id ON user_profiles(user_id);
```

### 2.2 菜谱相关表

#### categories (菜谱分类)
```sql
CREATE TABLE categories (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    name VARCHAR(100) NOT NULL,
    name_en VARCHAR(100),
    description TEXT,
    icon_url TEXT,
    color VARCHAR(7), -- 主题色 #FF5722
    sort_order INTEGER DEFAULT 0,
    is_active BOOLEAN DEFAULT true,
    created_at TIMESTAMP WITH TIME ZONE DEFAULT NOW()
);

-- 预设分类数据
INSERT INTO categories (name, name_en, description, color) VALUES
('快手菜', 'quick', '30分钟内完成', '#FF5722'),
('减脂健康', 'healthy', '低卡低脂菜谱', '#4CAF50'),
('家庭聚餐', 'family', '适合多人份', '#2196F3'),
('下饭菜', 'rice', '经典下饭菜', '#FF9800'),
('汤品', 'soup', '各类汤品', '#9C27B0');
```

#### recipes (菜谱主表)
```sql
CREATE TABLE recipes (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    title VARCHAR(200) NOT NULL,
    title_en VARCHAR(200),
    description TEXT,
    cover_image_url TEXT NOT NULL,
    difficulty_level INTEGER DEFAULT 1, -- 1-5 难度等级
    servings INTEGER DEFAULT 2, -- 几人份
    prep_time INTEGER, -- 准备时间(分钟)
    cook_time INTEGER, -- 烹饪时间(分钟)
    total_time INTEGER, -- 总时间(分钟)
    calories_per_serving INTEGER, -- 每份卡路里
    category_id UUID REFERENCES categories(id),
    author_id UUID REFERENCES users(id), -- 作者(官方/用户)
    is_featured BOOLEAN DEFAULT false, -- 是否精选
    is_official BOOLEAN DEFAULT false, -- 是否官方菜谱
    status VARCHAR(20) DEFAULT 'published', -- draft, published, archived
    view_count INTEGER DEFAULT 0,
    like_count INTEGER DEFAULT 0,
    completed_count INTEGER DEFAULT 0, -- 完成次数
    tags TEXT[], -- 标签：['川菜', '辣', '下酒菜']
    nutrition_info JSONB, -- 营养信息
    created_at TIMESTAMP WITH TIME ZONE DEFAULT NOW(),
    updated_at TIMESTAMP WITH TIME ZONE DEFAULT NOW(),
    published_at TIMESTAMP WITH TIME ZONE
);

-- 索引
CREATE INDEX idx_recipes_category_id ON recipes(category_id);
CREATE INDEX idx_recipes_author_id ON recipes(author_id);
CREATE INDEX idx_recipes_status ON recipes(status);
CREATE INDEX idx_recipes_is_featured ON recipes(is_featured);
CREATE INDEX idx_recipes_difficulty_level ON recipes(difficulty_level);
CREATE INDEX idx_recipes_total_time ON recipes(total_time);
CREATE INDEX idx_recipes_tags ON recipes USING GIN(tags);
CREATE INDEX idx_recipes_published_at ON recipes(published_at);
```

#### recipe_ingredients (菜谱食材)
```sql
CREATE TABLE recipe_ingredients (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    recipe_id UUID NOT NULL REFERENCES recipes(id) ON DELETE CASCADE,
    name VARCHAR(100) NOT NULL, -- 食材名称
    amount DECIMAL(10,2), -- 用量
    unit VARCHAR(20), -- 单位：克、个、勺、适量
    category VARCHAR(50), -- 食材分类：主料、调料、配菜
    is_optional BOOLEAN DEFAULT false, -- 是否可选
    substitute TEXT, -- 替代品建议
    notes TEXT, -- 备注
    sort_order INTEGER DEFAULT 0,
    created_at TIMESTAMP WITH TIME ZONE DEFAULT NOW()
);

CREATE INDEX idx_recipe_ingredients_recipe_id ON recipe_ingredients(recipe_id);
```

#### recipe_steps (菜谱步骤)
```sql
CREATE TABLE recipe_steps (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    recipe_id UUID NOT NULL REFERENCES recipes(id) ON DELETE CASCADE,
    step_number INTEGER NOT NULL,
    title VARCHAR(200), -- 步骤标题
    description TEXT NOT NULL, -- 步骤描述
    image_url TEXT, -- 步骤图片
    estimated_time INTEGER, -- 预估时间(秒)
    temperature VARCHAR(50), -- 温度：中火、大火、180°C
    tips TEXT, -- 小贴士
    voice_script TEXT, -- 语音播报文本
    voice_audio_url TEXT, -- 预生成语音文件URL
    is_timer_step BOOLEAN DEFAULT false, -- 是否需要计时
    created_at TIMESTAMP WITH TIME ZONE DEFAULT NOW()
);

CREATE INDEX idx_recipe_steps_recipe_id ON recipe_steps(recipe_id);
CREATE UNIQUE INDEX idx_recipe_steps_recipe_step ON recipe_steps(recipe_id, step_number);
```

### 2.3 烹饪记录表

#### cooking_sessions (烹饪会话)
```sql
CREATE TABLE cooking_sessions (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    user_id UUID NOT NULL REFERENCES users(id),
    recipe_id UUID NOT NULL REFERENCES recipes(id),
    status VARCHAR(20) DEFAULT 'in_progress', -- in_progress, completed, abandoned
    current_step INTEGER DEFAULT 1,
    start_time TIMESTAMP WITH TIME ZONE DEFAULT NOW(),
    end_time TIMESTAMP WITH TIME ZONE,
    total_duration INTEGER, -- 实际烹饪时长(秒)
    modifications JSONB, -- 用户修改：{skip_steps: [2, 3], extra_time: 300}
    notes TEXT, -- 用户备注
    rating INTEGER, -- 1-5星评分
    photos TEXT[], -- 完成照片URL数组
    shared_at TIMESTAMP WITH TIME ZONE, -- 分享时间
    created_at TIMESTAMP WITH TIME ZONE DEFAULT NOW()
);

CREATE INDEX idx_cooking_sessions_user_id ON cooking_sessions(user_id);
CREATE INDEX idx_cooking_sessions_recipe_id ON cooking_sessions(recipe_id);
CREATE INDEX idx_cooking_sessions_status ON cooking_sessions(status);
CREATE INDEX idx_cooking_sessions_start_time ON cooking_sessions(start_time);
```

#### cooking_step_logs (烹饪步骤日志)
```sql
CREATE TABLE cooking_step_logs (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    session_id UUID NOT NULL REFERENCES cooking_sessions(id) ON DELETE CASCADE,
    step_number INTEGER NOT NULL,
    start_time TIMESTAMP WITH TIME ZONE NOT NULL,
    end_time TIMESTAMP WITH TIME ZONE,
    actual_duration INTEGER, -- 实际耗时(秒)
    was_skipped BOOLEAN DEFAULT false,
    user_notes TEXT,
    created_at TIMESTAMP WITH TIME ZONE DEFAULT NOW()
);

CREATE INDEX idx_cooking_step_logs_session_id ON cooking_step_logs(session_id);
```

### 2.4 成就系统表

#### achievements (成就定义)
```sql
CREATE TABLE achievements (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    name VARCHAR(100) NOT NULL,
    name_en VARCHAR(100),
    description TEXT NOT NULL,
    icon_url TEXT,
    badge_url TEXT, -- 徽章图片
    type VARCHAR(50) NOT NULL, -- count, streak, time, special
    condition_data JSONB NOT NULL, -- 达成条件：{recipes_count: 10, consecutive_days: 7}
    points INTEGER DEFAULT 0, -- 成就积分
    rarity VARCHAR(20) DEFAULT 'common', -- common, rare, epic, legendary
    is_hidden BOOLEAN DEFAULT false, -- 隐藏成就
    is_active BOOLEAN DEFAULT true,
    created_at TIMESTAMP WITH TIME ZONE DEFAULT NOW()
);

-- 预设成就数据
INSERT INTO achievements (name, description, type, condition_data, points, rarity) VALUES
('初出茅庐', '完成第1道菜谱', 'count', '{"recipes_count": 1}', 100, 'common'),
('小有所成', '完成10道菜谱', 'count', '{"recipes_count": 10}', 500, 'rare'),
('坚持不懈', '连续7天做饭', 'streak', '{"consecutive_days": 7}', 300, 'rare'),
('速度之王', '30分钟内完成一道菜', 'time', '{"max_duration": 1800}', 200, 'common');
```

#### user_achievements (用户成就)
```sql
CREATE TABLE user_achievements (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    user_id UUID NOT NULL REFERENCES users(id),
    achievement_id UUID NOT NULL REFERENCES achievements(id),
    progress INTEGER DEFAULT 0, -- 当前进度
    is_completed BOOLEAN DEFAULT false,
    completed_at TIMESTAMP WITH TIME ZONE,
    session_id UUID REFERENCES cooking_sessions(id), -- 触发成就的会话
    created_at TIMESTAMP WITH TIME ZONE DEFAULT NOW(),
    UNIQUE(user_id, achievement_id)
);

CREATE INDEX idx_user_achievements_user_id ON user_achievements(user_id);
CREATE INDEX idx_user_achievements_completed ON user_achievements(is_completed);
```

### 2.5 用户互动表

#### user_recipe_interactions (用户菜谱互动)
```sql
CREATE TABLE user_recipe_interactions (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    user_id UUID NOT NULL REFERENCES users(id),
    recipe_id UUID NOT NULL REFERENCES recipes(id),
    interaction_type VARCHAR(20) NOT NULL, -- like, favorite, view
    created_at TIMESTAMP WITH TIME ZONE DEFAULT NOW(),
    UNIQUE(user_id, recipe_id, interaction_type)
);

CREATE INDEX idx_user_recipe_interactions_user_id ON user_recipe_interactions(user_id);
CREATE INDEX idx_user_recipe_interactions_recipe_id ON user_recipe_interactions(recipe_id);
```

#### user_recipe_comments (用户评论)
```sql
CREATE TABLE user_recipe_comments (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    user_id UUID NOT NULL REFERENCES users(id),
    recipe_id UUID NOT NULL REFERENCES recipes(id),
    session_id UUID REFERENCES cooking_sessions(id),
    content TEXT NOT NULL,
    rating INTEGER, -- 1-5星
    photos TEXT[], -- 评论图片
    is_verified BOOLEAN DEFAULT false, -- 是否已验证实做
    like_count INTEGER DEFAULT 0,
    reply_to UUID REFERENCES user_recipe_comments(id), -- 回复评论
    status VARCHAR(20) DEFAULT 'published', -- published, hidden, deleted
    created_at TIMESTAMP WITH TIME ZONE DEFAULT NOW(),
    updated_at TIMESTAMP WITH TIME ZONE DEFAULT NOW()
);

CREATE INDEX idx_user_recipe_comments_recipe_id ON user_recipe_comments(recipe_id);
CREATE INDEX idx_user_recipe_comments_user_id ON user_recipe_comments(user_id);
```

## 3. 视图和存储过程

### 3.1 常用查询视图

#### 菜谱统计视图
```sql
CREATE VIEW recipe_stats AS
SELECT 
    r.id,
    r.title,
    r.view_count,
    r.like_count,
    r.completed_count,
    COALESCE(AVG(c.rating), 0) as avg_rating,
    COUNT(c.id) as comment_count
FROM recipes r
LEFT JOIN user_recipe_comments c ON r.id = c.recipe_id AND c.status = 'published'
GROUP BY r.id, r.title, r.view_count, r.like_count, r.completed_count;
```

#### 用户成就进度视图
```sql
CREATE VIEW user_achievement_progress AS
SELECT 
    u.id as user_id,
    u.username,
    COUNT(ua.id) FILTER (WHERE ua.is_completed = true) as completed_achievements,
    COUNT(a.id) as total_achievements,
    COALESCE(SUM(a.points) FILTER (WHERE ua.is_completed = true), 0) as total_points
FROM users u
CROSS JOIN achievements a
LEFT JOIN user_achievements ua ON u.id = ua.user_id AND a.id = ua.achievement_id
WHERE a.is_active = true
GROUP BY u.id, u.username;
```

### 3.2 触发器

#### 更新菜谱完成次数
```sql
CREATE OR REPLACE FUNCTION update_recipe_completed_count()
RETURNS TRIGGER AS $$
BEGIN
    IF NEW.status = 'completed' AND OLD.status != 'completed' THEN
        UPDATE recipes 
        SET completed_count = completed_count + 1,
            updated_at = NOW()
        WHERE id = NEW.recipe_id;
    END IF;
    RETURN NEW;
END;
$$ LANGUAGE plpgsql;

CREATE TRIGGER trigger_update_recipe_completed_count
    AFTER UPDATE ON cooking_sessions
    FOR EACH ROW
    EXECUTE FUNCTION update_recipe_completed_count();
```

## 4. 数据分片策略

### 4.1 按用户分片
```sql
-- 用户数据按 user_id 进行哈希分片
-- 分片键：user_id
-- 分片数：8个分片（可根据数据量调整）

-- 示例分片表
CREATE TABLE cooking_sessions_shard_0 (
    LIKE cooking_sessions INCLUDING ALL,
    CHECK (hashtext(user_id::text) % 8 = 0)
) INHERITS (cooking_sessions);

CREATE TABLE cooking_sessions_shard_1 (
    LIKE cooking_sessions INCLUDING ALL,
    CHECK (hashtext(user_id::text) % 8 = 1)
) INHERITS (cooking_sessions);
```

## 5. 索引优化策略

### 5.1 复合索引
```sql
-- 菜谱搜索优化
CREATE INDEX idx_recipes_search ON recipes(category_id, difficulty_level, total_time) 
WHERE status = 'published';

-- 用户烹饪历史查询
CREATE INDEX idx_cooking_sessions_user_recent ON cooking_sessions(user_id, start_time DESC);

-- 热门菜谱查询
CREATE INDEX idx_recipes_popular ON recipes(completed_count DESC, like_count DESC) 
WHERE is_featured = true;
```

### 5.2 全文搜索索引
```sql
-- 菜谱标题和描述全文搜索
ALTER TABLE recipes ADD COLUMN search_vector tsvector;

CREATE INDEX idx_recipes_search_vector ON recipes USING GIN(search_vector);

-- 更新搜索向量的触发器
CREATE OR REPLACE FUNCTION update_recipe_search_vector()
RETURNS TRIGGER AS $$
BEGIN
    NEW.search_vector := to_tsvector('chinese', COALESCE(NEW.title, '') || ' ' || COALESCE(NEW.description, ''));
    RETURN NEW;
END;
$$ LANGUAGE plpgsql;

CREATE TRIGGER trigger_update_recipe_search_vector
    BEFORE INSERT OR UPDATE ON recipes
    FOR EACH ROW
    EXECUTE FUNCTION update_recipe_search_vector();
```

## 6. 数据备份和恢复策略

### 6.1 备份策略
- **每日全量备份**: 凌晨2点执行，保留30天
- **每小时增量备份**: 工作时间执行，保留24小时
- **实时WAL备份**: 流复制到备用服务器

### 6.2 恢复测试
- **每周恢复测试**: 验证备份可用性
- **灾难恢复演练**: 每月进行完整恢复测试