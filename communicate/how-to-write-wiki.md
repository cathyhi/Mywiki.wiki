# 如何编写Wiki

## Wiki编写规范

为了更好地维护Wiki，形成风格统一的文档库，请务必遵守下面的编写规范。

### 目录结构

wiki 的目录结构如下：

```
wiki/    # wiki 站点根目录
|                                            
+--  communicate/         # 存放内部交流的文档                   
|                                                               
+--  framework/           # hyperion框架的文档
|     |        
|     +----  intro/       # 存放整体简介性质的文档                                       
|     +----  ios/         # 存放iOS版的文档                                                     
|     +----  android/     # 存放android版的文档    
|     +----  research/    # 存放调研报告文档                                        
|
+--  renyimen/            # 存放任意门的文档
      |
      +----  intro/       # 存放整体简介性质的文档
      +----  ios/         # 存放iOS版的文档
      +----  android/     # 存放android版的文档 
|
+--  Home.md              # 首页                                                                                                                            
```

为了保持结构的完整性，避免日后文档命名冲突问题，新建文档时，一定要注意 **加上目录前缀** ，确保文档保存到对应的目录下。例如：

![新建文档](how-to-write-wiki/new.png)

> 注意：切记**文档名不要用中文**！以中文名字命名会导致Gollum出错，建议使用文档的英文名命名，空格使用连字符`-`连接。例如 `how-to-write-wiki` 。

### Markdown风格规范

Gollum使用[Github Flavored Markdown](https://help.github.com/articles/github-flavored-markdown/)(gfm)作为格式标记语言，它在基本的 Markdown 语法基础上做了一定的增强。详细的Markdown编写方法请查看gfm的文档。

下面主要列举我们文档中普遍存在的共性问题。

#### 多使用空行

Markdown 规定特殊的语法段之间应该用空行隔开。如果仅仅使用换行，而不插入多一行空行，则会导致Markdown不能渲染成我们需要的样子。

例如，下面的 Markdown 片段，本来是想前两行各自成段：

```
这是第一段
这是第二段
```

渲染出来的结果变成：

这是第一段
这是第二段

可以发现两段话并没有各自成段，而是被拼到了一起。

正确的写法应该是

```
这是第一段

这是第二段
```

中间加入了一行空行。

空行不仅用助于提高可读性，而且能确保你的文档被正确的渲染。所以，**段落之间一定要多留空行**，这里的段落不仅仅指文本段，还包括标题、代码段、引用等其他特殊段落，确保每一段的上面和下面都用空行清晰地隔开。

#### 少使用引用

目前文档中普遍存在的问题是引用 `>` 的滥用。引用更适合用作提醒或者对名言的引用。例如：

> God is in the details. -- Ludwig mies van der Rohe

除了这些场合，不要滥用引用！例如对每一个接口的描述：

> * 设置通知栏样式

``` java
	public <T> boolean setNotificationBuilder(T builder) 
```

> * 设置屏蔽接收推送消息时间

``` java
public void setSilenceTime(Context context, int startHour, int startMinute, int endHour, int endMinute) 
```

应该去掉引用，直接使用正文格式：


* 设置通知栏样式

``` java
	public <T> boolean setNotificationBuilder(T builder) 
```

* 设置屏蔽接收推送消息时间

``` java
public void setSilenceTime(Context context, int startHour, int startMinute, int endHour, int endMinute) 
```

### 正确使用代码高亮

Gollum 的语法高亮插件能够高亮你的代码，让你的代码看起来更加漂亮。但为了让这个高亮插件发挥效果，你在插入代码的时候必须顺便告诉它你的代码属于哪种语言。

例如，对于下面这段 Objective-C 代码：

```
+ (void)imageToWebP:(UIImage *)image quality:(CGFloat)quality alpha:(CGFloat)alpha preset:(WebPPreset)preset
    completionBlock:(void (^)(NSData *result))completionBlock
       failureBlock:(void (^)(NSError *error))failureBlock;

+ (void)imageWithWebP:(NSString *)filePath
      completionBlock:(void (^)(UIImage *result))completionBlock
         failureBlock:(void (^)(NSError *error))failureBlock;

- (UIImage *)imageByApplyingAlpha:(CGFloat)alpha;
```

由于仅仅使用三个反引号包围代码，Gollum 不知道该用什么语法进行高亮。正确的做法是在三个反引号后面加上语言标志 `objc` 。例如：

``` objc
+ (void)imageToWebP:(UIImage *)image quality:(CGFloat)quality alpha:(CGFloat)alpha preset:(WebPPreset)preset
    completionBlock:(void (^)(NSData *result))completionBlock
       failureBlock:(void (^)(NSError *error))failureBlock;

+ (void)imageWithWebP:(NSString *)filePath
      completionBlock:(void (^)(UIImage *result))completionBlock
         failureBlock:(void (^)(NSError *error))failureBlock;

- (UIImage *)imageByApplyingAlpha:(CGFloat)alpha;
```

感觉更好了吧`;-)`。各种语言的标志名请参考 [CSS classes reference](http://highlightjs.readthedocs.org/en/latest/css-classes-reference.html) 。

### 首页修改

如果新增了文档，记得修改各个板块的首页，添加该条目。

## 常见问题 

* 本地新增了文件后，wiki中没有显示，为什么？

要格外引起注意的是，Gollum 内部是使用 git 作为版本管理的，对本地文件的改动（例如新建文件/文件夹、新增图片）是不会在 Gollum 中生效的。为了刷新 Gollum 的数据，你需要提交改动的文件，例如。

``` sh
git add how-to-write    # 将新创建的 how-to-write 目录暂存
git commit -m "update"  # 提交暂存的文件，通知 Gollum 刷新
``` 