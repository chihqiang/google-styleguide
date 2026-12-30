# Angular Style Guide

上游：<https://angular.dev/style-guide>

> 本规范只覆盖 Angular 应用代码的组织与惯例。**TypeScript 层面另见 [typescript.md](typescript.md)**
> （上游明确把 TS 交给 Google TypeScript 规范）。
>
> 总则：这些规则与某个文件既有风格冲突时，**优先保持文件内一致**。一个文件里混多种风格，比偏离本规范更糟。

## 命名与文件

- 文件名用连字符分词：组件 `UserProfile` → `user-profile.ts`。
- 单元测试文件同主名，加 `.spec`：`user-profile.spec.ts`。
- 一个组件/指令的三件套同名不同扩展：`user-profile.ts`、`user-profile.html`、`user-profile.css`。多个样式文件加描述词：`user-profile-settings.css`。
- 文件名描述内容；文件里有 TS 类时文件名反映类名。
- 一个文件多个可命名标识符时，选能概括共同主题的名字。**避免** `helpers.ts`、`utils.ts`、`common.ts` 这类泛名。

## 目录结构

- 所有 Angular UI 代码（TS/HTML/样式）放 `src/` 下；配置与脚本放 `src/` 外。
- 启动代码固定为 `src/main.ts`。
- 组件相关文件（TS + 可选模板 + 样式）放同一目录；单元测试与待测代码同目录，不要集中到 `tests/`。
- 按**功能域**组织子目录，不按代码种类（不要 `components/`、`directives/`、`services/`）：

```text
src/
├─ movie-reel/
│  ├─ show-times/
│  │  ├─ film-calendar/
│  │  ├─ film-details/
│  ├─ reserve-tickets/
│  │  ├─ payment-info/
│  │  ├─ purchase-confirmation/
```

- 目录里文件多到难导航就再拆子目录。
- 文件聚焦单一概念：一般一个文件一个组件/指令/服务；类都很小且同属一个概念时允许多个。
- 拿不准就往「文件更小」的方向选。

## 依赖注入

- 优先 `inject()` 函数而非构造器参数注入：
  - 注入多个依赖时可读性更好；
  - 给注入依赖加注释更自然；
  - 类型推断更好；
  - 配 `useDefineForClassFields`（ES2022+）时不必把字段声明与初始化分开。

```ts
export class UserProfile {
  private readonly userService = inject(UserService);
}
```

## 组件与指令

- 选择器使用应用专属前缀（组件与指令同一前缀）。属性选择器用 camelCase：`[mrTooltip]`。
- Angular 特有属性（注入依赖、`input`、`output`、`model`、查询）集中放在类声明前部，方法之后；便于查找模板 API。
- 组件与指令只关注展示逻辑。与 UI 无关的逻辑（表单校验规则、数据转换）抽到独立函数或类。
- 模板里避免过度复杂逻辑：简单表达式直接写，复杂就抽成 `computed`。没有硬线，靠判断。
- 只在模板使用的成员标 `protected`（它们不属于组件公开 API）：

```ts
@Component({
  template: `<p>{{ fullName() }}</p>`,
})
export class UserProfile {
  firstName = input();
  lastName = input();

  protected fullName = computed(() => `${this.firstName()} ${this.lastName()}`);
}
```

- 由 Angular 初始化的属性标 `readonly`（`input`、`model`、`output`、查询），防止被覆盖。装饰器式 `@Input`/`@Output`/查询 API 下，该建议适用于输出属性与查询，不适用于输入属性。
- 优先 `class` / `style` 绑定，而不是 `NgClass` / `NgStyle`。
- **事件处理器按「做什么」命名，不按触发事件命名**：`(click)="saveUserData()"` 而不是 `(click)="onClick()"`。
- **用生命周期钩子接口**：加钩子就 `implements OnInit` 一类，从 `@angular/core` 导入，保证方法名拼写正确。

## 模板与样式

- 模板只做展示与轻量表达式；重逻辑回 TS。
- 组件样式以组件为边界，尽量不靠全局样式覆盖。
- 生命周期钩子保持精简，初始化逻辑放 `constructor` 或 `ngOnInit` 视依赖而定（有输入值依赖时用 `ngOnInit`）。

## 测试

- 测试文件与被测文件同目录，`.spec.ts` 结尾。
- 测试描述行为不描述实现；组件测试优先测对模板可见的效果。

## 提交前自查

- 文件名连字符、`.spec.ts` 规则、三件套同名。
- 目录按功能域组织，无 `utils.ts`/`helpers.ts` 泛名。
- 用 `inject()`，模板专用成员 `protected`，Angular 初始化属性 `readonly`。
- 选择器有应用前缀，属性选择器 camelCase；事件处理器按动作命名。
- 生命周期钩子都实现了对应接口（`OnInit` 等）。
- 文件内风格一致（哪怕与规范有小冲突）。
