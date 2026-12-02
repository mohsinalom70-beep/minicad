# MiniCAD

মোবাইল-ফ্রেন্ডলি CAD অ্যাপ (HTML/JS)।

## পদ্ধতি ১: GitHub Pages (সবচেয়ে সহজ)
1. Repository → Settings → Pages
2. Source: Deploy from a branch → Branch: main, Folder: /(root) → Save
3. ১-২ মিনিট পরে লিংক: https://<username>.github.io/<repo-name>/
4. Android Chrome-এ লিংক খুলে ⋮ মেনু → Add to Home screen / Install app

## পদ্ধতি ২: APK বানানো (GitHub Actions)
Actions ট্যাব → Build APK → Run workflow → শেষ হলে Artifacts থেকে MiniCAD-apk নামান (zip খুলে app-debug.apk ইনস্টল করুন)।
