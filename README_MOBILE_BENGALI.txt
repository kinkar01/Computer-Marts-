COMPUTER MARTS Android Project
==============================

এই ZIP হলো Android APK-এর source project; APK ফাইল নয়।

মোবাইল দিয়ে APK build:
1. ZIP-টি extract করুন।
2. github.com-এ sign in করে New repository তৈরি করুন।
3. Extract করা ফোল্ডারের ভেতরের ফাইলগুলো repository-তে upload করুন (ZIP ফাইলটি নিজে নয়)।
4. Repository > Actions > Build COMPUTER MARTS APK > Run workflow চাপুন।
5. Build সফল হলে workflow run খুলে Artifacts থেকে COMPUTER-MARTS-APK নামের ZIP download করুন।
6. Download করা ZIP extract করে app-debug.apk চাপুন। Android-এ অনুমতি চাইলে এই source থেকে app install করার অনুমতি দিন।

এই APK debug-signed এবং ব্যক্তিগত পরীক্ষামূলক ব্যবহারের জন্য। এটি Play Store release নয়।

এই প্রাথমিক সংস্করণে:
- Offline bill entry, edit-by-saving same bill number, saved bill list
- Basic print/PDF via Android print dialog
- Challan print view
- Data এই ডিভাইসের app storage-এ localStorage-এ থাকে

সীমাবদ্ধতা:
- Online cloud sync / cross-device sync নেই।
- পূর্ণ GST invoice compliance, stock auto deduction, backup/restore, password login নেই।
- App data clear/uninstall করলে local bill data মুছে যেতে পারে; নিয়মিত PDF/backup রাখুন।
- GST সংক্রান্ত invoice দেওয়ার আগে আপনার tax settings accountant-এর সঙ্গে যাচাই করুন।
