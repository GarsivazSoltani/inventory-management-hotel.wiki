
sequenceDiagram
    participant Employee as کارمند انبار
    participant System as سیستم انبار
    participant Database as پایگاه داده

    کارمند انبار->>سیستم انبار: درخواست ورود کالا
    سیستم انبار->>سیستم انبار: به‌روزرسانی موجودی
    سیستم انبار->>پایگاه داده: ذخیره اطلاعات کالا
    پایگاه داده-->>سیستم انبار: تأیید ذخیره
    سیستم انبار-->>کارمند انبار: تأیید درخواست

![SequenceDiagram](https://github.com/user-attachments/assets/9e5fd4e3-96a7-44e9-9279-0e58f088580e)
