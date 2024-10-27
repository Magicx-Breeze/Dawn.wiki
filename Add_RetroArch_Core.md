想在Dawn添加RetroArch核心,是一件很简单的事情.
***

首先确保你的设备使用Type-C链接到PC.<BR>

它是一个由多个对象组成的Json列表,它的路径位于:<BR>

我的电脑-QUAD-CORE A133 aw4->内部储存空间->Android->data->magic.mini.m->file->Config->json->EmulatorConfig.json <BR>

找到 "Ra_core" 字段,添加核心的名字即可,注意的是，它是一个数组格式,别忘记在前一个value上加上,号