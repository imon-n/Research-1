# 🤖 Word Smart Telegram Bot – Setup Guide

এই গাইড অনুসরণ করে খুব সহজেই নিজের Telegram Account-এ **Word Smart Bot** সেটআপ করতে পারবে।

### Step 1: Project Download

1. নিচের Google Drive Link-এ প্রবেশ করো।
2. Project Folder-টি Download করো।
3. ZIP File হলে Extract করে নাও।

📁 **Project Folder:** [[Google Drive Link এখানে দাও](https://drive.google.com/drive/folders/1SjL0XDZsrwEoHuewXRMoVLM8uJY48ljP?usp=sharing)]

### Step 2: GitHub Repository তৈরি

1. [GitHub](https://github.com/)-এ Login করো।
2. উপরের ডান পাশে **+** আইকনে ক্লিক করে **New repository** নির্বাচন করো।
3. Repository-এর একটি নাম দাও।
4. **Private** নির্বাচন করো।
5. সবশেষে **Create repository** ক্লিক করো।

### Step 3: Project Files Upload

1. নিজের তৈরি করা Repository-তে প্রবেশ করো।
2. **Add file → Upload files**-এ ক্লিক করো।
3. Download করা Project Folder-এর ভেতরের সব ফাইল Select করে Upload করো।
4. নিচে **Commit changes** ক্লিক করো।

### Step 4: Telegram Bot তৈরি

1. Telegram-এ [@BotFather](https://t.me/BotFather) ওপেন করো।
2. `/newbot` লিখে Send করো।
3. Bot-এর একটি Name দাও।
4. একটি Username দাও (Username-এর শেষে `bot` থাকতে হবে)।
5. BotFather তোমাকে একটি **Bot Token** দেবে। এটি নিরাপদে সংরক্ষণ করো।

### Step 5: নিজের Chat ID সংগ্রহ

1. Telegram-এ [@userinfobot](https://t.me/userinfobot) ওপেন করো।
2. `/start` লিখে Send করো।
3. তোমার **Chat ID** সংগ্রহ করে রাখো।

### Step 6: GitHub Secrets সেটআপ

নিজের GitHub Repository-তে গিয়ে:

1. **Settings**-এ ক্লিক করো।
2. **Secrets and variables → Actions**-এ যাও।
3. **New repository secret** ক্লিক করো।

এখন নিচের দুটি Secret যোগ করো:

| Name | Secret |
|---|---|
| `TELEGRAM_BOT_TOKEN` | BotFather থেকে পাওয়া Token |
| `TELEGRAM_CHAT_ID` | @userinfobot থেকে পাওয়া Chat ID |

### Step 7: Bot চালু করা

1. GitHub Repository থেকে **Actions** Tab-এ যাও।
2. বাম পাশ থেকে `daily-words` Workflow নির্বাচন করো।
3. **Run workflow** ক্লিক করো।
4. Workflow সফল হলে Telegram Bot-এ Word Message পাবে।

**মনে রাখবে:** প্রথমবার Message পাওয়ার আগে Telegram-এ নিজের Bot ওপেন করে অবশ্যই **Start** বাটনে ক্লিক করবে।

---

### 🎉 Setup Complete!

এখন তোমার Word Smart Telegram Bot স্বয়ংক্রিয়ভাবে প্রতিদিন সকাল ১১টায় (বাংলাদেশ সময়) ৫টি নতুন ইংরেজি শব্দ পাঠাবে।

*নোট: GitHub Actions-এর Schedule অনুযায়ী Message আসতে কয়েক মিনিট দেরি হতে পারে।*
