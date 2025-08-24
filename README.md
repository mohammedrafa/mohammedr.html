<!DOCTYPE html>
<html lang="ar" dir="rtl">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>ثانوية الجوهرة للبنات</title>
    <script src="https://cdn.tailwindcss.com"></script>
    <link href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.0.0/css/all.min.css" rel="stylesheet">
    <style>
        @import url('https://fonts.googleapis.com/css2?family=Tajawal:wght@300;400;500;700&display=swap');
        
        body {
            font-family: 'Tajawal', sans-serif;
        }
        
        .hero-pattern {
            background: linear-gradient(rgba(255, 255, 255, 0.9), rgba(255, 255, 255, 0.9)), url('data:image/svg+xml;utf8,<svg xmlns="http://www.w3.org/2000/svg" width="100" height="100" viewBox="0 0 100 100"><rect fill="%23f3f4f6" width="100" height="100"/><path fill="%23e5e7eb" d="M0 0h50v50H0z"/></svg>');
            background-size: cover;
        }
        
        .section-title {
            position: relative;
            padding-bottom: 1rem;
        }
        
        .section-title:after {
            content: "";
            position: absolute;
            bottom: 0;
            right: 0;
            width: 80px;
            height: 3px;
            background-color: #4f46e5;
        }
        
        .card-hover {
            transition: transform 0.3s ease, box-shadow 0.3s ease;
        }
        
        .card-hover:hover {
            transform: translateY(-5px);
            box-shadow: 0 10px 25px -5px rgba(0, 0, 0, 0.1);
        }
        
        .tab-content {
            display: none;
        }
        
        .tab-content.active {
            display: block;
            animation: fadeIn 0.5s;
        }
        
        @keyframes fadeIn {
            from { opacity: 0; }
            to { opacity: 1; }
        }
        
        .notification-item {
            border-right: 4px solid #4f46e5;
        }
        
        .schedule-day.active {
            background-color: #4f46e5;
            color: white;
        }
    </style>
</head>
<body class="bg-gray-50">
    <!-- شريط التنقل -->
    <header class="bg-white shadow-md sticky top-0 z-50">
        <div class="container mx-auto px-4 py-3">
            <div class="flex justify-between items-center">
                <div class="flex items-center">
                    <div class="bg-indigo-600 text-white p-2 rounded-lg mr-3">
                        <i class="fas fa-gem text-xl"></i>
                    </div>
                    <h1 class="text-xl font-bold text-indigo-700">ثانوية الجوهرة للبنات</h1>
                </div>
                
                <nav class="hidden md:flex space-x-8">
                    <a href="#home" class="text-indigo-600 font-medium hover:text-indigo-800">الرئيسية</a>
                    <a href="#announcements" class="text-gray-600 hover:text-indigo-600">الإعلانات</a>
                    <a href="#schedules" class="text-gray-600 hover:text-indigo-600">الجداول</a>
                    <a href="#results" class="text-gray-600 hover:text-indigo-600">النتائج</a>
                    <a href="#about" class="text-gray-600 hover:text-indigo-600">عن المدرسة</a>
                </nav>
                
                <button class="md:hidden text-gray-600">
                    <i class="fas fa-bars text-xl"></i>
                </button>
            </div>
        </div>
    </header>

    <!-- قسم البطل -->
    <section id="home" class="hero-pattern py-16">
        <div class="container mx-auto px-4">
            <div class="flex flex-col md:flex-row items-center">
                <div class="md:w-1/2 mb-8 md:mb-0">
                    <h2 class="text-3xl md:text-4xl font-bold text-gray-800 mb-4">مرحباً بكم في ثانوية الجوهرة للبنات</h2>
                    <p class="text-gray-600 mb-6">مؤسسة تعليمية رائدة تهدف إلى إعداد جيل من القائدات المتميزات academically و morally لتسهمن في بناء المجتمع</p>
                    <div class="flex space-x-4">
                        <a href="#announcements" class="bg-indigo-600 text-white px-6 py-2 rounded-lg hover:bg-indigo-700 transition">الإعلانات المهمة</a>
                        <a href="#schedules" class="border border-indigo-600 text-indigo-600 px-6 py-2 rounded-lg hover:bg-indigo-50 transition">الجداول الدراسية</a>
                    </div>
                </div>
                <div class="md:w-1/2">
                    <div class="bg-white p-6 rounded-xl shadow-lg">
                        <h3 class="text-xl font-bold text-gray-800 mb-4">آخر الإعلانات</h3>
                        <div class="space-y-4">
                            <div class="flex items-start">
                                <div class="bg-indigo-100 p-2 rounded-full mr-3">
                                    <i class="fas fa-bullhorn text-indigo-600"></i>
                                </div>
                                <div>
                                    <h4 class="font-medium">اجتماع أولياء الأمور</h4>
                                    <p class="text-sm text-gray-600">سيتم عقد اجتماع لأولياء الأمور يوم الأربعاء القادم</p>
                                </div>
                            </div>
                            <div class="flex items-start">
                                <div class="bg-green-100 p-2 rounded-full mr-3">
                                    <i class="fas fa-calendar-day text-green-600"></i>
                                </div>
                                <div>
                                    <h4 class="font-medium">بداية الفصل الدراسي الثاني</h4>
                                    <p class="text-sm text-gray-600">تبدأ الدراسة للفصل الثاني يوم الأحد الموافق 15/1/2023</p>
                                </div>
                            </div>
                        </div>
                    </div>
                </div>
            </div>
        </div>
    </section>

    <!-- قسم الإعلانات -->
    <section id="announcements" class="py-16 bg-white">
        <div class="container mx-auto px-4">
            <h2 class="text-2xl font-bold text-gray-800 mb-8 section-title">الإعلانات والنشرات</h2>
            
            <div class="grid grid-cols-1 md:grid-cols-2 gap-6">
                <div class="bg-gray-50 p-6 rounded-xl notification-item card-hover">
                    <div class="flex justify-between items-start mb-4">
                        <h3 class="font-bold text-lg">اجتماع أولياء الأمور</h3>
                        <span class="bg-indigo-100 text-indigo-800 text-xs px-2 py-1 rounded">مهم</span>
                    </div>
                    <p class="text-gray-600 mb-4">تدعو إدارة المدرسة أولياء أمور الطالبات لحضور اجتماع هام يوم الأربعاء القادم الساعة 4:00 مساءً في قاعة الاحتفالات.</p>
                    <div class="flex justify-between items-center text-sm text-gray-500">
                        <span><i class="far fa-clock mr-1"></i> ٢٤ ساعة مضت</span>
                        <span><i class="far fa-user mr-1"></i> إدارة المدرسة</span>
                    </div>
                </div>
                
                <div class="bg-gray-50 p-6 rounded-xl notification-item card-hover">
                    <div class="flex justify-between items-start mb-4">
                        <h3 class="font-bold text-lg">ورشة عمل في العلوم</h3>
                        <span class="bg-green-100 text-green-800 text-xs px-2 py-1 rounded">أنشطة</span>
                    </div>
                    <p class="text-gray-600 mb-4">سيتم تنظيم ورشة عمل في المختبر العلمي يوم الثلاثاء القادم لطالبات الصف الثاني الثانوي من الساعة 9:00 صباحاً حتى 12:00 ظهراً.</p>
                    <div class="flex justify-between items-center text-sm text-gray-500">
                        <span><i class="far fa-clock mr-1"></i> ٣ أيام مضت</span>
                        <span><i class="far fa-user mr-1"></i> قسم العلوم</span>
                    </div>
                </div>
                
                <div class="bg-gray-50 p-6 rounded-xl notification-item card-hover">
                    <div class="flex justify-between items-start mb-4">
                        <h3 class="font-bold text-lg">مسابقة القرآن الكريم</h3>
                        <span class="bg-yellow-100 text-yellow-800 text-xs px-2 py-1 rounded">مسابقة</span>
                    </div>
                    <p class="text-gray-600 mb-4">تعلن المدرسة عن مسابقة في حفظ وتلاوة القرآن الكريم للطالبات. آخر موعد للتسجيل نهاية دوام يوم الأحد القادم.</p>
                    <div class="flex justify-between items-center text-sm text-gray-500">
                        <span><i class="far fa-clock mr-1"></i> ٤ أيام مضت</span>
                        <span><i class="far fa-user mr-1"></i> النشاط الطلابي</span>
                    </div>
                </div>
                
                <div class="bg-gray-50 p-6 rounded-xl notification-item card-hover">
                    <div class="flex justify-between items-start mb-4">
                        <h3 class="font-bold text-lg">تغيير في جدول الحصص</h3>
                        <span class="bg-red-100 text-red-800 text-xs px-2 py-1 rounded">تنبيه</span>
                    </div>
                    <p class="text-gray-600 mb-4">تنبه إدارة المدرسة إلى وجود بعض التغييرات في جدول الحصص للفصل الدراسي الثاني. يرجى الاطلاع على الجدول الجديد.</p>
                    <div class="flex justify-between items-center text-sm text-gray-500">
                        <span><i class="far fa-clock mr-1"></i> ٥ أيام مضت</span>
                        <span><i class="far fa-user mr-1"></i> الشؤون التعليمية</span>
                    </div>
                </div>
            </div>
            
            <div class="text-center mt-8 flex justify-center gap-4">
                <button class="bg-indigo-600 text-white px-6 py-2 rounded-lg hover:bg-indigo-700 transition">عرض كل الإعلانات</button>
                <button class="bg-green-600 text-white px-6 py-2 rounded-lg hover:bg-green-700 transition">
                    <i class="fas fa-plus ml-2"></i>
                    نشر إعلان جديد
                </button>
            </div>
        </div>
    </section>

    <!-- قسم الجداول -->
    <section id="schedules" class="py-16 bg-gray-50">
        <div class="container mx-auto px-4">
            <h2 class="text-2xl font-bold text-gray-800 mb-8 section-title">الجداول الدراسية</h2>
            
            <div class="bg-white rounded-xl shadow-md overflow-hidden">
                <div class="border-b">
                    <div class="flex overflow-x-auto">
                        <button class="schedule-day px-6 py-3 border-b-2 border-transparent font-medium text-gray-600 hover:text-indigo-600 active" data-day="sunday">الأحد</button>
                        <button class="schedule-day px-6 py-3 border-b-2 border-transparent font-medium text-gray-600 hover:text-indigo-600" data-day="monday">الإثنين</button>
                        <button class="schedule-day px-6 py-3 border-b-2 border-transparent font-medium text-gray-600 hover:text-indigo-600" data-day="tuesday">الثلاثاء</button>
                        <button class="schedule-day px-6 py-3 border-b-2 border-transparent font-medium text-gray-600 hover:text-indigo-600" data-day="wednesday">الأربعاء</button>
                        <button class="schedule-day px-6 py-3 border-b-2 border-transparent font-medium text-gray-600 hover:text-indigo-600" data-day="thursday">الخميس</button>
                    </div>
                </div>
                
                <div class="p-6">
                    <div class="tab-content active" id="sunday">
                        <h3 class="text-lg font-bold mb-4">جدول الأحد - الصف الأول المتوسط</h3>
                        <div class="overflow-x-auto">
                            <table class="w-full text-right">
                                <thead class="bg-gray-100">
                                    <tr>
                                        <th class="px-4 py-2">الحصة</th>
                                        <th class="px-4 py-2">التوقيت</th>
                                        <th class="px-4 py-2">المادة</th>
                                        <th class="px-4 py-2">المعلمة</th>
                                        <th class="px-4 py-2">القاعة</th>
                                    </tr>
                                </thead>
                                <tbody>
                                    <tr class="border-b">
                                        <td class="px-4 py-3">الأولى</td>
                                        <td class="px-4 py-3">7:30 - 8:15</td>
                                        <td class="px-4 py-3">اللغة العربية</td>
                                        <td class="px-4 py-3">أ. فاطمة أحمد</td>
                                        <td class="px-4 py-3">قاعة ١٠١</td>
                                    </tr>
                                    <tr class="border-b">
                                        <td class="px-4 py-3">الثانية</td>
                                        <td class="px-4 py-3">8:15 - 9:00</td>
                                        <td class="px-4 py-3">الرياضيات</td>
                                        <td class="px-4 py-3">أ. سارة محمد</td>
                                        <td class="px-4 py-3">قاعة ١٠٢</td>
                                    </tr>
                                    <tr class="border-b">
                                        <td class="px-4 py-3">الثالثة</td>
                                        <td class="px-4 py-3">9:00 - 9:45</td>
                                        <td class="px-4 py-3">العلوم</td>
                                        <td class="px-4 py-3">أ. منى عبدالله</td>
                                        <td class="px-4 py-3">المختبر ١</td>
                                    </tr>
                                    <tr class="border-b">
                                        <td class="px-4 py-3">الراحة</td>
                                        <td class="px-4 py-3">9:45 - 10:15</td>
                                        <td class="px-4 py-3" colspan="3">فسحة</td>
                                    </tr>
                                    <tr class="border-b">
                                        <td class="px-4 py-3">الرابعة</td>
                                        <td class="px-4 py-3">10:15 - 11:00</td>
                                        <td class="px-4 py-3">اللغة الإنجليزية</td>
                                        <td class="px-4 py-3">أ. لمياء حسين</td>
                                        <td class="px-4 py-3">قاعة ١٠٣</td>
                                    </tr>
                                    <tr>
                                        <td class="px-4 py-3">الخامسة</td>
                                        <td class="px-4 py-3">11:00 - 11:45</td>
                                        <td class="px-4 py-3">التربية الإسلامية</td>
                                        <td class="px-4 py-3">أ. هدى السعدي</td>
                                        <td class="px-4 py-3">قاعة ١٠٤</td>
                                    </tr>
                                </tbody>
                            </table>
                        </div>
                    </div>
                    
                    <div class="tab-content" id="monday">
                        <h3 class="text-lg font-bold mb-4">جدول الإثنين - الصف الأول المتوسط</h3>
                        <p class="text-center py-8 text-gray-500">سيتم عرض جدول الإثنين قريباً</p>
                    </div>
                    
                    <div class="tab-content" id="tuesday">
                        <h3 class="text-lg font-bold mb-4">جدول الثلاثاء - الصف الأول المتوسط</h3>
                        <p class="text-center py-8 text-gray-500">سيتم عرض جدول الثلاثاء قريباً</p>
                    </div>
                    
                    <div class="tab-content" id="wednesday">
                        <h3 class="text-lg font-bold mb-4">جدول الأربعاء - الصف الأول المتوسط</h3>
                        <p class="text-center py-8 text-gray-500">سيتم عرض جدول الأربعاء قريباً</p>
                    </div>
                    
                    <div class="tab-content" id="thursday">
                        <h3 class="text-lg font-bold mb-4">جدول الخميس - الصف الأول المتوسط</h3>
                        <p class="text-center py-8 text-gray-500">سيتم عرض جدول الخميس قريباً</p>
                    </div>
                </div>
                
                <div class="border-t p-4 bg-gray-50">
                    <div class="flex flex-wrap gap-3">
                        <select class="bg-white border rounded-lg px-4 py-2">
                            <option>الصف الأول المتوسط</option>
                            <option>الصف الثاني المتوسط</option>
                            <option>الصف الثالث المتوسط</option>
                            <option>الصف الرابع العلمي</option>
                            <option>الصف الرابع الأدبي</option>
                            <option>الصف الخامس العلمي</option>
                            <option>الصف الخامس الأدبي</option>
                            <option>الصف السادس العلمي</option>
                            <option>الصف السادس الأدبي</option>
                        </select>
                        <button class="bg-indigo-600 text-white px-4 py-2 rounded-lg hover:bg-indigo-700">تحميل الجدول</button>
                        <button class="border border-indigo-600 text-indigo-600 px-4 py-2 rounded-lg hover:bg-indigo-50">طباعة الجدول</button>
                    </div>
                </div>
            </div>
        </div>
    </section>

    <!-- قسم النتائج -->
    <section id="results" class="py-16 bg-white">
        <div class="container mx-auto px-4">
            <h2 class="text-2xl font-bold text-gray-800 mb-8 section-title">النتائج الدراسية</h2>
            
            <div class="bg-gray-50 p-8 rounded-xl">
                <div class="max-w-md mx-auto bg-white p-6 rounded-lg shadow-md">
                    <h3 class="text-xl font-bold text-center mb-6">استعلام عن النتائج</h3>
                    
                    <form>
                        <div class="mb-4">
                            <label class="block text-gray-700 mb-2">رقم الطالبة</label>
                            <input type="text" class="w-full px-4 py-2 border rounded-lg focus:outline-none focus:ring-2 focus:ring-indigo-500" placeholder="أدخل رقم الطالبة">
                        </div>
                        
                        <div class="mb-4">
                            <label class="block text-gray-700 mb-2">الفصل الدراسي</label>
                            <select class="w-full px-4 py-2 border rounded-lg focus:outline-none focus:ring-2 focus:ring-indigo-500">
                                <option>الفصل الدراسي الأول</option>
                                <option>الفصل الدراسي الثاني</option>
                            </select>
                        </div>
                        
                        <div class="mb-6">
                            <label class="block text-gray-700 mb-2">الصف</label>
                            <select class="w-full px-4 py-2 border rounded-lg focus:outline-none focus:ring-2 focus:ring-indigo-500">
                                <option>الصف الأول الثانوي</option>
                                <option>الصف الثاني الثانوي</option>
                                <option>الصف الثالث الثانوي</option>
                            </select>
                        </div>
                        
                        <button type="submit" class="w-full bg-indigo-600 text-white py-2 rounded-lg hover:bg-indigo-700 transition">استعلام</button>
                    </form>
                </div>
                
                <div class="mt-12">
                    <h3 class="text-xl font-bold mb-6 text-center">إحصائيات النتائج</h3>
                    <div class="grid grid-cols-1 md:grid-cols-3 gap-6">
                        <div class bg-white p-6 rounded-lg shadow-md text-center">
                            <div class="text-4xl font-bold text-indigo-600 mb-2">٩٧٪</div>
                            <div class="text-gray-600">نسبة النجاح للفصل الأول</div>
                        </div>
                        <div class bg-white p-6 rounded-lg shadow-md text-center">
                            <div class="text-4xl font-bold text-green-600 mb-2">٤٥٪</div>
                            <div class="text-gray-600">نسبة التميز في النتائج</div>
                        </div>
                        <div class bg-white p-6 rounded-lg shadow-md text-center">
                            <div class="text-4xl font-bold text-blue-600 mb-2">١٢</div>
                            <div class="text-gray-600">طالبة حققن الدرجة النهائية</div>
                        </div>
                    </div>
                </div>
            </div>
        </div>
    </section>

    <!-- قسم عن المدرسة -->
    <section id="about" class="py-16 bg-gray-50">
        <div class="container mx-auto px-4">
            <h2 class="text-2xl font-bold text-gray-800 mb-8 section-title">عن المدرسة</h2>
            
            <div class="flex flex-col md:flex-row gap-8">
                <div class="md:w-1/2">
                    <h3 class="text-xl font-bold mb-4">ثانوية الجوهرة للبنات</h3>
                    <p class="text-gray-600 mb-4">تأسست مدرسة ثانوية الجوهرة للبنات عام 1995 بهدف تقديم تعليم متميز يجمع بين الأصالة والحداثة، وتهيئة الطالبات للمستقبل بكل كفاءة واقتدار.</p>
                    <p class="text-gray-600 mb-6">تضم المدرسة كادراً تدريسياً متميزاً ومرافق تعليمية متطورة تشمل مختبرات علمية حديثة، وقاعة رياضية، ومكتبة غنية بالمصادر التعليمية، وفصول دراسية مجهزة بأحدث التقنيات وفق النظام التعليمي العراقي.</p>
                    
                    <div class="flex items-center mb-4">
                        <div class="bg-indigo-100 p-3 rounded-full mr-3">
                            <i class="fas fa-users text-indigo-600"></i>
                        </div>
                        <div>
                            <h4 class="font-bold">كادر تدريسي متميز</h4>
                            <p class="text-gray-600">أكثر من 50 معلمة مؤهلات وذوات خبرة</p>
                        </div>
                    </div>
                    
                    <div class="flex items-center">
                        <div class="bg-green-100 p-3 rounded-full mr-3">
                            <i class="fas fa-graduation-cap text-green-600"></i>
                        </div>
                        <div>
                            <h4 class="font-bold">خريجات متميزات</h4>
                            <p class="text-gray-600">أكثر من 2000 خريجة في مختلف التخصصات</p>
                        </div>
                    </div>
                </div>
                
                <div class="md:w-1/2">
                    <div class="bg-white p-6 rounded-xl shadow-md">
                        <h3 class="text-xl font-bold mb-4">معلومات التواصل</h3>
                        
                        <div class="space-y-4">
                            <div class="flex items-center">
                                <div class="bg-gray-100 p-3 rounded-full mr-3">
                                    <i class="fas fa-map-marker-alt text-indigo-600"></i>
                                </div>
                                <div>
                                    <h4 class="font-bold">العنوان</h4>
                                    <p class="text-gray-600">حي المنصور، شارع المدارس، بغداد</p>
                                </div>
                            </div>
                            
                            <div class="flex items-center">
                                <div class="bg-gray-100 p-3 rounded-full mr-3">
                                    <i class="fas fa-phone text-indigo-600"></i>
                                </div>
                                <div>
                                    <h4 class="font-bold">الهاتف</h4>
                                    <p class="text-gray-600">0112345678</p>
                                </div>
                            </div>
                            
                            <div class="flex items-center">
                                <div class="bg-gray-100 p-3 rounded-full mr-3">
                                    <i class="fas fa-envelope text-indigo-600"></i>
                                </div>
                                <div>
                                    <h4 class="font-bold">البريد الإلكتروني</h4>
                                    <p class="text-gray-600">info@aljawahira.edu.sa</p>
                                </div>
                            </div>
                        </div>
                        
                        <div class="mt-6">
                            <h4 class="font-bold mb-2">ساعات العمل</h4>
                            <p class="text-gray-600">الأحد إلى الخميس: 7:30 صباحاً - 2:30 ظهراً</p>
                        </div>
                    </div>
                </div>
            </div>
        </div>
    </section>

    <!-- الفوتر -->
    <footer class="bg-indigo-800 text-white py-12">
        <div class="container mx-auto px-4">
            <div class="grid grid-cols-1 md:grid-cols-3 gap-8">
                <div>
                    <h3 class="text-xl font-bold mb-4">ثانوية الجوهرة للبنات</h3>
                    <p class="mb-4">مؤسسة تعليمية تهدف إلى إعداد جيل من القائدات المتميزات academically و morally لتسهمن في بناء المجتمع.</p>
                    <div class="flex space-x-4">
                        <a href="#" class="bg-indigo-700 p-2 rounded-full hover:bg-indigo-600"><i class="fab fa-twitter"></i></a>
                        <a href="#" class="bg-indigo-700 p-2 rounded-full hover:bg-indigo-600"><i class="fab fa-facebook-f"></i></a>
                        <a href="#" class="bg-indigo-700 p-2 rounded-full hover:bg-indigo-600"><i class="fab fa-instagram"></i></a>
                    </div>
                </div>
                
                <div>
                    <h3 class="text-xl font-bold mb-4">روابط سريعة</h3>
                    <ul class="space-y-2">
                        <li><a href="#home" class="hover:text-indigo-200">الرئيسية</a></li>
                        <li><a href="#announcements" class="hover:text-indigo-200">الإعلانات</a></li>
                        <li><a href="#schedules" class="hover:text-indigo-200">الجداول</a></li>
                        <li><a href="#results" class="hover:text-indigo-200">النتائج</a></li>
                        <li><a href="#about" class="hover:text-indigo-200">عن المدرسة</a></li>
                    </ul>
                </div>
                
                <div>
                    <h3 class="text-xl font-bold mb-4">النشرة الإخبارية</h3>
                    <p class="mb-4">اشترك في نشرتنا الإخبارية لتصلك آخر أخبار وأنشطة المدرسة.</p>
                    <form class="flex">
                        <input type="email" placeholder="بريدك الإلكتروني" class="px-4 py-2 rounded-l-lg w-full text-gray-800 focus:outline-none">
                        <button type="submit" class="bg-indigo-600 px-4 py-2 rounded-r-lg hover:bg-indigo-500">اشترك</button>
                    </form>
                </div>
            </div>
            
            <div class="border-t border-indigo-700 mt-8 pt-8 text-center">
                <p>© 2023 ثانوية الجوهرة للبنات. جميع الحقوق محفوظة.</p>
            </div>
        </div>
    </footer>

    <script>
        // تنقل بين أيام الجدول
        document.querySelectorAll('.schedule-day').forEach(button => {
            button.addEventListener('click', function() {
                // إزالة النشط من جميع الأزرار
                document.querySelectorAll('.schedule-day').forEach(btn => {
                    btn.classList.remove('active', 'bg-indigo-600', 'text-white');
                    btn.classList.add('text-gray-600');
                });
                
                // إضافة النشط للزر المحدد
                this.classList.add('active', 'bg-indigo-600', 'text-white');
                this.classList.remove('text-gray-600');
                
                // إخفاء جميع محتويات الجداول
                document.querySelectorAll('.tab-content').forEach(content => {
                    content.classList.remove('active');
                });
                
                // إظهار المحتوى المحدد
                const day = this.getAttribute('data-day');
                document.getElementById(day).classList.add('active');
            });
        });
        
        // تنقل سلس عند النقر على روابط القائمة
        document.querySelectorAll('a[href^="#"]').forEach(anchor => {
            anchor.addEventListener('click', function(e) {
                e.preventDefault();
                
                const targetId = this.getAttribute('href');
                const targetElement = document.querySelector(targetId);
                
                window.scrollTo({
                    top: targetElement.offsetTop - 80,
                    behavior: 'smooth'
                });
            });
        });
    </script>
</body>
</html>
