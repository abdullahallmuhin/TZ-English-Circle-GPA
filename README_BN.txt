TZ English Circle GPA Calculator — Android project

প্রজেক্টের ধরন: Android WebView + Offline HTML GPA Calculator
Application ID: com.tzenglishcircle.gpacalculator
Version: 1.1

GitHub Actions দিয়ে APK তৈরি:
1) Repository-র root-এ settings.gradle, build.gradle, gradle.properties এবং app/ ফোল্ডার থাকতে হবে।
2) GitHub repository-তে Actions tab খুলুন।
3) “Build Android APK” workflow নির্বাচন করে Run workflow চাপুন; main branch-এ push হলেও স্বয়ংক্রিয়ভাবে build হবে।
4) Build সফল হলে workflow run-এর Artifacts থেকে TZ-English-Circle-GPA-Calculator-APK ডাউনলোড করুন।
5) ZIP extract করে app-debug.apk ফোনে install করুন।

Build requirements:
- Java 17
- Gradle 8.9
- Android Gradle Plugin 8.7.3
- compileSdk 35

গুরুত্বপূর্ণ Excel-ভিত্তিক নোট:
- GPA ও বিষয়ভিত্তিক নম্বরের সূত্র দেওয়া Half Yearly 2025 workbook থেকে নেওয়া হয়েছে।
- Workbook-এ Art (CH:CO) কলামের হিসাব/গ্রেড সূত্র ফাঁকা; তাই অ্যাপ অনুমান করে Art-এর ফল দেখায় না।
- Agriculture ঐচ্ছিক বিষয় হিসেবে GPA-তে অতিরিক্ত পয়েন্ট দিতে পারে, Excel-এর সূত্র অনুযায়ী।
- এটি debug APK। Play Store release-এর জন্য release signing আলাদাভাবে করতে হবে।

অফলাইন ডেটা:
- বিষয়ভিত্তিক ইনপুট ও ফলাফল এই ডিভাইসের WebView local storage-এ থাকে।
- অ্যাপ uninstall বা app data clear করলে সংরক্ষিত ফলাফল মুছে যেতে পারে।
