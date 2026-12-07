# SaveNest — সেটআপ (সংক্ষেপে)

## ১) Firebase (একবার)
1. Firebase Console → Authentication → Sign-in method: **Email/Password** আর **Google** চালু করুন।
2. Authentication → Settings → **Authorized domains**: আপনার সাইটের ডোমেইন যোগ করুন (যেমন `yourname.github.io`)।
3. Firestore Database তৈরি করুন।
4. অ্যাপে Profile → Sign In → Firebase Config-এ `firebaseConfig` পেস্ট করুন।

## ২) ইমেইল ভেরিফিকেশন
Firebase শুধু **লিংক** পাঠায় (সংখ্যার কোড নয়)। মেইল স্প্যামে যেতে পারে।
Firebase Console → Authentication → Templates থেকে মেইলের লেখা/নাম বদলানো যায়।

## ৩) APK-তে Google সাইন-ইন (গুরুত্বপূর্ণ)
1. Firebase → Project Settings → Add app → **Android**। Package name: `com.savenest.workspace`
2. SHA-1 ঘরে এটি দিন (রিপোর সাথে থাকা fixed keystore-এর):
   `E4:8C:68:17:20:75:66:5A:76:44:C2:D3:5A:F3:18:BD:9A:F5:0F:E8`
3. `google-services.json` ডাউনলোড করুন।
4. GitHub রিপো → Settings → Secrets and variables → Actions → New secret:
   নাম `GOOGLE_SERVICES_JSON`, মান = ফাইলের পুরো লেখা।
5. Actions থেকে আবার Build চালান → নতুন APK ইনস্টল করুন।

ওয়েব/PWA-তে এটা লাগে না, শুধু ধাপ ১ যথেষ্ট।
