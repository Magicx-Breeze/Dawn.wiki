在Dawn中,想要添加支持的独立模拟器,你需要做到两件事情.
***
首先确保设备使用Type-C链接到PC，在 我的电脑-QUAD-CORE A133 aw4->内部储存空间->Android->data->magic.mini.m->file->Config->json->EmulatorConfig.json<br><br>
1、在 EmulatorConfig.json 文件中,编辑对应的平台,在 "sa_core"字段中,添加独立模拟器名称,例如 ppsspp-sa<br><br>

2、 找到 我的电脑-QUAD-CORE A133 aw4->内部储存空间->Android->data->magic.mini.m->file->Config->json->LaunchEmulator.json <br><br>

这是一个启动独立模拟器的文件配置,它是由多个json对象组成的,现在你需要为刚才添加的独立模拟器添加运行配置.你可以参考现有的配置,聪明的你相信很容易明白,以下列出一些参数说明<br><br>

| 字段           | 描述                                                      |
|----------------|-----------------------------------------------------------|
| **{file.path}**        | 这是ROM的路径变量                                                 |
| **{file.uri}** | 这是ROM的路径转Uri格式变量        |

