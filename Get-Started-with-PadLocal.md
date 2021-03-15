There are some ways to get started with PadLocal.

## 1. Have a quick run
Clone this repo -> [Apply token](https://github.com/padlocal/wechaty-puppet-padlocal/wiki/TOKEN-%E7%94%B3%E8%AF%B7%E6%96%B9%E6%B3%95) -> Put the token into [config file](https://github.com/padlocal/wechaty-puppet-padlocal/blob/master/config/default.json) -> Run command at the root directory of repo:

```
$ npm run demo
```
Then the demo bot is started successfully:
```
11:18:14 INFO 
      ============================================================
       Welcome to Wechaty PadLocal puppet!

       - wechaty-puppet-padlocal version: 0.2.38
       - padlocal-ts-client version: 0.2.27
      ============================================================
     
11:18:14 INFO TestBot started.
11:18:14 INFO [PuppetPadlocal] start login with type: OneClickLogin
11:18:14 INFO TestBot onScan: Waiting(2)
11:18:15 INFO TestBot onScan: Scanned(3)
11:18:30 INFO TestBot onScan: Confirmed(4)
11:18:30 INFO TestBot Contact<xxx> login
```

## 2. Play with Wechaty
PadLocal is a complete Wechaty puppet implementation, **zero code change** is needed to upgrade from old puppet. 
All you need to do is to set PadLocal as the puppet:

```
const bot = new Wechaty({
    name: "PadLocalBot",
    new PuppetPadlocal({ token: padLocalToken })
})
```
> You can use all the [Wechaty apis](https://github.com/wechaty/wechaty#guitar-api) as always. 

## 3. wechaty-puppet-padlocal-demo
Also, we provided a simple [demo project](https://github.com/padlocal/wechaty-puppet-padlocal-demo). You can use it as template to quick start your project.

## 4. Step-by-step instructions
If you want to explore PadLocal step by step, following instructions may be helpful.
#### a) Check your Node version first, the most recent version is recommended.
#### b) Create and init your bot project
```
mkdir my-padlocal-bot && cd my-padlocal-bot
npm init -y
npm install ts-node typescript -g --registry=https://r.npm.taobao.org
tsc --init --target ES6
``` 
#### c) Install Wechaty and Padlocal puppet
```
npm install wechaty@latest --registry=https://r.npm.taobao.org
npm install wechaty-puppet-padlocal@latest --registry=https://r.npm.taobao.org
```

#### d) Write bot demo code

```
// bot.ts

import {PuppetPadlocal} from "wechaty-puppet-padlocal";
import {Contact, Message, ScanStatus, Wechaty} from "wechaty";

const token: string = ""            // padlocal token
const puppet = new PuppetPadlocal({ token })

const bot = new Wechaty({
    name: "TestBot",
    puppet,
})

bot
.on("scan", (qrcode: string, status: ScanStatus) => {
    if (status === ScanStatus.Waiting && qrcode) {
        const qrcodeImageUrl = ["https://api.qrserver.com/v1/create-qr-code/?data=", encodeURIComponent(qrcode)].join("");
        console.log(`onScan: ${ScanStatus[status]}(${status}) - ${qrcodeImageUrl}`);
    } else {
        console.log(`onScan: ${ScanStatus[status]}(${status})`);
    }
})

.on("login", (user: Contact) => {
    console.log(`${user} login`);
})

.on("logout", (user: Contact) => {
    console.log(`${user} logout`);
})

.on("message", async (message: Message) => {
    console.log(`on message: ${message.toString()}`);
})

.start()

console.log("TestBot", "started");
```
Then run the bot:
```
$ ts-node bot.ts
```