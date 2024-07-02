> 外部工具统一放置在 `ultimateshell` 工作目录中的 `tools` 当中，并在 `tools` 目录下的 `settings.json` 中进行工具的集成配置。

### 集成规范
1. 区分不同的操作系统平台
1. 工具分类
1. 配置启动命令（必须）
1. 在 `tools` 目录下一个子目录为一个工具
1. 工具路径不能存在空格

### 内置变量
1. `%BasePath%`: 运行时替换为 `ConfigUtil.getWorkPath() + "/tools/external_tools"`
2. `%InstallPath%`: 运行时替换为 `AppConfig.getInstallPath()`




### 配置示例
```json
[
	{
		"name": "Godzilla",
		"category": "security", 
		"platform": "Windows", 
		"workdir": "%BasePath%/Godzilla/",
		"start": "java -jar %BasePath%/Godzilla/Godzilla.jar"
	}, 
	{
		"name": "Behinder",
		"category": "lucky", 
		"platform": "Windows", 
		"workdir": "%BasePath%/Behinder_v3.0_Beta_9_fixed/",
		"start": "java -jar %BasePath%/Behinder_v3.0_Beta_9_fixed/Behinder.jar"
	}
]

```