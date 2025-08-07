### **简单部署步骤**

#### **准备材料**
1. 一个 [Cloudflare 账号](https://dash.cloudflare.com/sign-up)（免费账号够用）
2. 一个 Telegram 机器人（按之前的方法创建，保存好 `BOT_TOKEN`）


### **第一步：创建 Cloudflare Workers 项目**
1. 登录 Cloudflare 控制台，点击左侧菜单 **Workers 和 Pages**
2. 点击 **创建应用程序** → **创建 Worker**
3. 给 Worker 起个名字（如 `tg-media-host`），点击 **部署**
4. 部署后点击 **编辑代码**，进入在线编辑器


### **第二步：粘贴代码（核心操作）**
1. 清空编辑器里的默认代码
2. 复制下面的代码（完整功能），粘贴到编辑器中：
   ```javascript
   export default {
     async fetch(request, env) {
       const url = new URL(request.url);
       const BOT_TOKEN = env.BOT_TOKEN;
       const ALLOWED_GROUPS = (env.ALLOWED_GROUP_IDS || '').split(',').map(Number);

       // 处理Telegram消息
       if (url.pathname === `/webhook/${BOT_TOKEN}` && request.method === 'POST') {
         const update = await request.json();
         const message = update.message;
         if (!message) return new Response('OK');

         const chatId = message.chat.id;
         const chatType = message.chat.type;

         // 1. 群组权限检查
         if (['group', 'supergroup'].includes(chatType) && 
             ALLOWED_GROUPS.length > 0 && 
             !ALLOWED_GROUPS.includes(chatId)) {
           return await sendMessage(BOT_TOKEN, chatId, '❌ 本机器人仅对指定群组开放');
         }

         // 2. 处理媒体文件（生成访问码）
         const mediaTypes = ['photo', 'video', 'document', 'audio', 'voice'];
         const mediaType = mediaTypes.find(type => message[type]);
         if (mediaType) {
           const mediaId = mediaType === 'photo' 
             ? message.photo[message.photo.length - 1].file_id
             : message[mediaType].file_id;
           
           const accessCode = generateCode();
           await env.DB.prepare(
             'INSERT INTO media (code, media_id, type, chat_id) VALUES (?, ?, ?, ?)'
           ).bind(accessCode, mediaId, mediaType, chatId).run();
           
           return await sendMessage(BOT_TOKEN, chatId, 
             `✅ 保存成功！访问码：${accessCode}\n发送此代码取回文件`);
         }

         // 3. 处理访问码（取回文件）
         if (message.text && message.text.length === 6) {
           const code = message.text.toUpperCase();
           const record = await env.DB.prepare(
             'SELECT media_id, type FROM media WHERE code = ?'
           ).bind(code).first();
           
           if (record) {
             return await sendMedia(BOT_TOKEN, chatId, record.media_id, record.type);
           } else {
             return await sendMessage(BOT_TOKEN, chatId, '❌ 未找到文件');
           }
         }

         return new Response('OK');
       }

       // 首页提示
       return new Response('TG媒体托管机器人运行中', { status: 200 });
     }
   };

   // 工具函数：生成6位访问码
   function generateCode() {
     const chars = 'ABCDEFGHIJKLMNOPQRSTUVWXYZ0123456789';
     return Array.from({ length: 6 }, () => chars[Math.floor(Math.random() * chars.length)]).join('');
   }

   // 工具函数：发送消息
   async function sendMessage(botToken, chatId, text) {
     await fetch(`https://api.telegram.org/bot${botToken}/sendMessage`, {
       method: 'POST',
       headers: { 'Content-Type': 'application/json' },
       body: JSON.stringify({ chat_id: chatId, text })
     });
     return new Response('OK');
   }

   // 工具函数：发送媒体
   async function sendMedia(botToken, chatId, mediaId, type) {
     const method = `send${type.charAt(0).toUpperCase() + type.slice(1)}`;
     await fetch(`https://api.telegram.org/bot${botToken}/${method}`, {
       method: 'POST',
       headers: { 'Content-Type': 'application/json' },
       body: JSON.stringify({ chat_id: chatId, [type]: mediaId })
     });
     return new Response('OK');
   }
   ```
3. 点击编辑器上方的 **保存并部署** → **部署**


### **第三步：创建数据库（一键复制）**
1. 在 Cloudflare 控制台左侧菜单，点击 **D1** → **创建数据库**
2. 数据库名称填 `media-db`，点击 **创建**
3. 进入数据库后，点击 **查询** → **新建查询**
4. 复制下面的代码，粘贴到查询框中，点击 **运行**：
   ```sql
   CREATE TABLE media (
     id INTEGER PRIMARY KEY AUTOINCREMENT,
     code TEXT UNIQUE NOT NULL,
     media_id TEXT NOT NULL,
     type TEXT NOT NULL,
     chat_id INTEGER NOT NULL,
     created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
   );
   CREATE INDEX idx_code ON media(code);
   ```
5. 看到“成功”提示后关闭查询窗口


### **第四步：绑定数据库和环境变量**
1. 回到 Workers 编辑页面，点击左侧 **设置** → **变量**
2. **绑定 D1 数据库**：
   - 点击 **D1 数据库绑定** 下的 **添加绑定**
   - 变量名称填 `DB`（必须和代码中一致）
   - 选择刚才创建的 `media-db` 数据库，点击 **保存**
3. **添加环境变量**：
   - 点击 **环境变量** 下的 **添加变量**
   - 名称填 `BOT_TOKEN`，值填你的 Telegram 机器人令牌（从 BotFather 获得）
   - 再添加一个变量：名称 `ALLOWED_GROUP_IDS`，值填允许的群组ID（多个用逗号分隔，留空表示允许所有群组）
   - 点击 **保存**


### **第五步：设置 Telegram Webhook（最后一步）**
1. 找到你的 Worker 域名（在 Workers 详情页顶部，格式：`https://你的项目名.你的用户名.workers.dev`）
2. 复制下面的链接，把 `[你的域名]` 和 `[你的BOT_TOKEN]` 替换成实际值：
   ```
   https://api.telegram.org/bot[你的BOT_TOKEN]/setWebhook?url=https://[你的域名]/webhook/[你的BOT_TOKEN]
   ```
3. 把替换后的链接粘贴到浏览器地址栏访问，看到 `{"ok":true,"result":true}` 表示成功


### **测试使用**
1. 在 Telegram 中找到你的机器人，发送一张图片或文件
2. 机器人会回复一个 6 位访问码
3. 发送这个访问码给机器人，会收到之前的文件


### **常见问题（小白必看）**
1. **“未找到文件”错误**：检查访问码是否正确（区分大小写，代码会自动转大写）
2. **机器人没反应**：
   - 检查 `BOT_TOKEN` 是否填对（不能有空格）
   - 检查 Webhook 链接是否正确（复制时注意不要漏字符）
   - 在 Cloudflare Workers 的 **日志** 中查看错误信息（点击左侧“日志”）
3. **群组无法使用**：
   - 确保 `ALLOWED_GROUP_IDS` 填对了群组ID（群组ID获取：在群组中发送 `/id` 给 `@getmyid_bot`）
   - 留空 `ALLOWED_GROUP_IDS` 表示允许所有群组


这个优化方案**移除了所有命令行操作**，全程通过网页界面完成，每一步都有明确的复制粘贴指引，小白用户也能轻松部署成功。