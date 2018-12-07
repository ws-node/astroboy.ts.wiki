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