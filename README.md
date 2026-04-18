<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>M-Tech Maintenance & Admin</title>
    <style>
        :root {
            --primary-color: #3b5a9a; 
            --accent-color: #2bb5d4;
            --bg-color: #f0faff;
            --white: #ffffff;
            --admin-dark: #1a1a2e;
        }

        body {
            font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
            background-color: var(--bg-color);
            background-image: url('logo.jpeg');
            background-repeat: no-repeat;
            background-position: center;
            background-attachment: fixed;
            background-size: cover;
            margin: 0;
            min-height: 100vh;
        }

        .container {
            width: 90%;
            max-width: 500px;
            background: rgba(255, 255, 255, 0.95);
            padding: 2rem;
            border-radius: 20px;
            box-shadow: 0 15px 35px rgba(0,0,0,0.1);
            text-align: center;
            margin: 50px auto;
            position: relative;
        }

        /* Admin Dashboard Styles */
        #admin-panel {
            max-width: 1000px;
            background: white;
            margin: 20px auto;
            padding: 20px;
            border-radius: 15px;
            display: none;
            box-shadow: 0 0 20px rgba(0,0,0,0.2);
            direction: rtl;
        }

        .admin-header {
            display: flex;
            justify-content: space-between;
            align-items: center;
            border-bottom: 2px solid var(--primary-color);
            padding-bottom: 10px;
        }

        table { width: 100%; border-collapse: collapse; margin-top: 20px; }
        th, td { border: 1px solid #ddd; padding: 12px; text-align: center; }
        th { background: var(--primary-color); color: white; }
        tr:nth-child(even) { background: #f9f9f9; }

        .status-badge {
            padding: 5px 10px;
            border-radius: 5px;
            font-size: 0.8rem;
            color: white;
        }
        .status-pending { background: #ff9800; }
        .status-done { background: #4caf50; }

        /* Pages & Buttons */
        .page { display: none; }
        .active { display: block; }
        .btn {
            display: block; width: 100%; padding: 14px; margin: 10px 0;
            border: 2px solid var(--primary-color); background: var(--white);
            color: var(--primary-color); border-radius: 10px; cursor: pointer;
            font-size: 1.1rem; font-weight: bold; transition: 0.3s;
        }
        .btn:hover { background: var(--primary-color); color: var(--white); }
        .back-btn { background: #eee; border-color: #ddd; color: #666; }

        input, select, textarea { width: 100%; padding: 12px; margin: 10px 0; border: 1px solid #ccc; border-radius: 8px; box-sizing: border-box; }
        .rtl { direction: rtl; }

        /* Logo Animation for Admin Trigger */
        .logo-admin-trigger {
            width: 180px; 
            margin-bottom:10px; 
            cursor: pointer;
            user-select: none; /* تمنع التحديد */
            -webkit-user-drag: none; /* تمنع السحب */
        }
    </style>
</head>
<body>

<div class="container" id="user-view">
    <div id="page1" class="page active">
        <img src="logo.jpeg" alt="M-Tech Logo" class="logo-admin-trigger" id="mtech-logo">
        <p id="welcome-text" style="font-weight: bold; font-size: 1.2rem;">Welcome to M-Tech</p>
        <button class="btn" onclick="setLanguage('en')">English</button>
        <button class="btn" onclick="setLanguage('ar')">عربي</button>
    </div>

    <div id="page2" class="page">
        <h2 id="device-title">Device Type</h2>
        <button class="btn" onclick="selectDevice('mobile')">Mobile</button>
        <button class="btn" onclick="selectDevice('computer')">Computer</button>
        <button class="btn" onclick="selectDevice('laptop')">Laptop</button>
        <button class="btn" onclick="selectDevice('playstation')">Playstation</button>
        <button class="btn back-btn" onclick="goBack(1)">Back</button>
    </div>

    <div id="page3" class="page">
        <h2 id="selection-title">Select Brand</h2>
        <div id="brand-options"></div>
        <button class="btn back-btn" onclick="goBack(2)">Back</button>
    </div>

    <div id="page4" class="page">
        <h2 id="service-title">Select Service</h2>
        <div id="service-options"></div>
        <button class="btn back-btn" onclick="goBack(3)">Back</button>
    </div>

    <div id="page4_5" class="page">
        <h2 id="screen-title">Screen Quality</h2>
        <button class="btn" onclick="selectScreenQuality('Original / أصلية')">Original / أصلية</button>
        <button class="btn" onclick="selectScreenQuality('Copy / عادية')">Copy / عادية</button>
        <button class="btn back-btn" onclick="goBack(4)">Back</button>
    </div>

    <div id="page5" class="page">
        <h2 id="method-title">Repair Method</h2>
        <button class="btn" onclick="selectMethod('At Shop')">I will come to shop</button>
        <button class="btn" onclick="selectMethod('Home Service')">Come to my location</button>
        <button class="btn back-btn" onclick="goBack(4)">Back</button>
    </div>

    <div id="page6" class="page">
        <h2 id="details-title">Enter Details</h2>
        <input type="text" id="cust-name" required>
        <input type="text" id="cust-phone" required>
        <input type="text" id="cust-address" required>
        <input type="text" id="dev-model" required>
        
        <label id="wait-label" style="display:block; text-align:right; margin-top:10px; font-weight:bold;">كم يمكنك الانتظار؟</label>
        <select id="wait-time">
            <option value="1-2 Hours">1-2 Hours / ساعة - ساعتين</option>
            <option value="Same Day">Same Day / بنفس اليوم</option>
            <option value="Next Day">Next Day / لثاني يوم</option>
            <option value="As long as needed">Take your time / خذ وقتك</option>
        </select>

        <textarea id="issue-desc" rows="3" required></textarea>
        <button class="btn" style="background:#25D366; color:white; border:none;" onclick="handleSubmission()">Submit & Open WhatsApp</button>
        <button class="btn back-btn" onclick="goBack(5)">Back</button>
    </div>
</div>

<div id="admin-panel">
    <div class="admin-header">
        <h2>لوحة تحكم M-Tech 🛠️</h2>
        <button class="btn" style="width: auto; padding: 5px 15px;" onclick="closeAdmin()">خروج</button>
    </div>
    <div id="stats" style="margin: 10px 0; font-weight: bold; color: var(--primary-color);"></div>
    <table>
        <thead>
            <tr>
                <th>الزبون</th>
                <th>الجهاز</th>
                <th>العطل</th>
                <th>الانتظار</th>
                <th>الحالة</th>
                <th>إجراء</th>
            </tr>
        </thead>
        <tbody id="orders-table-body">
            </tbody>
    </table>
    <button class="btn back-btn" onclick="clearOrders()" style="margin-top:20px; color: red;">مسح جميع الطلبات</button>
</div>

<script>
    let lang = 'en';
    let orderData = {};
    let orders = JSON.parse(localStorage.getItem('mtech_orders')) || [];

    const texts = {
        en: { welcome: "Your device in safe hands", deviceTitle: "Device Type", selectionTitle: "Select Brand", serviceTitle: "Select Service", screenTitle: "Select Screen Quality", methodTitle: "How to repair?", detailsTitle: "Final Details", nameP: "Full Name", phoneP: "Phone Number", addrP: "Address", modelP: "Device Model", issueP: "Problem details", waitL: "How long can you wait?", brands: ["Samsung", "Iphone", "Infinix", "Honor", "Realme", "Itel", "Tecno", "Xiaomi", "Huawei", "Blackview"] },
        ar: { welcome: "جهازك في أيدٍ أمينة", deviceTitle: "نوع الجهاز", selectionTitle: "اختر النوع", serviceTitle: "اختر الخدمة", screenTitle: "نوع الشاشة", methodTitle: "طريقة الإصلاح", detailsTitle: "التفاصيل الأخيرة", nameP: "الاسم الكامل", phoneP: "رقم الهاتف", addrP: "العنوان", modelP: "موديل الجهاز", issueP: "تفاصيل المشكلة", waitL: "كم يمكنك الانتظار؟", brands: ["سامسونج", "ايفون", "انفينيكس", "هونر", "ريلمي", "ايتل", "تكنو", "شاومي", "هواوي", "بلاك فيو"] }
    };

    function setLanguage(l) { lang = l; updateText(); showPage(2); }
    function updateText() {
        document.getElementById('welcome-text').innerText = texts[lang].welcome;
        document.getElementById('device-title').innerText = texts[lang].deviceTitle;
        document.getElementById('screen-title').innerText = texts[lang].screenTitle;
        document.getElementById('details-title').innerText = texts[lang].detailsTitle;
        document.getElementById('wait-label').innerText = texts[lang].waitL;
        document.getElementById('cust-name').placeholder = texts[lang].nameP;
        document.getElementById('cust-phone').placeholder = texts[lang].phoneP;
        document.getElementById('cust-address').placeholder = texts[lang].addrP;
        document.getElementById('dev-model').placeholder = texts[lang].modelP;
        document.getElementById('issue-desc').placeholder = texts[lang].issueP;
        document.getElementById('user-view').className = (lang === 'ar') ? 'container rtl' : 'container';
    }

    function showPage(p) {
        document.querySelectorAll('.page').forEach(page => page.classList.remove('active'));
        if (typeof p === 'number') document.getElementById('page' + p).classList.add('active');
        else document.getElementById(p).classList.add('active');
    }

    function selectDevice(type) {
        orderData.device = type;
        const brandDiv = document.getElementById('brand-options');
        brandDiv.innerHTML = '';
        let brandsList = (type === 'mobile') ? texts[lang].brands : (type === 'laptop') ? ["HP", "Dell", "Lenovo", "MacBook"] : (type === 'playstation') ? ["PS4", "PS5"] : ["PC"];
        brandsList.forEach(b => {
            let btn = document.createElement('button'); btn.className = 'btn'; btn.innerText = b; btn.onclick = () => selectBrand(b);
            brandDiv.appendChild(btn);
        });
        showPage(3);
    }

    function selectBrand(brand) {
        orderData.brand = brand;
        const serviceDiv = document.getElementById('service-options');
        serviceDiv.innerHTML = '';
        let services = (lang === 'en') ? ["Screen", "Battery", "Charging", "Software"] : ["شاشة", "بطارية", "شحن", "سوفوير"];
        services.forEach(s => {
            let btn = document.createElement('button'); btn.className = 'btn'; btn.innerText = s;
            btn.onclick = () => { orderData.service = s; if(s.includes("Screen") || s.includes("شاشة")) showPage('page4_5'); else showPage(5); };
            serviceDiv.appendChild(btn);
        });
        showPage(4);
    }

    function selectScreenQuality(q) { orderData.screenQuality = q; showPage(5); }
    function selectMethod(m) { orderData.method = m; showPage(6); }
    function goBack(p) { showPage(p); }

    function handleSubmission() {
        const name = document.getElementById('cust-name').value;
        const phone = document.getElementById('cust-phone').value;
        const wait = document.getElementById('wait-time').value;
        const model = document.getElementById('dev-model').value;
        const issue = document.getElementById('issue-desc').value;

        if(!name || !phone) { alert("Please fill details"); return; }

        const newOrder = {
            id: Date.now(),
            name, phone, model: orderData.brand + " " + model, wait,
            service: orderData.service + (orderData.screenQuality ? ` (${orderData.screenQuality})` : ""),
            status: 'Pending'
        };

        orders.push(newOrder);
        localStorage.setItem('mtech_orders', JSON.stringify(orders));
        
        let msg = `*M-Tech Order*%0A*Name:* ${name}%0A*Device:* ${orderData.brand} ${model}%0A*Service:* ${newOrder.service}%0A*Wait:* ${wait}`;
        window.open(`https://wa.me/96181855930?text=${msg}`, '_blank');
    }

    // --- Admin Dashboard Logic (Hidden Interaction) ---
    let pressTimer;
    const logoTrigger = document.getElementById('mtech-logo');

    // كشف الضغط المطول (2 ثانية) لفتح لوحة التحكم
    logoTrigger.addEventListener('mousedown', startPress);
    logoTrigger.addEventListener('mouseup', endPress);
    logoTrigger.addEventListener('touchstart', startPress);
    logoTrigger.addEventListener('touchend', endPress);

    function startPress() { pressTimer = window.setTimeout(loginAdmin, 2000); }
    function endPress() { window.clearTimeout(pressTimer); }

    function loginAdmin() {
        let pass = prompt("Enter Admin Password:");
        if(pass === "mtech2026") {
            document.getElementById('user-view').style.display = 'none';
            document.getElementById('admin-panel').style.display = 'block';
            renderOrders();
        } else if(pass !== null) { alert("Wrong Password!"); }
    }

    function closeAdmin() {
        document.getElementById('admin-panel').style.display = 'none';
        document.getElementById('user-view').style.display = 'block';
    }

    function renderOrders() {
        const tbody = document.getElementById('orders-table-body');
        tbody.innerHTML = '';
        document.getElementById('stats').innerText = `إجمالي الطلبات: ${orders.length}`;
        
        orders.slice().reverse().forEach(order => {
            const tr = document.createElement('tr');
            tr.innerHTML = `
                <td>${order.name}<br><small>${order.phone}</small></td>
                <td>${order.model}</td>
                <td>${order.service}</td>
                <td>${order.wait}</td>
                <td><span class="status-badge ${order.status === 'Pending' ? 'status-pending' : 'status-done'}">${order.status}</span></td>
                <td>
                    <button onclick="toggleStatus(${order.id})">تغيير الحالة</button>
                </td>
            `;
            tbody.appendChild(tr);
        });
    }

    function toggleStatus(id) {
        orders = orders.map(o => o.id === id ? {...o, status: o.status === 'Pending' ? 'Done' : 'Pending'} : o);
        localStorage.setItem('mtech_orders', JSON.stringify(orders));
        renderOrders();
    }

    function clearOrders() {
        if(confirm("هل أنت متأكد من مسح كل البيانات؟")) {
            orders = [];
            localStorage.removeItem('mtech_orders');
            renderOrders();
        }
    }
</script>
</body>
</html>
