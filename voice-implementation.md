# 🎤 做饭助手 App - 语音功能技术实现方案

## 1. 语音功能架构设计

### 1.1 语音系统整体架构
```
┌─────────────────┐    ┌─────────────────┐    ┌─────────────────┐
│   Mobile App    │    │  Voice Service  │    │   TTS Provider  │
│                 │    │     (Backend)   │    │  (阿里云/腾讯云) │
│ ┌─────────────┐ │    │ ┌─────────────┐ │    │ ┌─────────────┐ │
│ │Audio Player │ │◄──►│ │Voice Cache  │ │◄──►│ │TTS Engine   │ │
│ └─────────────┘ │    │ └─────────────┘ │    │ └─────────────┘ │
│ ┌─────────────┐ │    │ ┌─────────────┐ │    │                 │
│ │Voice UI     │ │    │ │Script Gen   │ │    │                 │
│ └─────────────┘ │    │ └─────────────┘ │    │                 │
└─────────────────┘    └─────────────────┘    └─────────────────┘
```

### 1.2 语音功能核心组件

#### 1.2.1 前端语音组件
```typescript
// 语音播放器组件
interface VoicePlayerProps {
  audioUrl: string;
  autoPlay?: boolean;
  onPlayStart?: () => void;
  onPlayEnd?: () => void;
  onError?: (error: Error) => void;
}

// 语音控制组件
interface VoiceControlProps {
  isPlaying: boolean;
  canReplay: boolean;
  volume: number;
  onPlay: () => void;
  onPause: () => void;
  onReplay: () => void;
  onVolumeChange: (volume: number) => void;
}
```

#### 1.2.2 后端语音服务
```typescript
// 语音生成服务
interface VoiceGenerationService {
  generateVoice(text: string, style: VoiceStyle, speed: number): Promise<VoiceResult>;
  getCachedVoice(textHash: string, style: VoiceStyle, speed: number): Promise<string | null>;
  preGenerateRecipeVoices(recipeId: string): Promise<void>;
}

// 语音样式定义
enum VoiceStyle {
  DEFAULT = 'default',    // 标准播报风格
  ENERGETIC = 'energetic', // 活力风格
  HUMOROUS = 'humorous'   // 幽默风格
}
```

## 2. 语音文本生成策略

### 2.1 语音脚本模板系统

#### 2.1.1 步骤语音模板
```typescript
// 语音脚本模板定义
interface VoiceScriptTemplate {
  stepStart: string;          // "现在开始第{step}步"
  stepDescription: string;    // 主要操作描述
  timeReminder: string;      // "预计需要{time}分钟"
  tipAppend: string;         // "小贴士：{tip}"
  stepComplete: string;      // "第{step}步完成"
}

// 不同风格的语音模板
const voiceTemplates = {
  default: {
    stepStart: "现在开始第{step}步：{title}",
    stepDescription: "{description}",
    timeReminder: "这个步骤大约需要{time}",
    tipAppend: "小贴士：{tip}",
    stepComplete: "第{step}步完成，准备下一步"
  },
  
  energetic: {
    stepStart: "太棒了！我们来做第{step}步：{title}",
    stepDescription: "{description}，加油！",
    timeReminder: "只需要{time}就能完成",
    tipAppend: "记住这个小技巧：{tip}",
    stepComplete: "完美！第{step}步搞定，继续前进！"
  },
  
  humorous: {
    stepStart: "哎呀，第{step}步来啦：{title}",
    stepDescription: "{description}，就像变魔术一样",
    timeReminder: "别着急，{time}后就见分晓",
    tipAppend: "偷偷告诉你：{tip}",
    stepComplete: "第{step}步完美收官，厨神之路更进一步！"
  }
};
```

#### 2.1.2 语音脚本生成器
```typescript
class VoiceScriptGenerator {
  private templates: Record<VoiceStyle, VoiceScriptTemplate>;
  
  generateStepScript(step: RecipeStep, style: VoiceStyle): string {
    const template = this.templates[style];
    let script = "";
    
    // 步骤开始
    script += this.interpolate(template.stepStart, {
      step: step.stepNumber,
      title: step.title
    });
    
    // 主要描述
    script += " " + this.interpolate(template.stepDescription, {
      description: step.description
    });
    
    // 时间提醒
    if (step.estimatedTime > 0) {
      script += " " + this.interpolate(template.timeReminder, {
        time: this.formatTime(step.estimatedTime)
      });
    }
    
    // 小贴士
    if (step.tips) {
      script += " " + this.interpolate(template.tipAppend, {
        tip: step.tips
      });
    }
    
    return script;
  }
  
  private formatTime(seconds: number): string {
    if (seconds < 60) return `${seconds}秒`;
    const minutes = Math.floor(seconds / 60);
    const remainingSeconds = seconds % 60;
    return remainingSeconds > 0 
      ? `${minutes}分${remainingSeconds}秒`
      : `${minutes}分钟`;
  }
  
  private interpolate(template: string, variables: Record<string, any>): string {
    return template.replace(/\{(\w+)\}/g, (match, key) => {
      return variables[key] || match;
    });
  }
}
```

### 2.2 特殊场景语音处理

#### 2.2.1 倒计时语音提醒
```typescript
// 倒计时语音提醒配置
interface TimerVoiceConfig {
  warningTimes: number[];    // 提醒时间点 [60, 30, 10, 5, 3, 2, 1]
  completeMessage: string;   // 完成提醒
  style: VoiceStyle;
}

const timerVoiceMessages = {
  warnings: {
    60: "还有1分钟",
    30: "还有30秒",
    10: "还有10秒",
    5: "5",
    4: "4", 
    3: "3",
    2: "2",
    1: "1"
  },
  complete: {
    default: "时间到！可以进行下一步了",
    energetic: "太棒了！时间到，完美完成！",
    humorous: "叮！时间到啦，你的厨艺又进步了一点点"
  }
};
```

#### 2.2.2 错误和异常情况语音
```typescript
const errorVoiceMessages = {
  networkError: "网络连接有问题，请检查网络后重试",
  voiceLoadFailed: "语音加载失败，您可以查看文字版本",
  timerError: "计时器出现问题，请手动把握时间",
  recipeNotFound: "没有找到菜谱信息，请重新选择"
};
```

## 3. TTS 服务集成方案

### 3.1 多厂商TTS服务集成

#### 3.1.1 TTS服务适配器设计
```typescript
// TTS服务统一接口
interface TTSProvider {
  name: string;
  generateSpeech(text: string, options: TTSOptions): Promise<TTSResult>;
  getSupportedVoices(): Promise<Voice[]>;
  getUsageQuota(): Promise<Quota>;
}

// TTS配置选项
interface TTSOptions {
  voice: string;           // 音色ID
  speed: number;          // 语速 0.5-2.0
  pitch: number;          // 音调 -50-50
  volume: number;         // 音量 0-100
  format: 'mp3' | 'wav';  // 音频格式
  sampleRate: number;     // 采样率
}

// TTS结果
interface TTSResult {
  audioUrl: string;       // 音频文件URL
  duration: number;       // 音频时长(秒)
  audioData?: Buffer;     // 音频二进制数据
  cost: number;          // 调用成本
}
```

#### 3.1.2 阿里云TTS实现
```typescript
class AliyunTTSProvider implements TTSProvider {
  private client: any;
  
  constructor(config: AliyunConfig) {
    this.client = new AlibabaCloudTTS(config);
  }
  
  async generateSpeech(text: string, options: TTSOptions): Promise<TTSResult> {
    try {
      const request = {
        Text: text,
        Voice: options.voice || 'zhixiaoxia',  // 默认音色
        Format: options.format || 'mp3',
        SampleRate: options.sampleRate || 16000,
        SpeechRate: Math.round(options.speed * 100), // 转换为百分比
        PitchRate: options.pitch
      };
      
      const response = await this.client.synthesizeSpeech(request);
      
      // 保存音频文件到云存储
      const audioUrl = await this.uploadAudio(response.AudioData);
      
      return {
        audioUrl,
        duration: this.calculateDuration(response.AudioData),
        audioData: response.AudioData,
        cost: this.calculateCost(text.length)
      };
    } catch (error) {
      throw new TTSError(`阿里云TTS调用失败: ${error.message}`);
    }
  }
  
  private async uploadAudio(audioData: Buffer): Promise<string> {
    // 上传到OSS或其他云存储
    const fileName = `voice_${Date.now()}_${Math.random().toString(36).substr(2, 9)}.mp3`;
    return await this.ossClient.upload(fileName, audioData);
  }
}
```

#### 3.1.3 腾讯云TTS实现
```typescript
class TencentTTSProvider implements TTSProvider {
  private client: any;
  
  constructor(config: TencentConfig) {
    this.client = new TencentCloudTTS(config);
  }
  
  async generateSpeech(text: string, options: TTSOptions): Promise<TTSResult> {
    try {
      const request = {
        Text: text,
        VoiceType: this.mapVoiceType(options.voice),
        Speed: options.speed,
        Volume: options.volume / 100,
        Codec: options.format,
        SampleRate: options.sampleRate
      };
      
      const response = await this.client.TextToVoice(request);
      
      const audioUrl = await this.uploadAudio(
        Buffer.from(response.Audio, 'base64')
      );
      
      return {
        audioUrl,
        duration: this.estimateDuration(text),
        cost: this.calculateCost(text.length)
      };
    } catch (error) {
      throw new TTSError(`腾讯云TTS调用失败: ${error.message}`);
    }
  }
}
```

#### 3.1.4 TTS服务管理器
```typescript
class TTSManager {
  private providers: TTSProvider[];
  private primaryProvider: TTSProvider;
  private fallbackProviders: TTSProvider[];
  
  constructor() {
    this.providers = [
      new AliyunTTSProvider(config.aliyun),
      new TencentTTSProvider(config.tencent)
    ];
    this.primaryProvider = this.providers[0];
    this.fallbackProviders = this.providers.slice(1);
  }
  
  async generateSpeech(text: string, options: TTSOptions): Promise<TTSResult> {
    try {
      return await this.primaryProvider.generateSpeech(text, options);
    } catch (error) {
      console.warn(`主要TTS服务失败: ${error.message}，尝试备用服务`);
      
      for (const fallback of this.fallbackProviders) {
        try {
          return await fallback.generateSpeech(text, options);
        } catch (fallbackError) {
          console.warn(`备用TTS服务失败: ${fallbackError.message}`);
        }
      }
      
      throw new Error('所有TTS服务都不可用');
    }
  }
}
```

### 3.2 语音缓存策略

#### 3.2.1 多级缓存设计
```typescript
// 缓存层级
enum CacheLevel {
  MEMORY = 'memory',      // 内存缓存（最快）
  REDIS = 'redis',        // Redis缓存（快）
  CDN = 'cdn',           // CDN缓存（中等）
  DATABASE = 'database'   // 数据库缓存（慢）
}

// 语音缓存管理器
class VoiceCacheManager {
  private memoryCache: Map<string, VoiceCache>;
  private redisClient: Redis;
  private cdnClient: CDN;
  
  constructor() {
    this.memoryCache = new Map();
    this.redisClient = new Redis(redisConfig);
    this.cdnClient = new CDN(cdnConfig);
  }
  
  async getVoice(cacheKey: string): Promise<string | null> {
    // 1. 尝试内存缓存
    const memoryResult = this.memoryCache.get(cacheKey);
    if (memoryResult && !this.isExpired(memoryResult)) {
      return memoryResult.audioUrl;
    }
    
    // 2. 尝试Redis缓存
    const redisResult = await this.redisClient.get(cacheKey);
    if (redisResult) {
      const cached = JSON.parse(redisResult);
      this.memoryCache.set(cacheKey, cached); // 回填内存缓存
      return cached.audioUrl;
    }
    
    // 3. 尝试数据库查询
    const dbResult = await this.findInDatabase(cacheKey);
    if (dbResult) {
      // 回填缓存
      await this.setVoice(cacheKey, dbResult.audioUrl, dbResult.duration);
      return dbResult.audioUrl;
    }
    
    return null;
  }
  
  async setVoice(cacheKey: string, audioUrl: string, duration: number): Promise<void> {
    const voiceCache: VoiceCache = {
      audioUrl,
      duration,
      createdAt: new Date(),
      expiresAt: new Date(Date.now() + 7 * 24 * 60 * 60 * 1000) // 7天过期
    };
    
    // 同时写入多级缓存
    this.memoryCache.set(cacheKey, voiceCache);
    await this.redisClient.setex(cacheKey, 24 * 60 * 60, JSON.stringify(voiceCache)); // 1天
    await this.saveToDatabase(cacheKey, voiceCache);
  }
  
  generateCacheKey(text: string, style: VoiceStyle, speed: number): string {
    const hash = crypto
      .createHash('md5')
      .update(`${text}:${style}:${speed}`)
      .digest('hex');
    return `voice:${hash}`;
  }
}
```

#### 3.2.2 预生成策略
```typescript
// 语音预生成服务
class VoicePreGenerationService {
  private ttsManager: TTSManager;
  private cacheManager: VoiceCacheManager;
  
  async preGenerateRecipeVoices(recipeId: string): Promise<void> {
    const recipe = await this.getRecipe(recipeId);
    const styles = [VoiceStyle.DEFAULT, VoiceStyle.ENERGETIC, VoiceStyle.HUMOROUS];
    const speeds = [0.8, 1.0, 1.2];
    
    const tasks = [];
    
    for (const step of recipe.steps) {
      for (const style of styles) {
        for (const speed of speeds) {
          tasks.push(this.preGenerateStepVoice(step, style, speed));
        }
      }
    }
    
    // 批量生成，限制并发数
    await this.executeBatch(tasks, 5);
  }
  
  private async preGenerateStepVoice(
    step: RecipeStep, 
    style: VoiceStyle, 
    speed: number
  ): Promise<void> {
    const script = this.generateVoiceScript(step, style);
    const cacheKey = this.cacheManager.generateCacheKey(script, style, speed);
    
    // 检查是否已存在
    const existing = await this.cacheManager.getVoice(cacheKey);
    if (existing) return;
    
    try {
      const result = await this.ttsManager.generateSpeech(script, {
        voice: this.getVoiceForStyle(style),
        speed,
        format: 'mp3',
        sampleRate: 16000
      });
      
      await this.cacheManager.setVoice(cacheKey, result.audioUrl, result.duration);
      console.log(`预生成语音完成: ${cacheKey}`);
    } catch (error) {
      console.error(`预生成语音失败: ${cacheKey}`, error);
    }
  }
}
```

## 4. 前端语音播放实现

### 4.1 React Native 语音播放组件

#### 4.1.1 语音播放器核心组件
```typescript
import Sound from 'react-native-sound';
import { useState, useEffect, useRef } from 'react';

interface VoicePlayerProps {
  audioUrl: string;
  autoPlay?: boolean;
  volume?: number;
  onPlayStart?: () => void;
  onPlayEnd?: () => void;
  onError?: (error: string) => void;
}

export const VoicePlayer: React.FC<VoicePlayerProps> = ({
  audioUrl,
  autoPlay = false,
  volume = 1.0,
  onPlayStart,
  onPlayEnd,
  onError
}) => {
  const [isPlaying, setIsPlaying] = useState(false);
  const [isLoading, setIsLoading] = useState(false);
  const soundRef = useRef<Sound | null>(null);
  
  useEffect(() => {
    if (audioUrl) {
      loadSound();
    }
    
    return () => {
      if (soundRef.current) {
        soundRef.current.release();
      }
    };
  }, [audioUrl]);
  
  const loadSound = async () => {
    setIsLoading(true);
    
    try {
      const sound = new Sound(audioUrl, Sound.MAIN_BUNDLE, (error) => {
        setIsLoading(false);
        
        if (error) {
          onError?.(`音频加载失败: ${error.message}`);
          return;
        }
        
        soundRef.current = sound;
        sound.setVolume(volume);
        
        if (autoPlay) {
          playSound();
        }
      });
    } catch (error) {
      setIsLoading(false);
      onError?.(`音频初始化失败: ${error}`);
    }
  };
  
  const playSound = () => {
    if (!soundRef.current) return;
    
    setIsPlaying(true);
    onPlayStart?.();
    
    soundRef.current.play((success) => {
      setIsPlaying(false);
      if (success) {
        onPlayEnd?.();
      } else {
        onError?.('音频播放失败');
      }
    });
  };
  
  const pauseSound = () => {
    if (!soundRef.current) return;
    
    soundRef.current.pause();
    setIsPlaying(false);
  };
  
  const stopSound = () => {
    if (!soundRef.current) return;
    
    soundRef.current.stop();
    setIsPlaying(false);
  };
  
  return {
    isPlaying,
    isLoading,
    play: playSound,
    pause: pauseSound,
    stop: stopSound
  };
};
```

#### 4.1.2 语音控制UI组件
```typescript
import React from 'react';
import { View, TouchableOpacity, Text, Slider } from 'react-native';
import Icon from 'react-native-vector-icons/MaterialIcons';

interface VoiceControlsProps {
  isPlaying: boolean;
  isLoading: boolean;
  volume: number;
  onPlay: () => void;
  onPause: () => void;
  onReplay: () => void;
  onVolumeChange: (volume: number) => void;
}

export const VoiceControls: React.FC<VoiceControlsProps> = ({
  isPlaying,
  isLoading,
  volume,
  onPlay,
  onPause,
  onReplay,
  onVolumeChange
}) => {
  return (
    <View style={styles.container}>
      {/* 主播放按钮 */}
      <TouchableOpacity
        style={[styles.mainButton, isPlaying && styles.playingButton]}
        onPress={isPlaying ? onPause : onPlay}
        disabled={isLoading}
      >
        {isLoading ? (
          <Text>加载中...</Text>
        ) : (
          <Icon 
            name={isPlaying ? 'pause' : 'play-arrow'} 
            size={32} 
            color="white" 
          />
        )}
      </TouchableOpacity>
      
      {/* 重播按钮 */}
      <TouchableOpacity style={styles.replayButton} onPress={onReplay}>
        <Icon name="replay" size={24} color="#666" />
        <Text style={styles.buttonText}>重播</Text>
      </TouchableOpacity>
      
      {/* 音量控制 */}
      <View style={styles.volumeContainer}>
        <Icon name="volume-down" size={20} color="#666" />
        <Slider
          style={styles.volumeSlider}
          value={volume}
          minimumValue={0}
          maximumValue={1}
          onValueChange={onVolumeChange}
          thumbStyle={styles.sliderThumb}
          trackStyle={styles.sliderTrack}
        />
        <Icon name="volume-up" size={20} color="#666" />
      </View>
    </View>
  );
};

const styles = StyleSheet.create({
  container: {
    flexDirection: 'row',
    alignItems: 'center',
    backgroundColor: '#f8f8f8',
    padding: 16,
    borderRadius: 12,
    marginVertical: 8,
  },
  mainButton: {
    width: 60,
    height: 60,
    borderRadius: 30,
    backgroundColor: '#FF5722',
    justifyContent: 'center',
    alignItems: 'center',
    marginRight: 16,
  },
  playingButton: {
    backgroundColor: '#4CAF50',
  },
  replayButton: {
    flexDirection: 'row',
    alignItems: 'center',
    paddingHorizontal: 12,
    paddingVertical: 8,
    borderRadius: 8,
    backgroundColor: '#e0e0e0',
    marginRight: 16,
  },
  buttonText: {
    marginLeft: 4,
    fontSize: 14,
    color: '#666',
  },
  volumeContainer: {
    flex: 1,
    flexDirection: 'row',
    alignItems: 'center',
  },
  volumeSlider: {
    flex: 1,
    marginHorizontal: 8,
  },
  sliderThumb: {
    backgroundColor: '#FF5722',
  },
  sliderTrack: {
    backgroundColor: '#ddd',
  },
});
```

### 4.2 语音播放策略优化

#### 4.2.1 预加载和缓存
```typescript
class VoicePreloader {
  private cache: Map<string, Sound>;
  private maxCacheSize = 10; // 最多缓存10个音频文件
  
  constructor() {
    this.cache = new Map();
  }
  
  async preloadVoice(url: string): Promise<void> {
    if (this.cache.has(url)) return;
    
    return new Promise((resolve, reject) => {
      const sound = new Sound(url, Sound.MAIN_BUNDLE, (error) => {
        if (error) {
          reject(error);
          return;
        }
        
        // 管理缓存大小
        if (this.cache.size >= this.maxCacheSize) {
          const firstKey = this.cache.keys().next().value;
          const firstSound = this.cache.get(firstKey);
          firstSound?.release();
          this.cache.delete(firstKey);
        }
        
        this.cache.set(url, sound);
        resolve();
      });
    });
  }
  
  getCachedSound(url: string): Sound | null {
    return this.cache.get(url) || null;
  }
  
  clearCache(): void {
    this.cache.forEach(sound => sound.release());
    this.cache.clear();
  }
}
```

#### 4.2.2 网络重试和降级策略
```typescript
class VoiceNetworkManager {
  private maxRetries = 3;
  private retryDelay = 1000;
  
  async loadVoiceWithRetry(url: string): Promise<Sound> {
    for (let attempt = 1; attempt <= this.maxRetries; attempt++) {
      try {
        return await this.loadVoice(url);
      } catch (error) {
        console.warn(`语音加载失败，第${attempt}次尝试:`, error);
        
        if (attempt === this.maxRetries) {
          // 最后一次失败，使用降级策略
          return this.handleLoadFailure(url);
        }
        
        // 等待后重试
        await this.delay(this.retryDelay * attempt);
      }
    }
  }
  
  private async handleLoadFailure(url: string): Promise<Sound> {
    // 降级策略1: 使用本地缓存的语音
    const cachedSound = await this.tryLocalCache(url);
    if (cachedSound) return cachedSound;
    
    // 降级策略2: 使用通用提示音
    const fallbackSound = await this.loadFallbackSound();
    if (fallbackSound) return fallbackSound;
    
    // 降级策略3: 静默处理（只显示文字）
    throw new Error('语音服务不可用，请查看文字说明');
  }
  
  private delay(ms: number): Promise<void> {
    return new Promise(resolve => setTimeout(resolve, ms));
  }
}
```

## 5. 性能优化策略

### 5.1 语音文件优化

#### 5.1.1 音频压缩配置
```typescript
const audioOptimizationConfig = {
  format: 'mp3',
  bitrate: 64,        // 64kbps，在质量和大小间平衡
  sampleRate: 16000,  // 16kHz，语音质量足够
  channels: 1,        // 单声道
  quality: 'medium'   // 中等质量
};
```

#### 5.1.2 CDN配置
```typescript
const cdnConfig = {
  // 地域分布
  regions: ['beijing', 'shanghai', 'guangzhou', 'hongkong'],
  
  // 缓存策略
  cacheControl: {
    voiceFiles: 'max-age=604800', // 7天
    images: 'max-age=86400',      // 1天
  },
  
  // 压缩配置
  compression: {
    gzip: true,
    brotli: true
  }
};
```

### 5.2 并发控制

#### 5.2.1 TTS调用限流
```typescript
class TTSRateLimiter {
  private queue: Array<() => Promise<any>> = [];
  private running = 0;
  private maxConcurrent = 3;
  
  async execute<T>(task: () => Promise<T>): Promise<T> {
    return new Promise((resolve, reject) => {
      this.queue.push(async () => {
        try {
          const result = await task();
          resolve(result);
        } catch (error) {
          reject(error);
        }
      });
      
      this.processQueue();
    });
  }
  
  private async processQueue(): Promise<void> {
    if (this.running >= this.maxConcurrent || this.queue.length === 0) {
      return;
    }
    
    const task = this.queue.shift();
    if (!task) return;
    
    this.running++;
    
    try {
      await task();
    } finally {
      this.running--;
      this.processQueue();
    }
  }
}
```

## 6. 监控和调试

### 6.1 语音服务监控
```typescript
interface VoiceMetrics {
  totalRequests: number;
  successRate: number;
  averageLatency: number;
  errorRate: number;
  cacheHitRate: number;
  costPerDay: number;
}

class VoiceMonitor {
  private metrics: VoiceMetrics;
  
  trackTTSRequest(latency: number, success: boolean, cost: number): void {
    this.metrics.totalRequests++;
    this.metrics.averageLatency = this.updateAverage(
      this.metrics.averageLatency, 
      latency, 
      this.metrics.totalRequests
    );
    
    if (success) {
      this.metrics.successRate = this.calculateSuccessRate();
    } else {
      this.metrics.errorRate = this.calculateErrorRate();
    }
    
    this.metrics.costPerDay += cost;
  }
  
  trackCacheHit(): void {
    // 缓存命中率统计
  }
  
  getHealthStatus(): 'healthy' | 'warning' | 'critical' {
    if (this.metrics.errorRate > 0.1) return 'critical';
    if (this.metrics.averageLatency > 3000) return 'warning';
    return 'healthy';
  }
}
```

### 6.2 用户体验监控
```typescript
class VoiceUXMonitor {
  trackVoicePlayback(stepId: string, duration: number, completed: boolean): void {
    // 跟踪语音播放完成率
    const event = {
      type: 'voice_playback',
      stepId,
      duration,
      completed,
      timestamp: Date.now()
    };
    
    this.sendAnalytics(event);
  }
  
  trackVoiceError(error: string, context: any): void {
    // 跟踪语音错误
    const event = {
      type: 'voice_error',
      error,
      context,
      timestamp: Date.now()
    };
    
    this.sendAnalytics(event);
  }
}
```

这个语音功能技术实现方案涵盖了从前端播放到后端生成的完整流程，确保了语音功能的稳定性、性能和用户体验。