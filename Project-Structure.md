inventory-management-hotel/
│
├── backend/               # بک‌اند (PHP و MySQL)
│   ├── controllers/          # کنترلرها
│   │   ├── InventoryController.php   # کنترل مدیریت موجودی
│   │   ├── OrderController.php       # کنترل مدیریت سفارش‌ها
│   │   └── ReportController.php      # کنترل گزارش‌گیری
│   ├── models/               # مدل‌ها
│   │   ├── InventoryModel.php        # مدل موجودی
│   │   ├── OrderModel.php            # مدل سفارش‌ها
│   │   └── ReportModel.php           # مدل گزارش‌ها
│   ├── views/                # نماها (نمایش داده‌ها)
│   │   ├── templates/               # قالب‌های مشترک
│   │   │   ├── header.php            # هدر مشترک
│   │   │   └── footer.php            # فوتر مشترک
│   │   ├── index.php                 # صفحه اصلی
│   │   ├── inventory.php             # صفحه مدیریت موجودی
│   │   ├── orders.php                # صفحه سفارش‌ها
│   │   └── reports.php               # صفحه گزارش‌ها
│   ├── public/               # فایل‌های عمومی (CSS, JS, تصاویر)
│   │   ├── css/
│   │   │   └── style.css              # استایل‌ها
│   │   ├── js/
│   │   │   ├── inventory.js           # اسکریپت‌های مربوط به موجودی
│   │   │   ├── order.js               # اسکریپت‌های مربوط به سفارش‌ها
│   │   │   └── reports.js             # اسکریپت‌های مربوط به گزارش‌ها
│   │   └── images/                    # تصاویر
│   ├── routes/               # مسیرها
│   │   ├── api/                      # مسیرهای API
│   │   │   ├── inventoryAPI.php       # API موجودی
│   │   │   ├── orderAPI.php           # API سفارش‌ها
│   │   │   └── reportAPI.php          # API گزارش‌ها
│   │   └── web.php                   # مسیرهای وب
│   ├── database/             # فایل‌های مربوط به پایگاه داده (MySQL)
│   │   ├── migrations/               # اسکریپت‌های مهاجرت پایگاه داده
│   │   │   └── create_tables.sql      # اسکریپت ایجاد جداول
│   │   ├── seeders/                  # داده‌های اولیه (Seederها)
│   │   │   └── sample_data.sql        # داده‌های نمونه
│   │   └── db_config.php             # پیکربندی پایگاه داده
│   ├── tests/                # تست‌ها
│   │   ├── unit/                    # تست‌های واحد
│   │   │   ├── InventoryTest.php         # تست‌های موجودی
│   │   │   ├── OrderTest.php             # تست‌های سفارش‌ها
│   │   │   └── ReportTest.php            # تست‌های گزارش‌ها
│   │   ├── integration/              # تست‌های یکپارچه‌سازی
│   │   └── functional/               # تست‌های عملکردی
│   ├── vendor/               # وابستگی‌های Composer (برای مدیریت پکیج‌های PHP)
│   ├── .env                  # فایل محیطی (تنظیمات حساس)
│   ├── README.md             # فایل مستندات اصلی پروژه
│   ├── .gitignore            # فایل‌های نادیده گرفته شده در گیت
│   └── index.php             # نقطه ورود اصلی پروژه
│
├── frontend/              # فرانت‌اند (React)
│   ├── public/               # فایل‌های عمومی React
│   │   ├── index.html          # HTML اصلی React
│   │   └── favicon.ico         # آیکون وب‌سایت
│   ├── src/                  # کدهای اصلی React
│   │   ├── components/         # کامپوننت‌های React
│   │   │   ├── Inventory.jsx   # کامپوننت مدیریت موجودی
│   │   │   ├── Orders.jsx      # کامپوننت سفارش‌ها
│   │   │   └── Reports.jsx     # کامپوننت گزارش‌ها
│   │   ├── App.js             # فایل اصلی اپلیکیشن React
│   │   ├── index.js           # نقطه ورود به اپلیکیشن React
│   │   └── api/               # متدهای ارتباط با API
│   │       ├── inventoryApi.js  # API مربوط به موجودی
│   │       ├── orderApi.js      # API مربوط به سفارش‌ها
│   │       └── reportApi.js     # API مربوط به گزارش‌ها
│   ├── package.json           # وابستگی‌ها و تنظیمات React
│   ├── .env                  # فایل محیطی برای تنظیمات فرانت‌اند
│   └── .gitignore             # فایل‌های نادیده گرفته شده در گیت
│
├── docker/                # فایل‌های مربوط به Docker
│   ├── backend/              # داکر برای بک‌اند
│   │   └── Dockerfile        # فایل Docker برای PHP و MySQL
│   ├── frontend/             # داکر برای فرانت‌اند
│   │   └── Dockerfile        # فایل Docker برای React
│   ├── docker-compose.yml    # فایل داکر کمپوز برای راه‌اندازی همزمان بک‌اند و فرانت‌اند
│   ├── .dockerignore         # فایل‌های نادیده گرفته شده در داکر
│   └── .env                  # فایل محیطی برای تنظیمات داکر
│
├── ci/                    # فایل‌های CI/CD
│   ├── github/               # تنظیمات GitHub Actions
│   │   └── main.yml          # تنظیمات اصلی CI/CD
│   ├── gitlab/               # تنظیمات GitLab CI
│   │   └── .gitlab-ci.yml    # فایل اصلی CI/CD
│   └── README.md             # مستندات مربوط به CI/CD
│
└── README.md               # مستندات نهایی پروژه
