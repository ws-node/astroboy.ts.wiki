## astroboy.ts

### 装饰器

> 1. 定义控制器
```typescript
@Controller(prefix: string): RouterFactory;
```
* 参数 prefix `string` 业务路由前缀

> 2. 定义可注入服务
```typescript
@Injectable(): ServiceFactory;
@Injectable(configs: Partial<{
  type: InjectScope,
  token: InjectToken
}>): ServiceFactory;
```
* 参数 configs.type? `enum InjectScope` 注入类型，枚举
* 参数 configs.token? `Class` provider令牌

------

## @bonbons/di

无

------

## astroboy-router

所有
