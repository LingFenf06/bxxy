# Assets目录说明

## 图片资源
此目录用于存放应用所需的图片资源文件。

## 图标资源
此目录用于存放应用所需的图标资源文件。

## 使用说明
在pubspec.yaml中已配置了assets目录：
```yaml
assets:
  - assets/images/
  - assets/icons/
```

## 注意事项
- 图片文件应放在 assets/images/ 目录下
- 图标文件应放在 assets/icons/ 目录下
- 使用 Image.asset('assets/images/xxx.png') 加载本地图片