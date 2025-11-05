# پاسخ به سؤالات ارزیابی فنی

## سؤال ۱: درک ساختار پروژه React بزرگ (Monorepo)

برای درک بهتر ساختار و معماری پروژه‌های React بزرگ و چندبخشی، این رویکرد را دنبال می‌کنم:

**مرحله اول - بررسی ساختار کلی:**
- ابتدا فایل‌های کلیدی مثل `package.json`، `tsconfig.json`، و ساختار پوشه‌ها را بررسی می‌کنم تا معماری کلی (Atomic Design، Feature-based، یا Domain-driven) را شناسایی کنم.
- نقشه‌برداری از دایرکتوری‌های اصلی (`components/`، `views/`، `utils/`، `requests/`) برای فهم الگوی سازمان‌دهی کد.

**مرحله دوم - تحلیل وابستگی‌ها:**
- استفاده از ابزارهایی مثل `dependency-cruiser` یا بررسی دستی import ها برای ترسیم نقشه وابستگی‌ها.
- شناسایی لایه‌های اصلی (UI، Business Logic، Data Layer) و نحوه ارتباط بین آن‌ها.

**مرحله سوم - بررسی Context و State Management:**
- بررسی Provider‌ها و Context‌ها برای فهم مدیریت State در سطح پروژه.
- شناسایی الگوهای استفاده شده (Context API، Redux، Zustand، و غیره).

**مرحله چهارم - مطالعه کدهای نمونه:**
- بررسی یک Feature کامل از ابتدا تا انتها (مثلاً یک فرم کامل با API calls) برای فهم الگوهای پیاده‌سازی.
- شناسایی کامپوننت‌های قابل استفاده مجدد و الگوهای طراحی.

**نکته مهم:** در پروژه‌های Monorepo، ابتدا ساختار workspace و ارتباط بین packages را بررسی می‌کنم و سپس داخل هر package به همین روش عمل می‌کنم.

---

## سؤال ۲: طراحی فرم چندمرحله‌ای با ولیدیشن و API های متعدد

برای طراحی و پیاده‌سازی یک فرم چندمرحله‌ای تمیز و قابل نگهداری، این رویکرد را پیش می‌گیرم:

**۱. طراحی معماری (Architecture First):**
- **جداسازی Concerns:** هر مرحله از فرم را به یک کامپوننت مستقل تبدیل می‌کنم که فقط مسئولیت نمایش و validation خودش را دارد.
- **State Management:** استفاده از Formik برای مدیریت state فرم و Yup برای validation schema های جداگانه برای هر مرحله.
- **API Layer:** ایجاد یک لایه جداگانه برای API calls (`requests/`) که هر endpoint را در یک تابع encapsulate می‌کند.

**۲. ساختار کد:**
```
MultiStepForm/
  ├── components/
  │   ├── Step1.tsx
  │   ├── Step2.tsx
  │   └── StepNavigation.tsx
  ├── hooks/
  │   ├── useFormSteps.ts
  │   └── useStepValidation.ts
  ├── schemas/
  │   ├── step1Validation.ts
  │   └── step2Validation.ts
  ├── services/
  │   └── formApi.ts
  └── index.tsx
```

**۳. Validation Strategy:**
- هر مرحله validation schema مخصوص خودش را دارد.
- Validation فقط در مرحله فعلی اجرا می‌شود (نه همه مراحل).
- استفاده از Yup برای conditional validation و async validation در صورت نیاز.

**۴. API Integration:**
- هر API call در یک تابع جداگانه در لایه `services/` یا `requests/`.
- استفاده از try-catch برای error handling و نمایش پیام‌های مناسب به کاربر.
- مدیریت loading state برای هر API call به صورت مستقل.

**۵. قابلیت نگهداری:**
- TypeScript برای type safety.
- استفاده از custom hooks برای منطق مشترک (مثلاً `useStepNavigation`، `useFormSubmission`).
- کامپوننت‌های قابل استفاده مجدد برای UI elements مشترک.
- مستندسازی کوتاه برای منطق پیچیده.

**مثال عملی:**
```typescript
// استفاده از Formik با validation جداگانه برای هر step
const validationSchema = step === 1 ? step1Schema : step2Schema;

// API calls جداگانه و مدیریت شده
const handleStep1Submit = async (values) => {
  const result = await api1(values);
  if (result.success) proceedToStep2();
};

const handleFinalSubmit = async (allValues) => {
  await Promise.all([
    api2(allValues.step1),
    api3(allValues.step2)
  ]);
};
```

این رویکرد باعث می‌شود کد تمیز، قابل تست، و در آینده راحت‌تر توسعه پذیر باشد.

