# 健身记录

一个只在手机上用的健身记录网页。数据保存在本机,可离线使用。

## 一、新建仓库并上传文件

1. 打开 https://github.com 并登录(没有账号就先注册)。
2. 点右上角的 **+** → **New repository**。
3. **Repository name** 填一个英文名,例如 `workout`。
4. 选 **Public**(免费账号只有公开仓库能开 Pages。数据不会上传,别人只能看到代码)。
5. 其他选项不用动,点最下面绿色的 **Create repository**。
6. 在新页面里找到 **uploading an existing file** 链接,点它。
7. 把这 7 个文件一起拖进去:
   `index.html`、`manifest.json`、`sw.js`、`icon-180.png`、`icon-192.png`、`icon-512.png`、`README.md`
8. 拉到下面,点绿色的 **Commit changes**。

## 二、开启 GitHub Pages

1. 在仓库页面点上方的 **Settings**(齿轮图标)。
2. 左边菜单点 **Pages**。
3. **Source** 选 **Deploy from a branch**。
4. **Branch** 选 **main**,右边文件夹选 **/(root)**,点 **Save**。
5. 等 1~2 分钟,刷新这个页面。顶部会出现网址,格式类似:
   `https://你的用户名.github.io/workout/`

## 三、在 iPhone 上添加到主屏幕

1. 用 iPhone 的 **Safari** 打开上面的网址(必须是 Safari)。
2. 等页面完全打开(第一次需要联网,它会把文件存到手机上)。
3. 点底部的 **分享** 按钮(方框加向上箭头)。
4. 往下找 **添加到主屏幕**,点它,再点右上角 **添加**。
5. 主屏幕上会出现蓝色哑铃图标。

## 四、重要提醒

- **以后只点主屏幕上的图标使用,不要再用 Safari 打开这个网址。** 主屏幕图标和 Safari 的数据是分开存的,在 Safari 里记的东西,主屏幕图标里看不到。
- 数据只存在这台手机上。**删除主屏幕图标会同时删除数据。** 请定期点"导出数据"备份,保存到"文件" App 或 iCloud 云盘。
- 换手机或误删后,用"导入数据"选择备份文件即可恢复。

## 以后修改了代码怎么更新

把改过的文件重新上传到仓库(同名文件会被覆盖)。手机联网时打开 App,它会在后台下载新版本,**下一次**打开时生效。
如果一直没更新,把 `sw.js` 第 2 行的 `workout-log-v1` 改成 `workout-log-v2` 再上传。
