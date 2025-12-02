# 📖 API Documentation

هذه الصفحة توضح واجهات الـ API المستخدمة في النظام.

---

## 🔑 المصادقة
- **POST /api/auth/login**  
  تسجيل الدخول باستخدام البريد الإلكتروني وكلمة المرور.

- **POST /api/auth/register**  
  تسجيل مستخدم جديد.

---

## 👨‍🎓 الطلاب
- **GET /api/students**  
  جلب قائمة الطلاب.

- **POST /api/students**  
  إضافة طالب جديد.

- **PUT /api/students/:id**  
  تعديل بيانات طالب.

- **DELETE /api/students/:id**  
  حذف طالب.

---

## 👩‍💼 الموظفين
- **GET /api/employees**  
  جلب قائمة الموظفين.

- **POST /api/employees**  
  إضافة موظف جديد.

---

## 🏫 الكليات والأقسام
- **GET /api/colleges**  
  جلب الكليات.

- **POST /api/colleges**  
  إضافة كلية جديدة.

---

## 📦 المخزون
- **GET /api/inventory**  
  جلب بيانات المخزون.

- **POST /api/inventory**  
  إضافة عنصر جديد.

---

## 📊 التقارير
- **GET /api/reports/students**  
  تقارير الطلاب.

- **GET /api/reports/employees**  
  تقارير الموظفين.
