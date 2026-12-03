# 支持的语言模型 / Supported language models

[简体中文](#支持的语言模型) · [English](#supported-language-models)

## 支持的语言模型

内置索引包含 **106 个语向模型、54 种语言**，以英语为中转语言：52 个语言标签与英语双向互译（简体与繁体中文分别计为一个标签，语言数合并计为中文），阿塞拜疆语仅支持英→阿，阿尔巴尼亚语仅支持阿→英。

`translatePivot` 使用“源语言→英语”和“英语→目标语言”两个模型完成中转翻译，例如日→中。模型版本与下载信息见 [registry.json](../registry.json)；`from` / `to` 语向代码与 `LanguagePair` 一致。上游模型由 Mozilla 随 Firefox 更新。

| 源语言 | 目标语言 | from | to | 版本 | 大小 |
|---|---|---|---|---|---|
| 英语 | 南非荷兰语 | `en` | `af` | 2.0 | 36 MB |
| 南非荷兰语 | 英语 | `af` | `en` | 2.0 | 36 MB |
| 英语 | 阿拉伯语 | `en` | `ar` | 2.2 | 36 MB |
| 阿拉伯语 | 英语 | `ar` | `en` | 2.2 | 37 MB |
| 英语 | 阿塞拜疆语 | `en` | `az` | 1.0 | 21 MB |
| 英语 | 保加利亚语 | `en` | `bg` | 2.0 | 36 MB |
| 保加利亚语 | 英语 | `bg` | `en` | 2.0 | 37 MB |
| 英语 | 孟加拉语 | `en` | `bn` | 1.0 | 21 MB |
| 孟加拉语 | 英语 | `bn` | `en` | 1.0 | 23 MB |
| 英语 | 波斯尼亚语 | `en` | `bs` | 2.0 | 36 MB |
| 波斯尼亚语 | 英语 | `bs` | `en` | 2.0 | 38 MB |
| 英语 | 加泰罗尼亚语 | `en` | `ca` | 2.0 | 37 MB |
| 加泰罗尼亚语 | 英语 | `ca` | `en` | 2.0 | 37 MB |
| 英语 | 捷克语 | `en` | `cs` | 2.0 | 36 MB |
| 捷克语 | 英语 | `cs` | `en` | 2.0 | 37 MB |
| 英语 | 丹麦语 | `en` | `da` | 1.0 | 22 MB |
| 丹麦语 | 英语 | `da` | `en` | 1.0 | 22 MB |
| 英语 | 德语 | `en` | `de` | 2.1 | 37 MB |
| 德语 | 英语 | `de` | `en` | 2.0 | 37 MB |
| 英语 | 希腊语 | `en` | `el` | 1.0 | 21 MB |
| 希腊语 | 英语 | `el` | `en` | 1.1 | 22 MB |
| 英语 | 西班牙语 | `en` | `es` | 2.1 | 37 MB |
| 西班牙语 | 英语 | `es` | `en` | 2.0 | 37 MB |
| 英语 | 爱沙尼亚语 | `en` | `et` | 2.0 | 36 MB |
| 爱沙尼亚语 | 英语 | `et` | `en` | 2.0 | 37 MB |
| 英语 | 巴斯克语 | `en` | `eu` | 2.0 | 36 MB |
| 巴斯克语 | 英语 | `eu` | `en` | 2.1 | 36 MB |
| 英语 | 波斯语 | `en` | `fa` | 1.1 | 22 MB |
| 波斯语 | 英语 | `fa` | `en` | 1.0 | 22 MB |
| 英语 | 芬兰语 | `en` | `fi` | 2.0 | 36 MB |
| 芬兰语 | 英语 | `fi` | `en` | 2.0 | 38 MB |
| 英语 | 法语 | `en` | `fr` | 2.0 | 37 MB |
| 法语 | 英语 | `fr` | `en` | 2.0 | 37 MB |
| 英语 | 加利西亚语 | `en` | `gl` | 2.1 | 35 MB |
| 加利西亚语 | 英语 | `gl` | `en` | 2.1 | 37 MB |
| 英语 | 古吉拉特语 | `en` | `gu` | 1.0 | 21 MB |
| 古吉拉特语 | 英语 | `gu` | `en` | 1.0 | 22 MB |
| 英语 | 希伯来语 | `en` | `he` | 1.0 | 21 MB |
| 希伯来语 | 英语 | `he` | `en` | 1.0 | 23 MB |
| 英语 | 印地语 | `en` | `hi` | 1.0 | 22 MB |
| 印地语 | 英语 | `hi` | `en` | 1.0 | 23 MB |
| 英语 | 克罗地亚语 | `en` | `hr` | 1.0 | 21 MB |
| 克罗地亚语 | 英语 | `hr` | `en` | 1.0 | 22 MB |
| 英语 | 匈牙利语 | `en` | `hu` | 2.1 | 36 MB |
| 匈牙利语 | 英语 | `hu` | `en` | 2.1 | 37 MB |
| 英语 | 印尼语 | `en` | `id` | 1.0 | 21 MB |
| 印尼语 | 英语 | `id` | `en` | 1.0 | 22 MB |
| 英语 | 冰岛语 | `en` | `is` | 2.0 | 36 MB |
| 冰岛语 | 英语 | `is` | `en` | 2.0 | 36 MB |
| 英语 | 意大利语 | `en` | `it` | 2.1 | 37 MB |
| 意大利语 | 英语 | `it` | `en` | 2.0 | 37 MB |
| 英语 | 日语 | `en` | `ja` | 2.3 | 50 MB |
| 日语 | 英语 | `ja` | `en` | 2.1 | 55 MB |
| 英语 | 卡纳达语 | `en` | `kn` | 1.0 | 21 MB |
| 卡纳达语 | 英语 | `kn` | `en` | 1.0 | 23 MB |
| 英语 | 韩语 | `en` | `ko` | 2.1 | 52 MB |
| 韩语 | 英语 | `ko` | `en` | 2.1 | 54 MB |
| 英语 | 立陶宛语 | `en` | `lt` | 2.1 | 36 MB |
| 立陶宛语 | 英语 | `lt` | `en` | 1.0 | 23 MB |
| 英语 | 拉脱维亚语 | `en` | `lv` | 2.1 | 36 MB |
| 拉脱维亚语 | 英语 | `lv` | `en` | 1.0 | 22 MB |
| 英语 | 马拉雅拉姆语 | `en` | `ml` | 1.0 | 21 MB |
| 马拉雅拉姆语 | 英语 | `ml` | `en` | 1.0 | 23 MB |
| 英语 | 马拉地语 | `en` | `mr` | 2.0 | 35 MB |
| 马拉地语 | 英语 | `mr` | `en` | 2.0 | 37 MB |
| 英语 | 马来语 | `en` | `ms` | 1.0 | 22 MB |
| 马来语 | 英语 | `ms` | `en` | 1.0 | 22 MB |
| 英语 | 挪威语(书面) | `en` | `nb` | 2.0 | 22 MB |
| 挪威语(书面) | 英语 | `nb` | `en` | 2.0 | 22 MB |
| 英语 | 荷兰语 | `en` | `nl` | 2.1 | 36 MB |
| 荷兰语 | 英语 | `nl` | `en` | 2.0 | 37 MB |
| 英语 | 波兰语 | `en` | `pl` | 2.1 | 36 MB |
| 波兰语 | 英语 | `pl` | `en` | 2.0 | 37 MB |
| 英语 | 葡萄牙语 | `en` | `pt` | 2.1 | 36 MB |
| 葡萄牙语 | 英语 | `pt` | `en` | 2.0 | 37 MB |
| 英语 | 罗马尼亚语 | `en` | `ro` | 1.0 | 22 MB |
| 罗马尼亚语 | 英语 | `ro` | `en` | 1.0 | 23 MB |
| 英语 | 俄语 | `en` | `ru` | 2.1 | 35 MB |
| 俄语 | 英语 | `ru` | `en` | 2.1 | 37 MB |
| 英语 | 斯洛伐克语 | `en` | `sk` | 2.1 | 36 MB |
| 斯洛伐克语 | 英语 | `sk` | `en` | 1.0 | 23 MB |
| 英语 | 斯洛文尼亚语 | `en` | `sl` | 2.1 | 36 MB |
| 斯洛文尼亚语 | 英语 | `sl` | `en` | 2.1 | 37 MB |
| 阿尔巴尼亚语 | 英语 | `sq` | `en` | 1.0 | 22 MB |
| 英语 | 塞尔维亚语 | `en` | `sr` | 2.0 | 35 MB |
| 塞尔维亚语 | 英语 | `sr` | `en` | 1.0 | 23 MB |
| 英语 | 瑞典语 | `en` | `sv` | 1.0 | 22 MB |
| 瑞典语 | 英语 | `sv` | `en` | 1.0 | 23 MB |
| 英语 | 泰米尔语 | `en` | `ta` | 2.0 | 35 MB |
| 泰米尔语 | 英语 | `ta` | `en` | 2.0 | 38 MB |
| 英语 | 泰卢固语 | `en` | `te` | 1.0 | 21 MB |
| 泰卢固语 | 英语 | `te` | `en` | 1.0 | 23 MB |
| 英语 | 泰语 | `en` | `th` | 2.0 | 36 MB |
| 泰语 | 英语 | `th` | `en` | 2.0 | 37 MB |
| 英语 | 土耳其语 | `en` | `tr` | 1.0 | 21 MB |
| 土耳其语 | 英语 | `tr` | `en` | 1.0 | 23 MB |
| 英语 | 乌克兰语 | `en` | `uk` | 2.2 | 36 MB |
| 乌克兰语 | 英语 | `uk` | `en` | 1.1 | 22 MB |
| 英语 | 乌尔都语 | `en` | `ur` | 2.0 | 35 MB |
| 乌尔都语 | 英语 | `ur` | `en` | 2.1 | 36 MB |
| 英语 | 越南语 | `en` | `vi` | 2.0 | 37 MB |
| 越南语 | 英语 | `vi` | `en` | 1.0 | 22 MB |
| 英语 | 中文(简体) | `en` | `zh-Hans` | 2.2 | 52 MB |
| 中文(简体) | 英语 | `zh-Hans` | `en` | 2.1 | 55 MB |
| 英语 | 中文(繁体) | `en` | `zh-Hant` | 2.0 | 49 MB |
| 中文(繁体) | 英语 | `zh-Hant` | `en` | 2.0 | 52 MB |

## Supported language models

The bundled index contains **106 directional models covering 54 languages**, with English as the intermediate language. There are 52 bidirectional links with English, plus English → Azerbaijani and Albanian → English. Simplified and Traditional Chinese are separate language tags for the same language.

`translatePivot` uses a source → English model followed by an English → target model, for example Japanese → Chinese. See [registry.json](../registry.json) for model versions and download details. The `from` / `to` codes match `LanguagePair`. Mozilla updates the upstream models with Firefox.

| Source language | Target language | from | to | Version | Size |
|---|---|---|---|---|---|
| English | Afrikaans | `en` | `af` | 2.0 | 36 MB |
| Afrikaans | English | `af` | `en` | 2.0 | 36 MB |
| English | Arabic | `en` | `ar` | 2.2 | 36 MB |
| Arabic | English | `ar` | `en` | 2.2 | 37 MB |
| English | Azerbaijani | `en` | `az` | 1.0 | 21 MB |
| English | Bulgarian | `en` | `bg` | 2.0 | 36 MB |
| Bulgarian | English | `bg` | `en` | 2.0 | 37 MB |
| English | Bengali | `en` | `bn` | 1.0 | 21 MB |
| Bengali | English | `bn` | `en` | 1.0 | 23 MB |
| English | Bosnian | `en` | `bs` | 2.0 | 36 MB |
| Bosnian | English | `bs` | `en` | 2.0 | 38 MB |
| English | Catalan | `en` | `ca` | 2.0 | 37 MB |
| Catalan | English | `ca` | `en` | 2.0 | 37 MB |
| English | Czech | `en` | `cs` | 2.0 | 36 MB |
| Czech | English | `cs` | `en` | 2.0 | 37 MB |
| English | Danish | `en` | `da` | 1.0 | 22 MB |
| Danish | English | `da` | `en` | 1.0 | 22 MB |
| English | German | `en` | `de` | 2.1 | 37 MB |
| German | English | `de` | `en` | 2.0 | 37 MB |
| English | Greek | `en` | `el` | 1.0 | 21 MB |
| Greek | English | `el` | `en` | 1.1 | 22 MB |
| English | Spanish | `en` | `es` | 2.1 | 37 MB |
| Spanish | English | `es` | `en` | 2.0 | 37 MB |
| English | Estonian | `en` | `et` | 2.0 | 36 MB |
| Estonian | English | `et` | `en` | 2.0 | 37 MB |
| English | Basque | `en` | `eu` | 2.0 | 36 MB |
| Basque | English | `eu` | `en` | 2.1 | 36 MB |
| English | Persian | `en` | `fa` | 1.1 | 22 MB |
| Persian | English | `fa` | `en` | 1.0 | 22 MB |
| English | Finnish | `en` | `fi` | 2.0 | 36 MB |
| Finnish | English | `fi` | `en` | 2.0 | 38 MB |
| English | French | `en` | `fr` | 2.0 | 37 MB |
| French | English | `fr` | `en` | 2.0 | 37 MB |
| English | Galician | `en` | `gl` | 2.1 | 35 MB |
| Galician | English | `gl` | `en` | 2.1 | 37 MB |
| English | Gujarati | `en` | `gu` | 1.0 | 21 MB |
| Gujarati | English | `gu` | `en` | 1.0 | 22 MB |
| English | Hebrew | `en` | `he` | 1.0 | 21 MB |
| Hebrew | English | `he` | `en` | 1.0 | 23 MB |
| English | Hindi | `en` | `hi` | 1.0 | 22 MB |
| Hindi | English | `hi` | `en` | 1.0 | 23 MB |
| English | Croatian | `en` | `hr` | 1.0 | 21 MB |
| Croatian | English | `hr` | `en` | 1.0 | 22 MB |
| English | Hungarian | `en` | `hu` | 2.1 | 36 MB |
| Hungarian | English | `hu` | `en` | 2.1 | 37 MB |
| English | Indonesian | `en` | `id` | 1.0 | 21 MB |
| Indonesian | English | `id` | `en` | 1.0 | 22 MB |
| English | Icelandic | `en` | `is` | 2.0 | 36 MB |
| Icelandic | English | `is` | `en` | 2.0 | 36 MB |
| English | Italian | `en` | `it` | 2.1 | 37 MB |
| Italian | English | `it` | `en` | 2.0 | 37 MB |
| English | Japanese | `en` | `ja` | 2.3 | 50 MB |
| Japanese | English | `ja` | `en` | 2.1 | 55 MB |
| English | Kannada | `en` | `kn` | 1.0 | 21 MB |
| Kannada | English | `kn` | `en` | 1.0 | 23 MB |
| English | Korean | `en` | `ko` | 2.1 | 52 MB |
| Korean | English | `ko` | `en` | 2.1 | 54 MB |
| English | Lithuanian | `en` | `lt` | 2.1 | 36 MB |
| Lithuanian | English | `lt` | `en` | 1.0 | 23 MB |
| English | Latvian | `en` | `lv` | 2.1 | 36 MB |
| Latvian | English | `lv` | `en` | 1.0 | 22 MB |
| English | Malayalam | `en` | `ml` | 1.0 | 21 MB |
| Malayalam | English | `ml` | `en` | 1.0 | 23 MB |
| English | Marathi | `en` | `mr` | 2.0 | 35 MB |
| Marathi | English | `mr` | `en` | 2.0 | 37 MB |
| English | Malay | `en` | `ms` | 1.0 | 22 MB |
| Malay | English | `ms` | `en` | 1.0 | 22 MB |
| English | Norwegian Bokmål | `en` | `nb` | 2.0 | 22 MB |
| Norwegian Bokmål | English | `nb` | `en` | 2.0 | 22 MB |
| English | Dutch | `en` | `nl` | 2.1 | 36 MB |
| Dutch | English | `nl` | `en` | 2.0 | 37 MB |
| English | Polish | `en` | `pl` | 2.1 | 36 MB |
| Polish | English | `pl` | `en` | 2.0 | 37 MB |
| English | Portuguese | `en` | `pt` | 2.1 | 36 MB |
| Portuguese | English | `pt` | `en` | 2.0 | 37 MB |
| English | Romanian | `en` | `ro` | 1.0 | 22 MB |
| Romanian | English | `ro` | `en` | 1.0 | 23 MB |
| English | Russian | `en` | `ru` | 2.1 | 35 MB |
| Russian | English | `ru` | `en` | 2.1 | 37 MB |
| English | Slovak | `en` | `sk` | 2.1 | 36 MB |
| Slovak | English | `sk` | `en` | 1.0 | 23 MB |
| English | Slovenian | `en` | `sl` | 2.1 | 36 MB |
| Slovenian | English | `sl` | `en` | 2.1 | 37 MB |
| Albanian | English | `sq` | `en` | 1.0 | 22 MB |
| English | Serbian | `en` | `sr` | 2.0 | 35 MB |
| Serbian | English | `sr` | `en` | 1.0 | 23 MB |
| English | Swedish | `en` | `sv` | 1.0 | 22 MB |
| Swedish | English | `sv` | `en` | 1.0 | 23 MB |
| English | Tamil | `en` | `ta` | 2.0 | 35 MB |
| Tamil | English | `ta` | `en` | 2.0 | 38 MB |
| English | Telugu | `en` | `te` | 1.0 | 21 MB |
| Telugu | English | `te` | `en` | 1.0 | 23 MB |
| English | Thai | `en` | `th` | 2.0 | 36 MB |
| Thai | English | `th` | `en` | 2.0 | 37 MB |
| English | Turkish | `en` | `tr` | 1.0 | 21 MB |
| Turkish | English | `tr` | `en` | 1.0 | 23 MB |
| English | Ukrainian | `en` | `uk` | 2.2 | 36 MB |
| Ukrainian | English | `uk` | `en` | 1.1 | 22 MB |
| English | Urdu | `en` | `ur` | 2.0 | 35 MB |
| Urdu | English | `ur` | `en` | 2.1 | 36 MB |
| English | Vietnamese | `en` | `vi` | 2.0 | 37 MB |
| Vietnamese | English | `vi` | `en` | 1.0 | 22 MB |
| English | Chinese (Simplified) | `en` | `zh-Hans` | 2.2 | 52 MB |
| Chinese (Simplified) | English | `zh-Hans` | `en` | 2.1 | 55 MB |
| English | Chinese (Traditional) | `en` | `zh-Hant` | 2.0 | 49 MB |
| Chinese (Traditional) | English | `zh-Hant` | `en` | 2.0 | 52 MB |
