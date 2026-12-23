<!DOCTYPE html>
<html lang="ar" dir="rtl">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>متجر مورغاني | Morghani Store</title>
    <style>
        body {
            font-family: Tahoma, Arial, sans-serif;
            background-color: #f8fafc;
            color: #1e293b;
            margin: 0;
            padding: 0;
        }
        /* الشريط العلوي */
        header {
            background: linear-gradient(135deg, #1e1b4b, #312e81);
            color: white;
            padding: 30px 15px;
            text-align: center;
            border-bottom: 4px solid #f59e0b;
        }
        header h1 {
            margin: 0 0 8px 0;
            font-size: 26px;
            color: #fbbf24;
        }
        header p {
            margin: 0;
            font-size: 14px;
            color: #e2e8f0;
        }

        .container {
            max-width: 600px;
            margin: auto;
            padding: 15px;
        }

        /* شريط الترحيب والمميزات */
        .features {
            display: flex;
            justify-content: space-around;
            background: white;
            padding: 12px;
            border-radius: 10px;
            margin-top: -20px;
            box-shadow: 0 4px 12px rgba(0,0,0,0.08);
            font-size: 13px;
            font-weight: bold;
            color: #312e81;
            margin-bottom: 20px;
        }

        .section-title {
            font-size: 19px;
            color: #1e1b4b;
            margin-bottom: 15px;
            border-right: 4px solid #f59e0b;
            padding-right: 10px;
        }

        /* بطاقات المنتجات */
        .product-card {
            background: white;
            border-radius: 14px;
            padding: 18px;
            margin-bottom: 16px;
            box-shadow: 0 2px 8px rgba(0,0,0,0.06);
            border: 1px solid #e2e8f0;
        }
        .badge {
            display: inline-block;
            background: #fef3c7;
            color: #b45309;
            padding: 4px 10px;
            border-radius: 6px;
            font-size: 12px;
            font-weight: bold;
            margin-bottom: 8px;
        }
        .product-title {
            font-size: 18px;
            font-weight: bold;
            color: #0f172a;
            margin-bottom: 6px;
        }
        .price {
            color: #059669;
            font-size: 17px;
            font-weight: bold;
            margin-bottom: 8px;
        }
        .desc {
            color: #475569;
            font-size: 14px;
            line-height: 1.5;
            margin-bottom: 15px;
        }
        .order-btn {
            display: block;
            text-align: center;
            background: #10b981;
            color: white;
            text-decoration: none;
            padding: 12px;
            border-radius: 8px;
            font-weight: bold;
            font-size: 15px;
        }

        /* نموذج طلب خاص أو ترويج منتج */
        .request-box {
            background: #1e1b4b;
            color: white;
            padding: 20px;
            border-radius: 14px;
            margin-top: 25px;
        }
        .request-box h3 {
            margin-top: 0;
            color: #fbbf24;
            font-size: 18px;
        }
        input, textarea {
            width: 100%;
            padding: 10px;
            margin-bottom: 10px;
            border: none;
            border-radius: 8px;
            box-sizing: border-box;
            font-family: inherit;
        }
        .send-btn {
            background: #f59e0b;
            color: #1e1b4b;
            border: none;
            width: 100%;
            padding: 12px;
            border-radius: 8px;
            font-weight: bold;
            font-size: 16px;
            cursor: pointer;
        }

        footer {
            text-align: center;
            padding: 20px;
            font-size: 13px;
            color: #64748b;
        }
    </style>
</head>
<body>

<header>
    <h1>🛍️ متجر مورغاني</h1>
    <p>وجهتك الأولى لأفضل المنتجات والعروض الحصرية في السودان</p>
</header>

<div class="container">
    <div class="features">
        <span>✅ جودة مضمونة</span>
        <span>🚚 توصيل سريع</span>
        <span>💬 طلب مباشر</span>
    </div>

    <h2 class="section-title">✨ أحدث منتجات متجر مورغاني</h2>

    <!-- المنتج الأول (عدّل الاسم والسعر والوصف حسب بضاعتك) -->
    <div class="product-card">
        <span class="badge">الأكثر طلباً</span>
        <div class="product-title">اسم المنتج الأول هنا</div>
        <div class="price">السعر: 20,000 جنيه سوداني</div>
        <div class="desc">اكتب هنا مواصفات المنتج، مميزاته، وحالة التوفر والتوصيل.</div>
        <a href="https://wa.meً متجر مورغاني، أرغب في طلب المنتج الأول" class="order-btn">اطلب المنتج عبر واتساب</a>
    </div>

    <!-- المنتج الثاني -->
    <div class="product-card">
        <span class="badge">عرض خاص</span>
        <div class="product-title">اسم المنتج الثاني هنا</div>
        <div class="price">السعر: 35,000 جنيه سوداني</div>
        <div class="desc">وصف مختصر وجذاب يوضح جودة المنتج للعميل.</div>
        <a href="https://wa.meً متجر مورغاني، أرغب في طلب المنتج الثاني" class="order-btn">اطلب المنتج عبر واتساب</a>
    </div>

    <!-- قسم ترويج منتج أو طلب خاص من الزبون -->
    <div class="request-box">
        <h3>📢 أعلن عن منتجك أو اطلب سلعة خاصة</h3>
        <input type="text" id="itemName" placeholder="اسم المنتج">
        <input type="text" id="itemPrice" placeholder="السعر أو الميزانية">
        <input type="text" id="userCity" placeholder="المدينة / الموقع">
        <textarea id="itemDetails" rows="2" placeholder="تفاصيل إضافية..."></textarea>
        <button class="send-btn" onclick="sendToMorghani()">إرسال إلى متجر مورغاني عبر واتساب</button>
    </div>
</div>

<footer>
    جميع الحقوق محفوظة © متجر مورغاني 2026
</footer>

<script>
    // ضع رقم واتساب متجر مورغاني هنا مكان الأصفار (مع مفتاح السودان 249)
    const storeWhatsApp = "249000000000";

    function sendToMorghani() {
        const name = document.getElementById("itemName").value;
        const price = document.getElementById("itemPrice").value;
        const city = document.getElementById("userCity").value;
        const details = document.getElementById("itemDetails").value;

        if (!name) {
            alert("يرجى كتابة اسم المنتج أولاً!");
            return;
        }

        const msg = `مرحباً متجر مورغاني:%0A*المنتج:* ${name}%0A*السعر:* ${price}%0A*المدينة:* ${city}%0A*التفاصيل:* ${details}`;
        window.open(`https://wa.me{storeWhatsApp}?text=${msg}`, "_blank");
    }
</script>

</body>
</html>

تطبيقات
