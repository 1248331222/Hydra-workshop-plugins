# 九头蛇工坊 · Hydra-workshop-plugins

[Dioxamine 增强版（九头蛇）](https://github.com/1248331222/Dioxamine) 的插件仓库。这里收录**专门为九头蛇增强版**制作的插件；
原作者的插件仓库仍在应用内的「原版仓库」中提供。

## 提交插件

1. 先把插件安装包（`.zip`）上传到一个可公开下载的地址。推荐上传到本仓库的 Releases 页面，
   或你自己仓库的 Releases。
2. 点击 **Issues → New issue → 插件提交**，按表单填写。表单里的内容会用来生成 `index.json` 的条目。
3. 等待审核。审核结果会以评论的形式写在 Issue 里；被拒绝时会说明理由。
4. 审核通过后，插件会出现在应用的「九头蛇工坊」中。

### 审核标准

- 插件必须能在九头蛇增强版上正常运行。用到了九头蛇独有接口（例如 `dioxamine.ui`）的插件，
  请在提交表单里写明所需的最低九头蛇版本。
- 如实声明用到的权限（ADB、Fastboot、文件、网络等）。
- 不包含恶意代码，不收集用户数据，不做未声明的高风险操作。
- 刷机、分区写入这类有风险的插件，必须在界面上明确提示风险。

### 更新已收录的插件

发布新版本后，再发起一次「插件提交」Issue，并在表单里选择「更新」。填写与之前相同的插件 ID 即可。

## 索引格式

`index.json` 与原版仓库格式相同：

```json
{
  "schemaVersion": 1,
  "updated": "2026-01-01T00:00:00Z",
  "count": 1,
  "plugins": [
    {
      "id": "com.example.myplugin",
      "name": "示例插件",
      "description": "一句话说明",
      "author": "作者",
      "icon": "data:image/png;base64,...",
      "homepage": "https://example.com",
      "permissions": { "adb": ["shell"] },
      "version": "1.0.0",
      "versionCode": 1,
      "download": "https://example.com/myplugin-1.0.0.zip",
      "changelog": "更新说明",
      "updateUrl": "https://example.com/latest.json",
      "repo": "https://example.com/myplugin"
    }
  ]
}
```

`permissions`、`changelog`、`updateUrl`、`repo`、`homepage`、`icon` 均可省略，详见应用内的创意工坊开发文档。
