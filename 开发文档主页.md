Welcome to the TokyuSurvival wiki!

现参考Monogatari的[开发文档](https://developers.monogatari.io/documentation)，将协作所需的最关键技术环节作以下简述：

# Monogatari游戏脚本基础

游戏中人物的对话、音效的设置、选项的设置等等，全部是通过JavaScript文件来完成的。您可以在[/js](https://github.com/reiwajidai/TokyuSurvival/tree/main/js)文件夹中找到这些后缀名为".js"的文件。

打开这些文件，您会看到类似于这样的代码（或者脚本）片段：
```
.....
monogatari.script ({
	// The game starts here.
	'antigen': [
		'play sound knocking_door',
		's 早上，睡梦中的你被一阵敲门声吵醒',
		'zyz 同学，请记得提交你的抗原检测结果',
		'zyz {{player.name}}同学！！',
		'i 欸欸欸，好的好的（你躺在床上应着）',
		'jump antigen-ending',
	],
......
```
这段脚本描述了这样一个故事：
```
这时响起了敲门声
（旁白）早上，睡梦中的你被一阵敲门声吵醒
志愿者同学：同学，请记得提交你的抗原检测结果
志愿者同学：XXX（玩家名称）同学！！
玩家：欸欸欸，好的好的（你躺在床上应着）
```
而这段故事将通过这个脚本文件，呈现在最终的游戏中。现在我们将从技术的角度，逐条解析以上部分脚本。

这第一段代码让游戏引擎解析脚本的，萌新直接忽略它就行，但代码中一定要有这个。
```
monogatari.script ({
```

打了两个双斜杠的就是注释，不影响程序运行的，随便写。
```
// The game starts here.
```

## 故事片段
为了方便开发，整个游戏剧情被分割为许多故事片段。在游戏运行的时候，剧情的切换，往往依靠的就是故事片段之间的跳转。而为了正确跳转到指定片段，每个故事片段在脚本中都拥有一个独一无二的名字。比如：

```
'antigen': [
```

这个故事片段的名字就是`antigen`。这个名字被两个英文单引号括了起来，后跟一个英文冒号和一个英文中括号，中括号之后的内容便是故事片段的内容了。

当然，故事片段的结尾需要以中括号和英文逗号结束。
```
],
```

## 音效
以下这段脚本播放了一个声音片段。播放声音片段的语法是`'play sound 音效名称',`。此处有几个需要注意的地方：
1. 整个语句以英文逗号结尾
2. 逗号前的语句用英文单引号括起来
3. `play sound `这几个字母不能改
```
'play sound knocking_door',
```

而有哪些音效可以选呢？[script.js](https://github.com/reiwajidai/TokyuSurvival/blob/main/js/script.js)中已经提供以下选择：
```
choices
click_button
envelope_unfold
knocking_door
meow
new_gallery
new_message
new_day
notification
ringtones
typing
```
当然可以自行增加新的音效，新增方式先按下不表。现在来看下一句脚本。

## 对白与人物角色

这句话是一句人物对白，人物对白的语法是`'人物代号 对白内容',`。同样地，对白语句以英文逗号结尾，逗号前的语句用英文单引号括起来。之后的语句都是如此。
```
's 早上，睡梦中的你被一阵敲门声吵醒',
```

在这个游戏中，旁白的代号是`s`，玩家的代号是`i`。其余常见角色的代号定义，可以在[script.js](https://github.com/reiwajidai/TokyuSurvival/blob/main/js/script.js)中查到。比如从以下脚本可看出， 角色`'冈田 茂（室友）'`的代号是`a`。
```
// Define the Characters
monogatari.characters ({
	...
	'a': {
		name: '冈田 茂（室友）',
		color: '#ff6666',
	...
```

当然，您还可以自行定义人物角色，例如在[这段脚本](https://github.com/reiwajidai/TokyuSurvival/blob/main/js/bureau/antigen.js)中就定义了一个新的人物：
```
monogatari.characters ({
	'zyz': {
		name: '志愿者同学',
		color: 'rgb(0, 168, 138)',
	},
});
```
对于萌新而言，这段脚本中的其余部分不需要理解，照抄就能用。我们只关注三个地方：
1. `'zyz'`表明这个角色在脚本中的代号是zyz
2. `'志愿者同学'`表明游戏运行的时候，这个角色在对话框中显示的人物名称是“志愿者同学”
3. `'rgb(0, 168, 138)'`表明游戏运行的时候，这个角色在对话框中显示的人物名称的字体颜色是RGB颜色(0, 168, 138)

以下几个语句同样是人物对白，不再赘述。值得注意的是，`{{player.name}}`在运行的时候将自动替换为玩家设定的用户名，暂时不用搞懂这是为什么，用就是了。
```
'zyz 同学，请记得提交你的抗原检测结果',
'zyz {{player.name}}同学！！',
'i 欸欸欸，好的好的（你躺在床上应着）',
```

## 故事片段跳转

为了让游戏剧情延续下去，在故事片段的结尾必须设置一个跳转，让这个故事片段的语句执行完毕后，可以跳转到其他故事片段。语法为`'jump 故事片段名称',`，举例如下：
```
'jump antigen-ending',
```
其中，`antigen-ending`是下一个故事片段的名称。