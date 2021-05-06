## BOT
### 创建 BOT
```ts
import { PuppetPadlocal } from "wechaty-puppet-padlocal";

export function createBot(): Wechaty {
  const token: string = "YOUR_PADLOCAL_TOKEN";
  const puppet = new PuppetPadlocal({
    token,
  });

  return new Wechaty({
    name: "BotName",
    puppet,
  });
}
```
### 启动并登录BOT
```ts
import QRCode from "qrcode-terminal";

export async function prepareBot(): Promise<Wechaty> {
  const bot = createBot();

  // 在这里配置 bot 各种事件回调
  bot.on("scan", (qrcode: string, status: ScanStatus) => {
    if (status === ScanStatus.Waiting && qrcode) {
      log.info(
        "TestBot",
        `onScan: ${ScanStatus[status]}(${status})\n\n ▼▼▼ Please scan following qr code to login ▼▼▼\n`
      );

      QRCode.generate(qrcode, { small: true });
    } else {
      log.info("TestBot", `onScan: ${ScanStatus[status]}(${status})`);
    }
  });

  bot.on("login", (user: Contact) => {
    log.info("TestBot", "%s login", user);
  });

  bot.on("logout", (user: Contact, reason: string) => {
    log.info("TestBot", "%s logout, reason:%s", user, reason);
  });

  await bot.start();
  await bot.ready();

  // ！！！只有当 bot ready 才能保证 bot 已经完全登录成功，才能调用 bot 各种API

  return bot;
}
```
### 登出BOT
```ts
await bot.logout();
```

## Message
### 发送文字
### 发送联系人卡片
### 发送图片
### 发送语音
### 发送视频
### 发送文件
### 发送链接
### 发送小程序卡片
### 发送表情
### 撤回消息
### 接收文字
### 接收图片
### 接收语音
### 接收视频
### 接收表情
### 接收连接
### 接收小程序卡片

## Contact
### 设置 Bot 自己的昵称
### 获取 Bot 自己的二维码
### 设置 Bot 自己的签名
### 为其他人设置昵称
### 获取自己/其他人的头像
### 获取所有联系人列表
### 删除联系人
### 通过好友申请
### 添加联系人
### 通过手机号搜索联系人
### 通过微信号搜索联系人

## Room
### 获取群聊列表
### 创建群聊
### 获取群聊成员
### 添加群聊成员
### 剔除群聊成员
### 获取群聊头像
### 获取群聊二维码（bot需保持在线至少24小时后才能获取）
### 获取群聊名称
### 设置群聊名称
### 获取群公告
### 设置群公告
### 退出群聊
### 通过群邀请（加入他人的群聊）
### 有人加入群聊通知
### 有人退出群聊通知（只有自己的群才可以）
### 群聊名称发生变化通知

## Tag
### 为用户添加标签
### 删除用户标签
### 删除标签
### 获取用户标签

