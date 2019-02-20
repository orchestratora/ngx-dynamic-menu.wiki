To use the library you need to import it's module.

You have to 2 options of doing this based on desired behavior:
1. Use Angular's `Router` configuration for menu generation
2. Manually provide all router configuration for menu generation

## Case #1

Import as:

```ts
DynamicMenuModule.forRouter(extras?: DynamicMenuExtras)
```

_Types_: [`DynamicMenuExtras`](https://github.com/orchestratora/ngx-dynamic-menu/blob/master/projects/dynamic-menu/src/lib/dynamic-menu-extras.ts#L6)

_`extras.listenForConfigChanges = true` by default_

This will use `Router` from Angular to get router configuration.
It will work just fine with one caveat - configuration from lazy loaded modules will not be available
until it's module is loaded by Angular, which means that NOT whole menu subtree will be rendered.

However once the module is loaded - menu will be re-built and re-rendered with new information.

## Case #2

Import as:

```ts
DynamicMenuModule.withRoutes(routes: RoutesWithMenu, extras?: DynamicMenuExtras)
```

_Types_: [`RoutesWithMenu`](https://github.com/orchestratora/ngx-dynamic-menu/blob/master/projects/dynamic-menu/src/lib/types.ts#L46), [`DynamicMenuExtras`](https://github.com/orchestratora/ngx-dynamic-menu/blob/master/projects/dynamic-menu/src/lib/dynamic-menu-extras.ts#L6)

This will use provided `routes` for menu.
It is useful if you can resolve your routing configuration Ahead-of-Time
so your lazy-loaded modules configuration is known at the beginning.

You can use [ng-router-resolver](https://github.com/gund/ng-router-resolver) to get your routing configuration as JSON file.

---

Now you are ready to [render menu](Rendering).
