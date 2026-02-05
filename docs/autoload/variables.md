---
sidebar_position: 1
---

# 变量
AutoLoad 中的可访问变量

## 数据变量
这些是存储数据的变量<br/>
可以在代码中访问

### `cg_textures`
类型：`Dictionary[String, Texture2D]`<br/>
储存游戏可以使用的 CG 纹理<br/>
通过 `cg_textures[<ID>]` 来获取对应的纹理<br/>
ID 和 CG 的对应关系会通过 `Configs/CGTextures.json` 来存储

一般情况下只需要读取，不需要也不应该修改<br/>
会在启动游戏时自动通过 `load_cg` 函数进行加载

### `portrait_textures`
类型：`Dictionary[String, Texture2D]`<br/>
储存游戏可以使用的立绘纹理<br/>
通过 `portrait_textures[<ID>]` 来获取对应的纹理<br/>
ID 和立绘的对应关系会通过 `Configs/PortraitTextures.json` 来存储

一般情况下只需要读取，不需要也不应该修改<br/>
会在启动游戏时自动通过 `load_portraits` 函数进行加载

## 节点变量
这些变量存储的是游戏内的节点<br/>
大部分都对应并存储了 AutoLoad 场景中的节点<br/>
可以通过代码访问设置其中节点的变量或调用函数来做出效果<br/>
大部分变量的内容在游戏过程中不会也不应修改

### `fader`
类型：`ColorRect`<br/>
显示在最前的全屏覆盖<br/>
可以设置其 `color` 来改变颜色与透明度<br/>

### `fader_balloon`
类型：`ColorRect`<br/>
显示在对话框下方的全屏覆盖<br/>
可以设置其 `color` 来改变颜色与透明度<br/>

### `cgplayer`
类型：`TextureRect`<br/>
用于播放 CG 的节点<br/>
可以使用 `show_cg()` 和 `hide_cg()` 函数来使用

### `cgplayer_switching`
类型：`TextureRect`<br/>
用于播放 CG 时进行两张 CG 之间切换的节点<br/>
当切换 CG 时候，会把这个作为前一张来展示并切换成后一张

### `music_player`
类型：`AudioStreamPlayer`<br/>
用于控制音乐播放的节点<br/>
可以使用 `play_music()` 函数来播放音乐

### `player`
类型：`Player`<br/>
存储了当前场景存在的 Player 节点<br/>
如果当前场景不存在 Player 节点，则为 null<br/>
会在切换场景时触发 `scene_changed()` 函数并自动更新