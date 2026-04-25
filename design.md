# ConfigKit - 配置管理库架构白皮书 (v1.0)

## 文档信息

| 项目 | 内容 |
|------|------|
| **项目名称** | ConfigKit |
| **版本** | 1.0.0 |
| **状态** | 设计定稿 |
| **更新日期** | 2026-04-25 |
| **目标平台** | Node.js / Electron / Web |
| **核心原则** | 最小配置、安全优先、统一 API |

---

## 一、项目概述

### 1.1 项目定位

ConfigKit 是一个跨平台的配置管理库，提供在 **Node.js、Electron、浏览器** 中一致的使用体验，并通过适配层自动选择合适的存储实现。

---

### 1.2 设计目标

| 目标 | 描述 | 优先级 |
|------|------|--------|
| **统一 API** | 所有平台使用相同接口 | P0 |
| **最小配置** | Electron 仅需最少接入代码 | P0 |
| **安全优先** | 遵循 Electron 安全模型 | P0 |
| **行为可预测** | 不使用隐式 fallback | P0 |
| **纯 JavaScript** | 无原生依赖 | P0 |
| **轻量级** | 核心库 < 20KB (gzipped) | P1 |

---

### 1.3 接入成本

| 环境 | 接入方式 |
|------|----------|
| Node.js | 0 行 |
| 浏览器 | 0 行 |
| Electron 主进程 | 1 行 |
| Electron Preload | 1 行 |

---

## 二、核心设计理念

```ts
import { ConfigKit } from 'configkit';

const config = new ConfigKit();

await config.set('theme', 'dark');
const theme = await config.get('theme');
````

* 所有平台 API 完全一致
* 默认异步，Node.js 支持同步扩展
* 不依赖环境特定代码

---

## 三、架构设计

### 3.1 分层结构

```
ConfigKit
 ├── Core Layer
 │     ├── Store
 │     ├── Cache
 │     └── Watcher
 │
 ├── Adapter Layer
 │     ├── NodeAdapter
 │     ├── WebAdapter
 │     ├── RendererAdapter
 │     └── MemoryAdapter
 │
 └── Transport Layer（Electron）
       ├── IPC Server（Main）
       └── IPC Client（Renderer）
```

---

### 3.2 环境适配

| 环境                | 适配器             |
| ----------------- | --------------- |
| Electron Main     | NodeAdapter     |
| Electron Renderer | RendererAdapter |
| Node.js           | NodeAdapter     |
| Browser           | WebAdapter      |
| Fallback          | MemoryAdapter   |

---

## 四、Electron 设计

### 4.1 设计原则

* 必须使用 preload
* 不自动注入 IPC
* 不提供不安全 fallback
* 所有通信显式建立

---

### 4.2 主进程

```ts
import { initElectron } from 'configkit';

initElectron({
  name: 'my-app'
});
```

---

### 4.3 Preload

```ts
import { exposeConfigKit } from 'configkit';

exposeConfigKit();
```

---

### 4.4 渲染进程

```ts
import { ConfigKit } from 'configkit';

const config = new ConfigKit();
```

---

### 4.5 IPC 规范

* 通道格式：

```
configkit:{name}:{method}
```

* 示例：

```
configkit:my-app:get
configkit:my-app:set
```

---

## 五、API 设计

### 5.1 主类

```ts
class ConfigKit<T = any> {
  constructor(options?: ConfigOptions);

  get(key: string): Promise<T | undefined>;
  get<D>(key: string, defaultValue: D): Promise<T | D>;

  set(key: string, value: any): Promise<void>;
  set(entries: Record<string, any>): Promise<void>;

  delete(key: string): Promise<boolean>;
  delete(keys: string[]): Promise<number>;

  has(key: string): Promise<boolean>;

  getAll(): Promise<Record<string, T>>;
  clear(): Promise<void>;

  keys(): Promise<string[]>;
  size(): Promise<number>;

  update(key: string, updater: (old: T | undefined) => T): Promise<T>;
  getOrSet(key: string, value: T | (() => T)): Promise<T>;

  onDidChange(
    key: string,
    callback: (newValue: T, oldValue: T, key: string) => void
  ): () => void;
}
```

---

### 5.2 Node.js 同步扩展

```ts
config.getSync(key);
config.setSync(key, value);
```

---

### 5.3 Electron API

```ts
export function initElectron(options?: ConfigOptions): ConfigKit;
export function exposeConfigKit(): void;
```

---

### 5.4 配置项

```ts
interface ConfigOptions {
  name?: string;

  adapter?: 'auto' | 'node' | 'web' | 'memory';

  basePath?: string;

  useIndexedDB?: boolean;

  mode?: 'async' | 'sync';

  cache?: {
    enabled?: boolean;
    maxSize?: number;
    ttl?: number;
  };

  defaults?: Record<string, any>;
}
```

---

## 六、事件系统

### 6.1 监听

```ts
const off = config.onDidChange('theme', (newVal, oldVal) => {});
off();
```

---

### 6.2 支持模式

* 精确 key：`theme`
* 通配符：`user.*`

---

### 6.3 Electron 同步策略

* 主进程维护订阅表
* 按 key 精确推送
* 默认批处理（16ms）

---

## 七、存储设计

### 7.1 NodeAdapter

* 内存缓存优先
* debounce 写入
* 原子文件写入（temp + rename）

---

### 7.2 WebAdapter

* 默认 localStorage
* 可选 IndexedDB

---

### 7.3 MemoryAdapter

* 用于 fallback / 测试

---

## 八、错误处理

```ts
class ConfigError extends Error {
  code:
    | 'INVALID_KEY'
    | 'QUOTA_EXCEEDED'
    | 'IPC_UNAVAILABLE'
    | 'UNAUTHORIZED';
}
```

---

## 九、使用示例

### 基础

```ts
const config = new ConfigKit();

await config.set('user', { name: 'Alice' });
const user = await config.get('user');
```

---

### 批量

```ts
await config.set({
  theme: 'dark',
  lang: 'zh-CN'
});
```

---

### 原子操作

```ts
await config.update('count', v => (v || 0) + 1);
```

---

### 监听

```ts
config.onDidChange('theme', (val) => {
  document.body.className = val;
});
```

---

## 十、目录结构

```
configkit/
├── src/
│   ├── core/
│   ├── adapters/
│   ├── electron/
│   ├── transport/
│   └── utils/
├── tests/
├── examples/
└── package.json
```

---

## 十一、性能目标

| 操作        | 延迟     |
| --------- | ------ |
| get（缓存）   | < 1ms  |
| get（Node） | < 5ms  |
| get（IPC）  | < 15ms |
| set       | < 20ms |

---

## 十二、版本路线图

### v1.1

* schema 校验
* key path 支持（a.b.c）
* TypeScript 类型增强
* 批量事务

---

### v1.2

* 数据加密
* 插件系统
* 多实例同步（浏览器）

---

### v1.3

* 高级缓存策略
* 大数据优化

---

### v2.0

* 远程配置（HTTP / WS）
* 多端同步
* DevTools 支持

---

*文档版本: 1.0.0 | 最后更新: 2026-04-25*
