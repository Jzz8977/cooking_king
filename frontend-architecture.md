# 📱 做饭助手 App - 前端架构设计

## 1. 前端技术栈选择

### 1.1 框架对比分析

| 技术栈 | 优势 | 劣势 | 推荐度 |
|--------|------|------|--------|
| **React Native** | 跨平台、生态成熟、开发效率高 | 性能不如原生、调试复杂 | ⭐⭐⭐⭐⭐ |
| **Flutter** | 性能优秀、UI一致性好 | 生态相对较新、包大小 | ⭐⭐⭐⭐ |
| **原生开发** | 性能最佳、平台特性完整 | 开发成本高、维护复杂 | ⭐⭐⭐ |

**推荐选择**: React Native + TypeScript

### 1.2 核心技术栈
```typescript
// 主要依赖
{
  "framework": "React Native 0.72+",
  "language": "TypeScript 5.0+",
  "stateManagement": "Redux Toolkit + RTK Query",
  "navigation": "React Navigation 6",
  "ui": "React Native Elements + Styled Components",
  "animation": "React Native Reanimated 3",
  "audio": "React Native Sound",
  "storage": "React Native Async Storage",
  "networking": "Axios + React Query",
  "testing": "Jest + React Native Testing Library"
}
```

## 2. 项目目录结构

### 2.1 整体目录架构
```
src/
├── components/              # 可复用组件
│   ├── common/             # 通用组件
│   │   ├── Button/
│   │   ├── Input/
│   │   ├── Card/
│   │   ├── Modal/
│   │   └── LoadingSpinner/
│   ├── recipe/             # 菜谱相关组件
│   │   ├── RecipeCard/
│   │   ├── IngredientList/
│   │   ├── StepCard/
│   │   └── NutritionInfo/
│   ├── cooking/            # 烹饪相关组件
│   │   ├── CookingTimer/
│   │   ├── VoicePlayer/
│   │   ├── StepNavigator/
│   │   └── ProgressIndicator/
│   └── achievement/        # 成就相关组件
│       ├── BadgeCard/
│       ├── ProgressBar/
│       └── ShareCard/
├── screens/                # 页面组件
│   ├── auth/              # 认证相关页面
│   │   ├── LoginScreen/
│   │   ├── RegisterScreen/
│   │   └── ForgotPasswordScreen/
│   ├── home/              # 首页相关
│   │   ├── HomeScreen/
│   │   ├── CategoryScreen/
│   │   └── SearchScreen/
│   ├── recipe/            # 菜谱相关页面
│   │   ├── RecipeListScreen/
│   │   ├── RecipeDetailScreen/
│   │   └── RecipeSearchScreen/
│   ├── cooking/           # 烹饪相关页面
│   │   ├── CookingModeScreen/
│   │   ├── CookingPrepScreen/
│   │   └── CookingCompleteScreen/
│   ├── profile/           # 个人中心
│   │   ├── ProfileScreen/
│   │   ├── AchievementScreen/
│   │   ├── HistoryScreen/
│   │   └── SettingsScreen/
│   └── tutorial/          # 引导页面
│       ├── OnboardingScreen/
│       └── CookingTutorialScreen/
├── navigation/            # 路由配置
│   ├── AppNavigator.tsx
│   ├── AuthNavigator.tsx
│   ├── MainNavigator.tsx
│   └── types.ts
├── store/                 # 状态管理
│   ├── slices/
│   │   ├── authSlice.ts
│   │   ├── recipeSlice.ts
│   │   ├── cookingSlice.ts
│   │   ├── userSlice.ts
│   │   └── achievementSlice.ts
│   ├── api/
│   │   ├── authApi.ts
│   │   ├── recipeApi.ts
│   │   ├── cookingApi.ts
│   │   └── achievementApi.ts
│   └── index.ts
├── services/              # 业务服务
│   ├── api/
│   │   ├── client.ts
│   │   ├── endpoints.ts
│   │   └── interceptors.ts
│   ├── audio/
│   │   ├── VoicePlayer.ts
│   │   ├── VoiceCache.ts
│   │   └── AudioManager.ts
│   ├── timer/
│   │   ├── CookingTimer.ts
│   │   └── TimerManager.ts
│   ├── storage/
│   │   ├── AsyncStorage.ts
│   │   ├── CacheManager.ts
│   │   └── OfflineManager.ts
│   └── analytics/
│       ├── EventTracker.ts
│       └── PerformanceMonitor.ts
├── hooks/                 # 自定义Hooks
│   ├── useAuth.ts
│   ├── useRecipe.ts
│   ├── useCooking.ts
│   ├── useVoice.ts
│   ├── useTimer.ts
│   ├── useNetworkStatus.ts
│   └── useAnalytics.ts
├── utils/                 # 工具函数
│   ├── constants.ts
│   ├── helpers.ts
│   ├── formatters.ts
│   ├── validators.ts
│   └── permissions.ts
├── types/                 # 类型定义
│   ├── api.ts
│   ├── recipe.ts
│   ├── cooking.ts
│   ├── user.ts
│   └── common.ts
├── assets/               # 静态资源
│   ├── images/
│   ├── icons/
│   ├── fonts/
│   └── sounds/
└── styles/               # 样式定义
    ├── theme.ts
    ├── colors.ts
    ├── typography.ts
    ├── spacing.ts
    └── global.ts
```

## 3. 核心组件设计

### 3.1 通用组件库

#### 3.1.1 Button 组件
```typescript
// src/components/common/Button/index.tsx
import React from 'react';
import { TouchableOpacity, Text, ActivityIndicator } from 'react-native';
import styled from 'styled-components/native';

interface ButtonProps {
  title: string;
  onPress: () => void;
  variant?: 'primary' | 'secondary' | 'danger' | 'ghost';
  size?: 'small' | 'medium' | 'large';
  disabled?: boolean;
  loading?: boolean;
  icon?: React.ReactNode;
  fullWidth?: boolean;
}

const StyledButton = styled(TouchableOpacity)<{
  variant: string;
  size: string;
  disabled: boolean;
  fullWidth: boolean;
}>`
  padding: ${props => getSizeStyle(props.size).padding};
  border-radius: 8px;
  background-color: ${props => getVariantStyle(props.variant, props.disabled).backgroundColor};
  border: ${props => getVariantStyle(props.variant, props.disabled).border};
  width: ${props => props.fullWidth ? '100%' : 'auto'};
  flex-direction: row;
  align-items: center;
  justify-content: center;
  opacity: ${props => props.disabled ? 0.6 : 1};
`;

const ButtonText = styled(Text)<{ variant: string; size: string }>`
  color: ${props => getVariantStyle(props.variant).textColor};
  font-size: ${props => getSizeStyle(props.size).fontSize}px;
  font-weight: 600;
  margin-left: ${props => props.children ? '8px' : '0px'};
`;

export const Button: React.FC<ButtonProps> = ({
  title,
  onPress,
  variant = 'primary',
  size = 'medium',
  disabled = false,
  loading = false,
  icon,
  fullWidth = false
}) => {
  return (
    <StyledButton
      variant={variant}
      size={size}
      disabled={disabled || loading}
      fullWidth={fullWidth}
      onPress={onPress}
      activeOpacity={0.8}
    >
      {loading ? (
        <ActivityIndicator 
          size="small" 
          color={getVariantStyle(variant).textColor} 
        />
      ) : (
        <>
          {icon && icon}
          <ButtonText variant={variant} size={size}>
            {title}
          </ButtonText>
        </>
      )}
    </StyledButton>
  );
};
```

#### 3.1.2 Card 组件
```typescript
// src/components/common/Card/index.tsx
import React from 'react';
import { View } from 'react-native';
import styled from 'styled-components/native';

interface CardProps {
  children: React.ReactNode;
  padding?: number;
  margin?: number;
  elevation?: number;
  backgroundColor?: string;
  borderRadius?: number;
  onPress?: () => void;
}

const StyledCard = styled(View)<CardProps>`
  background-color: ${props => props.backgroundColor || '#ffffff'};
  border-radius: ${props => props.borderRadius || 12}px;
  padding: ${props => props.padding || 16}px;
  margin: ${props => props.margin || 8}px;
  shadow-color: #000000;
  shadow-offset: 0px 2px;
  shadow-opacity: 0.1;
  shadow-radius: ${props => props.elevation || 4}px;
  elevation: ${props => props.elevation || 4};
`;

export const Card: React.FC<CardProps> = ({
  children,
  onPress,
  ...props
}) => {
  if (onPress) {
    return (
      <TouchableOpacity onPress={onPress} activeOpacity={0.9}>
        <StyledCard {...props}>
          {children}
        </StyledCard>
      </TouchableOpacity>
    );
  }
  
  return <StyledCard {...props}>{children}</StyledCard>;
};
```

### 3.2 菜谱组件

#### 3.2.1 RecipeCard 组件
```typescript
// src/components/recipe/RecipeCard/index.tsx
import React from 'react';
import { View, Text, Image, TouchableOpacity } from 'react-native';
import styled from 'styled-components/native';
import { Recipe } from '../../../types/recipe';
import { Card } from '../../common/Card';
import Icon from 'react-native-vector-icons/MaterialIcons';

interface RecipeCardProps {
  recipe: Recipe;
  onPress: (recipeId: string) => void;
  onLike?: (recipeId: string) => void;
  onFavorite?: (recipeId: string) => void;
}

const CardContainer = styled(Card)`
  margin: 8px;
  overflow: hidden;
`;

const ImageContainer = styled(View)`
  position: relative;
`;

const RecipeImage = styled(Image)`
  width: 100%;
  height: 180px;
  border-radius: 8px;
`;

const ImageOverlay = styled(View)`
  position: absolute;
  top: 8px;
  right: 8px;
  flex-direction: row;
`;

const ActionButton = styled(TouchableOpacity)`
  width: 32px;
  height: 32px;
  border-radius: 16px;
  background-color: rgba(255, 255, 255, 0.9);
  align-items: center;
  justify-content: center;
  margin-left: 8px;
`;

const ContentContainer = styled(View)`
  padding: 12px;
`;

const Title = styled(Text)`
  font-size: 16px;
  font-weight: 600;
  color: #333333;
  margin-bottom: 4px;
`;

const Description = styled(Text)`
  font-size: 14px;
  color: #666666;
  margin-bottom: 8px;
  line-height: 20px;
`;

const InfoRow = styled(View)`
  flex-direction: row;
  align-items: center;
  margin-bottom: 4px;
`;

const InfoText = styled(Text)`
  font-size: 12px;
  color: #888888;
  margin-left: 4px;
`;

const TagContainer = styled(View)`
  flex-direction: row;
  flex-wrap: wrap;
  margin-top: 8px;
`;

const Tag = styled(View)`
  background-color: #f0f0f0;
  border-radius: 12px;
  padding: 4px 8px;
  margin-right: 6px;
  margin-bottom: 4px;
`;

const TagText = styled(Text)`
  font-size: 10px;
  color: #666666;
`;

export const RecipeCard: React.FC<RecipeCardProps> = ({
  recipe,
  onPress,
  onLike,
  onFavorite
}) => {
  const handlePress = () => {
    onPress(recipe.id);
  };

  const handleLike = (e: any) => {
    e.stopPropagation();
    onLike?.(recipe.id);
  };

  const handleFavorite = (e: any) => {
    e.stopPropagation();
    onFavorite?.(recipe.id);
  };

  const getDifficultyStars = (level: number) => {
    return '★'.repeat(level) + '☆'.repeat(5 - level);
  };

  return (
    <CardContainer onPress={handlePress}>
      <ImageContainer>
        <RecipeImage source={{ uri: recipe.coverImageUrl }} />
        <ImageOverlay>
          <ActionButton onPress={handleFavorite}>
            <Icon
              name={recipe.userInteraction?.isFavorited ? 'favorite' : 'favorite-border'}
              size={18}
              color={recipe.userInteraction?.isFavorited ? '#FF5722' : '#666'}
            />
          </ActionButton>
          <ActionButton onPress={handleLike}>
            <Icon
              name={recipe.userInteraction?.isLiked ? 'thumb-up' : 'thumb-up-outline'}
              size={18}
              color={recipe.userInteraction?.isLiked ? '#2196F3' : '#666'}
            />
          </ActionButton>
        </ImageOverlay>
      </ImageContainer>

      <ContentContainer>
        <Title numberOfLines={1}>{recipe.title}</Title>
        <Description numberOfLines={2}>{recipe.description}</Description>

        <InfoRow>
          <Icon name="schedule" size={16} color="#888" />
          <InfoText>{recipe.totalTime}分钟</InfoText>
          <Icon name="restaurant" size={16} color="#888" style={{ marginLeft: 12 }} />
          <InfoText>{recipe.servings}人份</InfoText>
          <Icon name="star" size={16} color="#888" style={{ marginLeft: 12 }} />
          <InfoText>{getDifficultyStars(recipe.difficultyLevel)}</InfoText>
        </InfoRow>

        <InfoRow>
          <Icon name="visibility" size={16} color="#888" />
          <InfoText>{recipe.stats.viewCount}</InfoText>
          <Icon name="thumb-up" size={16} color="#888" style={{ marginLeft: 12 }} />
          <InfoText>{recipe.stats.likeCount}</InfoText>
          <Icon name="check-circle" size={16} color="#888" style={{ marginLeft: 12 }} />
          <InfoText>{recipe.stats.completedCount}人完成</InfoText>
        </InfoRow>

        <TagContainer>
          {recipe.tags.slice(0, 3).map((tag, index) => (
            <Tag key={index}>
              <TagText>{tag}</TagText>
            </Tag>
          ))}
        </TagContainer>
      </ContentContainer>
    </CardContainer>
  );
};
```

### 3.3 烹饪组件

#### 3.3.1 CookingTimer 组件
```typescript
// src/components/cooking/CookingTimer/index.tsx
import React, { useEffect, useState } from 'react';
import { View, Text } from 'react-native';
import styled from 'styled-components/native';
import Svg, { Circle } from 'react-native-svg';
import Animated, {
  useAnimatedProps,
  useSharedValue,
  withTiming,
  interpolate,
} from 'react-native-reanimated';

interface CookingTimerProps {
  duration: number;        // 总时长（秒）
  currentTime: number;     // 当前时间（秒）
  isRunning: boolean;      // 是否运行中
  onTimeEnd?: () => void;  // 时间结束回调
  size?: number;           // 组件大小
}

const TimerContainer = styled(View)<{ size: number }>`
  width: ${props => props.size}px;
  height: ${props => props.size}px;
  align-items: center;
  justify-content: center;
  position: relative;
`;

const TimerText = styled(Text)<{ size: number }>`
  font-size: ${props => props.size * 0.15}px;
  font-weight: bold;
  color: #333333;
  text-align: center;
`;

const SubText = styled(Text)<{ size: number }>`
  font-size: ${props => props.size * 0.08}px;
  color: #666666;
  text-align: center;
  margin-top: 4px;
`;

const AnimatedCircle = Animated.createAnimatedComponent(Circle);

export const CookingTimer: React.FC<CookingTimerProps> = ({
  duration,
  currentTime,
  isRunning,
  onTimeEnd,
  size = 200
}) => {
  const progress = useSharedValue(0);
  const radius = size * 0.4;
  const strokeWidth = size * 0.05;
  const circumference = 2 * Math.PI * radius;

  useEffect(() => {
    const progressValue = duration > 0 ? (duration - currentTime) / duration : 0;
    progress.value = withTiming(progressValue, { duration: 1000 });
  }, [currentTime, duration]);

  useEffect(() => {
    if (currentTime <= 0 && duration > 0) {
      onTimeEnd?.();
    }
  }, [currentTime, duration, onTimeEnd]);

  const animatedProps = useAnimatedProps(() => {
    const strokeDashoffset = interpolate(
      progress.value,
      [0, 1],
      [circumference, 0]
    );

    return {
      strokeDashoffset,
    };
  });

  const formatTime = (seconds: number): string => {
    const mins = Math.floor(seconds / 60);
    const secs = seconds % 60;
    return `${mins.toString().padStart(2, '0')}:${secs.toString().padStart(2, '0')}`;
  };

  const getTimerColor = (): string => {
    const remaining = currentTime;
    if (remaining <= 10) return '#FF5722'; // 红色警告
    if (remaining <= 30) return '#FF9800'; // 橙色提醒
    return '#4CAF50'; // 绿色正常
  };

  return (
    <TimerContainer size={size}>
      <Svg width={size} height={size}>
        {/* 背景圆环 */}
        <Circle
          cx={size / 2}
          cy={size / 2}
          r={radius}
          stroke="#E0E0E0"
          strokeWidth={strokeWidth}
          fill="transparent"
        />
        
        {/* 进度圆环 */}
        <AnimatedCircle
          cx={size / 2}
          cy={size / 2}
          r={radius}
          stroke={getTimerColor()}
          strokeWidth={strokeWidth}
          fill="transparent"
          strokeDasharray={circumference}
          strokeLinecap="round"
          animatedProps={animatedProps}
          transform={`rotate(-90 ${size / 2} ${size / 2})`}
        />
      </Svg>
      
      {/* 时间显示 */}
      <View style={{ position: 'absolute' }}>
        <TimerText size={size}>
          {formatTime(Math.max(0, currentTime))}
        </TimerText>
        <SubText size={size}>
          {isRunning ? '进行中' : currentTime <= 0 ? '已完成' : '已暂停'}
        </SubText>
      </View>
    </TimerContainer>
  );
};
```

#### 3.3.2 VoicePlayer 组件
```typescript
// src/components/cooking/VoicePlayer/index.tsx
import React, { useState, useEffect } from 'react';
import { View, TouchableOpacity, Text } from 'react-native';
import styled from 'styled-components/native';
import Icon from 'react-native-vector-icons/MaterialIcons';
import { useVoice } from '../../../hooks/useVoice';

interface VoicePlayerProps {
  audioUrl: string;
  text: string;
  autoPlay?: boolean;
  style?: 'default' | 'energetic' | 'humorous';
  speed?: number;
  onPlayStart?: () => void;
  onPlayEnd?: () => void;
  onError?: (error: string) => void;
}

const PlayerContainer = styled(View)`
  background-color: #f8f8f8;
  border-radius: 12px;
  padding: 16px;
  margin: 8px 0;
  flex-direction: row;
  align-items: center;
`;

const PlayButton = styled(TouchableOpacity)<{ isPlaying: boolean }>`
  width: 48px;
  height: 48px;
  border-radius: 24px;
  background-color: ${props => props.isPlaying ? '#4CAF50' : '#FF5722'};
  align-items: center;
  justify-content: center;
  margin-right: 12px;
`;

const ContentContainer = styled(View)`
  flex: 1;
  margin-right: 12px;
`;

const VoiceText = styled(Text)`
  font-size: 14px;
  color: #333333;
  line-height: 20px;
  margin-bottom: 4px;
`;

const StatusText = styled(Text)`
  font-size: 12px;
  color: #666666;
`;

const ControlsContainer = styled(View)`
  flex-direction: row;
  align-items: center;
`;

const ControlButton = styled(TouchableOpacity)`
  width: 32px;
  height: 32px;
  border-radius: 16px;
  background-color: #e0e0e0;
  align-items: center;
  justify-content: center;
  margin-left: 8px;
`;

export const VoicePlayer: React.FC<VoicePlayerProps> = ({
  audioUrl,
  text,
  autoPlay = false,
  style = 'default',
  speed = 1.0,
  onPlayStart,
  onPlayEnd,
  onError
}) => {
  const {
    isPlaying,
    isLoading,
    error,
    play,
    pause,
    stop,
    replay
  } = useVoice({
    url: audioUrl,
    autoPlay,
    onPlayStart,
    onPlayEnd,
    onError
  });

  const [showText, setShowText] = useState(false);

  const handlePlayToggle = () => {
    if (isPlaying) {
      pause();
    } else {
      play();
    }
  };

  const getStatusText = (): string => {
    if (isLoading) return '加载中...';
    if (error) return '播放失败';
    if (isPlaying) return '播放中';
    return '点击播放';
  };

  const getStyleIcon = (): string => {
    switch (style) {
      case 'energetic': return 'flash-on';
      case 'humorous': return 'mood';
      default: return 'record-voice-over';
    }
  };

  return (
    <PlayerContainer>
      <PlayButton 
        isPlaying={isPlaying} 
        onPress={handlePlayToggle}
        disabled={isLoading}
      >
        {isLoading ? (
          <ActivityIndicator size="small" color="white" />
        ) : (
          <Icon
            name={isPlaying ? 'pause' : 'play-arrow'}
            size={24}
            color="white"
          />
        )}
      </PlayButton>

      <ContentContainer>
        <StatusText>{getStatusText()}</StatusText>
        {showText && (
          <VoiceText numberOfLines={3}>{text}</VoiceText>
        )}
      </ContentContainer>

      <ControlsContainer>
        <ControlButton onPress={() => setShowText(!showText)}>
          <Icon 
            name={showText ? 'visibility-off' : 'visibility'} 
            size={16} 
            color="#666" 
          />
        </ControlButton>
        
        <ControlButton onPress={replay}>
          <Icon name="replay" size={16} color="#666" />
        </ControlButton>
        
        <ControlButton>
          <Icon name={getStyleIcon()} size={16} color="#666" />
        </ControlButton>
      </ControlsContainer>
    </PlayerContainer>
  );
};
```

## 4. 页面组件设计

### 4.1 烹饪模式主页面
```typescript
// src/screens/cooking/CookingModeScreen/index.tsx
import React, { useState, useEffect } from 'react';
import { View, Text, SafeAreaView, StatusBar } from 'react-native';
import styled from 'styled-components/native';
import { useCooking } from '../../../hooks/useCooking';
import { CookingTimer } from '../../../components/cooking/CookingTimer';
import { VoicePlayer } from '../../../components/cooking/VoicePlayer';
import { Button } from '../../../components/common/Button';

const Container = styled(SafeAreaView)`
  flex: 1;
  background-color: #fff5e6;
`;

const Header = styled(View)`
  padding: 16px;
  align-items: center;
  border-bottom-width: 1px;
  border-bottom-color: #e0e0e0;
`;

const RecipeTitle = styled(Text)`
  font-size: 18px;
  font-weight: bold;
  color: #333333;
  text-align: center;
`;

const ProgressInfo = styled(Text)`
  font-size: 14px;
  color: #666666;
  margin-top: 4px;
`;

const ContentContainer = styled(View)`
  flex: 1;
  padding: 24px;
  align-items: center;
  justify-content: space-between;
`;

const StepSection = styled(View)`
  flex: 1;
  width: 100%;
  align-items: center;
  justify-content: center;
`;

const StepNumber = styled(Text)`
  font-size: 16px;
  color: #FF5722;
  font-weight: bold;
  margin-bottom: 8px;
`;

const StepTitle = styled(Text)`
  font-size: 20px;
  font-weight: bold;
  color: #333333;
  text-align: center;
  margin-bottom: 12px;
`;

const StepDescription = styled(Text)`
  font-size: 16px;
  color: #555555;
  text-align: center;
  line-height: 24px;
  margin-bottom: 24px;
  padding: 0 16px;
`;

const TipsContainer = styled(View)`
  background-color: #fff3e0;
  border-radius: 8px;
  padding: 12px;
  margin: 16px 0;
  border-left-width: 4px;
  border-left-color: #FF9800;
`;

const TipsText = styled(Text)`
  font-size: 14px;
  color: #F57C00;
  font-style: italic;
`;

const ControlsSection = styled(View)`
  width: 100%;
  padding: 16px 0;
`;

const ButtonRow = styled(View)`
  flex-direction: row;
  justify-content: space-between;
  margin-bottom: 12px;
`;

const MainButtonRow = styled(View)`
  flex-direction: row;
  justify-content: center;
  margin-top: 16px;
`;

export const CookingModeScreen: React.FC = () => {
  const {
    currentSession,
    currentStep,
    remainingTime,
    isTimerRunning,
    startTimer,
    pauseTimer,
    nextStep,
    prevStep,
    completeCooking
  } = useCooking();

  if (!currentSession || !currentStep) {
    return null; // 或者显示错误页面
  }

  const handleTimerToggle = () => {
    if (isTimerRunning) {
      pauseTimer();
    } else {
      startTimer();
    }
  };

  const isLastStep = currentSession.currentStep === currentSession.totalSteps;
  const isFirstStep = currentSession.currentStep === 1;

  return (
    <Container>
      <StatusBar barStyle="dark-content" backgroundColor="#fff5e6" />
      
      <Header>
        <RecipeTitle>{currentSession.recipe.title}</RecipeTitle>
        <ProgressInfo>
          第 {currentSession.currentStep} 步，共 {currentSession.totalSteps} 步
        </ProgressInfo>
      </Header>

      <ContentContainer>
        <StepSection>
          <StepNumber>第 {currentStep.stepNumber} 步</StepNumber>
          
          {currentStep.title && (
            <StepTitle>{currentStep.title}</StepTitle>
          )}
          
          <StepDescription>{currentStep.description}</StepDescription>

          {currentStep.tips && (
            <TipsContainer>
              <TipsText>💡 {currentStep.tips}</TipsText>
            </TipsContainer>
          )}

          {currentStep.isTimerStep && (
            <CookingTimer
              duration={currentStep.estimatedTime}
              currentTime={remainingTime}
              isRunning={isTimerRunning}
              onTimeEnd={() => {
                // 自动进入下一步或提示用户
                if (!isLastStep) {
                  // 可以选择自动进入下一步或者提示用户
                }
              }}
              size={180}
            />
          )}

          {currentStep.voiceAudioUrl && (
            <VoicePlayer
              audioUrl={currentStep.voiceAudioUrl}
              text={currentStep.voiceScript || currentStep.description}
              autoPlay={true}
              style="default"
            />
          )}
        </StepSection>

        <ControlsSection>
          <ButtonRow>
            <Button
              title="上一步"
              onPress={prevStep}
              variant="ghost"
              disabled={isFirstStep}
              size="small"
            />
            
            {currentStep.isTimerStep && (
              <Button
                title={isTimerRunning ? '暂停' : '开始'}
                onPress={handleTimerToggle}
                variant="secondary"
                size="small"
              />
            )}
            
            <Button
              title={isLastStep ? '完成' : '下一步'}
              onPress={isLastStep ? completeCooking : nextStep}
              variant="primary"
              size="small"
            />
          </ButtonRow>

          <MainButtonRow>
            <Button
              title={isLastStep ? '完成烹饪' : '继续下一步'}
              onPress={isLastStep ? completeCooking : nextStep}
              variant="primary"
              size="large"
              fullWidth
            />
          </MainButtonRow>
        </ControlsSection>
      </ContentContainer>
    </Container>
  );
};
```

## 5. 状态管理设计

### 5.1 Redux Store 结构
```typescript
// src/store/index.ts
import { configureStore } from '@reduxjs/toolkit';
import { setupListeners } from '@reduxjs/toolkit/query';
import authSlice from './slices/authSlice';
import recipeSlice from './slices/recipeSlice';
import cookingSlice from './slices/cookingSlice';
import userSlice from './slices/userSlice';
import achievementSlice from './slices/achievementSlice';
import { recipeApi } from './api/recipeApi';
import { cookingApi } from './api/cookingApi';
import { achievementApi } from './api/achievementApi';

export const store = configureStore({
  reducer: {
    auth: authSlice,
    recipe: recipeSlice,
    cooking: cookingSlice,
    user: userSlice,
    achievement: achievementSlice,
    // RTK Query APIs
    [recipeApi.reducerPath]: recipeApi.reducer,
    [cookingApi.reducerPath]: cookingApi.reducer,
    [achievementApi.reducerPath]: achievementApi.reducer,
  },
  middleware: (getDefaultMiddleware) =>
    getDefaultMiddleware({
      serializableCheck: {
        ignoredActions: ['persist/PERSIST', 'persist/REHYDRATE'],
      },
    })
      .concat(recipeApi.middleware)
      .concat(cookingApi.middleware)
      .concat(achievementApi.middleware),
});

setupListeners(store.dispatch);

export type RootState = ReturnType<typeof store.getState>;
export type AppDispatch = typeof store.dispatch;
```

### 5.2 烹饪状态管理
```typescript
// src/store/slices/cookingSlice.ts
import { createSlice, PayloadAction } from '@reduxjs/toolkit';
import { CookingSession, RecipeStep } from '../../types/cooking';

interface CookingState {
  currentSession: CookingSession | null;
  currentStep: RecipeStep | null;
  remainingTime: number;
  isTimerRunning: boolean;
  voiceSettings: {
    style: 'default' | 'energetic' | 'humorous';
    speed: number;
    autoPlay: boolean;
  };
  completedSteps: number[];
  sessionHistory: CookingSession[];
}

const initialState: CookingState = {
  currentSession: null,
  currentStep: null,
  remainingTime: 0,
  isTimerRunning: false,
  voiceSettings: {
    style: 'default',
    speed: 1.0,
    autoPlay: true,
  },
  completedSteps: [],
  sessionHistory: [],
};

const cookingSlice = createSlice({
  name: 'cooking',
  initialState,
  reducers: {
    startCookingSession: (state, action: PayloadAction<CookingSession>) => {
      state.currentSession = action.payload;
      state.completedSteps = [];
    },
    
    setCurrentStep: (state, action: PayloadAction<RecipeStep>) => {
      state.currentStep = action.payload;
      state.remainingTime = action.payload.estimatedTime || 0;
      state.isTimerRunning = false;
    },
    
    startTimer: (state) => {
      state.isTimerRunning = true;
    },
    
    pauseTimer: (state) => {
      state.isTimerRunning = false;
    },
    
    updateRemainingTime: (state, action: PayloadAction<number>) => {
      state.remainingTime = Math.max(0, action.payload);
    },
    
    markStepCompleted: (state, action: PayloadAction<number>) => {
      if (!state.completedSteps.includes(action.payload)) {
        state.completedSteps.push(action.payload);
      }
    },
    
    updateVoiceSettings: (state, action: PayloadAction<Partial<CookingState['voiceSettings']>>) => {
      state.voiceSettings = { ...state.voiceSettings, ...action.payload };
    },
    
    completeCookingSession: (state) => {
      if (state.currentSession) {
        state.sessionHistory.push({
          ...state.currentSession,
          status: 'completed',
          endTime: new Date().toISOString(),
        });
      }
      state.currentSession = null;
      state.currentStep = null;
      state.remainingTime = 0;
      state.isTimerRunning = false;
      state.completedSteps = [];
    },
    
    abandonCookingSession: (state) => {
      if (state.currentSession) {
        state.sessionHistory.push({
          ...state.currentSession,
          status: 'abandoned',
          endTime: new Date().toISOString(),
        });
      }
      state.currentSession = null;
      state.currentStep = null;
      state.remainingTime = 0;
      state.isTimerRunning = false;
      state.completedSteps = [];
    },
  },
});

export const {
  startCookingSession,
  setCurrentStep,
  startTimer,
  pauseTimer,
  updateRemainingTime,
  markStepCompleted,
  updateVoiceSettings,
  completeCookingSession,
  abandonCookingSession,
} = cookingSlice.actions;

export default cookingSlice.reducer;
```

## 6. 自定义 Hooks

### 6.1 useCooking Hook
```typescript
// src/hooks/useCooking.ts
import { useSelector, useDispatch } from 'react-redux';
import { useEffect, useCallback } from 'react';
import { RootState } from '../store';
import {
  startCookingSession,
  setCurrentStep,
  startTimer,
  pauseTimer,
  updateRemainingTime,
  markStepCompleted,
  completeCookingSession,
} from '../store/slices/cookingSlice';
import { useStartCookingMutation, useUpdateCookingProgressMutation } from '../store/api/cookingApi';

export const useCooking = () => {
  const dispatch = useDispatch();
  const {
    currentSession,
    currentStep,
    remainingTime,
    isTimerRunning,
    completedSteps,
  } = useSelector((state: RootState) => state.cooking);

  const [startCookingMutation] = useStartCookingMutation();
  const [updateProgressMutation] = useUpdateCookingProgressMutation();

  // 定时器逻辑
  useEffect(() => {
    let interval: NodeJS.Timeout;
    
    if (isTimerRunning && remainingTime > 0) {
      interval = setInterval(() => {
        dispatch(updateRemainingTime(remainingTime - 1));
      }, 1000);
    }

    return () => {
      if (interval) {
        clearInterval(interval);
      }
    };
  }, [isTimerRunning, remainingTime, dispatch]);

  const startCooking = useCallback(async (recipeId: string, servings: number = 2) => {
    try {
      const result = await startCookingMutation({ recipeId, servings }).unwrap();
      dispatch(startCookingSession(result.session));
      
      // 设置第一步
      if (result.session.recipe.steps.length > 0) {
        dispatch(setCurrentStep(result.session.recipe.steps[0]));
      }
    } catch (error) {
      console.error('开始烹饪失败:', error);
    }
  }, [startCookingMutation, dispatch]);

  const nextStep = useCallback(async () => {
    if (!currentSession || !currentStep) return;

    const currentStepNumber = currentStep.stepNumber;
    const nextStepNumber = currentStepNumber + 1;
    
    // 标记当前步骤为已完成
    dispatch(markStepCompleted(currentStepNumber));
    
    // 更新服务器进度
    try {
      await updateProgressMutation({
        sessionId: currentSession.id,
        currentStep: nextStepNumber,
        action: 'next_step',
        stepDuration: currentStep.estimatedTime - remainingTime,
      });
    } catch (error) {
      console.error('更新进度失败:', error);
    }

    // 检查是否有下一步
    const nextStep = currentSession.recipe.steps.find(
      step => step.stepNumber === nextStepNumber
    );
    
    if (nextStep) {
      dispatch(setCurrentStep(nextStep));
    } else {
      // 已经是最后一步，完成烹饪
      await completeCooking();
    }
  }, [currentSession, currentStep, remainingTime, dispatch, updateProgressMutation]);

  const prevStep = useCallback(() => {
    if (!currentSession || !currentStep) return;

    const currentStepNumber = currentStep.stepNumber;
    const prevStepNumber = currentStepNumber - 1;
    
    if (prevStepNumber >= 1) {
      const prevStep = currentSession.recipe.steps.find(
        step => step.stepNumber === prevStepNumber
      );
      
      if (prevStep) {
        dispatch(setCurrentStep(prevStep));
      }
    }
  }, [currentSession, currentStep, dispatch]);

  const startStepTimer = useCallback(() => {
    dispatch(startTimer());
  }, [dispatch]);

  const pauseStepTimer = useCallback(() => {
    dispatch(pauseTimer());
  }, [dispatch]);

  const completeCooking = useCallback(async () => {
    if (!currentSession) return;

    try {
      // 完成烹饪会话
      dispatch(completeCookingSession());
      
      // 可以导航到完成页面
      // navigation.navigate('CookingComplete');
    } catch (error) {
      console.error('完成烹饪失败:', error);
    }
  }, [currentSession, dispatch]);

  return {
    // 状态
    currentSession,
    currentStep,
    remainingTime,
    isTimerRunning,
    completedSteps,
    
    // 操作
    startCooking,
    nextStep,
    prevStep,
    startTimer: startStepTimer,
    pauseTimer: pauseStepTimer,
    completeCooking,
  };
};
```

`★ Insight ─────────────────────────────────────`
这个前端架构设计体现了现代移动应用开发的最佳实践：组件化设计提高了代码复用性，TypeScript确保类型安全，Redux Toolkit简化了状态管理，自定义Hooks实现了业务逻辑的复用。特别值得注意的是，烹饪模式的实时计时器和语音播放功能采用了React Native的原生能力，确保了厨房环境下的稳定性和响应速度。
`─────────────────────────────────────────────────`