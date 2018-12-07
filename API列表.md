## astroboy.ts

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
