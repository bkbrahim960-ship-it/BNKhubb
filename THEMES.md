# نظام الألوان والـ Themes في BNKhub

## الملخص

تم حذف العلامات المائية من Lovable وإضافة نظام متقدم لتغيير الألوان والـ themes.

---

## 🎨 الـ Themes المتاحة

يحتوي التطبيق على 7 themes مختلفة:

1. **Dark** (الافتراضي) - ألوان داكنة بذهبي فاخر
2. **Light** - ألوان فاتحة وحديثة
3. **Ocean** - ألوان أزرق هادئة
4. **Forest** - ألوان أخضر طبيعية
5. **Sunset** - ألوان برتقالية دافئة
6. **Midnight** - ألوان بنفسجية عميقة
7. **Gold** - ألوان ذهبية مكثفة

---

## 🚀 كيفية الاستخدام

### تبديل الـ Theme من الواجهة

اضغط على أيقونة الـ Theme في الـ Header (بجانب زر البحث) واختر الـ Theme المفضل لديك.

**ميزات:**
- ✅ يتم حفظ اختيارك تلقائياً في localStorage
- ✅ يتم استعادة الـ Theme المفضل عند إعادة تحميل الصفحة
- ✅ انتقال سلس بين الـ Themes

---

## 📝 الملفات الجديدة

### 1. `src/lib/themeConfig.ts`
- يحتوي على تعريف جميع الـ themes
- يوفر دالة `applyTheme()` لتطبيق الـ theme على DOM

### 2. `src/hooks/useTheme.ts`
- Hook يدير الـ theme الحالي
- يتعامل مع localStorage
- يوفر دالة `changeTheme()` لتبديل الـ theme

### 3. `src/components/Theme/ThemeSwitcher.tsx`
- مكون UI لتبديل الـ themes
- يعرض قائمة بجميع الـ themes المتاحة
- يعرض أيقونة مختلفة لكل theme

---

## 🔧 كيفية إضافة Theme جديد

1. أضف الـ theme في `src/lib/themeConfig.ts`:

```typescript
export const themes: Record<ThemeName, Theme> = {
  // ... themes الأخرى
  myNewTheme: {
    name: "myNewTheme",
    label: "My Custom Theme",
    colors: {
      bgPrimary: "oklch(...)",
      bgSecondary: "oklch(...)",
      bgCard: "oklch(...)",
      bgElevated: "oklch(...)",
      primary: "oklch(...)",
      primaryLight: "oklch(...)",
      primaryDark: "oklch(...)",
      text: "oklch(...)",
      textMuted: "oklch(...)",
    },
  },
};
```

2. أضف أيقونة في `ThemeSwitcher.tsx`:

```typescript
const themeIcons: Record<string, React.ReactNode> = {
  // ...
  myNewTheme: <YourIcon className="h-4 w-4" />,
};
```

---

## 📱 التكامل مع التطبيق

- تم إضافة `useTheme()` في `src/routes/__root.tsx` لتحميل الـ theme المحفوظ عند بدء التطبيق
- تم إضافة `<ThemeSwitcher />` في `src/components/Layout/Header.tsx`

---

## 🔄 كيفية عمل النظام

1. **عند تحميل التطبيق:**
   - يتحقق من localStorage عن الـ theme المحفوظ
   - إذا لم يكن موجوداً، يستخدم "dark" كافتراضي

2. **عند تغيير الـ theme:**
   - يتم تحديث متغيرات CSS في `:root`
   - يتم حفظ الاختيار في localStorage
   - يتم تطبيق الألوان الجديدة فوراً

3. **متغيرات CSS المُحدثة:**
   - `--bg-primary`
   - `--bg-secondary`
   - `--bg-card`
   - `--bg-elevated`
   - `--or` (الألوان الأساسية)
   - `--or-clair` (الألوان الفاتحة)
   - `--or-sombre` (الألوان الداكنة)
   - `--texte`
   - `--texte-muted`

---

## ✨ ميزات إضافية

- تخزين الـ theme المختار محلياً
- انتقال سلس بين الـ themes
- استجابة كاملة للتصميم
- أيقونات معبرة لكل theme
- قائمة منسدلة سهلة الاستخدام

---

## 📸 الصور وMeta Tags

تم تحديث الـ meta tags في `src/routes/__root.tsx`:
- تم إزالة العلامات المائية من Lovable من `og:image` و `twitter:image`
- تم تعيين الصور لـ `/bnkhub-og-image.png` (يمكن إضافة صورة مخصصة في `public/`)

---

**استمتع بالـ themes الجديدة!** 🎉
