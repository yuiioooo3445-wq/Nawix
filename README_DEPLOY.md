
# دليل نشر Nawi Marketplace

## 1. رفع MongoDB Atlas
- سجل في https://www.mongodb.com/cloud/atlas
- أنشئ Cluster مجاني
- انسخ رابط الاتصال في `.env` كـ MONGO_URI

## 2. رفع Backend على Render
- سجل في https://render.com
- اختر New Web Service → Node
- اربط الكود أو ارفع الملفات
- Build: npm install
- Start: node server.js
- أضف المتغيرات من `.env`

## 3. رفع Frontend على Vercel
- سجل في https://vercel.com
- ارفع مجلد frontend
- تأكد من رابط الـ API في الكود
- نشر الموقع

## 4. عرض الموقع على جوجل
- سجل في https://search.google.com/search-console
- أضف رابط موقعك للتحقق
- أرسل Sitemap أو انتظر الفهرسة تلقائياً
