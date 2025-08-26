# Pattaranan-Wianganon.github.io
<!DOCTYPE html>
<html lang="th">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>แนะนำตัว ภัทรนันท์ เวียงนนท์</title>
    <!-- Tailwind CSS CDN สำหรับการจัดสไตล์ที่ตอบสนองและสวยงาม -->
    <script src="https://cdn.tailwindcss.com"></script>
    <!-- GSAP CDN สำหรับแอนิเมชันที่ลื่นไหลและน่าสนใจ -->
    <script src="https://cdnjs.cloudflare.com/ajax/libs/gsap/3.9.1/gsap.min.js"></script>
    <style>
        /* นำเข้าฟอนต์ Chakra Petch ที่เหมาะกับธีมไซไฟ */
        @import url('https://fonts.googleapis.com/css2?family=Chakra+Petch:wght@400;700&display=swap');
        body {
            font-family: 'Chakra Petch', sans-serif;
        }
        /* ซ่อนหน้าเว็บเริ่มต้น */
        .page {
            display: none;
        }
        /* แสดงหน้าเว็บที่กำลังใช้งาน */
        .active-page {
            display: block;
        }
        /* สไตล์ไล่ระดับสีสำหรับแต่ละธีม */
        .sci-fi-gradient {
            background: linear-gradient(135deg, #1a202c 0%, #2b6cb0 100%); /* โทนสีน้ำเงิน-เทา */
        }
        .mystery-gradient {
            background: linear-gradient(135deg, #2d3748 0%, #4a5568 100%); /* โทนสีเทาเข้ม */
        }
        .fantasy-gradient {
            background: linear-gradient(135deg, #4c51bf 0%, #805ad5 100%); /* โทนสีม่วง */
        }
        /* เอฟเฟกต์เรืองแสงสำหรับข้อความ */
        .glowing-text {
            text-shadow: 0 0 8px rgba(78, 205, 196, 0.8), 0 0 16px rgba(78, 205, 196, 0.6);
        }
        /* เอฟเฟกต์เรืองแสงสำหรับขอบ */
        .glowing-border {
            box-shadow: 0 0 10px rgba(78, 205, 196, 0.8), 0 0 20px rgba(78, 205, 196, 0.6);
        }
        /* แอนิเมชันพื้นหลังดาวกระจายสำหรับธีมไซไฟ */
        .starfield {
            position: absolute;
            width: 100%;
            height: 100%;
            overflow: hidden;
            z-index: -1; /* ให้ดาวอยู่ด้านหลัง */
        }
        .star {
            position: absolute;
            background: white;
            border-radius: 50%;
            animation: twinkle linear infinite; /* แอนิเมชันกระพริบ */
        }
        @keyframes twinkle {
            0%, 100% { opacity: 0.5; transform: scale(0.5); }
            50% { opacity: 1; transform: scale(1); }
        }

        /* เอฟเฟกต์แสงสะท้อนบนการ์ด */
        .shine-effect {
            position: relative;
            overflow: hidden;
        }
        .shine-effect::before {
            content: '';
            position: absolute;
            top: 0;
            left: -75%;
            width: 50%;
            height: 100%;
            background: rgba(255, 255, 255, 0.3); /* สีขาวใส */
            transform: skewX(-20deg); /* ทำให้เป็นแนวเฉียง */
            animation: shine 2s infinite;
            animation-delay: var(--delay); /* หน่วงเวลาเพื่อความหลากหลาย */
        }

        @keyframes shine {
            0% { left: -75%; }
            20% { left: -75%; }
            80% { left: 125%; }
            100% { left: 125%; }
        }
    </style>
</head>
<body class="bg-gray-900 text-white min-h-screen flex flex-col items-center justify-center p-4">
    <!-- พื้นหลังดาวกระจาย -->
    <div class="starfield"></div>

    <!-- คอนเทนเนอร์หลักของแอป -->
    <div id="app-container" class="relative w-full max-w-4xl bg-gray-800 rounded-2xl shadow-lg overflow-hidden flex flex-col md:flex-row min-h-[600px]">
        <!-- แถบนำทางด้านข้าง/ด้านบน -->
        <nav class="w-full md:w-1/4 bg-gray-900 p-6 flex flex-row md:flex-col justify-around items-center space-x-2 md:space-x-0 md:space-y-4 border-r border-gray-700">
            <button class="nav-button p-3 rounded-full bg-blue-600 hover:bg-blue-700 transition duration-300 text-white font-bold text-sm md:text-base glowing-border w-24 md:w-auto" data-page="home">หน้าแรก</button>
            <button class="nav-button p-3 rounded-full bg-green-600 hover:bg-green-700 transition duration-300 text-white font-bold text-sm md:text-base glowing-border w-24 md:w-auto" data-page="movies">ภาพยนตร์</button>
            <button class="nav-button p-3 rounded-full bg-purple-600 hover:bg-purple-700 transition duration-300 text-white font-bold text-sm md:text-base glowing-border w-24 md:w-auto" data-page="mystery-scifi">ลี้ลับ/ไซไฟ</button>
            <button class="nav-button p-3 rounded-full bg-red-600 hover:bg-red-700 transition duration-300 text-white font-bold text-sm md:text-base glowing-border w-24 md:w-auto" data-page="school-hobby">รร./งานอดิเรก</button>
            <button class="nav-button p-3 rounded-full bg-yellow-600 hover:bg-yellow-700 transition duration-300 text-white font-bold text-sm md:text-base glowing-border w-24 md:w-auto" data-page="contact">ติดต่อ</button>
        </nav>

        <!-- พื้นที่เนื้อหาของหน้าต่างๆ -->
        <main class="flex-1 p-8 relative">
            <!-- หน้า 1: Home (หน้าแรก) -->
            <div id="home" class="page active-page absolute inset-0 p-8 flex flex-col justify-center items-center text-center sci-fi-gradient rounded-r-2xl">
                <h1 class="text-5xl md:text-7xl font-bold mb-4 glowing-text">สวัสดี! ฉันคือ <span class="text-cyan-400">ภัทรนันท์</span></h1>
                <p class="text-3xl md:text-4xl text-gray-300 mb-8">เรียกฉันว่า <span class="text-pink-400 font-bold">เปรม</span></p>
                <p class="text-lg md:text-xl text-gray-400 max-w-2xl">ยินดีต้อนรับสู่โลกส่วนตัวของฉัน ที่ซึ่งความลี้ลับ, ไซไฟ, และแฟนตาซีมาบรรจบกัน!</p>
                <img src="https://placehold.co/200x200/4ECDC4/ffffff?text=Prem" alt="Prem's Avatar" class="rounded-full mt-8 w-32 h-32 md:w-48 md:h-48 border-4 border-cyan-400 glowing-border">
            </div>

            <!-- หน้า 2: Movies (ภาพยนตร์) -->
            <div id="movies" class="page absolute inset-0 p-8 flex flex-col justify-center items-center text-center fantasy-gradient rounded-r-2xl">
                <h2 class="text-4xl md:text-6xl font-bold mb-4 glowing-text">หลงใหลใน <span class="text-orange-300">ภาพยนตร์</span></h2>
                <p class="text-lg md:text-xl text-gray-200 max-w-2xl mb-6">ฉันชอบดำดิ่งสู่เรื่องราวที่น่าตื่นเต้นและโลกที่สร้างสรรค์ผ่านจอเงิน</p>
                <div class="grid grid-cols-1 md:grid-cols-3 gap-6 mt-6">
                    <div class="bg-gray-700 p-6 rounded-lg glowing-border relative shine-effect" style="--delay: 0s;">
                        <h3 class="text-xl font-semibold mb-2 text-yellow-300">แอคชั่น</h3>
                        <p class="text-gray-300">ความตื่นเต้นและฉากต่อสู้ที่ทำให้อะดรีนาลีนพลุ่งพล่าน</p>
                    </div>
                    <div class="bg-gray-700 p-6 rounded-lg glowing-border relative shine-effect" style="--delay: 0.5s;">
                        <h3 class="text-xl font-semibold mb-2 text-green-300">ดราม่า</h3>
                        <p class="text-gray-300">เรื่องราวที่ลึกซึ้งกินใจและตัวละครที่น่าจดจำ</p>
                    </div>
                    <div class="bg-gray-700 p-6 rounded-lg glowing-border relative shine-effect" style="--delay: 1s;">
                        <h3 class="text-xl font-semibold mb-2 text-blue-300">แอนิเมชัน</h3>
                        <p class="text-gray-300">โลกจินตนาการและภาพที่สวยงาม</p>
                    </div>
                </div>
            </div>

            <!-- หน้า 3: Mystery & Sci-Fi (ลี้ลับ/ไซไฟ) -->
            <div id="mystery-scifi" class="page absolute inset-0 p-8 flex flex-col justify-center items-center text-center mystery-gradient rounded-r-2xl">
                <h2 class="text-4xl md:text-6xl font-bold mb-4 glowing-text">ลี้ลับและ <span class="text-indigo-300">ไซไฟ</span></h2>
                <p class="text-lg md:text-xl text-gray-200 max-w-2xl mb-6">จิตวิญญาณของฉันเฝ้าหาความจริงที่ซ่อนเร้นและการผจญภัยในอวกาศ</p>
                <div class="flex flex-col md:flex-row gap-8 mt-6">
                    <div class="bg-gray-700 p-8 rounded-full glowing-border flex flex-col items-center justify-center relative shine-effect" style="--delay: 0s;">
                        <!-- ไอคอนลี้ลับ (จาก Heroicons) -->
                        <svg class="w-16 h-16 text-yellow-400 mb-4" fill="currentColor" viewBox="0 0 24 24" xmlns="http://www.w3.org/2000/svg"><path d="M12 2C6.48 2 2 6.48 2 12s4.48 10 10 10 10-4.48 10-10S17.52 2 12 2zm-1 17.93c-3.95-.49-7-3.47-7-7.23 0-2.03.88-3.88 2.32-5.18l.84.84-1.28 1.28c-.29.29-.29.77 0 1.06l1.41 1.41c.29.29.77.29 1.06 0l1.28-1.28.84.84C8.95 15.05 10.39 16.9 12 17.93V12h-1c-.55 0-1-.45-1-1s.45-1 1-1h1V8h1v3h-1c-.55 0-1 .45-1 1s.45 1 1 1h1v4.93zM12 4.07V12h1c.55 0 1 .45 1 1s-.45 1-1 1h-1v-4.93c3.95.49 7 3.47 7 7.23 0 2.03-.88 3.88-2.32 5.18l-.84-.84 1.28-1.28c.29-.29.29-.77 0-1.06l-1.41-1.41c-.29-.29-.77-.29-1.06 0l-1.28 1.28-.84-.84C15.05 8.95 13.61 7.1 12 6.07z"/></svg>
                        <p class="text-xl font-bold text-gray-100">ความลี้ลับ</p>
                    </div>
                    <div class="bg-gray-700 p-8 rounded-full glowing-border flex flex-col items-center justify-center relative shine-effect" style="--delay: 0.5s;">
                        <!-- ไอคอนไซไฟ (จาก Heroicons) -->
                        <svg class="w-16 h-16 text-cyan-400 mb-4" fill="currentColor" viewBox="0 0 24 24" xmlns="http://www.w3.org/2000/svg"><path d="M12 2C6.48 2 2 6.48 2 12s4.48 10 10 10 10-4.48 10-10S17.52 2 12 2zm-1 17.93c-3.95-.49-7-3.47-7-7.23 0-2.03.88-3.88 2.32-5.18l.84.84-1.28 1.28c-.29.29-.29.77 0 1.06l1.41 1.41c.29.29.77.29 1.06 0l1.28-1.28.84.84C8.95 15.05 10.39 16.9 12 17.93V12h-1c-.55 0-1-.45-1-1s.45-1 1-1h1V8h1v3h-1c-.55 0-1 .45-1 1s.45 1 1 1h1v4.93zM12 4.07V12h1c.55 0 1 .45 1 1s-.45 1-1 1h-1v-4.93c3.95.49 7 3.47 7 7.23 0 2.03-.88 3.88-2.32 5.18l-.84-.84 1.28-1.28c.29-.29.29-.77 0-1.06l-1.41-1.41c-.29-.29-.77-.29-1.06 0l-1.28 1.28-.84-.84C15.05 8.95 13.61 7.1 12 6.07z"/></svg>
                        <p class="text-xl font-bold text-gray-100">ไซไฟ</p>
                    </div>
                </div>
            </div>

            <!-- หน้า 4: School & Hobby (โรงเรียน/งานอดิเรก) -->
            <div id="school-hobby" class="page absolute inset-0 p-8 flex flex-col justify-center items-center text-center sci-fi-gradient rounded-r-2xl">
                <h2 class="text-4xl md:text-6xl font-bold mb-4 glowing-text">ชีวิตนักเรียน & <span class="text-emerald-300">งานอดิเรก</span></h2>
                <p class="text-lg md:text-xl text-gray-200 max-w-2xl mb-6">ฉันกำลังศึกษาอยู่ที่ <span class="text-yellow-300 font-bold">โรงเรียนสุรธรรมพิทักษ์</span></p>
                <div class="bg-gray-700 p-6 rounded-lg glowing-border relative shine-effect" style="--delay: 0s;">
                    <h3 class="text-2xl font-semibold mb-2 text-rose-300">งานอดิเรก</h3>
                    <p class="text-gray-300 text-xl">เวลาว่างของฉันคือการ <span class="font-bold">เล่นเกม</span>! มันเหมือนกับการผจญภัยในโลกแฟนตาซีและไขปริศนาไปพร้อมกัน</p>
                    <div class="text-6xl mt-4">🎮</div> <!-- ไอคอนจอยเกม -->
                </div>
            </div>

            <!-- หน้า 5: Contact/Farewell (ติดต่อ) -->
            <div id="contact" class="page absolute inset-0 p-8 flex flex-col justify-center items-center text-center fantasy-gradient rounded-r-2xl">
                <h2 class="text-4xl md:text-6xl font-bold mb-4 glowing-text">อยากรู้จักกันมากขึ้นไหม?</h2>
                <p class="text-lg md:text-xl text-gray-200 max-w-2xl mb-6">ฉันยินดีที่จะพูดคุยเกี่ยวกับภาพยนตร์, เรื่องลี้ลับ, หรือเกมโปรดของคุณ!</p>
                <div class="flex items-center space-x-4 mt-6">
                    <span class="text-4xl">👋</span> <!-- ไอคอนโบกมือ -->
                    <p class="text-2xl text-yellow-300 font-bold">แล้วพบกันใหม่!</p>
                </div>
                <img src="https://placehold.co/150x150/805ad5/ffffff?text=Good+Bye" alt="Farewell Icon" class="rounded-full mt-8 w-24 h-24 md:w-32 md:h-32 border-4 border-yellow-300 glowing-border">
            </div>
        </main>
    </div>

    <script>
        document.addEventListener('DOMContentLoaded', () => {
            const navButtons = document.querySelectorAll('.nav-button');
            const pages = document.querySelectorAll('.page');
            const appContainer = document.getElementById('app-container');
            const starfield = document.querySelector('.starfield');

            // สร้างดาวบนพื้นหลังดาวกระจาย
            const numStars = 100;
            for (let i = 0; i < numStars; i++) {
                const star = document.createElement('div');
                star.classList.add('star');
                star.style.width = star.style.height = `${Math.random() * 3 + 1}px`; /* ขนาดดาว */
                star.style.left = `${Math.random() * 100}%`; /* ตำแหน่งแนวนอน */
                star.style.top = `${Math.random() * 100}%`; /* ตำแหน่งแนวตั้ง */
                star.style.animationDelay = `${Math.random() * 5}s`; /* หน่วงเวลาแอนิเมชัน */
                starfield.appendChild(star);
            }

            // ฟังก์ชันสำหรับเปลี่ยนหน้าด้วย GSAP
            const goToPage = (pageId) => {
                const currentPage = document.querySelector('.page.active-page');
                const nextPage = document.getElementById(pageId);

                if (currentPage && currentPage.id === pageId) {
                    return; // ถ้าอยู่หน้าเดิม ไม่ต้องทำอะไร
                }

                // แอนิเมชันนำหน้าปัจจุบันออก
                if (currentPage) {
                    gsap.to(currentPage, {
                        duration: 0.8, /* ระยะเวลาแอนิเมชัน */
                        opacity: 0, /* ทำให้จางหายไป */
                        scale: 0.9, /* ย่อขนาดลงเล็กน้อย */
                        y: 50, /* เลื่อนลงเล็กน้อย */
                        ease: "power2.in", /* รูปแบบการเคลื่อนไหว */
                        onComplete: () => {
                            currentPage.classList.remove('active-page');
                            currentPage.style.display = 'none'; // ซ่อนหน้าหลังจากแอนิเมชันเสร็จสิ้น
                            currentPage.style.opacity = 1; // รีเซ็ตค่าเพื่อใช้งานครั้งต่อไป
                            currentPage.style.scale = 1; // รีเซ็ตค่าเพื่อใช้งานครั้งต่อไป
                            currentPage.style.y = 0; // รีเซ็ตค่าเพื่อใช้งานครั้งต่อไป
                        }
                    });
                }

                // แอนิเมชันนำหน้าถัดไปเข้า
                if (nextPage) {
                    nextPage.style.display = 'block'; // แสดงหน้าก่อนเริ่มแอนิเมชัน
                    nextPage.classList.add('active-page');
                    gsap.fromTo(nextPage,
                        { opacity: 0, scale: 0.9, y: -50 }, /* สถานะเริ่มต้น */
                        { duration: 0.8, opacity: 1, scale: 1, y: 0, ease: "power2.out" } /* สถานะสุดท้าย */
                    );
                }
            };

            // เพิ่ม Event Listener ให้กับปุ่มนำทาง
            navButtons.forEach(button => {
                button.addEventListener('click', () => {
                    const pageId = button.dataset.page;
                    goToPage(pageId);
                });
            });

            // แอนิเมชันเริ่มต้นสำหรับคอนเทนเนอร์หลัก
            gsap.from(appContainer, {
                duration: 1.5,
                opacity: 0,
                y: -100,
                ease: "elastic.out(1, 0.5)",
                delay: 0.5
            });

            // แอนิเมชันเริ่มต้นสำหรับหน้าแรก
            gsap.fromTo("#home",
                { opacity: 0, scale: 0.9, y: -50 },
                { duration: 1, opacity: 1, scale: 1, y: 0, ease: "power2.out", delay: 1.5 }
            );
        });
    </script>
</body>
</html>
