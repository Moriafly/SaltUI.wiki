# SaltUI for Android

DEMO 可以查看项目 app 文件夹

## ui

### SaltTheme

### SaltDimens

- `corner` 全局基本组件圆角大小
- outerHorizontalPadding
- innerHorizontalPadding
- outerVerticalPadding
- innerVerticalPadding
- contentPadding

### UnstableSaltApi 注解

表示此组件或者方法非稳定

## .ext 包拓展

### ContextExt

`Context.findActivity()` 用以在 Compose 中获取 Activity

### WindowInsetsExt

`WindowInsets.Companion.safeMain` 获取 systemBars + displayCutout

