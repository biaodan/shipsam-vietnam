ShipSam 越南落地页 - GitHub Pages 上传说明

文件：
- index.html：网页主体
- contacts.json：备用 Telegram ID 配置（以后改 ID 只改这个文件）
- assets/shipsam-logo.png：你提供的原版 ShipSam Logo
- assets/hero-woman.webp：首屏人物图片（如果该图片随包提供）

上线前务必确认：
1. 收入数字 300.000+ / 600.000+ / 1.200.000+ 目前是示意占位，必须替换为真实、可证明的数据，或删除收入模块。
2. 加入人数当前显示“Sẽ cập nhật”，请在取得真实人数后再更新。
3. 检查 Meta Pixel ID 是否确实属于本网站的数据集。
4. 备用客服 ID 需要确认账号有效且可联系。

上传步骤：
1. 登录 https://github.com/
2. 右上角 + -> New repository
3. Repository name 填 shipsam-vietnam（或你喜欢的名字）
4. 选择 Public；勾选 Add a README file；Create repository
5. 进入仓库，点击 Add file -> Upload files
6. 将本压缩包解压，把 index.html、contacts.json、assets 文件夹一起拖入上传区域（不要只上传 ZIP）
7. 等待文件列表显示 index.html、contacts.json、assets 文件夹，点击 Commit changes
8. 打开仓库 Settings -> Pages
9. Build and deployment 下 Source 选 Deploy from a branch
10. Branch 选 main，文件夹选 /(root)，点击 Save
11. 等待约 1-5 分钟，刷新 Settings -> Pages，打开显示的网址
12. 测试手机显示、主按钮跳转、三个 ID 复制、Pixel 事件。

以后修改备用客服：
1. 仓库中打开 contacts.json
2. 点击铅笔 Edit this file
3. 按 JSON 格式修改 contacts 数组
4. 点击 Commit changes
启用： "enabled": true；停用： "enabled": false。
新增时复制一行并改成新的 @TelegramID。GitHub Pages 更新可能需要几分钟。
