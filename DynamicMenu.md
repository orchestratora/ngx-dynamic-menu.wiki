Will render menu based on provided route configuration.

You have to provide template(s) for pieces of menu.

## Selector

`ndm-dynamic-menu`

## Template

### dynamicMenuItem <sub>`[ndmDynamicMenuItem]`</sub>

> - Captures template that will render each menu item
> - Required
> - Context:
> ```ts
> interface DynamicMenuItemContext {
>   /** Each computed route config */
>   $implicit: DynamicMenuRouteConfig;
>   /** From each computed route config's `data.menu` prop */
>   item: DynamicMenuItem;
> }
> ```
> _Types:_ [`DynamicMenuRouteConfig`](https://github.com/orchestratora/ngx-dynamic-menu/blob/master/projects/dynamic-menu/src/lib/dynamic-menu.service.ts#L26), [`DynamicMenuItem`](https://github.com/orchestratora/ngx-dynamic-menu/blob/master/projects/dynamic-menu/src/lib/dynamic-menu.service.ts#L18)

**Example:**

```html
<ndm-dynamic-menu>
  <li *ndmDynamicMenuItem="let route; let item = item">
    <a [routerLink]="route.fullUrl">{{ item.label }}</a>
    <ndm-dynamic-menu-items></ndm-dynamic-menu-items>
  </li>
</ndm-dynamic-menu>
```

### dynamicMenuWrapper <sub>`[ndmDynamicMenuWrapper]`</sub>

> - Captures template that will wrap menu items
> - Optional, by default renders list of items without wrapping tags
> - Context:
> ```ts
> interface DynamicMenuWrapperContext {
>   /** Reference to template with children items */
>   $implicit: TemplateRef<any>;
>   /** Context that has to be passed along to TemplateRef */
>   ctx: any;
>   /** Array of route configurations that will be rendered */
>   configs: DynamicMenuRouteConfig[];
> }
> ```
> _Types:_ `@angular/core`[`TemplateRef`](https://github.com/angular/angular/blob/master/packages/core/src/linker/template_ref.ts#L34), [`DynamicMenuRouteConfig`](https://github.com/orchestratora/ngx-dynamic-menu/blob/master/projects/dynamic-menu/src/lib/dynamic-menu.service.ts#L26)

**Example:**

```html
<ndm-dynamic-menu>
  <ul *ndmDynamicMenuWrapper>
    <ndm-dynamic-menu-items></ndm-dynamic-menu-items>
  </ul>
</ndm-dynamic-menu>
```

### dynamicMenuToggle <sub>`[ndmDynamicMenuToggle]`</sub>

This will usually contain toggling elements with icon like `<button>`

> - Captures template that will render menu item whose config `renderAsToggle` set to `true`
> - Optional, be default renders `dynamicMenuItem` template and `dynamicMenuWrapper`
one after another
> - Context:
> ```ts
> interface DynamicMenuToggleContext {
>   /** Each computed route config */
>   $implicit: DynamicMenuRouteConfig;
>   /** From each computed route config's `data.menu` prop */
>   item: DynamicMenuItem;
>   /** Template that renders sub-level of menu */
>   tpl: TemplateRef<any>;
>   /** Context that has to be passed along to TemplateRef */
>   ctx: any;
>   /** Flag that helps to control visibility of children, `false` by default */
>   context = { opened: false };
> }
> ```
> _Types:_ [`DynamicMenuRouteConfig`](https://github.com/orchestratora/ngx-dynamic-menu/blob/master/projects/dynamic-menu/src/lib/dynamic-menu.service.ts#L26), [`DynamicMenuItem`](https://github.com/orchestratora/ngx-dynamic-menu/blob/master/projects/dynamic-menu/src/lib/dynamic-menu.service.ts#L18), `@angular/core`[`TemplateRef`](https://github.com/angular/angular/blob/master/packages/core/src/linker/template_ref.ts#L34)

**Example:**

```html
<ndm-dynamic-menu>
  <li
    *ndmDynamicMenuToggle="
      let item;
      let route = route;
      let ctx = context
    "
  >
    <a [routerLink]="route.fullUrl">{{ item.label }}</a>
    <i class="down" (click)="ctx.opened = !ctx.opened"></i>
    <div class="group" *ngIf="ctx.opened">
      <ndm-dynamic-menu-items></ndm-dynamic-menu-items>
    </div>
  </li>
</ndm-dynamic-menu>
```

### `<ndm-dynamic-menu-items>`

This component will render sub-menu of current menu node if exist.
