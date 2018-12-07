## astroboy.ts

### 核心组件

> 1. Server
```typescript
export class Server {

  // 创建一个默认服务（astroboy）
  static Create(): Server;
  // 重载1：使用astroboy继承版本创建服务
  static Create(ctor: Constructor<any>): Server;
  // 重载2：创建一个默认服务（astroboy），并提供参数
  static Create(configs: any): Server;
  // 重载3：使用astroboy继承版本创建服务，并提供参数
  static Create(ctor: Constructor<any>, configs: any): Server;

   /**
   * ### 声明一个配置项
   * * 仅声明，不设置默认值
   */
  option<T>(token: ConfigToken<T>): this;
  /**
   * ### 注入一个配置项
   * * 需要设置默认值
   * * 重载
   */
  option<T>(token: ConfigToken<T>, value: Partial<T>): this;

  // 使用一个class注册一个范围服务
  scoped<TInject>(srv: Constructor<TInject>): this;
  // 重载1: 使用provider和实现类注册一个范围服务
  scoped<TToken, TImplement>(token: AbstractType<TToken>, srv: ImplementType<TImplement>): this;
  // 重载2: 使用provider和工厂方法注册一个范围服务
  scoped<TToken, TImplement>(token: AbstractType<TToken>, srv: ImplementFactory<TImplement>): this;

  // 使用一个class注册一个全局单例服务
  singleton<TInject>(srv: Constructor<TInject>): this;
  // 重载1: 使用provider和实现类注册一个全局单例服务
  singleton<TToken, TImplement>(token: AbstractType<TToken>, srv: ImplementType<TImplement>): this;
  // 重载2: 使用provider和工厂方法注册一个全局单例服务
  singleton<TToken, TImplement>(token: AbstractType<TToken>, srv: ImplementFactory<TImplement>): this;
  // 重载3: 使用provider和已经存在的对象注册一个全局单例服务
  singleton<TToken, TImplement>(token: AbstractType<TToken>, srv: TImplement): this;

  // 启动app
  // * onStart： 启动回调
  // * onError： 错误回调
  run(events?: Partial<{
    onStart: (app) => void;
    onError: (error, ctx) => void;
  }>): void;

}
```

> 2. 中间件辅助
```typescript
// 中间件的注入范围
interface IMiddlewaresScope<T = IContext> {
  // 当前范围的手工注入器
  injector: InjectService;
  // 全局配置容器
  configs: Configs;
  // koa上下文对象
  ctx: T;
  // koa 下一个中间件调用
  next: () => Promise<void>;
}

// 创建具有依赖注入能力的中间件
function injectScope<T extends IContext = IContext>(middleware: ProvideInvoker<T>): Koa.Middleware;
```

> 3. 配置生成器
```typescript
// 生成一个运行时options
function createOptions<T>(key: string): ConfigToken<T>;
// 生成一个与从config.*.js映射的options
function createConfig<T>(key: string): ConfigToken<T>;
```

### 装饰器

> 1. 定义控制器
```typescript
@Controller(prefix: string): RouterFactory;
```
* 参数 prefix `string` 业务路由前缀

> 2. 定义可注入服务
```typescript
interface IInjectableConfigs {
  // 注入类型，枚举 
  type: InjectScope,
  // provider令牌
  token: InjectToken
}

@Injectable(): ServiceFactory;
@Injectable(configs: Partial<IInjectableConfigs>): ServiceFactory;
```

> 3. 定义路由
```typescript
@Index(path: string[]): RouteFactory;
@GET(path: string): RouteFactory;
@POST(path: string): RouteFactory;
@PUT(path: string): RouteFactory;
@DELETE(path: string): RouteFactory;
```

> 4. 定义参数
```typescript
interface ParamsOptions {
  // 转换函数
  transform: (value: any)=> any;
  // 使用静态类型安全
  useStatic: boolean;
}

// 定义路由params
@FromParams(): ParamsFactory;
@FromParams(options: Partial<ParamsOptions>): ParamsFactory;

// 定义路由body
@FromBody(): ParamsFactory;
@FromBody(options: Partial<ParamsOptions>): ParamsFactory;
```

> still in working...

------

## @bonbons/di

[无](https://github.com/ws-Bonbons/di)

------

## astroboy-router

[所有](https://github.com/ws-node/astroboy-router)
