---
sidebar_position: 2
---

# 函数
AutoLoad 中的可使用函数

## 内部使用函数
这些函数是 AutoLoad 自身会用到的函数<br/>
通常不会需要另外调用

### `load_locales()`
会在游戏启动时自动调用<br/>
用于加载本地化文件<br/>
会从游戏目录下的 Locale 文件夹中加载所有 po 结尾的文件

### `load_cg()`
会在游戏启动时自动调用<br/>
用于加载 CG 图和其与 ID 的对应关系<br/>
会加载游戏目录下的 `Configs/CGTextures.json`<br/>
并自动提前加载所有的纹理<br/>
并将 ID 与纹理存储至 `cg_textures` 变量

### `load_portraits()`
会在游戏启动时自动调用<br/>
用于加载立绘和其与 ID 的对应关系<br/>
会加载游戏目录下的 `Configs/PortraitTextures.json`<br/>
并自动提前加载所有的纹理<br/>
并将 ID 与纹理存储至 `portrait_textures` 变量

## 常用函数
这些是提前准备 / AutoLoad 本身用到的常用函数<br/>
可以随时通过 `AutoLoad.<函数>(<参数>)` 来调用

### `get_game_dir_path()`
会返回游戏的当前的运行目录<br/>
这个函数的目的是区分编辑器运行与导出后运行<br/>
在编辑器运行时 `OS.get_executable_path()` 会返回编辑器的安装位置<br/>
而 `res://` 路径在导出后会无法正常全局化获取全局路径<br/>
所以需要分开两种情况处理

### `change_scene(<path>)`
切换场景<br/>
`path`：目标场景的路径，类型为 `String`<br/>
会自动调用 `fader` 进行缓入缓出的黑屏<br/>
并且会自动异步加载目标场景来避免游戏冻结<br/>

### `show_cg(<cg>, [duration])`
展示 CG<br/>
`cg`：CG 的 ID，类型为 `String`<br/>
`duration`：缓入的动画时长，类型为 `float`，默认为 `1`<br/>
会自动缓入展示 CG 图，自动从变量 `cg_textures` 中获取对应的纹理<br/>
当已经展示了一张 CG 时，会自动使用变量节点 `cgplayer_switching` 来进行缓入缓出切换

### `hide_cg([duration])`
退出 CG 展示<br/>
`duration`：缓出的动画时长，类型为 `float`，默认为 `1`<br/>
自动缓出将当前展示的 CG 退出

### `play_music(<music>, [from_position])`
播放音乐<br/>
`music`：要播放的音乐，类型为 `AudioStream` 或 `String`<br/>
`from_position`：从指定位置开始播放，类型为 `float`，默认为 `0`<br/>
通过节点变量 `music_player` 来播放音乐

`music` 参数接收 `AudioStream` 时直接当成音频流加载<br/>
而接收 `String` 时自动加载对应位置资源<br/>
加载资源不会使用异步防止延迟，注意过大的档案大小可能冻结游戏

### `create_tween_property(<object>, <property>, <start_value>, <final_value>, <duration>, [delay], [ease_type], [trans])`
创建一个缓动<br/>
`object`：要缓动的对象，类型为 `Object`<br/>
`property`：变量名，类型为 `NodePath`（输入 `String` 即可）<br/>
`start_value`：初始值，类型为 `Variant`，如果设置为 `null` 则会使用当前的值<br/>
`final_value`：目标值，类型为 `Variant`<br/>
`duration`：时长，类型为 `float`<br/>
`delay`：开始前的延迟，类型为 `float`，默认为 `0`<br/>
`ease_type`：缓动的 Ease 类型，类型为 `Tween.EaseType`，默认为 `EASE_IN`<br/>
`trans`：缓动的 Trans 类型，类型为 `Tween.TransitionType`，默认为 `TRANS_LINEAR`<br/>
会自动创建一个缓动<br/>
按照设置的时长，根据设置的缓动类型，从初始值过渡到目标值<br/>
可以通过 `await create_tween_property(<参数>)` 的方式来等待缓动结束