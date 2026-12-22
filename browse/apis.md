# API 包 · LumiGarden 免费商城

<p align="center"><a href="../README.md">商城首页</a>　·　<a href="scenes.md">沉浸式场景</a>　·　<a href="skins.md">皮肤</a>　·　<a href="sites.md">网站库</a>　·　<a href="playlists.md">片单库</a>　·　<a href="charts.md">豆瓣热榜</a>　·　<a href="skills.md">创作 Skill</a>　·　<strong>〔API 包〕</strong></p>

**使用方式**　将主程序更新至 beta.64.003 或更高版本，在「扩展中心 → 免费商城」点刷新，选择「API 包」安装。每项服务需要单独授权。文件链接供核对，工具包不支持普通扩展 ZIP 导入。

| 封面 | 资源 | 功能 | 规则包 |
|:---|:---|:---|:---|
| <img width="184" alt="下载 API 包" src="../api/covers/a5105e81afca83e141d318c0e582056f3b2a598f592d96db50babb3411f044b4.webp"> | **下载 API 包**<br><sub>v1.0.0 · 2.2 KiB</sub> | 仅查询当前作品或选集的公开链接。先尝试已有直链，再用已授权的米人、慕名等免费接口。yt-dlp 作为主要备用，SnapAny 最后尝试。 | [查看文件](../api/download/170dac54b7c654d594db5979df3f9ec81bf8e6dc9747394f6829ad8f7cd0d2ef.zip) |
| <img width="184" alt="以图搜图 API 包" src="../api/covers/70b72442101253c75311128e99cb28e2a2f644aae1d1dfde336a8c17363b04a6.webp"> | **以图搜图 API 包**<br><sub>v1.0.0 · 10.2 KiB</sub> | 本地匹配已收录的影视海报与剧照，提供作品和演职员线索。可另选 trace.moe 动画识图或 SerpApi 全网相似图。 | [查看文件](../api/image-search/1d4251c10a21f3e5f26a417e715ead9f0cb9b3d2564a8e8deb4d00c8f7b969d4.zip) |
| <img width="184" alt="文字搜图 API 包" src="../api/covers/119f9e29e0f8a53c609e2b9f1069eb47821ec860eabd02a0f9431f271e1aa550.webp"> | **文字搜图 API 包**<br><sub>v1.0.0 · 4.2 KiB</sub> | 按片名、演员、剧情、外形和场景寻找已有图片。可选 TVmaze、中英文维基百科、维基共享资源和 Openverse。描述类结果仅供参考。 | [查看文件](../api/text-search/d0525c62cb48df050b617b4058eba1cfb1d8a12f64f72a9b37774c473bc8b1ba.zip) |

## 使用前须知

- 本机指纹库覆盖有限。演职员来自匹配的作品资料。启用联网识图会向相应服务发送图片，启用文字搜图会发送关键词或检索线索。
- 启用下载接口后，浏览搜索结果时会自动排队查询当前作品的公开链接，命中即停。仅保存有权下载的作品。yt-dlp 由主程序从上游按需安装，约 22.58 MiB，规则包不包含可执行程序。
- SnapAny 自动接口需要个人密钥和调用预算，可能消耗个人点数。SerpApi 同样需个人密钥。可不启用这两项。第三方的免费范围、配额和可用性会变化。

[独立签名目录](../api/catalog.json)　·　[返回商城首页](../README.md)　·　[查看主程序更新](https://github.com/l395624064/LumiGarden/releases/tag/v2.0.0-beta.64.003)
