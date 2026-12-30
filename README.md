![Hemant Joshi · Web and Android · A signal crosses a mountain ridge at sunset](./banner.png)

**What happens if I switch to airplane mode just as I tap Send?**

I build web and Android apps. I care about the little details that make a conversation feel reliable, from a draft that survives a restart to a retry that delivers your message exactly once.

### On my workbench

[**Heshlynk**](https://github.com/hemantjoshidev06/Heshlynk) is a messenger for friends and study groups. A message can become a shared deadline on the Class Board. When the group gets a new post, the Android app can wake up without putting the text in a Firebase notification.

[Try the web app](https://heshlynk.heshlynk.workers.dev/) · [Get the Android beta](https://github.com/hemantjoshidev06/Heshlynk/releases/tag/v3.2.0-beta.1) · [See how I test delivery](https://github.com/hemantjoshidev06/Heshlynk/blob/main/BETA.md)

### A test worth reading

I put [100 simulated users in ten groups](https://github.com/hemantjoshidev06/Heshlynk/blob/main/launch-checks.mjs), sent every group message twice with the same ID, then checked what each person received. Each inbox should show exactly nine new group messages. One extra is a bug. So is one missing.

I work mainly with JavaScript, Java, SQLite, WebRTC and Cloudflare Workers.
