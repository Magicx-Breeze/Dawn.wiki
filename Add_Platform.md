如果你想添加支持新的平台,你需要一点Json的基础.
***
首先确保你的设备使用Type-C链接到PC.<br><br>
它是一个由多个对象组成的Json列表,它的路径位于:<br><br>我的电脑-QUAD-CORE A133 aw4->内部储存空间->Android->data->magic.mini.m->file->Config->json->EmulatorConfig.json
***
以下是一个例子,我将为你说明每个key对应的意义.<br><br>
```json
{
"n64": {
    "Ra_Overlay": "",
    "DefaultCpuMode": 0,
    "Ra_core": [
      "mupen64plus_next",
      "mupen64plus",
      "parallel_n64"
    ],
    "default_core": "mupen64plusFz-sa",
    "extension": [
      ".z64",
      ".n64",
      ".v64",
      ".zip",
      ".7z"
    ],
    "fullname": "Nintendo 64",
    "id": 14,
    "name": "n64",
    "sa_core": [
      "mupen64plusFz-sa"
    ]
  }
}
```

| 字段           | 描述                                                      |
|----------------|-----------------------------------------------------------|
| **N64**        | 平台目录                                                 |
| **Ra_Overlay** | 默认该平台的遮罩，一般默认为 `""`，它会由程序生成        |
| **DefaultCpuMode** | 该平台默认的CPU模式：<br>0 代表遵从全局CPU模式，<br>1 省电，<br>2 平衡，<br>3 性能 |
| **Ra_core**    | RetroArch的核心，它必须是一个数组，确保你的RetroArch存在该核心 |
| **default_core** | 该平台的默认核心/独立模拟器                            |
| **extension**  | 该平台支持的后缀名扫描文件，确保RetroArch核心/独立模拟器支持该后缀名格式的文件 |
| **fullname**   | 该平台的全称，会在Dawn显示                             |
| **id**         | screenscraper的对应该平台的id                          |
| **name**       | 该平台的简称，会在Dawn显示                             |
| **sa_core**    | 该平台的独立模拟器列表，它必须是一个数组，添加后必须添加对应的运行配置 |

