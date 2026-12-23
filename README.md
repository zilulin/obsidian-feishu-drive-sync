# Feishu Drive Sync

An Obsidian plugin that mirrors local PDFs and Markdown reading notes with a Feishu (Lark) Drive folder.

This was split out of [PDF Auto Annotate](https://github.com/zilulin/obsidian-pdf-auto-annotate) v2.0.0 so that the Feishu sync and OAuth/Docs permissions live in their own plugin.

## Features

- Upload local PDFs (`原件`) and Markdown notes (`阅读文件`) to a chosen Feishu Drive folder.
- Download PDFs and Markdown notes from Feishu into the local folders.
- **Folder structure mirroring (default on):** creates `原件/` and `阅读文件/` subfolders under the target Feishu folder and mirrors nested subfolders, including empty ones. Turn off **保留文件夹结构** to upload flat into the target root instead.
- Sync directions: **both**, **upload only**, or **download only**.
- Two-way sync keeps a local sync state per file, compares modification times, and lets the newer side win.
- Renames are propagated when the sync state can identify the file (same-folder local rename → Feishu rename API; remote rename/move → local rename/move by matching file token).
- Normal sync never deletes anything. A separate **清理文件夹下的所有文件** command/settings button can delete all files recursively under the target Feishu folder (folders are kept, local files untouched) after a confirmation modal; sync state is cleared so the next sync re-uploads local files.
- Files larger than 20 MB use Feishu multipart upload; smaller files use `upload_all`.
- Manual sync via settings buttons or command palette:
  - `Feishu Drive Sync: 同步飞书云文档`
  - `Feishu Drive Sync: 上传本地论文到飞书云文档`
  - `Feishu Drive Sync: 从飞书云文档下载论文`
  - `Feishu Drive Sync: 清理飞书目标文件夹下的所有文件`

The plugin UI is in Chinese. It is desktop-only because Feishu OAuth uses a local loopback callback server.

## Feishu app setup

The plugin signs in as **you** using Feishu OAuth (`user_access_token`). The folder, the app, and the account used for browser authorization must belong to the same Feishu account/organization. A folder in a personal `my.feishu.cn` account may not be accessible through the Open API; if you hit `1061004`, use a team/organization account's `云空间 → 我的空间` folder.

### 1. Create a Feishu custom app

1. Go to [Feishu Open Platform](https://open.feishu.cn/app) and create a **Custom App** (自建应用).
2. Copy the **App ID** and **App Secret** from **Credentials & Basic Info**.
3. Under **Permissions & Scopes** (权限管理), enable these **user-identity** (用户身份) permissions:

| Scope | 飞书后台权限名称 | Identity | Used for |
|---|---|---|---|
| `drive:drive:readonly` | 查看、评论和下载云空间中所有文件 | 用户身份 | List folder contents and download files |
| `drive:file:upload` | 上传文件 | 用户身份 | Upload, overwrite, rename, and multipart upload |
| `drive:file:download` | 下载云空间下的文件 | 用户身份 | Download files |
| `space:folder:create` | 创建云空间文件夹 | 用户身份 | Create mirrored folders/subfolders |
| `space:document:delete` | 删除云空间文件夹和云文档 | 用户身份 | Only for the cleanup command that deletes all files in the target folder |
| `offline_access` | 离线访问（刷新用户授权） | 用户身份 | Refresh tokens without re-login every 2 hours |

Not needed: `drive:drive` (full read/write), `drive:drive.metadata:readonly`, `space:document:retrieve`, wiki permissions, bot capability, tenant/app-identity scopes.

If search cannot find `space:document:delete`, use **批量导入/导出权限** with:

```json
{
  "scopes": {
    "tenant": [],
    "user": [
      "drive:drive:readonly",
      "drive:file:upload",
      "drive:file:download",
      "space:folder:create",
      "space:document:delete",
      "offline_access"
    ]
  }
}
```

4. Under **Security Settings** → **Redirect URLs**, add exactly:

   ```text
   http://127.0.0.1:17890/callback
   ```

   (If you change the plugin's local callback URL, add that exact URL instead.)
5. Create and publish a new app version. After changing permissions you must publish a new version and reconnect in the plugin settings.

### 2. Configure the plugin

1. Open plugin settings and fill in **飞书 App ID**, **飞书 App Secret**, and **回调地址**.
2. Paste the target Feishu folder URL (or raw `fldcn...` token) into **飞书云文档文件夹**.
3. Click **连接飞书** and authorize in the browser.
4. Choose sync direction and content, then click **立即同步**.

## Behavior details

- Only PDFs under `原件` and `.md` files under `阅读文件` are synced; other file types and Feishu online docs are ignored. Unrelated top-level remote folders/files are ignored.
- Previously uploaded flat files in the target root are not deleted or moved when switching to folder mirroring. Run **清理文件夹下的所有文件** if you want to wipe all files under the target folder and re-sync from local.
- Tokens and App Secret are stored in plain text in `<vault>/.obsidian/plugins/feishu-drive-sync/data.json`. Keep that file private (it is in `.gitignore`). Revoke by disconnecting in the plugin and/or deleting the Feishu app.
- Feishu requires re-authorization after 365 days even with a refresh token.

## Development

Single self-contained `main.js` (CommonJS), no build step or npm dependencies. Uses Obsidian's public API and Node's built-in `http` for the OAuth loopback callback.

## License

MIT — see [LICENSE](LICENSE).
