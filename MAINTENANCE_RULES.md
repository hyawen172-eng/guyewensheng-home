# 顾夜雯声小家维护规则

## 受保护的数据
任何只涉及界面、动画或单项功能的更新，都不得重置、清除、改名、覆盖或重新生成以下资料：

- 聊天记录与当前会话：gyw_chats、gyw_activeChatId
- 双方资料卡：gyw_chatProfile，包括双方 ID、昵称、签名、头像
- 记忆与关系：gyw_memories、gyw_memoryLinks
- 日记、心情、摆件和相册数据及照片 IndexedDB
- 网易云登录凭证主键与本机备份键：gyw_netease_cookie_remember_v1、gyw_netease_cookie_backup_v1
- 网易云接口地址：gyw_netease_api_base_v1
- 一起听自定义背景：gyw_together_visuals_v1
- 用户自行设置的聊天 API 地址、模型与密钥

## 每次更新的要求
1. 只修改用户明确要求的功能区域，不顺手重构资料、聊天或存储逻辑。
2. 禁止在普通更新中调用 localStorage.clear()，也不得删除受保护的存储键。
3. 不得擅自更改存储键名或数据结构；确需迁移时，先备份、验证，再合并。
4. 提交前检查受保护数据键仍存在、HTML/JavaScript 语法通过。
5. 网易云扫码登录凭证保留在当前设备本地。二维码登录凭证可能由服务端过期；当前接口不支持刷新二维码登录凭证，不能承诺永久免扫码。
6. 公开仓库不得包含个人聊天 API Key 或个人聊天 API 地址。
