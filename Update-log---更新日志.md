*不定期记录，如果需要知道特定问题，可以先看看 [release](https://github.com/rosuH/AndroidFilePicker/releases) 直接提 issues、commit*

*Irregular records, if you need to know a specific problem, you can check the [release note](https://github.com/rosuH/AndroidFilePicker/releases) or create a issues.*

# 0.4.0
> 2019-01-07

⚡️ 🎨 🐛 ✨ ⬆️

 [Update]
- 使用协程异步进行文件读取工作
- 将 item 根布局从 ConstraintLayout 更改为 RelativeLayout，避免在部分 Android 版本中性能下降的问题

[Fix]
- 修复长按选择数量错误问题

[Add]
- 添加了占位视图
- 添加确认按钮点击样式

## 已知问题 🏴 
- 大量文件情况下，第一次点击选中会遍历文件列表，导致 UI 线程卡顿
将会在后续版本解决

# 0.2.0

>2018-11-27  

:recycle: :art: :rocket: :memo:

### Add

- 链式调用
- 添加文件类型抽象类
  - 公开文件类型接口
- 添加文件过滤抽象类
  - 公开文件过滤器接口
- 公开条目点击接口，可以自实现条目点击效果
- 添加界面字符串自定义功能
- 返回键返回上层目录功能
- 添加 FilePickerConfig 类保存配置
- 新增四种主题配色

### Update

- 文件类型可由调用者自己实现，也可以使用默认实现
- FileItemBean 添加图标资源变量，支持自定义类型图标
- 调用 FilePickerManager.obtainData() 获取数据，Intent 仅作消息发送功能
- 更新部分文件类型默认 icon
- README
