موجودیت‌ها (Entities) برای پروژه مدیریت انبار:
1. User (کاربر)
  •id: شناسه کاربر
  •name: نام کاربر
  •email: ایمیل
  •password: رمز عبور
  •created_at: تاریخ ایجاد حساب
  •updated_at: تاریخ آخرین به‌روزرسانی
2. Product (محصول)
  •id: شناسه محصول
  •name: نام محصول
  •description: توضیحات محصول
  •price: قیمت
  •quantity_in_stock: تعداد موجودی
  •created_at: تاریخ ایجاد محصول
  •updated_at: تاریخ آخرین به‌روزرسانی
3. Inventory (موجودی)
  •id: شناسه موجودی
  •product_id: شناسه محصول (کلید خارجی به محصول)
  •quantity: تعداد موجودی
  •last_updated_at: تاریخ آخرین به‌روزرسانی موجودی
4. Transaction (تراکنش)
  •id: شناسه تراکنش
  •user_id: شناسه کاربر (کلید خارجی به کاربر)
  •product_id: شناسه محصول (کلید خارجی به محصول)
  •transaction_type: نوع تراکنش (ورود یا خروج)
  •quantity_changed: تعداد تغییر یافته
  •created_at: تاریخ ایجاد تراکنش
5. Report (گزارش)
  •id: شناسه گزارش
  •report_type: نوع گزارش (موجودی، فروش، خرید)
  •generated_at: تاریخ و زمان تولید گزارش
  •user_id: شناسه کاربر (کلید خارجی به کاربر)
  •details: جزئیات گزارش
روابط (Relationships):
  •یک User (کاربر) می‌تواند چندین Transaction (تراکنش) انجام دهد.
  •یک Product (محصول) می‌تواند در چندین Transaction (تراکنش) ظاهر شود.
  •یک Product (محصول) می‌تواند یک Inventory (موجودی) مرتبط داشته باشد.
  •هر Transaction (تراکنش) یک User (کاربر) و یک Product (محصول) را تحت تاثیر قرار می‌دهد.
  •هر Report (گزارش) به یک یا چند Transaction (تراکنش) و Inventory (موجودی) ارجاع داده می‌شود.
