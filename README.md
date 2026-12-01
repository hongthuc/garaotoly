<html lang="vi">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=5.0">
    <title>GARA OTO LY SÀI GÒN | Sửa Chữa, Bảo Dưỡng & Cứu Hộ Ô Tô 24/7 Tại Hội An</title>
    <meta name="description" content="GARA OTO LY SÀI GÒN - 256 Nguyễn Tất Thành, Hội An, Đà Nẵng. Chuyên bảo dưỡng định kỳ, sửa chữa động cơ hộp số, gầm lái phanh, điện lạnh ô tô và cứu hộ 24/7. Hotline: 0909.002.786.">

    <!-- Meta Open Graph & Thumbnail chia sẻ link hiển thị Logo GARA OTO LY SÀI GÒN -->
    <meta property="og:type" content="website">
    <meta property="og:url" content="https://garaotoly.com/">
    <meta property="og:site_name" content="GARA OTO LY SÀI GÒN">
    <meta property="og:title" content="GARA OTO LY SÀI GÒN - Sửa Chữa & Bảo Dưỡng Ô Tô Chuyên Nghiệp">
    <meta property="og:description" content="Địa chỉ: 256 Nguyễn Tất Thành, Hội An, Đà Nẵng | Hotline & Cứu hộ 24/7: 0909.002.786">
    <meta property="og:image" content="https://lh3.googleusercontent.com/d/1oKSP6Mgmhvld_sCvMV33NBoycXmE281n">
    <meta property="og:image:alt" content="Logo GARA OTO LY SÀI GÒN">
    <meta name="twitter:card" content="summary_large_image">
    <meta name="twitter:title" content="GARA OTO LY SÀI GÒN | garaotoly.com">
    <meta name="twitter:description" content="Bảo dưỡng định kỳ, sửa chữa máy gầm điện lạnh & cứu hộ ô tô 24/7 tại Hội An, Đà Nẵng.">
    <meta name="twitter:image" content="https://lh3.googleusercontent.com/d/1oKSP6Mgmhvld_sCvMV33NBoycXmE281n">
    <link rel="icon" type="image/png" href="https://lh3.googleusercontent.com/d/1oKSP6Mgmhvld_sCvMV33NBoycXmE281n">

    <!-- Font Inter chuẩn giao diện hiện đại, dễ đọc trên mọi thiết bị -->
    <link rel="preconnect" href="https://fonts.googleapis.com">
    <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
    <link href="https://fonts.googleapis.com/css2?family=Inter:wght@400;500;600;700;800&display=swap" rel="stylesheet">

    <!-- Tailwind CSS CDN -->
    <script src="https://cdn.tailwindcss.com"></script>
    <script>
        tailwind.config = {
            theme: {
                extend: {
                    fontFamily: {
                        sans: ['Inter', 'system-ui', '-apple-system', 'sans-serif'],
                    },
                    colors: {
                        brand: {
                            red: '#C8102E',
                            redDark: '#A10C24',
                            navy: '#0F223D',
                            navyLight: '#1B355B',
                            gold: '#E5A910',
                            surface: '#F4F6F9',
                            border: '#E2E8F0'
                        }
                    }
                }
            }
        }
    </script>

    <!-- CSS tùy chỉnh tối ưu chuẩn Flatsome, chống tràn viền 100% và tỷ lệ banner chuẩn -->
    <style>
        *, *::before, *::after {
            box-sizing: border-box;
        }
        html, body {
            width: 100%;
            max-width: 100%;
            overflow-x: hidden;
            margin: 0;
            padding: 0;
            scroll-behavior: smooth;
            font-family: 'Inter', sans-serif;
            color: #1E293B;
            background-color: #FFFFFF;
        }

        /* Khung chiều ngang 95% trên máy tính, căn giữa tuyệt đối không lệch phải */
        .site-wrap {
            width: 95%;
            max-width: 1840px;
            margin-left: auto;
            margin-right: auto;
        }

        /* Tỷ lệ 2 Banner tự trượt chuẩn yêu cầu:
           - Điện thoại: 300 x 250 px (tỷ lệ 6:5)
           - Máy tính: 1920 x 800 px (tỷ lệ 12:5) */
        .hero-slider-frame {
            position: relative;
            width: 100%;
            aspect-ratio: 300 / 250;
            min-height: 250px;
            overflow: hidden;
            border-radius: 12px;
            background-color: #0F223D;
        }
        @media (min-width: 768px) {
            .hero-slider-frame {
                aspect-ratio: 1920 / 800;
                min-height: 0;
                max-height: 760px;
            }
        }

        .hero-track {
            display: flex;
            width: 100%;
            height: 100%;
            transition: transform 0.65s cubic-bezier(0.25, 0.8, 0.25, 1);
        }
        .hero-slide {
            flex: 0 0 100%;
            width: 100%;
            height: 100%;
            position: relative;
            overflow: hidden;
        }

        /* Danh mục 1 hàng gọn đẹp trên máy tính, không xuống dòng từng mục */
        .nav-item-link {
            white-space: nowrap;
            display: inline-flex;
            align-items: center;
            transition: color 0.2s ease, background-color 0.2s ease;
        }

        /* Menu dropdown Flatsome mượt mà */
        .has-dropdown {
            position: relative;
        }
        .has-dropdown .dropdown-menu {
            opacity: 0;
            visibility: hidden;
            transform: translateY(8px);
            transition: all 0.22s ease;
        }
        .has-dropdown:hover .dropdown-menu,
        .has-dropdown:focus-within .dropdown-menu {
            opacity: 1;
            visibility: visible;
            transform: translateY(0);
        }

        /* Tiêu đề mục kiểu Flatsome */
        .section-heading {
            position: relative;
            display: inline-block;
            padding-bottom: 10px;
        }
        .section-heading::after {
            content: '';
            position: absolute;
            left: 50%;
            bottom: 0;
            transform: translateX(-50%);
            width: 56px;
            height: 3px;
            border-radius: 9999px;
            background-color: #C8102E;
        }
        .section-heading-left::after {
            left: 0;
            transform: none;
        }

        /* Hiệu ứng nút liên hệ nổi bật */
        @keyframes softPulse {
            0%, 100% { box-shadow: 0 0 0 0 rgba(200, 16, 46, 0.45); }
            50% { box-shadow: 0 0 0 10px rgba(200, 16, 46, 0); }
        }
        .pulse-hotline {
            animation: softPulse 2.2s infinite;
        }

        /* Ẩn thanh cuộn phụ nhưng vẫn trượt mượt nếu dùng tab danh mục */
        .no-scrollbar::-webkit-scrollbar {
            display: none;
        }
        .no-scrollbar {
            -ms-overflow-style: none;
            scrollbar-width: none;
        }
    </style>
</head>
<body class="antialiased selection:bg-brand-red selection:text-white">

    <!-- ==================== HEADER 2 HÀNG CHUẨN FLATSOME ==================== -->
    <!-- Hàng trên: Logo gọn nhỏ + Thanh tìm kiếm (Không để nút Gọi ngay tránh tràn viền) -->
    <!-- Hàng dưới: Thanh danh mục nằm gọn trên 1 hàng, chữ nhỏ gọn, không xuống dòng -->
    <header id="site-header" class="sticky top-0 z-40 w-full bg-white shadow-sm border-b border-slate-200">
        <!-- Hàng 1: Logo & Tìm kiếm -->
        <div class="w-full border-b border-slate-100">
            <div class="site-wrap py-2.5 flex items-center justify-between gap-3">
                <!-- Logo thu gọn sắc nét + Tên thương hiệu -->
                <a href="#trang-chu" class="flex items-center gap-2.5 shrink-0 min-w-0 group" aria-label="GARA OTO LY SÀI GÒN">
                    <img
                        src="https://lh3.googleusercontent.com/d/1oKSP6Mgmhvld_sCvMV33NBoycXmE281n"
                        data-gdrive-id="1oKSP6Mgmhvld_sCvMV33NBoycXmE281n"
                        alt="Logo GARA OTO LY SÀI GÒN"
                        class="h-10 sm:h-11 md:h-12 w-auto max-w-[130px] object-contain rounded-lg transition-transform duration-200 group-hover:scale-[1.02]"
                        onerror="handleDriveImgError(this, 'LOGO LY SAI GON')"
                    >
                    <div class="hidden sm:flex flex-col leading-tight">
                        <span class="text-sm md:text-base font-extrabold tracking-tight text-brand-navy">GARA OTO LY SÀI GÒN</span>
                        <span class="text-[11px] font-medium text-slate-500">garaotoly.com • Hội An, Đà Nẵng</span>
                    </div>
                </a>

                <!-- Khu vực Tìm kiếm ở hàng trên -->
                <div class="flex items-center gap-2 flex-1 justify-end max-w-md lg:max-w-lg relative">
                    <form id="header-search-form" class="w-full relative" onsubmit="return false;">
                        <input
                            id="header-search-input"
                            type="text"
                            autocomplete="off"
                            placeholder="Tìm dịch vụ, bảng giá, tin tức..."
                            class="w-full h-9 sm:h-10 pl-3.5 pr-10 text-xs sm:text-sm bg-slate-100 border border-slate-200 rounded-full focus:outline-none focus:bg-white focus:border-brand-red focus:ring-2 focus:ring-brand-red/15 transition-all"
                        >
                        <button
                            id="header-search-btn"
                            type="submit"
                            aria-label="Tìm kiếm"
                            class="absolute right-1 top-1/2 -translate-y-1/2 w-7 h-7 sm:w-8 sm:h-8 rounded-full bg-brand-red hover:bg-brand-redDark text-white flex items-center justify-center transition-colors"
                        >
                            <svg class="w-3.5 h-3.5 sm:w-4 sm:h-4" fill="none" stroke="currentColor" stroke-width="2.2" viewBox="0 0 24 24">
                                <circle cx="11" cy="11" r="7"></circle>
                                <path stroke-linecap="round" d="M20 20l-3.5-3.5"></path>
                            </svg>
                        </button>
                    </form>

                    <!-- Hộp gợi ý tìm kiếm nhanh -->
                    <div id="search-results-dropdown" class="hidden absolute top-full right-0 left-0 mt-1.5 bg-white border border-slate-200 rounded-xl shadow-xl overflow-hidden z-50 max-h-72 overflow-y-auto"></div>

                    <!-- Nút mở Menu trên điện thoại -->
                    <button
                        id="mobile-menu-toggle"
                        type="button"
                        aria-label="Mở danh mục"
                        class="md:hidden shrink-0 w-9 h-9 rounded-lg border border-slate-200 bg-slate-50 hover:bg-slate-100 text-brand-navy flex items-center justify-center"
                    >
                        <svg class="w-5 h-5" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24">
                            <path stroke-linecap="round" stroke-linejoin="round" d="M4 6h16M4 12h16M4 18h16"></path>
                        </svg>
                    </button>
                </div>
            </div>
        </div>

        <!-- Hàng 2: Thanh Danh mục Máy tính (1 hàng gọn gàng, chữ nhỏ, không xuống dòng tên danh mục) -->
        <nav aria-label="Danh mục chính" class="hidden md:block w-full bg-brand-navy text-white">
            <div class="site-wrap">
                <ul class="flex flex-wrap items-center justify-center gap-x-5 lg:gap-x-8 py-0 text-[13px] lg:text-[13.5px] font-semibold tracking-wide">
                    <li>
                        <a href="#trang-chu" class="nav-item-link py-2.5 text-white hover:text-brand-gold">Trang chủ</a>
                    </li>
                    <li>
                        <a href="#gioi-thieu" class="nav-item-link py-2.5 text-white/90 hover:text-brand-gold">Giới thiệu</a>
                    </li>
                    <li class="has-dropdown">
                        <a href="#dich-vu" class="nav-item-link py-2.5 text-white/90 hover:text-brand-gold gap-1">
                            <span>Dịch vụ sửa chữa</span>
                            <svg class="w-3.5 h-3.5 opacity-80" fill="none" stroke="currentColor" stroke-width="2.2" viewBox="0 0 24 24">
                                <path stroke-linecap="round" stroke-linejoin="round" d="M19 9l-7 7-7-7"></path>
                            </svg>
                        </a>
                        <!-- Menu con 5 dịch vụ sửa chữa -->
                        <div class="dropdown-menu absolute left-0 top-full w-72 bg-white text-slate-800 rounded-b-xl shadow-xl border border-slate-200 py-2 z-50">
                            <a href="#dich-vu" onclick="openServiceModalById('bao-duong')" class="block px-4 py-2.5 text-[13px] font-medium hover:bg-brand-surface hover:text-brand-red border-b border-slate-100">Bảo dưỡng định kỳ</a>
                            <a href="#dich-vu" onclick="openServiceModalById('dong-co')" class="block px-4 py-2.5 text-[13px] font-medium hover:bg-brand-surface hover:text-brand-red border-b border-slate-100">Sửa chữa Động cơ – Hộp số</a>
                            <a href="#dich-vu" onclick="openServiceModalById('gam-lai-phanh')" class="block px-4 py-2.5 text-[13px] font-medium hover:bg-brand-surface hover:text-brand-red border-b border-slate-100">Sửa chữa Hệ thống Gầm – Lái – Phanh</a>
                            <a href="#dich-vu" onclick="openServiceModalById('dien-lanh')" class="block px-4 py-2.5 text-[13px] font-medium hover:bg-brand-surface hover:text-brand-red border-b border-slate-100">Điện – Điện lạnh ô tô</a>
                            <a href="#dich-vu" onclick="openServiceModalById('cuu-ho')" class="block px-4 py-2.5 text-[13px] font-medium hover:bg-brand-surface hover:text-brand-red">Cứu hộ ô tô 24/7</a>
                        </div>
                    </li>
                    <li>
                        <a href="#bang-gia" class="nav-item-link py-2.5 text-white/90 hover:text-brand-gold">Bảng giá</a>
                    </li>
                    <li>
                        <a href="#tin-tuc" class="nav-item-link py-2.5 text-white/90 hover:text-brand-gold">Tin tức</a>
                    </li>
                    <li>
                        <a href="#lien-he" class="nav-item-link py-2.5 text-white/90 hover:text-brand-gold">Liên hệ</a>
                    </li>
                </ul>
            </div>
        </nav>

        <!-- Thanh danh mục rút gọn hiển thị đẹp trên Điện thoại (2 hàng gọn hoặc trượt ngang không tràn viền) -->
        <nav aria-label="Danh mục nhanh di động" class="md:hidden w-full bg-brand-navy text-white border-t border-white/10">
            <div class="site-wrap py-2">
                <div class="flex items-center justify-between gap-1.5 overflow-x-auto no-scrollbar">
                    <a href="#trang-chu" class="nav-item-link px-2.5 py-1 rounded-md text-[12px] font-medium bg-white/10 text-white">Trang chủ</a>
                    <a href="#gioi-thieu" class="nav-item-link px-2.5 py-1 rounded-md text-[12px] font-medium text-white/90 hover:bg-white/10">Giới thiệu</a>
                    <a href="#dich-vu" class="nav-item-link px-2.5 py-1 rounded-md text-[12px] font-medium text-white/90 hover:bg-white/10">Dịch vụ</a>
                    <a href="#bang-gia" class="nav-item-link px-2.5 py-1 rounded-md text-[12px] font-medium text-white/90 hover:bg-white/10">Bảng giá</a>
                    <a href="#tin-tuc" class="nav-item-link px-2.5 py-1 rounded-md text-[12px] font-medium text-white/90 hover:bg-white/10">Tin tức</a>
                    <a href="#lien-he" class="nav-item-link px-2.5 py-1 rounded-md text-[12px] font-medium text-white/90 hover:bg-white/10">Liên hệ</a>
                </div>
            </div>
        </nav>
    </header>

    <!-- ==================== NGĂN KÉO MENU DI ĐỘNG (MOBILE DRAWER) ==================== -->
    <div id="mobile-drawer-overlay" class="fixed inset-0 z-50 bg-slate-900/60 hidden transition-opacity">
        <div id="mobile-drawer" class="w-[82%] max-w-xs h-full bg-white shadow-2xl flex flex-col overflow-y-auto">
            <div class="p-4 border-b border-slate-200 flex items-center justify-between bg-brand-navy text-white">
                <div class="flex items-center gap-2">
                    <img
                        src="https://lh3.googleusercontent.com/d/1oKSP6Mgmhvld_sCvMV33NBoycXmE281n"
                        data-gdrive-id="1oKSP6Mgmhvld_sCvMV33NBoycXmE281n"
                        alt="Logo GARA OTO LY SÀI GÒN"
                        class="h-8 w-auto object-contain rounded bg-white p-0.5"
                        onerror="handleDriveImgError(this, 'LOGO')"
                    >
                    <span class="text-xs font-bold tracking-tight">GARA OTO LY SÀI GÒN</span>
                </div>
                <button id="mobile-menu-close" type="button" aria-label="Đóng menu" class="w-8 h-8 rounded-lg bg-white/10 flex items-center justify-center text-white">
                    <svg class="w-5 h-5" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24">
                        <path stroke-linecap="round" stroke-linejoin="round" d="M6 18L18 6M6 6l12 12"></path>
                    </svg>
                </button>
            </div>
            <div class="p-3 flex flex-col divide-y divide-slate-100 text-sm font-semibold text-slate-800">
                <a href="#trang-chu" onclick="closeMobileMenu()" class="py-3 px-2 hover:text-brand-red">Trang chủ</a>
                <a href="#gioi-thieu" onclick="closeMobileMenu()" class="py-3 px-2 hover:text-brand-red">Giới thiệu</a>
                <div class="py-2">
                    <button id="mobile-sub-toggle" type="button" class="w-full py-1.5 px-2 flex items-center justify-between hover:text-brand-red">
                        <span>Dịch vụ sửa chữa</span>
                        <svg id="mobile-sub-icon" class="w-4 h-4 transition-transform" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24">
                            <path stroke-linecap="round" stroke-linejoin="round" d="M19 9l-7 7-7-7"></path>
                        </svg>
                    </button>
                    <div id="mobile-sub-list" class="mt-1 pl-4 flex flex-col space-y-1 text-[13px] font-medium text-slate-600">
                        <a href="#dich-vu" onclick="closeMobileMenu(); openServiceModalById('bao-duong')" class="py-1.5 hover:text-brand-red">• Bảo dưỡng định kỳ</a>
                        <a href="#dich-vu" onclick="closeMobileMenu(); openServiceModalById('dong-co')" class="py-1.5 hover:text-brand-red">• Sửa chữa Động cơ – Hộp số</a>
                        <a href="#dich-vu" onclick="closeMobileMenu(); openServiceModalById('gam-lai-phanh')" class="py-1.5 hover:text-brand-red">• Hệ thống Gầm – Lái – Phanh</a>
                        <a href="#dich-vu" onclick="closeMobileMenu(); openServiceModalById('dien-lanh')" class="py-1.5 hover:text-brand-red">• Điện – Điện lạnh ô tô</a>
                        <a href="#dich-vu" onclick="closeMobileMenu(); openServiceModalById('cuu-ho')" class="py-1.5 hover:text-brand-red">• Cứu hộ ô tô 24/7</a>
                    </div>
                </div>
                <a href="#bang-gia" onclick="closeMobileMenu()" class="py-3 px-2 hover:text-brand-red">Bảng giá</a>
                <a href="#tin-tuc" onclick="closeMobileMenu()" class="py-3 px-2 hover:text-brand-red">Tin tức</a>
                <a href="#lien-he" onclick="closeMobileMenu()" class="py-3 px-2 hover:text-brand-red">Liên hệ</a>
            </div>
            <div class="mt-auto p-4 bg-brand-surface border-t border-slate-200 text-xs text-slate-600 space-y-1.5">
                <p class="font-bold text-brand-navy">256 Nguyễn Tất Thành, Hội An, Đà Nẵng</p>
                <p>Hotline 24/7: <a href="tel:0909002786" class="font-bold text-brand-red">0909.002.786</a></p>
                <p>Website: garaotoly.com</p>
            </div>
        </div>
    </div>

    <main id="trang-chu" class="w-full overflow-x-hidden">

        <!-- ==================== 2 ẢNH BANNER TỰ TRƯỢT CHUYÊN NGHIỆP ==================== -->
        <!-- Máy tính: tỷ lệ 1920 x 800 px | Điện thoại: tỷ lệ 300 x 250 px -->
        <!-- Chữ & nội dung nằm trọn trong vùng an toàn, cách xa viền ảnh, không bị thiếu chữ -->
        <section class="w-full pt-3 pb-4 md:pt-4 md:pb-6 bg-white">
            <div class="site-wrap">
                <div id="hero-slider" class="hero-slider-frame shadow-lg select-none">
                    <div id="hero-track" class="hero-track">

                        <!-- BANNER 1: Dịch vụ Sửa chữa & Bảo dưỡng Toàn diện -->
                        <div class="hero-slide">
                            <img
                                src="https://lh3.googleusercontent.com/d/1hi5PW23e5ipHBVt7x-HdzWtCBzMNBudP"
                                data-gdrive-id="1hi5PW23e5ipHBVt7x-HdzWtCBzMNBudP"
                                alt="GARA OTO LY SÀI GÒN - Bảo dưỡng & sửa chữa ô tô chuyên nghiệp tại Hội An"
                                class="absolute inset-0 w-full h-full object-cover object-center"
                                onerror="handleDriveImgError(this, 'GARA OTO LY SAI GON')"
                            >
                            <!-- Lớp phủ chuyển sắc đảm bảo chữ sắc nét trên cả mobile và desktop -->
                            <div class="absolute inset-0 bg-gradient-to-r from-brand-navy/92 via-brand-navy/75 to-brand-navy/35"></div>

                            <!-- Vùng nội dung an toàn cách xa 4 viền banner -->
                            <div class="relative z-10 w-full h-full flex items-center px-8 py-6 sm:px-14 sm:py-8 md:px-20 md:py-12 lg:px-28">
                                <div class="max-w-full md:max-w-2xl text-white">
                                    <p class="text-[11px] sm:text-xs md:text-sm font-semibold uppercase tracking-widest text-brand-gold mb-1.5 md:mb-3">
                                        GARA OTO LY SÀI GÒN • HỘI AN, ĐÀ NẴNG
                                    </p>
                                    <h1 class="text-base sm:text-xl md:text-4xl lg:text-5xl font-extrabold leading-snug md:leading-tight mb-2 md:mb-4">
                                        Chăm Sóc &amp; Sửa Chữa Ô Tô Chuẩn Chuyên Nghiệp
                                    </h1>
                                    <p class="text-[11px] sm:text-xs md:text-base text-slate-200 leading-relaxed mb-3 md:mb-6 max-w-xl">
                                        Bảo dưỡng định kỳ, đại tu động cơ - hộp số, gầm lái phanh và điện lạnh bằng thiết bị chẩn đoán hiện đại, báo giá minh bạch.
                                    </p>
                                    <div class="flex flex-wrap items-center gap-2 md:gap-3">
                                        <a href="#bao-gia-form" class="inline-flex items-center justify-center px-3.5 py-2 md:px-6 md:py-3 rounded-lg bg-brand-red hover:bg-brand-redDark text-white text-[11px] sm:text-xs md:text-sm font-bold shadow transition-colors">
                                            Đặt Lịch Báo Giá
                                        </a>
                                        <a href="#dich-vu" class="inline-flex items-center justify-center px-3.5 py-2 md:px-6 md:py-3 rounded-lg bg-white/15 hover:bg-white/25 border border-white/40 text-white text-[11px] sm:text-xs md:text-sm font-semibold transition-colors">
                                            Xem Dịch Vụ
                                        </a>
                                    </div>
                                </div>
                            </div>
                        </div>

                        <!-- BANNER 2: Cứu hộ ô tô 24/7 & Phụ tùng chính hãng -->
                        <div class="hero-slide">
                            <img
                                src="https://lh3.googleusercontent.com/d/1WUAT0rbUROmBcxHyhr-QktcwcqWL4pA3"
                                data-gdrive-id="1WUAT0rbUROmBcxHyhr-QktcwcqWL4pA3"
                                alt="Cứu hộ ô tô 24/7 Hội An - GARA OTO LY SÀI GÒN"
                                class="absolute inset-0 w-full h-full object-cover object-center"
                                onerror="handleDriveImgError(this, 'CUU HO OTO 24/7')"
                            >
                            <div class="absolute inset-0 bg-gradient-to-r from-brand-navy/92 via-brand-navy/75 to-brand-navy/35"></div>

                            <!-- Vùng nội dung an toàn cách xa 4 viền banner -->
                            <div class="relative z-10 w-full h-full flex items-center px-8 py-6 sm:px-14 sm:py-8 md:px-20 md:py-12 lg:px-28">
                                <div class="max-w-full md:max-w-2xl text-white">
                                    <p class="text-[11px] sm:text-xs md:text-sm font-semibold uppercase tracking-widest text-brand-gold mb-1.5 md:mb-3">
                                        HỖ TRỢ KHẨN CẤP 24/7 • 256 NGUYỄN TẤT THÀNH
                                    </p>
                                    <h2 class="text-base sm:text-xl md:text-4xl lg:text-5xl font-extrabold leading-snug md:leading-tight mb-2 md:mb-4">
                                        Cứu Hộ Ô Tô 24/7 Nhanh Chóng &amp; Phụ Tùng Chính Hãng
                                    </h2>
                                    <p class="text-[11px] sm:text-xs md:text-base text-slate-200 leading-relaxed mb-3 md:mb-6 max-w-xl">
                                        Kích bình ắc quy, thay lốp dự phòng, cẩu kéo xe gặp sự cố có mặt kịp thời. Cam kết bảo hành chu đáo, phụ tùng rõ nguồn gốc.
                                    </p>
                                    <div class="flex flex-wrap items-center gap-2 md:gap-3">
                                        <a href="tel:0909002786" class="inline-flex items-center justify-center px-3.5 py-2 md:px-6 md:py-3 rounded-lg bg-brand-red hover:bg-brand-redDark text-white text-[11px] sm:text-xs md:text-sm font-bold shadow transition-colors">
                                            Hotline: 0909.002.786
                                        </a>
                                        <a href="#bang-gia" class="inline-flex items-center justify-center px-3.5 py-2 md:px-6 md:py-3 rounded-lg bg-white/15 hover:bg-white/25 border border-white/40 text-white text-[11px] sm:text-xs md:text-sm font-semibold transition-colors">
                                            Xem Bảng Giá
                                        </a>
                                    </div>
                                </div>
                            </div>
                        </div>

                    </div>

                    <!-- Nút chuyển ảnh trên máy tính (tách biệt hoàn toàn khỏi vùng chữ) -->
                    <button id="hero-prev" type="button" aria-label="Banner trước" class="hidden md:flex absolute left-4 top-1/2 -translate-y-1/2 z-20 w-10 h-10 rounded-full bg-black/35 hover:bg-brand-red text-white items-center justify-center transition-colors">
                        <svg class="w-5 h-5" fill="none" stroke="currentColor" stroke-width="2.4" viewBox="0 0 24 24">
                            <path stroke-linecap="round" stroke-linejoin="round" d="M15 19l-7-7 7-7"></path>
                        </svg>
                    </button>
                    <button id="hero-next" type="button" aria-label="Banner tiếp theo" class="hidden md:flex absolute right-4 top-1/2 -translate-y-1/2 z-20 w-10 h-10 rounded-full bg-black/35 hover:bg-brand-red text-white items-center justify-center transition-colors">
                        <svg class="w-5 h-5" fill="none" stroke="currentColor" stroke-width="2.4" viewBox="0 0 24 24">
                            <path stroke-linecap="round" stroke-linejoin="round" d="M9 5l7 7-7 7"></path>
                        </svg>
                    </button>

                    <!-- Chấm chỉ báo 2 slide gọn gàng sát đáy -->
                    <div class="absolute bottom-2.5 md:bottom-4 left-1/2 -translate-x-1/2 z-20 flex items-center gap-2">
                        <button type="button" onclick="goToSlide(0)" id="hero-dot-0" aria-label="Slide 1" class="w-6 h-1.5 rounded-full bg-brand-red transition-all"></button>
                        <button type="button" onclick="goToSlide(1)" id="hero-dot-1" aria-label="Slide 2" class="w-2.5 h-1.5 rounded-full bg-white/60 hover:bg-white transition-all"></button>
                    </div>
                </div>
            </div>
        </section>

        <!-- ==================== 4 CAM KẾT CỐT LÕI (PHONG CÁCH OTOBAOKHOA / FLATSOME) ==================== -->
        <section class="w-full py-4 md:py-6 bg-brand-surface border-y border-slate-200">
            <div class="site-wrap">
                <div class="grid grid-cols-2 lg:grid-cols-4 gap-3 md:gap-5">
                    <div class="bg-white rounded-xl p-3.5 md:p-5 border border-slate-200/80 flex items-start gap-3">
                        <div class="w-9 h-9 md:w-11 md:h-11 rounded-lg bg-brand-red/10 text-brand-red flex items-center justify-center shrink-0">
                            <svg class="w-5 h-5 md:w-6 md:h-6" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24">
                                <path stroke-linecap="round" stroke-linejoin="round" d="M12 8v4l3 3m6-3a9 9 0 11-18 0 9 9 0 0118 0z"></path>
                            </svg>
                        </div>
                        <div class="min-w-0">
                            <h3 class="text-xs sm:text-sm font-bold text-brand-navy">Cứu hộ 24/7</h3>
                            <p class="text-[11px] sm:text-xs text-slate-600 mt-0.5 leading-snug">Hỗ trợ nhanh chóng qua số 0909.002.786</p>
                        </div>
                    </div>

                    <div class="bg-white rounded-xl p-3.5 md:p-5 border border-slate-200/80 flex items-start gap-3">
                        <div class="w-9 h-9 md:w-11 md:h-11 rounded-lg bg-brand-navy/10 text-brand-navy flex items-center justify-center shrink-0">
                            <svg class="w-5 h-5 md:w-6 md:h-6" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24">
                                <path stroke-linecap="round" stroke-linejoin="round" d="M9 12l2 2 4-4m5.618-4.016A11.955 11.955 0 0112 2.944a11.955 11.955 0 01-8.618 3.04A12.02 12.02 0 003 9c0 5.591 3.824 10.29 9 11.622 5.176-1.332 9-6.03 9-11.622 0-1.042-.133-2.052-.382-3.016z"></path>
                            </svg>
                        </div>
                        <div class="min-w-0">
                            <h3 class="text-xs sm:text-sm font-bold text-brand-navy">Bảo hành chu đáo</h3>
                            <p class="text-[11px] sm:text-xs text-slate-600 mt-0.5 leading-snug">Phụ tùng chính hãng, nguồn gốc rõ ràng</p>
                        </div>
                    </div>

                    <div class="bg-white rounded-xl p-3.5 md:p-5 border border-slate-200/80 flex items-start gap-3">
                        <div class="w-9 h-9 md:w-11 md:h-11 rounded-lg bg-brand-red/10 text-brand-red flex items-center justify-center shrink-0">
                            <svg class="w-5 h-5 md:w-6 md:h-6" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24">
                                <path stroke-linecap="round" stroke-linejoin="round" d="M10.325 4.317c.426-1.756 2.924-1.756 3.35 0a1.724 1.724 0 002.573 1.066c1.543-.94 3.31.826 2.37 2.37a1.724 1.724 0 001.065 2.572c1.756.426 1.756 2.924 0 3.35a1.724 1.724 0 00-1.066 2.573c.94 1.543-.826 3.31-2.37 2.37a1.724 1.724 0 00-2.572 1.065c-.426 1.756-2.924 1.756-3.35 0a1.724 1.724 0 00-2.573-1.066c-1.543.94-3.31-.826-2.37-2.37a1.724 1.724 0 00-1.065-2.572c-1.756-.426-1.756-2.924 0-3.35a1.724 1.724 0 001.066-2.573c-.94-1.543.826-3.31 2.37-2.37.996.608 2.296.07 2.572-1.065z"></path>
                                <path stroke-linecap="round" stroke-linejoin="round" d="M15 12a3 3 0 11-6 0 3 3 0 016 0z"></path>
                            </svg>
                        </div>
                        <div class="min-w-0">
                            <h3 class="text-xs sm:text-sm font-bold text-brand-navy">Kỹ thuật viên giỏi</h3>
                            <p class="text-[11px] sm:text-xs text-slate-600 mt-0.5 leading-snug">Kinh nghiệm sửa chữa đa dạng dòng xe</p>
                        </div>
                    </div>

                    <div class="bg-white rounded-xl p-3.5 md:p-5 border border-slate-200/80 flex items-start gap-3">
                        <div class="w-9 h-9 md:w-11 md:h-11 rounded-lg bg-brand-navy/10 text-brand-navy flex items-center justify-center shrink-0">
                            <svg class="w-5 h-5 md:w-6 md:h-6" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24">
                                <path stroke-linecap="round" stroke-linejoin="round" d="M9 5H7a2 2 0 00-2 2v12a2 2 0 002 2h10a2 2 0 002-2V7a2 2 0 00-2-2h-2M9 5a2 2 0 002 2h2a2 2 0 002-2M9 5a2 2 0 012-2h2a2 2 0 012 2m-6 9l2 2 4-4"></path>
                            </svg>
                        </div>
                        <div class="min-w-0">
                            <h3 class="text-xs sm:text-sm font-bold text-brand-navy">Minh bạch giá cả</h3>
                            <p class="text-[11px] sm:text-xs text-slate-600 mt-0.5 leading-snug">Báo giá rõ ràng trước khi tiến hành</p>
                        </div>
                    </div>
                </div>
            </div>
        </section>

        <!-- ==================== PHẦN GIỚI THIỆU GARA ==================== -->
        <section id="gioi-thieu" class="w-full py-10 md:py-16 bg-white">
            <div class="site-wrap">
                <div class="grid grid-cols-1 lg:grid-cols-12 gap-6 md:gap-10 items-center">
                    <!-- Ảnh Gara thực tế -->
                    <div class="lg:col-span-6">
                        <div class="rounded-2xl overflow-hidden shadow-md border border-slate-200 aspect-[16/10] bg-slate-100">
                            <img
                                src="https://lh3.googleusercontent.com/d/1PERMBYKb_6R9_whNe22040EpF_K_VIQK"
                                data-gdrive-id="1PERMBYKb_6R9_whNe22040EpF_K_VIQK"
                                alt="Không gian xưởng GARA OTO LY SÀI GÒN tại 256 Nguyễn Tất Thành, Hội An"
                                class="w-full h-full object-cover"
                                onerror="handleDriveImgError(this, 'XƯỞNG GARA OTO LY SÀI GÒN')"
                            >
                        </div>
                    </div>

                    <!-- Nội dung Giới thiệu -->
                    <div class="lg:col-span-6 space-y-4">
                        <p class="text-xs font-bold uppercase tracking-widest text-brand-red">Về GARA OTO LY SÀI GÒN</p>
                        <h2 class="section-heading section-heading-left text-xl sm:text-2xl md:text-3xl font-extrabold text-brand-navy">
                            Địa Chỉ Sửa Chữa &amp; Bảo Dưỡng Ô Tô Tin Cậy Tại Hội An, Đà Nẵng
                        </h2>
                        <p class="text-sm md:text-[15px] text-slate-600 leading-relaxed">
                            Tọa lạc tại trục đường rộng rãi <strong>256 Nguyễn Tất Thành, Hội An, Đà Nẵng</strong>, <strong>GARA OTO LY SÀI GÒN</strong> là trung tâm sửa chữa, bảo dưỡng và cứu hộ ô tô chuyên nghiệp được đông đảo chủ xe tin tưởng lựa chọn.
                        </p>
                        <p class="text-sm md:text-[15px] text-slate-600 leading-relaxed">
                            Xưởng được đầu tư đầy đủ hệ thống cầu nâng chuyên dụng, máy chẩn đoán đọc lỗi hộp đen ECU, thiết bị bảo dưỡng điện lạnh và sử dụng dầu nhớt, phụ tùng chính hãng (hệ thống đối tác TotalEnergies). Chúng tôi cam kết kiểm tra đúng bệnh, báo đúng giá và bảo hành tận tâm cho từng hạng mục.
                        </p>

                        <div class="grid grid-cols-2 gap-3 pt-2">
                            <div class="p-3.5 rounded-xl bg-brand-surface border border-slate-200">
                                <p class="text-lg md:text-2xl font-extrabold text-brand-red">100%</p>
                                <p class="text-xs md:text-sm text-slate-600 font-medium">Phụ tùng &amp; dầu nhớt chính hãng</p>
                            </div>
                            <div class="p-3.5 rounded-xl bg-brand-surface border border-slate-200">
                                <p class="text-lg md:text-2xl font-extrabold text-brand-navy">24/7</p>
                                <p class="text-xs md:text-sm text-slate-600 font-medium">Sẵn sàng cứu hộ khẩn cấp</p>
                            </div>
                        </div>

                        <div class="pt-2 flex flex-wrap gap-3">
                            <a href="#bao-gia-form" class="px-5 py-2.5 rounded-lg bg-brand-red hover:bg-brand-redDark text-white text-sm font-bold transition-colors">
                                Đặt Lịch Kiểm Tra Xe
                            </a>
                            <a href="#lien-he" class="px-5 py-2.5 rounded-lg bg-brand-navy hover:bg-brand-navyLight text-white text-sm font-semibold transition-colors">
                                Xem Bản Đồ Gara
                            </a>
                        </div>
                    </div>
                </div>
            </div>
        </section>

        <!-- ==================== DỊCH VỤ SỬA CHỮA (2 CỘT TRÊN MOBILE, KHÔNG NHÃN DÁN, KHÔNG CẮT CHỮ) ==================== -->
        <section id="dich-vu" class="w-full py-10 md:py-16 bg-brand-surface border-t border-slate-200">
            <div class="site-wrap">
                <div class="text-center max-w-2xl mx-auto mb-8 md:mb-10">
                    <p class="text-xs font-bold uppercase tracking-widest text-brand-red mb-1.5">Dịch Vụ Chuyên Sâu</p>
                    <h2 class="section-heading text-xl sm:text-2xl md:text-3xl font-extrabold text-brand-navy">
                        Dịch Vụ Sửa Chữa &amp; Bảo Dưỡng Ô Tô
                    </h2>
                    <p class="text-xs sm:text-sm md:text-[15px] text-slate-600 mt-4">
                        Đầy đủ các hạng mục bảo dưỡng định kỳ, sửa chữa máy - gầm - điện lạnh và cứu hộ ô tô lưu động 24/7.
                    </p>
                </div>

                <!-- Lưới sản phẩm/dịch vụ: luôn chia 2 cột trên điện thoại, 3 cột trên máy tính -->
                <div id="services-grid" class="grid grid-cols-2 lg:grid-cols-3 gap-3 sm:gap-5 lg:gap-6">
                    <!-- Được render tự động từ dữ liệu JS để đồng bộ tìm kiếm & hộp thoại chi tiết -->
                </div>
            </div>
        </section>

        <!-- ==================== BẢNG GIÁ DỊCH VỤ THAM KHẢO ==================== -->
        <section id="bang-gia" class="w-full py-10 md:py-16 bg-white border-t border-slate-200">
            <div class="site-wrap">
                <div class="text-center max-w-2xl mx-auto mb-6 md:mb-8">
                    <p class="text-xs font-bold uppercase tracking-widest text-brand-red mb-1.5">Công Khai &amp; Minh Bạch</p>
                    <h2 class="section-heading text-xl sm:text-2xl md:text-3xl font-extrabold text-brand-navy">
                        Bảng Giá Dịch Vụ Tham Khảo
                    </h2>
                    <p class="text-xs sm:text-sm text-slate-600 mt-4">
                        Chi phí có thể điều chỉnh nhẹ tùy dòng xe (4 chỗ, 7 chỗ, bán tải, xe sang). Gara luôn báo giá chi tiết trước khi thực hiện.
                    </p>
                </div>

                <!-- Bộ lọc danh mục bảng giá -->
                <div class="flex flex-wrap items-center justify-center gap-2 mb-6">
                    <button type="button" onclick="filterPricing('all')" data-price-tab="all" class="price-tab px-3.5 py-2 rounded-lg text-xs sm:text-sm font-semibold bg-brand-navy text-white transition-colors">Tất cả hạng mục</button>
                    <button type="button" onclick="filterPricing('bao-duong')" data-price-tab="bao-duong" class="price-tab px-3.5 py-2 rounded-lg text-xs sm:text-sm font-semibold bg-slate-100 text-slate-700 hover:bg-slate-200 transition-colors">Bảo dưỡng định kỳ</button>
                    <button type="button" onclick="filterPricing('may-gam')" data-price-tab="may-gam" class="price-tab px-3.5 py-2 rounded-lg text-xs sm:text-sm font-semibold bg-slate-100 text-slate-700 hover:bg-slate-200 transition-colors">Động cơ &amp; Gầm phanh</button>
                    <button type="button" onclick="filterPricing('dien-cuu-ho')" data-price-tab="dien-cuu-ho" class="price-tab px-3.5 py-2 rounded-lg text-xs sm:text-sm font-semibold bg-slate-100 text-slate-700 hover:bg-slate-200 transition-colors">Điện lạnh &amp; Cứu hộ</button>
                </div>

                <!-- Bảng giá cuộn ngang an toàn trên màn hình hẹp -->
                <div class="w-full overflow-x-auto rounded-xl border border-slate-200 shadow-sm">
                    <table class="w-full text-left border-collapse min-w-[540px]">
                        <thead>
                            <tr class="bg-brand-navy text-white text-xs sm:text-sm">
                                <th class="py-3.5 px-4 font-bold">Hạng mục dịch vụ</th>
                                <th class="py-3.5 px-4 font-bold">Nội dung thực hiện</th>
                                <th class="py-3.5 px-4 font-bold text-right">Giá tham khảo</th>
                                <th class="py-3.5 px-4 font-bold text-center w-32">Đặt lịch</th>
                            </tr>
                        </thead>
                        <tbody id="pricing-table-body" class="divide-y divide-slate-200 text-xs sm:text-sm bg-white">
                            <!-- Render từ JS -->
                        </tbody>
                    </table>
                </div>
            </div>
        </section>

        <!-- ==================== HÌNH ẢNH THỰC TẾ TẠI GARA (9 ẢNH THỰC TẾ) ==================== -->
        <section id="hinh-anh-gara" class="w-full py-10 md:py-16 bg-brand-surface border-t border-slate-200">
            <div class="site-wrap">
                <div class="text-center max-w-2xl mx-auto mb-8">
                    <p class="text-xs font-bold uppercase tracking-widest text-brand-red mb-1.5">Hoạt Động Xưởng Sửa Chữa</p>
                    <h2 class="section-heading text-xl sm:text-2xl md:text-3xl font-extrabold text-brand-navy">
                        Hình Ảnh Thực Tế Tại Gara
                    </h2>
                    <p class="text-xs sm:text-sm text-slate-600 mt-4">
                        Ghi nhận trực tiếp quy trình tiếp nhận, bảo dưỡng và sửa chữa xe của khách hàng tại GARA OTO LY SÀI GÒN.
                    </p>
                </div>

                <!-- Lưới 2 cột trên điện thoại, 3 cột trên máy tính -->
                <div id="gallery-grid" class="grid grid-cols-2 md:grid-cols-3 gap-2.5 sm:gap-4">
                    <!-- Render 9 ảnh thực tế tại gara từ JS -->
                </div>
            </div>
        </section>

        <!-- ==================== DANH MỤC CÁC BÀI VIẾT & TIN TỨC TRANG CHỦ ==================== -->
        <section id="tin-tuc" class="w-full py-10 md:py-16 bg-white border-t border-slate-200">
            <div class="site-wrap">
                <div class="text-center max-w-2xl mx-auto mb-6 md:mb-8">
                    <p class="text-xs font-bold uppercase tracking-widest text-brand-red mb-1.5">Cẩm Nang Ô Tô</p>
                    <h2 class="section-heading text-xl sm:text-2xl md:text-3xl font-extrabold text-brand-navy">
                        Danh Mục Bài Viết &amp; Tin Tức
                    </h2>
                </div>

                <!-- Thanh chọn danh mục bài viết gọn đẹp -->
                <div class="flex flex-wrap items-center justify-center gap-2 mb-7">
                    <button type="button" onclick="filterNews('all')" data-news-tab="all" class="news-tab px-3.5 py-1.5 rounded-lg text-xs sm:text-sm font-semibold bg-brand-red text-white transition-colors">Tất cả bài viết</button>
                    <button type="button" onclick="filterNews('bao-duong')" data-news-tab="bao-duong" class="news-tab px-3.5 py-1.5 rounded-lg text-xs sm:text-sm font-semibold bg-slate-100 text-slate-700 hover:bg-slate-200 transition-colors">Kinh nghiệm bảo dưỡng</button>
                    <button type="button" onclick="filterNews('ky-thuat')" data-news-tab="ky-thuat" class="news-tab px-3.5 py-1.5 rounded-lg text-xs sm:text-sm font-semibold bg-slate-100 text-slate-700 hover:bg-slate-200 transition-colors">Sửa chữa &amp; Kỹ thuật</button>
                    <button type="button" onclick="filterNews('cuu-ho')" data-news-tab="cuu-ho" class="news-tab px-3.5 py-1.5 rounded-lg text-xs sm:text-sm font-semibold bg-slate-100 text-slate-700 hover:bg-slate-200 transition-colors">An toàn &amp; Cứu hộ</button>
                </div>

                <!-- Lưới bài viết -->
                <div id="news-grid" class="grid grid-cols-1 md:grid-cols-3 gap-5 md:gap-6">
                    <!-- Render 3 bài viết với 3 ảnh tin tức từ JS -->
                </div>
            </div>
        </section>

        <!-- ==================== FORM YÊU CẦU & BÁO GIÁ TRANG CHỦ ==================== -->
        <section id="bao-gia-form" class="w-full py-10 md:py-16 bg-brand-navy text-white">
            <div class="site-wrap">
                <div class="grid grid-cols-1 lg:grid-cols-12 gap-8 items-center">
                    <!-- Cột thông tin hỗ trợ -->
                    <div class="lg:col-span-5 space-y-4">
                        <p class="text-xs font-bold uppercase tracking-widest text-brand-gold">Tư Vấn Kỹ Thuật Miễn Phí</p>
                        <h2 class="text-2xl sm:text-3xl font-extrabold leading-tight">
                            Gửi Yêu Cầu &amp; Nhận Báo Giá Nhanh
                        </h2>
                        <p class="text-sm text-slate-300 leading-relaxed">
                            Để lại thông tin dòng xe và tình trạng cần kiểm tra. Kỹ thuật viên <strong>GARA OTO LY SÀI GÒN</strong> sẽ liên hệ tư vấn phương án tối ưu và gửi báo giá chi tiết trong vòng 15 phút.
                        </p>

                        <div class="space-y-3 pt-2 text-sm">
                            <div class="flex items-start gap-3">
                                <span class="w-8 h-8 rounded-lg bg-white/10 flex items-center justify-center shrink-0 text-brand-gold">
                                    <svg class="w-4 h-4" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24">
                                        <path stroke-linecap="round" stroke-linejoin="round" d="M3 5a2 2 0 012-2h3.28a1 1 0 01.948.684l1.498 4.493a1 1 0 01-.502 1.21l-2.257 1.13a11.042 11.042 0 005.516 5.516l1.13-2.257a1 1 0 011.21-.502l4.493 1.498a1 1 0 01.684.949V19a2 2 0 01-2 2h-1C9.716 21 3 14.284 3 6V5z"></path>
                                    </svg>
                                </span>
                                <div>
                                    <p class="text-xs text-slate-400">Hotline / Zalo 24/7</p>
                                    <a href="tel:0909002786" class="font-bold text-base text-white hover:text-brand-gold">0909.002.786</a>
                                </div>
                            </div>
                            <div class="flex items-start gap-3">
                                <span class="w-8 h-8 rounded-lg bg-white/10 flex items-center justify-center shrink-0 text-brand-gold">
                                    <svg class="w-4 h-4" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24">
                                        <path stroke-linecap="round" stroke-linejoin="round" d="M17.657 16.657L13.414 20.9a1.998 1.998 0 01-2.827 0l-4.244-4.243a8 8 0 1111.314 0z"></path>
                                        <path stroke-linecap="round" stroke-linejoin="round" d="M15 11a3 3 0 11-6 0 3 3 0 016 0z"></path>
                                    </svg>
                                </span>
                                <div>
                                    <p class="text-xs text-slate-400">Địa chỉ xưởng</p>
                                    <p class="font-semibold text-white">256 Nguyễn Tất Thành, Hội An, Đà Nẵng</p>
                                </div>
                            </div>
                        </div>
                    </div>

                    <!-- Cột Form nhập liệu -->
                    <div class="lg:col-span-7">
                        <form id="quote-form" class="bg-white text-slate-800 rounded-2xl p-5 sm:p-7 shadow-xl space-y-4">
                            <div class="grid grid-cols-1 sm:grid-cols-2 gap-4">
                                <div>
                                    <label for="qf-name" class="block text-xs font-bold text-slate-700 mb-1.5">Họ và tên *</label>
                                    <input id="qf-name" type="text" required placeholder="Nhập họ tên của bạn" class="w-full h-11 px-3.5 text-sm rounded-lg border border-slate-300 focus:outline-none focus:border-brand-red focus:ring-2 focus:ring-brand-red/15">
                                </div>
                                <div>
                                    <label for="qf-phone" class="block text-xs font-bold text-slate-700 mb-1.5">Số điện thoại / Zalo *</label>
                                    <input id="qf-phone" type="tel" required placeholder="Ví dụ: 0909 002 786" class="w-full h-11 px-3.5 text-sm rounded-lg border border-slate-300 focus:outline-none focus:border-brand-red focus:ring-2 focus:ring-brand-red/15">
                                </div>
                            </div>

                            <div class="grid grid-cols-1 sm:grid-cols-2 gap-4">
                                <div>
                                    <label for="qf-car" class="block text-xs font-bold text-slate-700 mb-1.5">Dòng xe &amp; Đời xe</label>
                                    <input id="qf-car" type="text" placeholder="Ví dụ: Toyota Vios 2021, Mazda CX-5..." class="w-full h-11 px-3.5 text-sm rounded-lg border border-slate-300 focus:outline-none focus:border-brand-red focus:ring-2 focus:ring-brand-red/15">
                                </div>
                                <div>
                                    <label for="qf-service" class="block text-xs font-bold text-slate-700 mb-1.5">Dịch vụ quan tâm *</label>
                                    <select id="qf-service" required class="w-full h-11 px-3 text-sm rounded-lg border border-slate-300 bg-white focus:outline-none focus:border-brand-red focus:ring-2 focus:ring-brand-red/15">
                                        <option value="Bảo dưỡng định kỳ">Bảo dưỡng định kỳ (5.000 - 40.000km...)</option>
                                        <option value="Sửa chữa Động cơ – Hộp số">Sửa chữa Động cơ – Hộp số</option>
                                        <option value="Sửa chữa Hệ thống Gầm – Lái – Phanh">Sửa chữa Hệ thống Gầm – Lái – Phanh</option>
                                        <option value="Điện – Điện lạnh ô tô">Điện – Điện lạnh ô tô</option>
                                        <option value="Cứu hộ ô tô 24/7">Cứu hộ ô tô 24/7</option>
                                        <option value="Thay nhớt & Phụ tùng chính hãng">Thay nhớt &amp; Phụ tùng chính hãng</option>
                                        <option value="Tư vấn hạng mục khác">Tư vấn hạng mục khác</option>
                                    </select>
                                </div>
                            </div>

                            <div>
                                <label for="qf-note" class="block text-xs font-bold text-slate-700 mb-1.5">Mô tả tình trạng xe hoặc thời gian dự kiến ghé gara</label>
                                <textarea id="qf-note" rows="3" placeholder="Ví dụ: Xe đến kỳ thay nhớt 10.000km, điều hòa mát yếu, muốn ghé sáng mai..." class="w-full p-3.5 text-sm rounded-lg border border-slate-300 focus:outline-none focus:border-brand-red focus:ring-2 focus:ring-brand-red/15 resize-y"></textarea>
                            </div>

                            <div class="flex flex-col sm:flex-row sm:items-center justify-between gap-3 pt-1">
                                <p class="text-xs text-slate-500">Thông tin của quý khách được bảo mật tuyệt đối.</p>
                                <button type="submit" class="w-full sm:w-auto px-7 py-3 rounded-lg bg-brand-red hover:bg-brand-redDark text-white text-sm font-bold shadow transition-colors">
                                    Gửi Yêu Cầu Báo Giá
                                </button>
                            </div>
                        </form>
                    </div>
                </div>
            </div>
        </section>

        <!-- ==================== LIÊN HỆ: FANPAGE FACEBOOK & GOOGLE MAPS NGOÀI TRANG CHỦ ==================== -->
        <section id="lien-he" class="w-full py-10 md:py-16 bg-brand-surface border-t border-slate-200">
            <div class="site-wrap">
                <div class="text-center max-w-2xl mx-auto mb-8">
                    <p class="text-xs font-bold uppercase tracking-widest text-brand-red mb-1.5">Kết Nối Trực Tiếp</p>
                    <h2 class="section-heading text-xl sm:text-2xl md:text-3xl font-extrabold text-brand-navy">
                        Bản Đồ Gara &amp; Fanpage Chính Thức
                    </h2>
                </div>

                <div class="grid grid-cols-1 lg:grid-cols-12 gap-6 items-stretch">
                    <!-- Cột Google Maps ra ngoài trang chủ -->
                    <div class="lg:col-span-7 bg-white rounded-2xl border border-slate-200 shadow-sm overflow-hidden flex flex-col">
                        <div class="p-4 sm:p-5 border-b border-slate-100 flex flex-wrap items-center justify-between gap-3">
                            <div>
                                <h3 class="text-base font-bold text-brand-navy">Bản Đồ Google Maps - GARA OTO LY SÀI GÒN</h3>
                                <p class="text-xs sm:text-sm text-slate-600 mt-0.5">256 Nguyễn Tất Thành, Hội An, Đà Nẵng</p>
                            </div>
                            <a
                                href="https://share.google/PUCdMGxt6VKvXu2LI"
                                target="_blank"
                                rel="noopener noreferrer"
                                class="inline-flex items-center gap-1.5 px-3.5 py-2 rounded-lg bg-brand-red hover:bg-brand-redDark text-white text-xs font-bold transition-colors"
                            >
                                <svg class="w-4 h-4" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24">
                                    <path stroke-linecap="round" stroke-linejoin="round" d="M17.657 16.657L13.414 20.9a1.998 1.998 0 01-2.827 0l-4.244-4.243a8 8 0 1111.314 0z"></path>
                                    <path stroke-linecap="round" stroke-linejoin="round" d="M15 11a3 3 0 11-6 0 3 3 0 016 0z"></path>
                                </svg>
                                <span>Mở Chỉ Đường</span>
                            </a>
                        </div>
                        <div class="w-full flex-1 min-h-[320px] sm:min-h-[380px] bg-slate-100 relative">
                            <iframe
                                title="Bản đồ GARA OTO LY SÀI GÒN - 256 Nguyễn Tất Thành, Hội An"
                                src="https://maps.google.com/maps?q=GARA%20OTO%20LY%20S%C3%80I%20G%C3%92N%2C%20256%20Nguy%E1%BB%85n%20T%E1%BA%A5t%20Th%C3%A0nh%2C%20H%E1%BB%99i%20An&t=&z=16&ie=UTF8&iwloc=&output=embed"
                                class="w-full h-full min-h-[320px] sm:min-h-[380px] border-0"
                                loading="lazy"
                                referrerpolicy="no-referrer-when-downgrade"
                                allowfullscreen
                            ></iframe>
                        </div>
                    </div>

                    <!-- Cột Fanpage Facebook ra ngoài trang chủ -->
                    <div class="lg:col-span-5 bg-white rounded-2xl border border-slate-200 shadow-sm overflow-hidden flex flex-col">
                        <div class="p-4 sm:p-5 border-b border-slate-100 flex items-center justify-between gap-2">
                            <div class="flex items-center gap-2.5">
                                <span class="w-9 h-9 rounded-lg bg-[#1877F2] text-white flex items-center justify-center shrink-0">
                                    <svg class="w-5 h-5 fill-current" viewBox="0 0 24 24">
                                        <path d="M22 12c0-5.523-4.477-10-10-10S2 6.477 2 12c0 4.991 3.657 9.128 8.438 9.878v-6.987h-2.54V12h2.54V9.797c0-2.506 1.492-3.89 3.777-3.89 1.094 0 2.238.195 2.238.195v2.46h-1.26c-1.243 0-1.63.771-1.63 1.562V12h2.773l-.443 2.89h-2.33v6.988C18.343 21.128 22 16.991 22 12z"/>
                                    </svg>
                                </span>
                                <div>
                                    <h3 class="text-base font-bold text-brand-navy">Fanpage Facebook</h3>
                                    <p class="text-xs text-slate-500">fb.com/garaotolysaigon</p>
                                </div>
                            </div>
                            <a
                                href="https://www.facebook.com/garaotolysaigon/"
                                target="_blank"
                                rel="noopener noreferrer"
                                class="px-3 py-1.5 rounded-lg bg-[#1877F2] hover:bg-blue-700 text-white text-xs font-bold transition-colors"
                            >
                                Theo dõi
                            </a>
                        </div>

                        <!-- Khung nhúng Fanpage + giao diện hiển thị trực quan luôn hoạt động đẹp -->
                        <div class="p-4 flex-1 flex flex-col justify-between gap-4">
                            <!-- Thẻ nhận diện Fanpage với ảnh bìa gara thực tế & logo -->
                            <div class="rounded-xl overflow-hidden border border-slate-200 bg-slate-50">
                                <div class="relative h-36 sm:h-40 w-full overflow-hidden">
                                    <img
                                        src="https://lh3.googleusercontent.com/d/1hi5PW23e5ipHBVt7x-HdzWtCBzMNBudP"
                                        data-gdrive-id="1hi5PW23e5ipHBVt7x-HdzWtCBzMNBudP"
                                        alt="Ảnh bìa Fanpage GARA OTO LY SÀI GÒN"
                                        class="w-full h-full object-cover"
                                        onerror="handleDriveImgError(this, 'FANPAGE GARA OTO LY SAI GON')"
                                    >
                                    <div class="absolute inset-0 bg-gradient-to-t from-black/75 via-black/25 to-transparent"></div>
                                    <div class="absolute bottom-3 left-3 right-3 flex items-center gap-3">
                                        <img
                                            src="https://lh3.googleusercontent.com/d/1oKSP6Mgmhvld_sCvMV33NBoycXmE281n"
                                            data-gdrive-id="1oKSP6Mgmhvld_sCvMV33NBoycXmE281n"
                                            alt="Avatar Fanpage GARA OTO LY SÀI GÒN"
                                            class="w-12 h-12 rounded-lg bg-white p-1 object-contain shadow border border-white/80 shrink-0"
                                            onerror="handleDriveImgError(this, 'LOGO')"
                                        >
                                        <div class="text-white min-w-0">
                                            <p class="font-bold text-sm leading-tight truncate">GARA OTO LY SÀI GÒN</p>
                                            <p class="text-[11px] text-slate-200 truncate">Dịch vụ sửa chữa &amp; cứu hộ ô tô 24/7 Hội An</p>
                                        </div>
                                    </div>
                                </div>
                                <div class="p-3.5 text-xs text-slate-600 space-y-2 bg-white">
                                    <p>Cập nhật hình ảnh sửa chữa thực tế hằng ngày, mẹo bảo dưỡng xe và ưu đãi thay nhớt định kỳ trên Fanpage chính thức của gara.</p>
                                    <div class="flex flex-wrap gap-2 pt-1">
                                        <a href="https://www.facebook.com/garaotolysaigon/" target="_blank" rel="noopener noreferrer" class="flex-1 text-center py-2 px-3 rounded-lg bg-[#1877F2] hover:bg-blue-700 text-white font-bold transition-colors">
                                            Thích Trang Facebook
                                        </a>
                                        <a href="https://zalo.me/0909002786" target="_blank" rel="noopener noreferrer" class="flex-1 text-center py-2 px-3 rounded-lg bg-[#0068FF] hover:bg-blue-600 text-white font-bold transition-colors">
                                            Nhắn Tin Zalo
                                        </a>
                                    </div>
                                </div>
                            </div>

                            <!-- Plugin Facebook Page nhúng chính thức -->
                            <div class="w-full overflow-hidden rounded-xl border border-slate-200 bg-white flex justify-center">
                                <iframe
                                    title="Fanpage Facebook GARA OTO LY SÀI GÒN"
                                    src="https://www.facebook.com/plugins/page.php?href=https%3A%2F%2Fwww.facebook.com%2Fgaraotolysaigon%2F&tabs=&width=340&height=130&small_header=false&adapt_container_width=true&hide_cover=false&show_facepile=true"
                                    width="340"
                                    height="130"
                                    style="border:none;overflow:hidden;max-width:100%;"
                                    scrolling="no"
                                    frameborder="0"
                                    allowfullscreen="true"
                                    loading="lazy"
                                    allow="autoplay; clipboard-write; encrypted-media; picture-in-picture; web-share"
                                ></iframe>
                            </div>
                        </div>
                    </div>
                </div>
            </div>
        </section>
    </main>

    <!-- ==================== FOOTER CHUẨN FLATSOME ==================== -->
    <footer class="w-full bg-brand-navy text-slate-300 border-t border-white/10">
        <div class="site-wrap py-10 md:py-12">
            <div class="grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-4 gap-8">
                <!-- Cột 1: Thông tin Gara -->
                <div class="space-y-3.5">
                    <div class="flex items-center gap-2.5">
                        <img
                            src="https://lh3.googleusercontent.com/d/1oKSP6Mgmhvld_sCvMV33NBoycXmE281n"
                            data-gdrive-id="1oKSP6Mgmhvld_sCvMV33NBoycXmE281n"
                            alt="Logo GARA OTO LY SÀI GÒN"
                            class="h-10 w-auto object-contain rounded-lg bg-white p-1"
                            onerror="handleDriveImgError(this, 'LOGO')"
                        >
                        <span class="text-sm font-extrabold text-white">GARA OTO LY SÀI GÒN</span>
                    </div>
                    <p class="text-xs sm:text-sm leading-relaxed text-slate-300">
                        Chuyên bảo dưỡng định kỳ, sửa chữa động cơ - hộp số, hệ thống gầm - lái - phanh, điện lạnh ô tô và cứu hộ 24/7 uy tín tại Hội An, Đà Nẵng.
                    </p>
                </div>

                <!-- Cột 2: Dịch vụ chính -->
                <div>
                    <h4 class="text-sm font-bold text-white uppercase tracking-wider mb-3.5">Dịch Vụ Sửa Chữa</h4>
                    <ul class="space-y-2 text-xs sm:text-sm">
                        <li><a href="#dich-vu" onclick="openServiceModalById('bao-duong')" class="hover:text-brand-gold transition-colors">Bảo dưỡng định kỳ</a></li>
                        <li><a href="#dich-vu" onclick="openServiceModalById('dong-co')" class="hover:text-brand-gold transition-colors">Sửa chữa Động cơ – Hộp số</a></li>
                        <li><a href="#dich-vu" onclick="openServiceModalById('gam-lai-phanh')" class="hover:text-brand-gold transition-colors">Hệ thống Gầm – Lái – Phanh</a></li>
                        <li><a href="#dich-vu" onclick="openServiceModalById('dien-lanh')" class="hover:text-brand-gold transition-colors">Điện – Điện lạnh ô tô</a></li>
                        <li><a href="#dich-vu" onclick="openServiceModalById('cuu-ho')" class="hover:text-brand-gold transition-colors">Cứu hộ ô tô 24/7</a></li>
                    </ul>
                </div>

                <!-- Cột 3: Danh mục trang -->
                <div>
                    <h4 class="text-sm font-bold text-white uppercase tracking-wider mb-3.5">Danh Mục Trang</h4>
                    <ul class="space-y-2 text-xs sm:text-sm">
                        <li><a href="#trang-chu" class="hover:text-brand-gold transition-colors">Trang chủ</a></li>
                        <li><a href="#gioi-thieu" class="hover:text-brand-gold transition-colors">Giới thiệu</a></li>
                        <li><a href="#bang-gia" class="hover:text-brand-gold transition-colors">Bảng giá dịch vụ</a></li>
                        <li><a href="#tin-tuc" class="hover:text-brand-gold transition-colors">Tin tức &amp; Cẩm nang</a></li>
                        <li><a href="#bao-gia-form" class="hover:text-brand-gold transition-colors">Yêu cầu báo giá</a></li>
                    </ul>
                </div>

                <!-- Cột 4: Thông tin liên hệ -->
                <div>
                    <h4 class="text-sm font-bold text-white uppercase tracking-wider mb-3.5">Thông Tin Liên Hệ</h4>
                    <ul class="space-y-2.5 text-xs sm:text-sm">
                        <li><strong>Địa chỉ:</strong> 256 Nguyễn Tất Thành, Hội An, Đà Nẵng</li>
                        <li><strong>Hotline / Zalo:</strong> <a href="tel:0909002786" class="text-brand-gold font-bold hover:underline">0909.002.786</a></li>
                        <li><strong>Website:</strong> <a href="https://garaotoly.com" class="hover:text-white">garaotoly.com</a></li>
                        <li><strong>Giờ làm việc:</strong> 07:30 – 19:00 (Cứu hộ 24/7)</li>
                    </ul>
                </div>
            </div>
        </div>

        <!-- Bản quyền cuối trang (dành khoảng trống đáy trên mobile để thanh nút nổi không che chữ) -->
        <div class="w-full bg-slate-950/60 border-t border-white/10 py-4 pb-20 md:pb-4">
            <div class="site-wrap flex flex-col sm:flex-row items-center justify-between gap-2 text-xs text-slate-400">
                <p>© 2026 GARA OTO LY SÀI GÒN (garaotoly.com). Bảo lưu mọi quyền.</p>
                <p>256 Nguyễn Tất Thành, Hội An, Đà Nẵng • Hotline: 0909.002.786</p>
            </div>
        </div>
    </footer>

    <!-- ==================== CÁC NÚT LIÊN HỆ NỔI BẬT: ZALO, FACEBOOK, HOTLINE ==================== -->
    <!-- Hiển thị dạng cột gọn bên góc phải trên máy tính -->
    <div class="hidden md:flex fixed right-4 bottom-5 z-40 flex-col items-end gap-2.5">
        <a
            href="https://zalo.me/0909002786"
            target="_blank"
            rel="noopener noreferrer"
            aria-label="Chat Zalo 0909.002.786"
            class="group flex items-center gap-2 bg-[#0068FF] hover:bg-blue-700 text-white px-3.5 py-2.5 rounded-full shadow-lg transition-all hover:scale-105"
        >
            <span class="w-6 h-6 rounded-full bg-white text-[#0068FF] font-extrabold text-[11px] flex items-center justify-center">Zalo</span>
            <span class="text-xs font-bold pr-1">Chat Zalo</span>
        </a>

        <a
            href="https://www.facebook.com/garaotolysaigon/"
            target="_blank"
            rel="noopener noreferrer"
            aria-label="Fanpage Facebook GARA OTO LY SÀI GÒN"
            class="group flex items-center gap-2 bg-[#1877F2] hover:bg-blue-800 text-white px-3.5 py-2.5 rounded-full shadow-lg transition-all hover:scale-105"
        >
            <svg class="w-5 h-5 fill-current" viewBox="0 0 24 24">
                <path d="M22 12c0-5.523-4.477-10-10-10S2 6.477 2 12c0 4.991 3.657 9.128 8.438 9.878v-6.987h-2.54V12h2.54V9.797c0-2.506 1.492-3.89 3.777-3.89 1.094 0 2.238.195 2.238.195v2.46h-1.26c-1.243 0-1.63.771-1.63 1.562V12h2.773l-.443 2.89h-2.33v6.988C18.343 21.128 22 16.991 22 12z"/>
            </svg>
            <span class="text-xs font-bold pr-1">Facebook</span>
        </a>

        <a
            href="tel:0909002786"
            aria-label="Gọi Hotline 0909.002.786"
            class="pulse-hotline flex items-center gap-2 bg-brand-red hover:bg-brand-redDark text-white px-4 py-2.5 rounded-full shadow-xl transition-all hover:scale-105"
        >
            <svg class="w-5 h-5" fill="none" stroke="currentColor" stroke-width="2.2" viewBox="0 0 24 24">
                <path stroke-linecap="round" stroke-linejoin="round" d="M3 5a2 2 0 012-2h3.28a1 1 0 01.948.684l1.498 4.493a1 1 0 01-.502 1.21l-2.257 1.13a11.042 11.042 0 005.516 5.516l1.13-2.257a1 1 0 011.21-.502l4.493 1.498a1 1 0 01.684.949V19a2 2 0 01-2 2h-1C9.716 21 3 14.284 3 6V5z"></path>
            </svg>
            <span class="text-xs font-extrabold">0909.002.786</span>
        </a>
    </div>

    <!-- Thanh liên hệ nổi bật cố định dưới đáy trên Điện thoại (3 nút đều nhau, không tràn viền) -->
    <div class="md:hidden fixed bottom-0 left-0 right-0 z-40 bg-white border-t border-slate-200 shadow-[0_-4px_16px_rgba(0,0,0,0.08)] px-2 py-2">
        <div class="grid grid-cols-3 gap-2">
            <a href="https://zalo.me/0909002786" target="_blank" rel="noopener noreferrer" class="flex items-center justify-center gap-1.5 py-2.5 rounded-lg bg-[#0068FF] text-white text-xs font-bold">
                <span>Zalo</span>
            </a>
            <a href="https://www.facebook.com/garaotolysaigon/" target="_blank" rel="noopener noreferrer" class="flex items-center justify-center gap-1.5 py-2.5 rounded-lg bg-[#1877F2] text-white text-xs font-bold">
                <span>Facebook</span>
            </a>
            <a href="tel:0909002786" class="flex items-center justify-center gap-1.5 py-2.5 rounded-lg bg-brand-red text-white text-xs font-bold">
                <span>Hotline</span>
            </a>
        </div>
    </div>

    <!-- ==================== MODAL CHI TIẾT DỊCH VỤ / BÀI VIẾT / THÔNG BÁO ==================== -->
    <div id="info-modal" class="fixed inset-0 z-50 hidden bg-slate-900/70 p-3 sm:p-5 flex items-center justify-center overflow-y-auto">
        <div class="bg-white rounded-2xl w-full max-w-2xl max-h-[90vh] overflow-y-auto shadow-2xl relative">
            <button id="info-modal-close" type="button" aria-label="Đóng hộp thoại" class="sticky top-3 float-right mr-3 mt-3 z-10 w-9 h-9 rounded-full bg-slate-100 hover:bg-slate-200 text-slate-700 flex items-center justify-center">
                <svg class="w-5 h-5" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24">
                    <path stroke-linecap="round" stroke-linejoin="round" d="M6 18L18 6M6 6l12 12"></path>
                </svg>
            </button>
            <div id="info-modal-body" class="p-5 sm:p-7 clear-both"></div>
        </div>
    </div>

    <!-- ==================== LIGHTBOX XEM ẢNH THỰC TẾ PHÓNG TO ==================== -->
    <div id="lightbox-modal" class="fixed inset-0 z-50 hidden bg-black/90 p-3 sm:p-6 flex flex-col items-center justify-center">
        <button id="lightbox-close" type="button" aria-label="Đóng ảnh" class="absolute top-4 right-4 w-10 h-10 rounded-full bg-white/15 hover:bg-white/25 text-white flex items-center justify-center">
            <svg class="w-6 h-6" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24">
                <path stroke-linecap="round" stroke-linejoin="round" d="M6 18L18 6M6 6l12 12"></path>
            </svg>
        </button>
        <div class="relative w-full max-w-4xl flex items-center justify-center">
            <button id="lightbox-prev" type="button" aria-label="Ảnh trước" class="absolute left-1 sm:left-3 z-10 w-10 h-10 rounded-full bg-black/50 hover:bg-brand-red text-white flex items-center justify-center">
                <svg class="w-5 h-5" fill="none" stroke="currentColor" stroke-width="2.2" viewBox="0 0 24 24">
                    <path stroke-linecap="round" stroke-linejoin="round" d="M15 19l-7-7 7-7"></path>
                </svg>
            </button>
            <img id="lightbox-img" src="" alt="Ảnh thực tế tại GARA OTO LY SÀI GÒN" class="max-h-[78vh] max-w-full rounded-xl object-contain shadow-2xl">
            <button id="lightbox-next" type="button" aria-label="Ảnh tiếp theo" class="absolute right-1 sm:right-3 z-10 w-10 h-10 rounded-full bg-black/50 hover:bg-brand-red text-white flex items-center justify-center">
                <svg class="w-5 h-5" fill="none" stroke="currentColor" stroke-width="2.2" viewBox="0 0 24 24">
                    <path stroke-linecap="round" stroke-linejoin="round" d="M9 5l7 7-7 7"></path>
                </svg>
            </button>
        </div>
        <p id="lightbox-caption" class="text-white text-xs sm:text-sm font-medium mt-4 text-center px-4"></p>
    </div>

    <!-- ==================== JAVASCRIPT XỬ LÝ TƯƠNG TÁC & DỮ LIỆU ==================== -->
    <script>
        /* Hàm dự phòng tải ảnh Google Drive đa tầng để đảm bảo không bao giờ lỗi ảnh */
        function driveUrl(id) {
            return 'https://lh3.googleusercontent.com/d/' + id;
        }

        function handleDriveImgError(imgEl, fallbackText) {
            try {
                const id = imgEl.getAttribute('data-gdrive-id');
                const step = parseInt(imgEl.getAttribute('data-fallback-step') || '0', 10);
                if (id && step === 0) {
                    imgEl.setAttribute('data-fallback-step', '1');
                    imgEl.src = 'https://drive.google.com/thumbnail?id=' + id + '&sz=w1200';
                    return;
                }
                if (id && step === 1) {
                    imgEl.setAttribute('data-fallback-step', '2');
                    imgEl.src = 'https://drive.google.com/uc?export=view&id=' + id;
                    return;
                }
                imgEl.onerror = null;
                const label = encodeURIComponent(fallbackText || 'GARA OTO LY SAI GON');
                imgEl.src = 'https://placehold.co/800x600/0F223D/FFFFFF?text=' + label;
            } catch (err) {
                imgEl.onerror = null;
            }
        }

        /* ==================== DỮ LIỆU DỊCH VỤ SỬA CHỮA ==================== */
        const SERVICES_DATA = [
            {
                id: 'bao-duong',
                title: 'Bảo dưỡng định kỳ',
                shortDesc: 'Thay nhớt, lọc nhớt, lọc gió, bảo dưỡng theo cấp (5.000km, 10.000km, 40.000km...).',
                imgId: '1a3CRD0OD18IqYnifu1aszKoBytwDypd0',
                priceNote: 'Từ 450.000đ',
                details: [
                    'Thay dầu nhớt động cơ, lọc nhớt, lọc gió động cơ và lọc gió điều hòa chính hãng.',
                    'Thực hiện đầy đủ các cấp bảo dưỡng: 5.000km, 10.000km, 20.000km, 40.000km, 80.000km.',
                    'Kiểm tra tổng quát 19 hạng mục an toàn: phanh, lốp, ắc quy, nước làm mát, dầu trợ lực.',
                    'Nhắc lịch bảo dưỡng miễn phí và lưu hồ sơ lịch sử chăm sóc xe.'
                ]
            },
            {
                id: 'dong-co',
                title: 'Sửa chữa Động cơ – Hộp số',
                shortDesc: 'Đại tu máy, sửa chữa hộp số tự động/số sàn, xử lý chảy nhớt, máy yếu, hao xăng.',
                imgId: '1bwA_RtcsGJ0VgVWxRtSeAhQ0HHiUpQtX',
                priceNote: 'Kiểm tra & báo giá',
                details: [
                    'Đại tu động cơ xăng & dầu theo đúng thông số kỹ thuật nhà sản xuất.',
                    'Sửa chữa, bảo dưỡng hộp số tự động (AT/CVT/DCT) và hộp số sàn (MT).',
                    'Xử lý triệt để tình trạng chảy nhớt máy, động cơ kêu lạ, rung giật, máy yếu, hao xăng.',
                    'Vệ sinh kim phun, họng ga, buồng đốt giúp xe vận hành bốc và tiết kiệm nhiên liệu.'
                ]
            },
            {
                id: 'gam-lai-phanh',
                title: 'Sửa chữa Hệ thống Gầm – Lái – Phanh',
                shortDesc: 'Cân chỉnh thước lái, thay phuộc giảm xóc, bảo dưỡng hệ thống phanh (thắng), thay rô-tuyn.',
                imgId: '1AoLFE4393wmaqfoAvjz33WQyvPIuwKm0',
                priceNote: 'Từ 300.000đ',
                details: [
                    'Kiểm tra, phục hồi và cân chỉnh thước lái chính xác, xử lý vô lăng lệch hoặc rung.',
                    'Thay phuộc nhún giảm xóc, cao su càng A, rô-tuyn lái, rô-tuyn trụ giúp xe êm ái.',
                    'Bảo dưỡng 4 cụm phanh, thay má phanh, láng đĩa phanh và thay dầu phanh định kỳ.',
                    'Khắc phục tiếng kêu lục cục dưới gầm khi đi qua đường xấu hoặc gờ giảm tốc.'
                ]
            },
            {
                id: 'dien-lanh',
                title: 'Điện – Điện lạnh ô tô',
                shortDesc: 'Sửa chữa điều hòa (bơm gas, vệ sinh dàn lạnh), chẩn đoán lỗi bằng máy đọc lỗi chuyên dụng, sửa khởi động/máy phát.',
                imgId: '1O0lIIKE-xsv0omoPKIpISNm6YtLoQOOQ',
                priceNote: 'Từ 350.000đ',
                details: [
                    'Bảo dưỡng điều hòa ô tô: bơm gas lạnh chuẩn, vệ sinh dàn lạnh nội soi khử mùi.',
                    'Sửa chữa lốc lạnh, dàn nóng, van tiết lưu khi máy lạnh yếu hoặc không mát.',
                    'Chẩn đoán lỗi hệ thống điện tử và hộp đen ECU bằng máy đọc lỗi chuyên dụng.',
                    'Sửa chữa máy phát điện, củ đề khởi động, hệ thống đèn chiếu sáng và bình ắc quy.'
                ]
            },
            {
                id: 'cuu-ho',
                title: 'Cứu hộ ô tô 24/7',
                shortDesc: 'Kích bình ắc quy, thay lốp dự phòng, cẩu kéo xe gặp sự cố nhanh chóng tại Hội An & Đà Nẵng.',
                imgId: '1l8_Trlzl6Y02yqYKv9tCcwYt0gHNJ514',
                priceNote: 'Hỗ trợ 24/7',
                details: [
                    'Kích nổ bình ắc quy và thay mới ắc quy chính hãng tận nơi trong thời gian ngắn.',
                    'Vá lốp lưu động, hỗ trợ thay lốp dự phòng an toàn ngay trên đường.',
                    'Cẩu kéo, vận chuyển xe gặp sự cố tai nạn hoặc chết máy về xưởng bằng xe chuyên dụng.',
                    'Trực tổng đài cứu hộ 24/7 tất cả các ngày trong tuần: 0909.002.786.'
                ]
            },
            {
                id: 'phu-tung-nhot',
                title: 'Thay nhớt & Phụ tùng chính hãng',
                shortDesc: 'Cung cấp dầu nhớt chính hãng TotalEnergies, bình ắc quy, lọc dầu, bugi và phụ tùng thay thế chuẩn hãng.',
                imgId: '1PERMBYKb_6R9_whNe22040EpF_K_VIQK',
                priceNote: 'Giá niêm yết',
                details: [
                    'Điểm dịch vụ sử dụng dầu nhớt động cơ, dầu hộp số chính hãng TotalEnergies.',
                    'Cung cấp phụ tùng bảo dưỡng cho các dòng xe Toyota, Hyundai, Kia, Mazda, Ford, Honda, Mitsubishi...',
                    'Kiểm tra miễn phí mức dầu, nước làm mát, áp suất lốp và lỗi điện tử khi ghé xưởng.',
                    'Đảm bảo xuất xứ minh bạch cùng chính sách bảo hành rõ ràng.'
                ]
            }
        ];

        /* ==================== DỮ LIỆU BẢNG GIÁ ==================== */
        const PRICING_DATA = [
            { cat: 'bao-duong', name: 'Thay nhớt & lọc nhớt (cấp 5.000km)', desc: 'Thay dầu nhớt chính hãng, vệ sinh lọc gió, kiểm tra 19 hạng mục', price: 'Từ 550.000đ' },
            { cat: 'bao-duong', name: 'Bảo dưỡng cấp 10.000km – 20.000km', desc: 'Thay nhớt, lọc nhớt, vệ sinh phanh 4 bánh, đảo lốp, đọc lỗi ECU', price: 'Từ 1.200.000đ' },
            { cat: 'bao-duong', name: 'Bảo dưỡng lớn cấp 40.000km', desc: 'Thay nhớt máy, dầu phanh, nước làm mát, lọc gió, lọc nhiên liệu, bugi', price: 'Từ 2.800.000đ' },
            { cat: 'may-gam', name: 'Bảo dưỡng hệ thống phanh 4 bánh', desc: 'Vệ sinh cụm phanh, tra mỡ ắc phanh, kiểm tra bố thắng & dầu phanh', price: '300.000đ – 500.000đ' },
            { cat: 'may-gam', name: 'Cân chỉnh thước lái & kiểm tra gầm', desc: 'Kiểm tra rô-tuyn, cao su càng A, phuộc giảm xóc, căn chỉnh lái', price: '350.000đ – 600.000đ' },
            { cat: 'may-gam', name: 'Sửa chữa động cơ – hộp số', desc: 'Xử lý chảy nhớt, vệ sinh kim phun/buồng đốt, đại tu máy - hộp số', price: 'Kiểm tra báo giá' },
            { cat: 'dien-cuu-ho', name: 'Vệ sinh dàn lạnh & nạp gas điều hòa', desc: 'Nội soi làm sạch dàn lạnh, hút chân không, châm dầu và bơm gas lạnh', price: 'Từ 450.000đ' },
            { cat: 'dien-cuu-ho', name: 'Đọc lỗi ECU bằng máy chẩn đoán', desc: 'Quét toàn bộ hệ thống điện động cơ, ABS, túi khí, xóa lỗi cảnh báo', price: 'Miễn phí khi sửa' },
            { cat: 'dien-cuu-ho', name: 'Cứu hộ kích bình / thay lốp / kéo xe 24/7', desc: 'Có mặt nhanh tại khu vực Hội An, Điện Bàn, Đà Nẵng 24/7', price: 'Liên hệ 0909.002.786' }
        ];

        /* ==================== DỮ LIỆU 9 ẢNH THỰC TẾ TẠI GARA ==================== */
        const GALLERY_DATA = [
            { id: '1jExzF72wBtUtRnMLuPbChR_xIO2amiqy', caption: 'Tiếp nhận và kiểm tra kỹ thuật xe tại GARA OTO LY SÀI GÒN' },
            { id: '1RyKTw2bLOOM1PRi1lpLvlPdfRtk1Jiuu', caption: 'Bảo dưỡng định kỳ và kiểm tra khoang động cơ chuyên sâu' },
            { id: '19FKSSFk_7mhto7FhTzZSajWCLP2X7oby', caption: 'Kỹ thuật viên xử lý hệ thống gầm, lái và phanh trên cầu nâng' },
            { id: '1SjGfDH-v0IXOcqtUZmiOgF1A3neJyzUB', caption: 'Kiểm tra và sửa chữa hệ thống động cơ – hộp số ô tô' },
            { id: '1twsG_D9GTBmM1x14Wq3N2vERXXd2hX8r', caption: 'Bảo dưỡng hệ thống điện và điều hòa ô tô bằng thiết bị chuyên dụng' },
            { id: '1q8-x6lw-IF9oE4uXyyU8g-vIwEXFjcmY', caption: 'Thay thế phụ tùng chính hãng chuẩn thông số kỹ thuật' },
            { id: '1wp3WJ9iO4ufpA6A22OrlsJ5NgkX3elAr', caption: 'Hoạt động sửa chữa hằng ngày tại 256 Nguyễn Tất Thành, Hội An' },
            { id: '1ao5xVECmAkAeT1EviHnuARrHJY5Kq3AN', caption: 'Kiểm tra an toàn toàn diện trước khi bàn giao xe cho khách hàng' },
            { id: '1ExYuc2uQhI-YWtkyaXWa3-fpebEUr42Z', caption: 'Đội ngũ GARA OTO LY SÀI GÒN tận tâm chăm sóc từng chi tiết xe' }
        ];

        /* ==================== DỮ LIỆU BÀI VIẾT & TIN TỨC ==================== */
        const NEWS_DATA = [
            {
                id: 'news-1',
                cat: 'bao-duong',
                catLabel: 'Kinh nghiệm bảo dưỡng',
                date: '20/11/2026',
                imgId: '1Q-SrJKiINXm4dsXyn8XqGn3lCTm2h7O1',
                title: 'Các mốc bảo dưỡng ô tô định kỳ quan trọng chủ xe cần nhớ',
                excerpt: 'Thực hiện bảo dưỡng đúng mốc 5.000km, 10.000km và 40.000km giúp động cơ bền bỉ, tiết kiệm nhiên liệu và hạn chế hư hỏng nặng.',
                content: [
                    'Bảo dưỡng định kỳ là cách hiệu quả và tiết kiệm nhất để giữ chiếc ô tô luôn vận hành êm ái, an toàn trên mọi hành trình.',
                    'Ở mốc 5.000km (hoặc 6 tháng), chủ xe nên thay dầu nhớt động cơ, vệ sinh lọc gió và kiểm tra áp suất lốp, nước làm mát. Đến mốc 10.000km, cần thay kèm lọc nhớt và đảo lốp để lốp mòn đều.',
                    'Đặc biệt ở mốc bảo dưỡng lớn 40.000km, hệ thống lọc nhiên liệu, dầu phanh, bugi, dầu hộp số và hệ thống phanh gầm cần được kiểm tra thay mới toàn diện tại các gara uy tín như GARA OTO LY SÀI GÒN.'
                ]
            },
            {
                id: 'news-2',
                cat: 'ky-thuat',
                catLabel: 'Sửa chữa & Kỹ thuật',
                date: '08/11/2026',
                imgId: '1tGP-z_UF1Of5n-yrcZ8xQcMy8I0Dcii1',
                title: 'Dấu hiệu nhận biết hệ thống gầm, thước lái và phanh cần kiểm tra ngay',
                excerpt: 'Vô lăng rung lắc, xe nhao lái, phanh kêu rít hoặc gầm kêu lục cục là cảnh báo cần đưa xe vào xưởng kiểm tra sớm để đảm bảo an toàn.',
                content: [
                    'Hệ thống gầm, lái và phanh chịu tác động trực tiếp từ mặt đường và quyết định khả năng kiểm soát xe trong các tình huống khẩn cấp.',
                    'Nếu nhận thấy tiếng kêu lạ dưới gầm khi đi qua ổ gà, phanh đạp sâu mới ăn, vô lăng bị lệch hoặc lốp mòn không đều hai bên, rất có thể rô-tuyn, phuộc giảm xóc hoặc má phanh đã xuống cấp.',
                    'Quý khách nên ghé GARA OTO LY SÀI GÒN (256 Nguyễn Tất Thành, Hội An) để kỹ thuật viên nâng cầu kiểm tra miễn phí và cân chỉnh chính xác trước các chuyến đi xa.'
                ]
            },
            {
                id: 'news-3',
                cat: 'cuu-ho',
                catLabel: 'An toàn & Cứu hộ',
                date: '25/10/2026',
                imgId: '1xGMnyh1VJU2aUqWkzhdEE8DQ5VtI4weI',
                title: 'Cách xử lý nhanh khi ô tô hết bình ắc quy hoặc xịt lốp giữa đường',
                excerpt: 'Hướng dẫn các bước đảm bảo an toàn khi xe gặp sự cố đột xuất và số hotline cứu hộ ô tô 24/7 nhanh nhất tại Hội An – Đà Nẵng.',
                content: [
                    'Khi xe đột ngột báo lỗi, chết máy, hết bình ắc quy hoặc thủng lốp trên đường, điều đầu tiên tài xế cần làm là bật đèn cảnh báo nguy hiểm (Hazard) và đưa xe vào sát lề đường an toàn.',
                    'Không nên cố gắng khởi động liên tục nhiều lần nếu xe báo đèn nhiệt độ nước làm mát hoặc áp suất dầu động cơ để tránh gây hư hại nghiêm trọng cho máy.',
                    'Hãy gọi ngay Hotline Cứu hộ 24/7 của GARA OTO LY SÀI GÒN: 0909.002.786 để đội ngũ kỹ thuật viên có mặt hỗ trợ kích bình, thay lốp dự phòng hoặc cẩu kéo xe về xưởng an toàn.'
                ]
            }
        ];

        /* ==================== RENDER DỊCH VỤ (2 CỘT MOBILE, TÊN RÕ RÀNG KHÔNG TRÀN) ==================== */
        function renderServices() {
            const container = document.getElementById('services-grid');
            if (!container) return;

            container.innerHTML = SERVICES_DATA.map(function (srv) {
                return `
                    <article class="bg-white rounded-xl border border-slate-200 overflow-hidden shadow-sm hover:shadow-md transition-shadow flex flex-col">
                        <div class="w-full aspect-[4/3] bg-slate-100 overflow-hidden cursor-pointer" onclick="openServiceModalById('${srv.id}')">
                            <img
                                src="${driveUrl(srv.imgId)}"
                                data-gdrive-id="${srv.imgId}"
                                alt="${srv.title}"
                                loading="lazy"
                                class="w-full h-full object-cover hover:scale-105 transition-transform duration-300"
                                onerror="handleDriveImgError(this, '${srv.title.replace(/'/g, '')}')"
                            >
                        </div>
                        <div class="p-2.5 sm:p-4 md:p-5 flex-1 flex flex-col">
                            <h3 class="text-[13px] sm:text-base font-bold text-brand-navy leading-snug break-words mb-1.5 cursor-pointer hover:text-brand-red transition-colors" onclick="openServiceModalById('${srv.id}')">
                                ${srv.title}
                            </h3>
                            <p class="text-[11px] sm:text-[13px] text-slate-600 leading-relaxed mb-3 flex-1 break-words">
                                ${srv.shortDesc}
                            </p>
                            <div class="pt-2.5 border-t border-slate-100 flex items-center justify-between gap-1.5">
                                <span class="text-[11px] sm:text-xs font-bold text-brand-red">${srv.priceNote}</span>
                                <button
                                    type="button"
                                    onclick="openServiceModalById('${srv.id}')"
                                    class="px-2.5 py-1.5 sm:px-3.5 sm:py-1.5 rounded-lg bg-brand-navy hover:bg-brand-red text-white text-[11px] sm:text-xs font-semibold transition-colors shrink-0"
                                >
                                    Chi tiết
                                </button>
                            </div>
                        </div>
                    </article>
                `;
            }).join('');
        }

        /* ==================== RENDER BẢNG GIÁ ==================== */
        function renderPricing(filterCat) {
            const tbody = document.getElementById('pricing-table-body');
            if (!tbody) return;

            const rows = filterCat === 'all'
                ? PRICING_DATA
                : PRICING_DATA.filter(function (item) { return item.cat === filterCat; });

            tbody.innerHTML = rows.map(function (item) {
                return `
                    <tr class="hover:bg-slate-50 transition-colors">
                        <td class="py-3.5 px-4 font-bold text-brand-navy">${item.name}</td>
                        <td class="py-3.5 px-4 text-slate-600">${item.desc}</td>
                        <td class="py-3.5 px-4 text-right font-bold text-brand-red whitespace-nowrap">${item.price}</td>
                        <td class="py-3.5 px-4 text-center">
                            <button
                                type="button"
                                onclick="prefillQuote('${item.name.replace(/'/g, '')}')"
                                class="px-3 py-1.5 rounded-lg bg-brand-red/10 hover:bg-brand-red text-brand-red hover:text-white text-xs font-bold transition-colors whitespace-nowrap"
                            >
                                Báo giá
                            </button>
                        </td>
                    </tr>
                `;
            }).join('');
        }

        function filterPricing(cat) {
            document.querySelectorAll('.price-tab').forEach(function (btn) {
                const active = btn.getAttribute('data-price-tab') === cat;
                btn.className = active
                    ? 'price-tab px-3.5 py-2 rounded-lg text-xs sm:text-sm font-semibold bg-brand-navy text-white transition-colors'
                    : 'price-tab px-3.5 py-2 rounded-lg text-xs sm:text-sm font-semibold bg-slate-100 text-slate-700 hover:bg-slate-200 transition-colors';
            });
            renderPricing(cat);
        }

        /* ==================== RENDER 9 ẢNH THỰC TẾ TẠI GARA ==================== */
        function renderGallery() {
            const grid = document.getElementById('gallery-grid');
            if (!grid) return;

            grid.innerHTML = GALLERY_DATA.map(function (item, idx) {
                return `
                    <div
                        onclick="openLightbox(${idx})"
                        class="group relative aspect-[4/3] rounded-xl overflow-hidden bg-slate-200 border border-slate-200 cursor-pointer shadow-sm"
                    >
                        <img
                            src="${driveUrl(item.id)}"
                            data-gdrive-id="${item.id}"
                            alt="${item.caption}"
                            loading="lazy"
                            class="w-full h-full object-cover group-hover:scale-105 transition-transform duration-300"
                            onerror="handleDriveImgError(this, 'ANH THUC TE GARA')"
                        >
                        <div class="absolute inset-0 bg-brand-navy/0 group-hover:bg-brand-navy/30 transition-colors flex items-end">
                            <p class="w-full p-2.5 text-[11px] sm:text-xs text-white font-medium bg-gradient-to-t from-black/75 to-transparent opacity-0 group-hover:opacity-100 transition-opacity">
                                ${item.caption}
                            </p>
                        </div>
                    </div>
                `;
            }).join('');
        }

        /* ==================== RENDER TIN TỨC & DANH MỤC BÀI VIẾT ==================== */
        function renderNews(filterCat) {
            const grid = document.getElementById('news-grid');
            if (!grid) return;

            const list = filterCat === 'all'
                ? NEWS_DATA
                : NEWS_DATA.filter(function (n) { return n.cat === filterCat; });

            grid.innerHTML = list.map(function (post) {
                return `
                    <article class="bg-white rounded-xl border border-slate-200 overflow-hidden shadow-sm hover:shadow-md transition-shadow flex flex-col">
                        <div class="aspect-[16/10] w-full bg-slate-100 overflow-hidden cursor-pointer" onclick="openNewsModal('${post.id}')">
                            <img
                                src="${driveUrl(post.imgId)}"
                                data-gdrive-id="${post.imgId}"
                                alt="${post.title}"
                                loading="lazy"
                                class="w-full h-full object-cover hover:scale-105 transition-transform duration-300"
                                onerror="handleDriveImgError(this, 'TIN TUC GARA')"
                            >
                        </div>
                        <div class="p-4 sm:p-5 flex-1 flex flex-col">
                            <div class="flex items-center justify-between text-[11px] text-slate-500 font-medium mb-2">
                                <span class="text-brand-red font-semibold">${post.catLabel}</span>
                                <span>${post.date}</span>
                            </div>
                            <h3 class="text-sm sm:text-base font-bold text-brand-navy leading-snug mb-2 cursor-pointer hover:text-brand-red transition-colors" onclick="openNewsModal('${post.id}')">
                                ${post.title}
                            </h3>
                            <p class="text-xs sm:text-sm text-slate-600 leading-relaxed mb-4 flex-1">
                                ${post.excerpt}
                            </p>
                            <button
                                type="button"
                                onclick="openNewsModal('${post.id}')"
                                class="self-start text-xs sm:text-sm font-bold text-brand-red hover:text-brand-navy inline-flex items-center gap-1 transition-colors"
                            >
                                <span>Đọc chi tiết</span>
                                <svg class="w-4 h-4" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24">
                                    <path stroke-linecap="round" stroke-linejoin="round" d="M9 5l7 7-7 7"></path>
                                </svg>
                            </button>
                        </div>
                    </article>
                `;
            }).join('');
        }

        function filterNews(cat) {
            document.querySelectorAll('.news-tab').forEach(function (btn) {
                const active = btn.getAttribute('data-news-tab') === cat;
                btn.className = active
                    ? 'news-tab px-3.5 py-1.5 rounded-lg text-xs sm:text-sm font-semibold bg-brand-red text-white transition-colors'
                    : 'news-tab px-3.5 py-1.5 rounded-lg text-xs sm:text-sm font-semibold bg-slate-100 text-slate-700 hover:bg-slate-200 transition-colors';
            });
            renderNews(cat);
        }

        /* ==================== MODAL CHI TIẾT DỊCH VỤ & BÀI VIẾT ==================== */
        function openInfoModal(htmlContent) {
            const modal = document.getElementById('info-modal');
            const body = document.getElementById('info-modal-body');
            if (!modal || !body) return;
            body.innerHTML = htmlContent;
            modal.classList.remove('hidden');
            document.body.style.overflow = 'hidden';
        }

        function closeInfoModal() {
            const modal = document.getElementById('info-modal');
            if (!modal) return;
            modal.classList.add('hidden');
            document.body.style.overflow = '';
        }

        function openServiceModalById(id) {
            const srv = SERVICES_DATA.find(function (s) { return s.id === id; });
            if (!srv) return;

            const listHtml = srv.details.map(function (d) {
                return `<li class="flex items-start gap-2 text-sm text-slate-700"><span class="text-brand-red font-bold mt-0.5">✓</span><span>${d}</span></li>`;
            }).join('');

            openInfoModal(`
                <div class="space-y-4">
                    <div class="rounded-xl overflow-hidden aspect-[16/9] bg-slate-100">
                        <img src="${driveUrl(srv.imgId)}" data-gdrive-id="${srv.imgId}" alt="${srv.title}" class="w-full h-full object-cover" onerror="handleDriveImgError(this, '${srv.title.replace(/'/g, '')}')">
                    </div>
                    <div>
                        <p class="text-xs font-bold uppercase tracking-wider text-brand-red">Dịch vụ tại GARA OTO LY SÀI GÒN</p>
                        <h3 class="text-xl sm:text-2xl font-extrabold text-brand-navy mt-1">${srv.title}</h3>
                        <p class="text-sm text-slate-600 mt-2">${srv.shortDesc}</p>
                    </div>
                    <div class="bg-brand-surface rounded-xl p-4 border border-slate-200">
                        <p class="text-xs font-bold uppercase text-brand-navy mb-2.5">Hạng mục kỹ thuật thực hiện:</p>
                        <ul class="space-y-2">${listHtml}</ul>
                    </div>
                    <div class="flex flex-wrap items-center justify-between gap-3 pt-2">
                        <div>
                            <p class="text-xs text-slate-500">Chi phí tham khảo</p>
                            <p class="text-base font-extrabold text-brand-red">${srv.priceNote}</p>
                        </div>
                        <div class="flex flex-wrap gap-2">
                            <a href="tel:0909002786" class="px-4 py-2.5 rounded-lg bg-brand-navy hover:bg-brand-navyLight text-white text-xs sm:text-sm font-bold transition-colors">Gọi 0909.002.786</a>
                            <button type="button" onclick="closeInfoModal(); prefillQuote('${srv.title.replace(/'/g, '')}')" class="px-4 py-2.5 rounded-lg bg-brand-red hover:bg-brand-redDark text-white text-xs sm:text-sm font-bold transition-colors">Đặt lịch dịch vụ này</button>
                        </div>
                    </div>
                </div>
            `);
        }

        function openNewsModal(id) {
            const post = NEWS_DATA.find(function (p) { return p.id === id; });
            if (!post) return;

            const paras = post.content.map(function (p) {
                return `<p class="text-sm sm:text-[15px] text-slate-700 leading-relaxed">${p}</p>`;
            }).join('');

            openInfoModal(`
                <div class="space-y-4">
                    <div class="rounded-xl overflow-hidden aspect-[16/9] bg-slate-100">
                        <img src="${driveUrl(post.imgId)}" data-gdrive-id="${post.imgId}" alt="${post.title}" class="w-full h-full object-cover" onerror="handleDriveImgError(this, 'TIN TUC GARA')">
                    </div>
                    <div class="flex items-center gap-3 text-xs text-slate-500">
                        <span class="font-bold text-brand-red">${post.catLabel}</span>
                        <span>•</span>
                        <span>${post.date}</span>
                    </div>
                    <h3 class="text-xl sm:text-2xl font-extrabold text-brand-navy leading-snug">${post.title}</h3>
                    <div class="space-y-3">${paras}</div>
                    <div class="pt-4 border-t border-slate-200 flex flex-wrap items-center justify-between gap-3">
                        <span class="text-xs text-slate-500">GARA OTO LY SÀI GÒN • 256 Nguyễn Tất Thành, Hội An</span>
                        <button type="button" onclick="closeInfoModal(); prefillQuote('Tư vấn từ bài viết')" class="px-4 py-2 rounded-lg bg-brand-red hover:bg-brand-redDark text-white text-xs sm:text-sm font-bold">Đặt lịch kiểm tra xe</button>
                    </div>
                </div>
            `);
        }

        /* ==================== LIGHTBOX 9 ẢNH THỰC TẾ ==================== */
        let currentLightboxIndex = 0;

        function updateLightbox() {
            const item = GALLERY_DATA[currentLightboxIndex];
            const img = document.getElementById('lightbox-img');
            const cap = document.getElementById('lightbox-caption');
            if (!item || !img || !cap) return;
            img.removeAttribute('data-fallback-step');
            img.setAttribute('data-gdrive-id', item.id);
            img.src = driveUrl(item.id);
            img.onerror = function () { handleDriveImgError(img, 'ANH THUC TE GARA'); };
            cap.textContent = (currentLightboxIndex + 1) + ' / ' + GALLERY_DATA.length + ' — ' + item.caption;
        }

        function openLightbox(idx) {
            currentLightboxIndex = idx;
            updateLightbox();
            document.getElementById('lightbox-modal').classList.remove('hidden');
            document.body.style.overflow = 'hidden';
        }

        function closeLightbox() {
            document.getElementById('lightbox-modal').classList.add('hidden');
            document.body.style.overflow = '';
        }

        /* ==================== ĐIỀN NHANH FORM BÁO GIÁ ==================== */
        function prefillQuote(serviceName) {
            const sel = document.getElementById('qf-service');
            const note = document.getElementById('qf-note');
            if (sel) {
                let matched = false;
                for (let i = 0; i < sel.options.length; i++) {
                    if (sel.options[i].value.toLowerCase().indexOf(serviceName.toLowerCase()) !== -1) {
                        sel.selectedIndex = i;
                        matched = true;
                        break;
                    }
                }
                if (!matched && note) {
                    note.value = 'Yêu cầu báo giá dịch vụ: ' + serviceName;
                }
            }
            const formSection = document.getElementById('bao-gia-form');
            if (formSection) {
                formSection.scrollIntoView({ behavior: 'smooth', block: 'start' });
            }
        }

        /* ==================== SLIDER 2 BANNER TỰ TRƯỢT + VUỐT CẢM ỨNG ==================== */
        let currentSlide = 0;
        const totalSlides = 2;
        let sliderTimer = null;

        function goToSlide(idx) {
            currentSlide = (idx + totalSlides) % totalSlides;
            const track = document.getElementById('hero-track');
            if (track) {
                track.style.transform = 'translateX(-' + (currentSlide * 100) + '%)';
            }
            for (let i = 0; i < totalSlides; i++) {
                const dot = document.getElementById('hero-dot-' + i);
                if (dot) {
                    dot.className = i === currentSlide
                        ? 'w-6 h-1.5 rounded-full bg-brand-red transition-all'
                        : 'w-2.5 h-1.5 rounded-full bg-white/60 hover:bg-white transition-all';
                }
            }
        }

        function startSliderAuto() {
            stopSliderAuto();
            sliderTimer = setInterval(function () {
                goToSlide(currentSlide + 1);
            }, 5000);
        }

        function stopSliderAuto() {
            if (sliderTimer) {
                clearInterval(sliderTimer);
                sliderTimer = null;
            }
        }

        /* ==================== TÌM KIẾM NHANH TRÊN HEADER ==================== */
        function setupSearch() {
            const input = document.getElementById('header-search-input');
            const dropdown = document.getElementById('search-results-dropdown');
            const form = document.getElementById('header-search-form');
            if (!input || !dropdown) return;

            function performSearch() {
                const q = input.value.trim().toLowerCase();
                if (!q) {
                    dropdown.classList.add('hidden');
                    dropdown.innerHTML = '';
                    return;
                }

                const results = [];
                SERVICES_DATA.forEach(function (s) {
                    if (s.title.toLowerCase().includes(q) || s.shortDesc.toLowerCase().includes(q)) {
                        results.push({ type: 'Dịch vụ', title: s.title, action: "openServiceModalById('" + s.id + "')" });
                    }
                });
                PRICING_DATA.forEach(function (p) {
                    if (p.name.toLowerCase().includes(q) || p.desc.toLowerCase().includes(q)) {
                        results.push({ type: 'Bảng giá', title: p.name + ' (' + p.price + ')', action: "prefillQuote('" + p.name.replace(/'/g, '') + "')" });
                    }
                });
                NEWS_DATA.forEach(function (n) {
                    if (n.title.toLowerCase().includes(q) || n.excerpt.toLowerCase().includes(q)) {
                        results.push({ type: 'Bài viết', title: n.title, action: "openNewsModal('" + n.id + "')" });
                    }
                });

                if (results.length === 0) {
                    dropdown.innerHTML = '<div class="p-3.5 text-xs text-slate-500 text-center">Không tìm thấy kết quả phù hợp. Vui lòng gọi 0909.002.786 để được tư vấn trực tiếp.</div>';
                } else {
                    dropdown.innerHTML = results.slice(0, 6).map(function (r) {
                        return `
                            <button type="button" onclick="document.getElementById('search-results-dropdown').classList.add('hidden'); ${r.action}" class="w-full text-left px-3.5 py-2.5 hover:bg-brand-surface border-b border-slate-100 last:border-0 flex items-center justify-between gap-2">
                                <span class="text-xs sm:text-sm font-medium text-slate-800 line-clamp-1">${r.title}</span>
                                <span class="text-[10px] font-bold text-brand-red shrink-0 uppercase">${r.type}</span>
                            </button>
                        `;
                    }).join('');
                }
                dropdown.classList.remove('hidden');
            }

            input.addEventListener('input', performSearch);
            form.addEventListener('submit', function (e) {
                e.preventDefault();
                performSearch();
            });
            document.addEventListener('click', function (e) {
                if (!form.contains(e.target) && !dropdown.contains(e.target)) {
                    dropdown.classList.add('hidden');
                }
            });
        }

        /* ==================== MENU DI ĐỘNG ==================== */
        function openMobileMenu() {
            document.getElementById('mobile-drawer-overlay').classList.remove('hidden');
            document.body.style.overflow = 'hidden';
        }
        function closeMobileMenu() {
            document.getElementById('mobile-drawer-overlay').classList.add('hidden');
            document.body.style.overflow = '';
        }

        /* ==================== KHỞI TẠO TOÀN BỘ ỨNG DỤNG ==================== */
        document.addEventListener('DOMContentLoaded', function () {
            renderServices();
            renderPricing('all');
            renderGallery();
            renderNews('all');
            setupSearch();
            startSliderAuto();

            // Nút chuyển banner
            const prevBtn = document.getElementById('hero-prev');
            const nextBtn = document.getElementById('hero-next');
            const heroSlider = document.getElementById('hero-slider');

            if (prevBtn) prevBtn.addEventListener('click', function () { goToSlide(currentSlide - 1); startSliderAuto(); });
            if (nextBtn) nextBtn.addEventListener('click', function () { goToSlide(currentSlide + 1); startSliderAuto(); });

            // Hỗ trợ vuốt cảm ứng (Touch Swipe) cho 2 banner trên điện thoại
            let touchStartX = 0;
            if (heroSlider) {
                heroSlider.addEventListener('mouseenter', stopSliderAuto);
                heroSlider.addEventListener('mouseleave', startSliderAuto);
                heroSlider.addEventListener('touchstart', function (e) {
                    touchStartX = e.changedTouches[0].screenX;
                    stopSliderAuto();
                }, { passive: true });
                heroSlider.addEventListener('touchend', function (e) {
                    const diff = e.changedTouches[0].screenX - touchStartX;
                    if (Math.abs(diff) > 40) {
                        goToSlide(diff < 0 ? currentSlide + 1 : currentSlide - 1);
                    }
                    startSliderAuto();
                }, { passive: true });
            }

            // Menu mobile
            const mobToggle = document.getElementById('mobile-menu-toggle');
            const mobClose = document.getElementById('mobile-menu-close');
            const mobOverlay = document.getElementById('mobile-drawer-overlay');
            const subToggle = document.getElementById('mobile-sub-toggle');
            const subList = document.getElementById('mobile-sub-list');
            const subIcon = document.getElementById('mobile-sub-icon');

            if (mobToggle) mobToggle.addEventListener('click', openMobileMenu);
            if (mobClose) mobClose.addEventListener('click', closeMobileMenu);
            if (mobOverlay) {
                mobOverlay.addEventListener('click', function (e) {
                    if (e.target === mobOverlay) closeMobileMenu();
                });
            }
            if (subToggle && subList) {
                subToggle.addEventListener('click', function () {
                    subList.classList.toggle('hidden');
                    if (subIcon) subIcon.classList.toggle('rotate-180');
                });
            }

            // Modal & Lightbox controls
            const modalClose = document.getElementById('info-modal-close');
            const modalBg = document.getElementById('info-modal');
            if (modalClose) modalClose.addEventListener('click', closeInfoModal);
            if (modalBg) {
                modalBg.addEventListener('click', function (e) {
                    if (e.target === modalBg) closeInfoModal();
                });
            }

            const lbClose = document.getElementById('lightbox-close');
            const lbPrev = document.getElementById('lightbox-prev');
            const lbNext = document.getElementById('lightbox-next');
            const lbBg = document.getElementById('lightbox-modal');

            if (lbClose) lbClose.addEventListener('click', closeLightbox);
            if (lbPrev) lbPrev.addEventListener('click', function () {
                currentLightboxIndex = (currentLightboxIndex - 1 + GALLERY_DATA.length) % GALLERY_DATA.length;
                updateLightbox();
            });
            if (lbNext) lbNext.addEventListener('click', function () {
                currentLightboxIndex = (currentLightboxIndex + 1) % GALLERY_DATA.length;
                updateLightbox();
            });
            if (lbBg) {
                lbBg.addEventListener('click', function (e) {
                    if (e.target === lbBg) closeLightbox();
                });
            }

            // Phím ESC đóng hộp thoại
            document.addEventListener('keydown', function (e) {
                if (e.key === 'Escape') {
                    closeInfoModal();
                    closeLightbox();
                    closeMobileMenu();
                }
            });

            // Xử lý gửi Form Yêu cầu & Báo giá (không dùng alert)
            const quoteForm = document.getElementById('quote-form');
            if (quoteForm) {
                quoteForm.addEventListener('submit', function (e) {
                    e.preventDefault();
                    const name = document.getElementById('qf-name').value.trim();
                    const phone = document.getElementById('qf-phone').value.trim();
                    const car = document.getElementById('qf-car').value.trim() || 'Chưa cung cấp';
                    const service = document.getElementById('qf-service').value;

                    openInfoModal(`
                        <div class="text-center space-y-4 py-2">
                            <div class="w-14 h-14 mx-auto rounded-full bg-emerald-100 text-emerald-600 flex items-center justify-center">
                                <svg class="w-8 h-8" fill="none" stroke="currentColor" stroke-width="2.5" viewBox="0 0 24 24">
                                    <path stroke-linecap="round" stroke-linejoin="round" d="M5 13l4 4L19 7"></path>
                                </svg>
                            </div>
                            <h3 class="text-xl font-extrabold text-brand-navy">Đã Tiếp Nhận Yêu Cầu Báo Giá!</h3>
                            <p class="text-sm text-slate-600 max-w-md mx-auto">
                                Cảm ơn anh/chị <strong>${name}</strong>. Kỹ thuật viên <strong>GARA OTO LY SÀI GÒN</strong> sẽ liên hệ lại số <strong>${phone}</strong> trong ít phút tới.
                            </p>
                            <div class="bg-brand-surface rounded-xl p-4 text-left text-xs sm:text-sm space-y-1.5 border border-slate-200 max-w-md mx-auto">
                                <p><strong>Dịch vụ:</strong> ${service}</p>
                                <p><strong>Dòng xe:</strong> ${car}</p>
                                <p><strong>Địa chỉ gara:</strong> 256 Nguyễn Tất Thành, Hội An, Đà Nẵng</p>
                            </div>
                            <div class="flex flex-wrap justify-center gap-2.5 pt-2">
                                <a href="https://zalo.me/0909002786" target="_blank" rel="noopener noreferrer" class="px-5 py-2.5 rounded-lg bg-[#0068FF] text-white text-xs sm:text-sm font-bold">Nhắn Zalo Ngay</a>
                                <button type="button" onclick="closeInfoModal()" class="px-5 py-2.5 rounded-lg bg-brand-navy text-white text-xs sm:text-sm font-bold">Đóng lại</button>
                            </div>
                        </div>
                    `);
                    quoteForm.reset();
                });
            }
        });
    </script>
</body>
</html>
