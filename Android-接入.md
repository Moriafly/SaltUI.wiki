# SaltUI for Android

DEMO 可以查看项目 app 文件夹

## ui

### SaltTheme

### SaltDimens

为 SaltUI 中元素编排边距的设定，可以查看 SaltUI [设计理念](https://github.com/Moriafly/SaltUI/wiki/%E8%AE%BE%E8%AE%A1%E7%90%86%E5%BF%B5)

- `corner` 全局基本组件圆角大小
- `outerHorizontalPadding` 外部横向边距
- `innerHorizontalPadding` 内部横向边距
- `outerVerticalPadding` 外部竖向边距
- `innerVerticalPadding` 内部竖向边距
- `contentPadding` 外/部元素边距（不涉及内外层相连）

### UnstableSaltApi 注解

表示此组件或者方法非稳定

## .ext 包拓展

### ContextExt

`Context.findActivity()` 用以在 Compose 中获取 Activity

### WindowInsetsExt

`WindowInsets.Companion.safeMain` 获取 systemBars + displayCutout

