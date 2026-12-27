<html lang="vi">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=5.0">
    <title>CÔNG TY TNHH MTV QUẢNG CÁO TRÚC LINH - Thi Công Bảng Hiệu Quảng Cáo Chuyên Nghiệp</title>
    <meta name="description" content="CÔNG TY TNHH MTV QUẢNG CÁO TRÚC LINH - Chuyên thiết kế, gia công, thi công bảng hiệu chữ nổi Mica, Inox, hộp đèn, LED ma trận, mặt dựng Alu tại Nam Trà My, TP Đà Nẵng. Hotline: 0977.737.199.">

    <!-- Ảnh Thumbnail (Logo) khi chia sẻ liên kết trang web lên Zalo, Facebook -->
    <meta property="og:type" content="website">
    <meta property="og:url" content="https://quangcaotruclinh.com/">
    <meta property="og:title" content="CÔNG TY TNHH MTV QUẢNG CÁO TRÚC LINH | quangcaotruclinh.com">
    <meta property="og:description" content="Thiết kế & Thi công bảng hiệu quảng cáo, chữ nổi Mica - Inox, hộp đèn, màn hình LED, ốp mặt dựng Alu trọn gói giá xưởng. Hotline: 0977.737.199.">
    <meta property="og:image" content="https://lh3.googleusercontent.com/d/148SSDwwTJHLbvr5I9VKsHR9HX9TCNxrO=w1200">
    <meta property="og:image:width" content="1200">
    <meta property="og:image:height" content="630">
    <meta name="twitter:card" content="summary_large_image">
    <meta name="twitter:title" content="CÔNG TY TNHH MTV QUẢNG CÁO TRÚC LINH">
    <meta name="twitter:description" content="Thi công bảng hiệu quảng cáo chuyên nghiệp tại Đà Nẵng - Hotline: 0977.737.199.">
    <meta name="twitter:image" content="https://lh3.googleusercontent.com/d/148SSDwwTJHLbvr5I9VKsHR9HX9TCNxrO=w1200">
    <link rel="icon" type="image/png" href="https://lh3.googleusercontent.com/d/148SSDwwTJHLbvr5I9VKsHR9HX9TCNxrO=w128">

    <!-- Font Inter hỗ trợ đầy đủ tiếng Việt -->
    <link rel="preconnect" href="https://fonts.googleapis.com">
    <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
    <link href="https://fonts.googleapis.com/css2?family=Inter:wght@400;500;600;700;800&display=swap" rel="stylesheet">

    <!-- Tailwind CSS CDN -->
    <script src="https://cdn.tailwindcss.com"></script>

    <!-- Font Awesome 6 cho biểu tượng gọn đẹp -->
    <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.5.1/css/all.min.css">

    <style>
        /* =========================================================
           BIẾN MÀU CHỦ ĐẠO THEO LOGO QUẢNG CÁO TRÚC LINH
           (Tự động tinh chỉnh theo tông màu chủ đạo của logo nếu trình duyệt cho phép,
            mặc định xanh ngọc trúc kết hợp vàng ánh kim sang trọng)
           ========================================================= */
        :root {
            --brand-primary: #0f6b47;
            --brand-primary-dark: #094d32;
            --brand-primary-light: #e7f4ee;
            --brand-accent: #d97706;
            --brand-sale: #c81e1e;
            --text-main: #222222;
            --text-muted: #666666;
            --border-light: #e5e7eb;
        }

        /* Chống tràn viền ngang và lệch trang trên mọi thiết bị */
        *, *::before, *::after {
            box-sizing: border-box;
        }

        html, body {
            margin: 0;
            padding: 0;
            width: 100%;
            max-width: 100%;
            overflow-x: hidden;
            font-family: 'Inter', -apple-system, BlinkMacSystemFont, sans-serif;
            color: var(--text-main);
            background-color: #ffffff;
            scroll-behavior: smooth;
        }

        /* Khung chuẩn 98% màn hình trên máy tính, đầy đủ gọn gàng trên điện thoại */
        .flatsome-container {
            width: 100%;
            margin-left: auto;
            margin-right: auto;
            padding-left: 12px;
            padding-right: 12px;
        }

        @media (min-width: 1024px) {
            .flatsome-container {
                width: 98%;
                max-width: 98%;
                padding-left: 16px;
                padding-right: 16px;
            }
        }

        /* Màu thương hiệu tái sử dụng */
        .bg-brand { background-color: var(--brand-primary); }
        .bg-brand-dark { background-color: var(--brand-primary-dark); }
        .bg-brand-light { background-color: var(--brand-primary-light); }
        .text-brand { color: var(--brand-primary); }
        .border-brand { border-color: var(--brand-primary); }
        .hover-bg-brand-dark:hover { background-color: var(--brand-primary-dark); }

        /* =========================================================
           TIÊU ĐỀ SECTION CHUẨN FLATSOME (Dễ dựng lại trên UX Builder)
           ========================================================= */
        .flatsome-section-title {
            position: relative;
            display: flex;
            align-items: center;
            justify-content: space-between;
            border-bottom: 2px solid #ececec;
            margin-bottom: 18px;
            padding-bottom: 8px;
        }

        .flatsome-section-title h2 {
            position: relative;
            font-size: 16px;
            font-weight: 700;
            text-transform: uppercase;
            color: var(--brand-primary);
            margin: 0;
            padding-bottom: 8px;
            margin-bottom: -10px;
            border-bottom: 2px solid var(--brand-primary);
        }

        @media (min-width: 768px) {
            .flatsome-section-title h2 {
                font-size: 19px;
            }
        }

        /* =========================================================
           MENU DANH MỤC 1 HÀNG CHUẨN FLATSOME TRÊN MÁY TÍNH
           Không bao giờ xuống dòng tên danh mục
           ========================================================= */
        .desktop-nav-list {
            display: flex;
            align-items: center;
            justify-content: center;
            flex-wrap: nowrap;
            gap: 4px;
            margin: 0;
            padding: 0;
            list-style: none;
        }

        @media (min-width: 1280px) {
            .desktop-nav-list {
                gap: 14px;
            }
        }

        .desktop-nav-item {
            position: relative;
            flex-shrink: 0;
        }

        .desktop-nav-link {
            display: inline-flex;
            align-items: center;
            gap: 4px;
            white-space: nowrap;
            font-size: 12px;
            font-weight: 600;
            letter-spacing: 0.01em;
            color: #ffffff;
            padding: 11px 8px;
            text-transform: uppercase;
            transition: background-color 0.2s ease, color 0.2s ease;
        }

        @media (min-width: 1200px) {
            .desktop-nav-link {
                font-size: 13px;
                padding: 12px 11px;
            }
        }

        .desktop-nav-link:hover,
        .desktop-nav-item:hover > .desktop-nav-link {
            background-color: rgba(255, 255, 255, 0.14);
            color: #fde68a;
        }

        /* Menu thả xuống (Dropdown) chuẩn Flatsome */
        .flatsome-dropdown {
            position: absolute;
            top: 100%;
            left: 0;
            min-width: 260px;
            background: #ffffff;
            border: 1px solid #e5e7eb;
            border-top: 3px solid var(--brand-accent);
            box-shadow: 0 12px 28px rgba(0, 0, 0, 0.12);
            border-radius: 0 0 8px 8px;
            opacity: 0;
            visibility: hidden;
            transform: translateY(6px);
            transition: all 0.2s ease;
            z-index: 60;
        }

        .desktop-nav-item:hover .flatsome-dropdown {
            opacity: 1;
            visibility: visible;
            transform: translateY(0);
        }

        .mega-dropdown {
            width: 680px;
            left: 50%;
            transform: translate(-50%, 6px);
        }

        .desktop-nav-item:hover .mega-dropdown {
            transform: translate(-50%, 0);
        }

        /* =========================================================
           HERO BANNER SLIDER TỶ LỆ CHUẨN:
           - Điện thoại: 300 x 250 px (tỷ lệ 6:5)
           - Máy tính: 1920 x 1000 px (tỷ lệ 48:25)
           Chữ nổi bật, cách xa viền, nằm gọn 100% trong banner
           ========================================================= */
        .hero-slider-viewport {
            position: relative;
            width: 100%;
            aspect-ratio: 300 / 250;
            overflow: hidden;
            border-radius: 10px;
            background-color: #0b2419;
        }

        @media (min-width: 768px) {
            .hero-slider-viewport {
                aspect-ratio: 1920 / 1000;
            }
        }

        .hero-slide {
            position: absolute;
            inset: 0;
            width: 100%;
            height: 100%;
            opacity: 0;
            pointer-events: none;
            transition: opacity 0.65s ease-in-out;
        }

        .hero-slide.is-active {
            opacity: 1;
            pointer-events: auto;
            z-index: 2;
        }

        /* Vùng an toàn giúp chữ luôn cách xa mép ảnh banner trên cả Mobile 300x250 & PC 1920x1000 */
        .hero-safe-box {
            position: relative;
            z-index: 10;
            width: 100%;
            height: 100%;
            display: flex;
            align-items: center;
            justify-content: space-between;
            padding: 24px 36px 34px 36px;
        }

        @media (min-width: 640px) {
            .hero-safe-box {
                padding: 36px 64px 44px 64px;
            }
        }

        @media (min-width: 1024px) {
            .hero-safe-box {
                padding: 64px 96px 76px 96px;
            }
        }

        @media (min-width: 1440px) {
            .hero-safe-box {
                padding: 84px 130px 92px 130px;
            }
        }

        .hero-text-shadow {
            text-shadow: 0 2px 14px rgba(0, 0, 0, 0.72);
        }

        /* =========================================================
           THẺ SẢN PHẨM CHUẨN FLATSOME
           - % giảm giá nằm góc trái bên trên
           - Tên sản phẩm chữ nhỏ, hiển thị trọn vẹn, không tràn viền
           ========================================================= */
        .flatsome-product-card {
            background: #ffffff;
            border: 1px solid #eeeeee;
            border-radius: 8px;
            overflow: hidden;
            display: flex;
            flex-direction: column;
            transition: box-shadow 0.25s ease, transform 0.25s ease, border-color 0.25s ease;
        }

        .flatsome-product-card:hover {
            box-shadow: 0 8px 22px rgba(0, 0, 0, 0.08);
            border-color: #d1d5db;
            transform: translateY(-2px);
        }

        .flatsome-badge-sale {
            position: absolute;
            top: 8px;
            left: 8px;
            z-index: 5;
            background-color: var(--brand-sale);
            color: #ffffff;
            font-size: 11px;
            font-weight: 700;
            line-height: 1;
            padding: 5px 7px;
            border-radius: 4px;
            box-shadow: 0 2px 6px rgba(200, 30, 30, 0.35);
        }

        .flatsome-product-title {
            font-size: 12.5px;
            line-height: 1.4;
            font-weight: 500;
            color: #222222;
            word-break: break-word;
            overflow-wrap: anywhere;
        }

        @media (min-width: 640px) {
            .flatsome-product-title {
                font-size: 13.5px;
            }
        }

        /* =========================================================
           NÚT LIÊN HỆ NỔI BẬT (ZALO, FACEBOOK, HOTLINE)
           Tương thích gọn gàng trên máy tính và điện thoại
           ========================================================= */
        .floating-contact-dock {
            position: fixed;
            right: 12px;
            bottom: 18px;
            z-index: 80;
            display: flex;
            flex-direction: column;
            gap: 10px;
            align-items: flex-end;
        }

        @media (min-width: 768px) {
            .floating-contact-dock {
                right: 18px;
                bottom: 24px;
                gap: 12px;
            }
        }

        .contact-pill-btn {
            display: inline-flex;
            align-items: center;
            gap: 8px;
            border-radius: 9999px;
            padding: 9px;
            color: #ffffff;
            font-weight: 600;
            font-size: 13px;
            box-shadow: 0 4px 14px rgba(0, 0, 0, 0.22);
            transition: transform 0.2s ease, box-shadow 0.2s ease;
            text-decoration: none;
        }

        @media (min-width: 768px) {
            .contact-pill-btn {
                padding: 8px 14px 8px 10px;
            }
        }

        .contact-pill-btn:hover {
            transform: translateY(-2px) scale(1.03);
            box-shadow: 0 8px 20px rgba(0, 0, 0, 0.28);
        }

        @keyframes pulseRing {
            0% { box-shadow: 0 0 0 0 rgba(220, 38, 38, 0.55); }
            70% { box-shadow: 0 0 0 12px rgba(220, 38, 38, 0); }
            100% { box-shadow: 0 0 0 0 rgba(220, 38, 38, 0); }
        }

        .hotline-pulse {
            animation: pulseRing 2s infinite;
        }

        /* Thanh cuộn ẩn gọn cho thanh danh mục nhanh trên mobile */
        .no-scrollbar::-webkit-scrollbar {
            display: none;
        }
        .no-scrollbar {
            -ms-overflow-style: none;
            scrollbar-width: none;
        }
    </style>
</head>

<body class="bg-white text-gray-800 antialiased">

    <!-- =========================================================
         HEADER CHUẨN FLATSOME 2 HÀNG
         Hàng trên: Logo gọn nhỏ, Thanh tìm kiếm, Giỏ hàng (KHÔNG có nút Gọi ngay)
         Hàng dưới: Thanh danh mục nằm gọn trên 1 hàng ngang
         ========================================================= -->
    <header id="site-header" class="sticky top-0 z-50 bg-white shadow-sm border-b border-gray-100">
        <!-- HÀNG TRÊN: Logo + Tìm kiếm + Giỏ hàng -->
        <div class="flatsome-container py-2 sm:py-2.5">
            <div class="flex items-center justify-between gap-2 sm:gap-4">
                <!-- Nút mở menu trên điện thoại + Logo gọn nhỏ -->
                <div class="flex items-center gap-2 shrink-0">
                    <button id="mobileMenuBtn" type="button" aria-label="Mở danh mục"
                        class="lg:hidden inline-flex items-center justify-center w-9 h-9 rounded-lg border border-gray-200 text-gray-700 hover:bg-gray-50 active:scale-95">
                        <i class="fa-solid fa-bars text-base"></i>
                    </button>

                    <a href="#trang-chu" class="flex items-center gap-2 shrink-0">
                        <img id="site-logo"
                            src="https://lh3.googleusercontent.com/d/148SSDwwTJHLbvr5I9VKsHR9HX9TCNxrO=w400"
                            onerror="this.onerror=null;this.src='https://drive.google.com/thumbnail?id=148SSDwwTJHLbvr5I9VKsHR9HX9TCNxrO&sz=w400';"
                            alt="Logo CÔNG TY TNHH MTV QUẢNG CÁO TRÚC LINH"
                            class="h-9 sm:h-11 w-auto max-w-[130px] sm:max-w-[165px] object-contain rounded">
                        <div class="hidden xl:block leading-tight">
                            <div class="text-[12px] font-extrabold text-brand uppercase tracking-tight">QUẢNG CÁO TRÚC LINH</div>
                            <div class="text-[10px] text-gray-500">quangcaotruclinh.com</div>
                        </div>
                    </a>
                </div>

                <!-- Thanh tìm kiếm sản phẩm ở giữa -->
                <div class="relative flex-1 max-w-xl mx-1 sm:mx-3">
                    <form id="headerSearchForm" class="flex items-center w-full">
                        <input id="headerSearchInput" type="search" autocomplete="off"
                            placeholder="Tìm bảng hiệu, chữ nổi, hộp đèn..."
                            class="w-full h-9 sm:h-10 pl-3 pr-10 text-xs sm:text-sm bg-gray-50 border border-gray-300 rounded-lg focus:outline-none focus:bg-white focus:border-emerald-700 transition">
                        <button type="submit" aria-label="Tìm kiếm"
                            class="absolute right-0 top-0 h-9 sm:h-10 w-9 sm:w-10 flex items-center justify-center bg-brand text-white rounded-r-lg hover-bg-brand-dark transition">
                            <i class="fa-solid fa-magnifying-glass text-xs sm:text-sm"></i>
                        </button>
                    </form>
                    <!-- Hộp gợi ý kết quả tìm kiếm trực tiếp -->
                    <div id="searchDropdown"
                        class="hidden absolute left-0 right-0 top-full mt-1 bg-white border border-gray-200 rounded-lg shadow-xl max-h-80 overflow-y-auto z-50">
                    </div>
                </div>

                <!-- Nút Giỏ hàng bên phải -->
                <div class="flex items-center shrink-0">
                    <button id="openCartBtn" type="button"
                        class="inline-flex items-center gap-1.5 sm:gap-2 px-2.5 sm:px-3.5 h-9 sm:h-10 rounded-lg border border-gray-200 bg-gray-50 hover:bg-emerald-50 hover:border-emerald-600 text-gray-800 transition">
                        <span class="relative inline-flex items-center justify-center">
                            <i class="fa-solid fa-cart-shopping text-brand text-sm sm:text-base"></i>
                            <span id="cartCountBadge"
                                class="absolute -top-2 -right-2.5 min-w-[18px] h-[18px] px-1 rounded-full bg-red-600 text-white text-[10px] font-bold flex items-center justify-center">0</span>
                        </span>
                        <span class="hidden sm:inline text-xs font-semibold text-gray-700">Giỏ hàng</span>
                    </button>
                </div>
            </div>
        </div>

        <!-- HÀNG DƯỚI (MÁY TÍNH): Thanh danh mục 1 hàng ngang gọn đẹp, không xuống dòng -->
        <nav aria-label="Danh mục chính" class="hidden lg:block bg-brand border-t border-white/10">
            <div class="flatsome-container">
                <ul class="desktop-nav-list">
                    <li class="desktop-nav-item">
                        <a href="#trang-chu" class="desktop-nav-link">TRANG CHỦ</a>
                    </li>
                    <li class="desktop-nav-item">
                        <a href="#gioi-thieu" class="desktop-nav-link">GIỚI THIỆU</a>
                    </li>

                    <!-- Dropdown DỊCH VỤ / LOẠI BẢNG HIỆU -->
                    <li class="desktop-nav-item">
                        <a href="#dich-vu" class="desktop-nav-link">
                            DỊCH VỤ / LOẠI BẢNG HIỆU
                            <i class="fa-solid fa-chevron-down text-[10px] opacity-80"></i>
                        </a>
                        <div class="flatsome-dropdown mega-dropdown p-4 text-gray-700">
                            <div class="grid grid-cols-2 gap-4 text-xs">
                                <div>
                                    <a href="#cat-chu-noi" class="block font-bold text-brand uppercase mb-1.5 hover:underline">Bảng hiệu chữ nổi</a>
                                    <ul class="space-y-1 text-gray-600 mb-3">
                                        <li><a href="#cat-chu-noi" class="hover:text-brand block">• Chữ nổi Mica (có đèn / không đèn)</a></li>
                                        <li><a href="#cat-chu-noi" class="hover:text-brand block">• Chữ nổi Inox (vàng gương, trắng xước, đồng...)</a></li>
                                        <li><a href="#cat-chu-noi" class="hover:text-brand block">• Chữ nổi Tôn sơn tĩnh điện</a></li>
                                        <li><a href="#cat-chu-noi" class="hover:text-brand block">• Chữ nổi Alu</a></li>
                                    </ul>

                                    <a href="#cat-hop-den" class="block font-bold text-brand uppercase mb-1.5 hover:underline">Bảng hiệu hộp đèn</a>
                                    <ul class="space-y-1 text-gray-600 mb-3">
                                        <li><a href="#cat-hop-den" class="hover:text-brand block">• Hộp đèn bạt Hiflex / bạt 3M</a></li>
                                        <li><a href="#cat-hop-den" class="hover:text-brand block">• Hộp đèn Mica hút nổi (tròn, vuông, elip)</a></li>
                                        <li><a href="#cat-hop-den" class="hover:text-brand block">• Hộp đèn siêu mỏng (tranh điện)</a></li>
                                        <li><a href="#cat-hop-den" class="hover:text-brand block">• Hộp đèn LED vẫy</a></li>
                                    </ul>

                                    <a href="#cat-led" class="block font-bold text-brand uppercase mb-1.5 hover:underline">Bảng hiệu đèn LED & Điện tử</a>
                                    <ul class="space-y-1 text-gray-600">
                                        <li><a href="#cat-led" class="hover:text-brand block">• Bảng hiệu LED ma trận (chạy chữ)</a></li>
                                        <li><a href="#cat-led" class="hover:text-brand block">• Đèn LED Neon Sign (uốn chữ nghệ thuật)</a></li>
                                        <li><a href="#cat-led" class="hover:text-brand block">• Màn hình LED quảng cáo</a></li>
                                    </ul>
                                </div>

                                <div>
                                    <a href="#cat-mat-dung" class="block font-bold text-brand uppercase mb-1.5 hover:underline">Mặt dựng & Trang trí nội ngoại thất</a>
                                    <ul class="space-y-1 text-gray-600 mb-3">
                                        <li><a href="#cat-mat-dung" class="hover:text-brand block">• Ốp mặt dựng Alu (Aluminium)</a></li>
                                        <li><a href="#cat-mat-dung" class="hover:text-brand block">• Vách ngăn CNC / Cắt khắc Laser</a></li>
                                        <li><a href="#cat-mat-dung" class="hover:text-brand block">• Tranh dán tường, decal kính văn phòng</a></li>
                                    </ul>

                                    <a href="#cat-nganh-nghe" class="block font-bold text-brand uppercase mb-1.5 hover:underline">Dịch vụ theo ngành nghề</a>
                                    <ul class="space-y-1 text-gray-600">
                                        <li><a href="#cat-nganh-nghe" class="hover:text-brand block">• Bảng hiệu Spa / Thẩm mỹ viện</a></li>
                                        <li><a href="#cat-nganh-nghe" class="hover:text-brand block">• Bảng hiệu Quán Cafe / Trà sữa / Nhà hàng</a></li>
                                        <li><a href="#cat-nganh-nghe" class="hover:text-brand block">• Bảng hiệu Shop thời trang / Showroom</a></li>
                                        <li><a href="#cat-nganh-nghe" class="hover:text-brand block">• Bảng hiệu Công ty / Văn phòng / Nhà xưởng</a></li>
                                    </ul>
                                </div>
                            </div>
                        </div>
                    </li>

                    <!-- Dropdown DỰ ÁN ĐÃ LÀM -->
                    <li class="desktop-nav-item">
                        <a href="#du-an" class="desktop-nav-link">
                            DỰ ÁN ĐÃ LÀM
                            <i class="fa-solid fa-chevron-down text-[10px] opacity-80"></i>
                        </a>
                        <div class="flatsome-dropdown p-2.5 text-xs text-gray-700">
                            <a href="#du-an" class="block px-3 py-2 rounded hover:bg-emerald-50 hover:text-brand font-medium">Bảng hiệu mặt tiền / Mặt dựng Alu</a>
                            <a href="#du-an" class="block px-3 py-2 rounded hover:bg-emerald-50 hover:text-brand font-medium">Hộp đèn / LED vẫy</a>
                            <a href="#du-an" class="block px-3 py-2 rounded hover:bg-emerald-50 hover:text-brand font-medium">Backdrop lễ tân / Văn phòng</a>
                            <a href="#du-an" class="block px-3 py-2 rounded hover:bg-emerald-50 hover:text-brand font-medium">Chữ nổi nghệ thuật / Neon Sign</a>
                        </div>
                    </li>

                    <li class="desktop-nav-item">
                        <a href="#bang-gia" class="desktop-nav-link">BẢNG GIÁ</a>
                    </li>
                    <li class="desktop-nav-item">
                        <a href="#tin-tuc" class="desktop-nav-link">TIN TỨC</a>
                    </li>
                    <li class="desktop-nav-item">
                        <a href="#lien-he" class="desktop-nav-link">LIÊN HỆ</a>
                    </li>
                </ul>
            </div>
        </nav>

        <!-- HÀNG DANH MỤC NHANH TRÊN ĐIỆN THOẠI (Gọn đẹp, cuộn mượt, không tràn trang) -->
        <div class="lg:hidden bg-brand text-white border-t border-white/10">
            <div class="flex items-center gap-1.5 overflow-x-auto no-scrollbar px-2.5 py-2">
                <a href="#trang-chu" class="shrink-0 whitespace-nowrap text-[11px] font-semibold px-2.5 py-1 rounded-full bg-white/15">TRANG CHỦ</a>
                <a href="#gioi-thieu" class="shrink-0 whitespace-nowrap text-[11px] font-semibold px-2.5 py-1 rounded-full bg-white/10">GIỚI THIỆU</a>
                <a href="#dich-vu" class="shrink-0 whitespace-nowrap text-[11px] font-semibold px-2.5 py-1 rounded-full bg-white/10">DỊCH VỤ / BẢNG HIỆU</a>
                <a href="#du-an" class="shrink-0 whitespace-nowrap text-[11px] font-semibold px-2.5 py-1 rounded-full bg-white/10">DỰ ÁN ĐÃ LÀM</a>
                <a href="#bang-gia" class="shrink-0 whitespace-nowrap text-[11px] font-semibold px-2.5 py-1 rounded-full bg-white/10">BẢNG GIÁ</a>
                <a href="#tin-tuc" class="shrink-0 whitespace-nowrap text-[11px] font-semibold px-2.5 py-1 rounded-full bg-white/10">TIN TỨC</a>
                <a href="#lien-he" class="shrink-0 whitespace-nowrap text-[11px] font-semibold px-2.5 py-1 rounded-full bg-white/10">LIÊN HỆ</a>
            </div>
        </div>
    </header>

    <!-- =========================================================
         MENU NGĂN KÉO TRÊN ĐIỆN THOẠI (MOBILE DRAWER)
         ========================================================= -->
    <div id="mobileDrawerOverlay" class="fixed inset-0 bg-black/50 z-[90] hidden"></div>
    <aside id="mobileDrawer"
        class="fixed top-0 left-0 bottom-0 w-[82%] max-w-[320px] bg-white z-[95] transform -translate-x-full transition-transform duration-300 flex flex-col shadow-2xl">
        <div class="flex items-center justify-between px-4 py-3 border-b border-gray-200 bg-brand text-white">
            <span class="text-xs font-bold uppercase tracking-wide">Danh Mục Trang Web</span>
            <button id="closeMobileDrawer" type="button" aria-label="Đóng menu"
                class="w-8 h-8 rounded-lg bg-white/15 flex items-center justify-center">
                <i class="fa-solid fa-xmark"></i>
            </button>
        </div>
        <div class="flex-1 overflow-y-auto p-3 space-y-1 text-sm">
            <a href="#trang-chu" class="mobile-nav-link block px-3 py-2.5 rounded-lg font-semibold text-gray-800 hover:bg-emerald-50">TRANG CHỦ</a>
            <a href="#gioi-thieu" class="mobile-nav-link block px-3 py-2.5 rounded-lg font-semibold text-gray-800 hover:bg-emerald-50">GIỚI THIỆU</a>

            <div class="border-t border-b border-gray-100 py-1.5">
                <a href="#dich-vu" class="mobile-nav-link block px-3 py-2 font-bold text-brand">DỊCH VỤ / LOẠI BẢNG HIỆU</a>
                <div class="pl-5 space-y-1 text-xs text-gray-600 pb-1">
                    <a href="#cat-chu-noi" class="mobile-nav-link block py-1.5 hover:text-brand">• Bảng hiệu chữ nổi</a>
                    <a href="#cat-hop-den" class="mobile-nav-link block py-1.5 hover:text-brand">• Bảng hiệu hộp đèn</a>
                    <a href="#cat-led" class="mobile-nav-link block py-1.5 hover:text-brand">• Bảng hiệu đèn LED & Điện tử</a>
                    <a href="#cat-mat-dung" class="mobile-nav-link block py-1.5 hover:text-brand">• Mặt dựng & Trang trí nội ngoại thất</a>
                    <a href="#cat-nganh-nghe" class="mobile-nav-link block py-1.5 hover:text-brand">• Dịch vụ theo ngành nghề</a>
                </div>
            </div>

            <a href="#du-an" class="mobile-nav-link block px-3 py-2.5 rounded-lg font-semibold text-gray-800 hover:bg-emerald-50">DỰ ÁN ĐÃ LÀM</a>
            <a href="#bang-gia" class="mobile-nav-link block px-3 py-2.5 rounded-lg font-semibold text-gray-800 hover:bg-emerald-50">BẢNG GIÁ</a>
            <a href="#tin-tuc" class="mobile-nav-link block px-3 py-2.5 rounded-lg font-semibold text-gray-800 hover:bg-emerald-50">TIN TỨC</a>
            <a href="#lien-he" class="mobile-nav-link block px-3 py-2.5 rounded-lg font-semibold text-gray-800 hover:bg-emerald-50">LIÊN HỆ</a>
        </div>
        <div class="p-3 bg-gray-50 border-t border-gray-200 text-xs text-gray-600">
            <div class="font-bold text-brand mb-0.5">QUẢNG CÁO TRÚC LINH</div>
            <div>Hotline: <strong class="text-red-600">0977.737.199</strong></div>
        </div>
    </aside>

    <!-- =========================================================
         NỘI DUNG CHÍNH TRANG CHỦ
         ========================================================= -->
    <main id="trang-chu" class="w-full">

        <!-- =====================================================
             SECTION 1: 2 BANNER TỰ TRƯỢT 3 GIÂY CHUYÊN NGHIỆP
             - Kích thước chuẩn tỷ lệ: PC 1920x1000 px | Mobile 300x250 px
             - Chữ nổi bật, cách xa viền ảnh, không bị thiếu chữ trên mọi màn hình
             ===================================================== -->
        <section class="flatsome-container pt-3 pb-4 sm:pt-4 sm:pb-6">
            <div id="heroSlider" class="hero-slider-viewport shadow-md select-none">

                <!-- SLIDE 1 -->
                <div class="hero-slide is-active">
                    <!-- Ảnh nền thực tế sản phẩm chữ nổi quảng cáo -->
                    <img src="https://lh3.googleusercontent.com/d/1eltuZPPzWU59Xlu4KUlzd0CXNowtyyut=w1600"
                        onerror="this.onerror=null;this.src='https://drive.google.com/thumbnail?id=1eltuZPPzWU59Xlu4KUlzd0CXNowtyyut&sz=w1600';"
                        alt="Thi công bảng hiệu chữ nổi Quảng Cáo Trúc Linh"
                        class="absolute inset-0 w-full h-full object-cover object-center">
                    <!-- Lớp phủ tối tương phản cao giúp chữ cực kỳ nổi bật -->
                    <div class="absolute inset-0 bg-gradient-to-r from-[#062b1d]/92 via-[#093d29]/80 to-[#062b1d]/55"></div>

                    <!-- Vùng nội dung an toàn cách xa 4 viền banner -->
                    <div class="hero-safe-box">
                        <div class="max-w-full md:max-w-[58%] text-white space-y-2 sm:space-y-3 lg:space-y-5">
                            <p class="text-[10px] sm:text-xs lg:text-sm font-bold uppercase tracking-widest text-amber-300 hero-text-shadow">
                                CÔNG TY TNHH MTV QUẢNG CÁO TRÚC LINH
                            </p>
                            <h1 class="text-[17px] leading-snug sm:text-3xl md:text-4xl lg:text-5xl xl:text-[56px] font-extrabold tracking-tight text-white hero-text-shadow">
                                THIẾT KẾ & THI CÔNG BẢNG HIỆU QUẢNG CÁO CHUYÊN NGHIỆP
                            </h1>
                            <p class="text-[11px] sm:text-sm md:text-base lg:text-lg text-emerald-50 leading-relaxed hero-text-shadow">
                                Chữ nổi Mica - Inox 304, Ốp mặt dựng Alu, Hộp đèn LED. Gia công trực tiếp tại xưởng, bền đẹp vượt trội, bảo hành dài lâu.
                            </p>
                            <div class="pt-1 sm:pt-2 flex flex-wrap items-center gap-2 sm:gap-3">
                                <a href="#form-bao-gia"
                                    class="inline-flex items-center gap-1.5 bg-amber-500 hover:bg-amber-600 text-gray-950 font-bold text-[11px] sm:text-sm lg:text-base px-3.5 py-2 sm:px-6 sm:py-3 rounded-lg shadow-lg transition">
                                    <i class="fa-solid fa-file-signature"></i>
                                    Nhận Báo Giá Ngay
                                </a>
                                <a href="#dich-vu"
                                    class="inline-flex items-center gap-1.5 bg-white/15 hover:bg-white/25 border border-white/50 text-white font-semibold text-[11px] sm:text-sm lg:text-base px-3.5 py-2 sm:px-6 sm:py-3 rounded-lg backdrop-blur-sm transition">
                                    Xem Dịch Vụ
                                </a>
                            </div>
                        </div>

                        <!-- Khung ảnh minh họa nổi bật bên phải trên màn hình máy tính -->
                        <div class="hidden md:flex flex-col items-end justify-center w-[36%]">
                            <div class="w-full max-w-[440px] rounded-xl overflow-hidden border-2 border-amber-300/60 shadow-2xl bg-black/30">
                                <img src="https://lh3.googleusercontent.com/d/1Q6V9g-FSJEQVV14hkUCmHU_WAIRrFzmy=w800"
                                    onerror="this.onerror=null;this.src='https://drive.google.com/thumbnail?id=1Q6V9g-FSJEQVV14hkUCmHU_WAIRrFzmy&sz=w800';"
                                    alt="Chữ nổi inox vàng đồng 304"
                                    class="w-full aspect-[4/3] object-cover">
                                <div class="bg-[#073624]/95 px-4 py-2.5 text-center text-xs lg:text-sm font-semibold text-amber-300">
                                    Gia Công Chuẩn Xác • Lắp Đặt Tận Nơi Toàn Đà Nẵng
                                </div>
                            </div>
                        </div>
                    </div>
                </div>

                <!-- SLIDE 2 -->
                <div class="hero-slide">
                    <!-- Ảnh nền thực tế màn hình LED & đèn Neon quảng cáo -->
                    <img src="https://lh3.googleusercontent.com/d/1USMMiH87hI6eHzomjhOg3mscwjYdpV3t=w1600"
                        onerror="this.onerror=null;this.src='https://drive.google.com/thumbnail?id=1USMMiH87hI6eHzomjhOg3mscwjYdpV3t&sz=w1600';"
                        alt="Hộp đèn LED, Màn hình LED, Mặt dựng Alu Quảng Cáo Trúc Linh"
                        class="absolute inset-0 w-full h-full object-cover object-center">
                    <div class="absolute inset-0 bg-gradient-to-r from-[#0b1f3a]/92 via-[#0f3443]/80 to-[#062b1d]/55"></div>

                    <!-- Vùng nội dung an toàn cách xa 4 viền banner -->
                    <div class="hero-safe-box">
                        <div class="max-w-full md:max-w-[58%] text-white space-y-2 sm:space-y-3 lg:space-y-5">
                            <p class="text-[10px] sm:text-xs lg:text-sm font-bold uppercase tracking-widest text-amber-300 hero-text-shadow">
                                GIẢI PHÁP NỔI BẬT THƯƠNG HIỆU 24/7
                            </p>
                            <h2 class="text-[17px] leading-snug sm:text-3xl md:text-4xl lg:text-5xl xl:text-[56px] font-extrabold tracking-tight text-white hero-text-shadow">
                                HỘP ĐÈN HÚT NỔI, LED MA TRẬN & MẶT DỰNG ALU
                            </h2>
                            <p class="text-[11px] sm:text-sm md:text-base lg:text-lg text-sky-50 leading-relaxed hero-text-shadow">
                                Trọn gói cho Spa, Quán Cafe, Shop Thời Trang, Showroom và Công Ty. Khảo sát thực tế miễn phí - Tiến độ nhanh chóng.
                            </p>
                            <div class="pt-1 sm:pt-2 flex flex-wrap items-center gap-2 sm:gap-3">
                                <a href="#du-an"
                                    class="inline-flex items-center gap-1.5 bg-amber-500 hover:bg-amber-600 text-gray-950 font-bold text-[11px] sm:text-sm lg:text-base px-3.5 py-2 sm:px-6 sm:py-3 rounded-lg shadow-lg transition">
                                    <i class="fa-solid fa-images"></i>
                                    Xem Dự Án Đã Làm
                                </a>
                                <a href="#bang-gia"
                                    class="inline-flex items-center gap-1.5 bg-white/15 hover:bg-white/25 border border-white/50 text-white font-semibold text-[11px] sm:text-sm lg:text-base px-3.5 py-2 sm:px-6 sm:py-3 rounded-lg backdrop-blur-sm transition">
                                    Xem Bảng Giá
                                </a>
                            </div>
                        </div>

                        <!-- Khung ảnh minh họa nổi bật bên phải trên màn hình máy tính -->
                        <div class="hidden md:flex flex-col items-end justify-center w-[36%]">
                            <div class="w-full max-w-[440px] rounded-xl overflow-hidden border-2 border-amber-300/60 shadow-2xl bg-black/30">
                                <img src="https://lh3.googleusercontent.com/d/1msNWGPQztOxk2t4fQT1_q1bUvFcmWx_z=w800"
                                    onerror="this.onerror=null;this.src='https://drive.google.com/thumbnail?id=1msNWGPQztOxk2t4fQT1_q1bUvFcmWx_z&sz=w800';"
                                    alt="Thi công đèn Neon Sign LED nghệ thuật"
                                    class="w-full aspect-[4/3] object-cover">
                                <div class="bg-[#0b273a]/95 px-4 py-2.5 text-center text-xs lg:text-sm font-semibold text-amber-300">
                                    Tư Vấn Thiết Kế Miễn Phí • Hotline: 0977.737.199
                                </div>
                            </div>
                        </div>
                    </div>
                </div>

                <!-- Nút điều hướng Trái / Phải sát mép an toàn -->
                <button id="heroPrevBtn" type="button" aria-label="Banner trước"
                    class="absolute left-1.5 sm:left-3 top-1/2 -translate-y-1/2 z-20 w-7 h-7 sm:w-10 sm:h-10 rounded-full bg-black/40 hover:bg-black/65 text-white flex items-center justify-center transition">
                    <i class="fa-solid fa-chevron-left text-xs sm:text-sm"></i>
                </button>
                <button id="heroNextBtn" type="button" aria-label="Banner kế tiếp"
                    class="absolute right-1.5 sm:right-3 top-1/2 -translate-y-1/2 z-20 w-7 h-7 sm:w-10 sm:h-10 rounded-full bg-black/40 hover:bg-black/65 text-white flex items-center justify-center transition">
                    <i class="fa-solid fa-chevron-right text-xs sm:text-sm"></i>
                </button>

                <!-- Dấu chấm chuyển slide ở giữa phía dưới -->
                <div class="absolute bottom-2.5 sm:bottom-4 left-1/2 -translate-x-1/2 z-20 flex items-center gap-2">
                    <button type="button" class="hero-dot w-6 h-2 rounded-full bg-amber-400 transition-all" data-slide="0" aria-label="Slide 1"></button>
                    <button type="button" class="hero-dot w-2.5 h-2 rounded-full bg-white/50 transition-all" data-slide="1" aria-label="Slide 2"></button>
                </div>
            </div>
        </section>

        <!-- =====================================================
             SECTION 2: GIỚI THIỆU NGẮN GỌN (CHUẨN FLATSOME 2 CỘT)
             ===================================================== -->
        <section id="gioi-thieu" class="py-6 sm:py-10 bg-gray-50 border-y border-gray-100">
            <div class="flatsome-container">
                <div class="flatsome-section-title">
                    <h2>GIỚI THIỆU QUẢNG CÁO TRÚC LINH</h2>
                    <span class="hidden sm:inline text-xs text-gray-500">MST: 4001327809</span>
                </div>

                <div class="grid grid-cols-1 lg:grid-cols-12 gap-5 items-center">
                    <div class="lg:col-span-7 space-y-3 text-sm text-gray-700 leading-relaxed">
                        <h3 class="text-base sm:text-xl font-bold text-gray-900">
                            CÔNG TY TNHH MTV QUẢNG CÁO TRÚC LINH – ĐỐI TÁC THI CÔNG BẢNG HIỆU ĐÁNG TIN CẬY
                        </h3>
                        <p>
                            Với xưởng sản xuất trực tiếp và đội ngũ kỹ thuật viên tay nghề cao tại <strong>Nam Trà My, TP Đà Nẵng</strong>, <strong>Quảng Cáo Trúc Linh</strong> chuyên tư vấn, thiết kế và thi công trọn gói các hạng mục: bảng hiệu chữ nổi Mica – Inox – Alu – Tôn sơn tĩnh điện, hộp đèn hút nổi, bảng đèn LED ma trận, Neon Sign nghệ thuật, ốp mặt dựng Alu và trang trí nội ngoại thất.
                        </p>
                        <div class="grid grid-cols-2 sm:grid-cols-4 gap-2.5 pt-1">
                            <div class="bg-white p-3 rounded-lg border border-gray-200 text-center">
                                <div class="text-brand font-extrabold text-base sm:text-lg">Giá Xưởng</div>
                                <div class="text-[11px] text-gray-500 mt-0.5">Không qua trung gian</div>
                            </div>
                            <div class="bg-white p-3 rounded-lg border border-gray-200 text-center">
                                <div class="text-brand font-extrabold text-base sm:text-lg">CNC & Laser</div>
                                <div class="text-[11px] text-gray-500 mt-0.5">Gia công sắc nét</div>
                            </div>
                            <div class="bg-white p-3 rounded-lg border border-gray-200 text-center">
                                <div class="text-brand font-extrabold text-base sm:text-lg">Đúng Tiến Độ</div>
                                <div class="text-[11px] text-gray-500 mt-0.5">Lắp đặt nhanh gọn</div>
                            </div>
                            <div class="bg-white p-3 rounded-lg border border-gray-200 text-center">
                                <div class="text-brand font-extrabold text-base sm:text-lg">Bảo Hành</div>
                                <div class="text-[11px] text-gray-500 mt-0.5">Hỗ trợ tận tâm</div>
                            </div>
                        </div>
                    </div>

                    <div class="lg:col-span-5">
                        <div class="rounded-lg overflow-hidden border border-gray-200 bg-white shadow-sm">
                            <img src="https://lh3.googleusercontent.com/d/1fP9zmgUXoK61CXrJ59WUcIhjqfBf77YN=w900"
                                onerror="this.onerror=null;this.src='https://drive.google.com/thumbnail?id=1fP9zmgUXoK61CXrJ59WUcIhjqfBf77YN&sz=w900';"
                                alt="Thi công bảng hiệu quảng cáo Trúc Linh"
                                class="w-full aspect-[16/10] object-cover">
                        </div>
                    </div>
                </div>
            </div>
        </section>

        <!-- =====================================================
             SECTION 3: DỊCH VỤ / LOẠI BẢNG HIỆU (18 SẢN PHẨM CHUẨN FLATSOME)
             - Chia 2 cột trên điện thoại, 4 cột trên máy tính
             - Tên sản phẩm chữ nhỏ chuẩn Flatsome, hiển thị đủ không cắt chữ
             - Giá gốc gạch ngang + giá khuyến mãi + % giảm giá góc trái trên
             - Không dùng nhãn dán rườm rà trên trang chủ
             ===================================================== -->
        <section id="dich-vu" class="py-7 sm:py-10 bg-white">
            <div class="flatsome-container">
                <!-- Thanh lọc danh mục nhỏ gọn trên trang chủ -->
                <div class="flex flex-wrap items-center justify-between gap-2 mb-6 pb-3 border-b border-gray-200">
                    <div>
                        <h2 class="text-base sm:text-xl font-extrabold text-brand uppercase">DỊCH VỤ / LOẠI BẢNG HIỆU</h2>
                        <p class="text-xs text-gray-500 mt-0.5">Chọn nhóm dịch vụ hoặc xem toàn bộ các mẫu bảng hiệu thi công thực tế</p>
                    </div>
                    <div id="categoryFilterBar" class="flex flex-wrap items-center gap-1.5">
                        <button type="button" data-filter="all"
                            class="cat-filter-btn px-3 py-1.5 rounded-lg text-[11px] sm:text-xs font-semibold bg-brand text-white transition">Tất cả</button>
                        <button type="button" data-filter="chu-noi"
                            class="cat-filter-btn px-3 py-1.5 rounded-lg text-[11px] sm:text-xs font-semibold bg-gray-100 text-gray-700 hover:bg-emerald-50 hover:text-brand transition">Bảng hiệu chữ nổi</button>
                        <button type="button" data-filter="hop-den"
                            class="cat-filter-btn px-3 py-1.5 rounded-lg text-[11px] sm:text-xs font-semibold bg-gray-100 text-gray-700 hover:bg-emerald-50 hover:text-brand transition">Bảng hiệu hộp đèn</button>
                        <button type="button" data-filter="led"
                            class="cat-filter-btn px-3 py-1.5 rounded-lg text-[11px] sm:text-xs font-semibold bg-gray-100 text-gray-700 hover:bg-emerald-50 hover:text-brand transition">Đèn LED & Điện tử</button>
                        <button type="button" data-filter="mat-dung"
                            class="cat-filter-btn px-3 py-1.5 rounded-lg text-[11px] sm:text-xs font-semibold bg-gray-100 text-gray-700 hover:bg-emerald-50 hover:text-brand transition">Mặt dựng & Nội thất</button>
                        <button type="button" data-filter="nganh-nghe"
                            class="cat-filter-btn px-3 py-1.5 rounded-lg text-[11px] sm:text-xs font-semibold bg-gray-100 text-gray-700 hover:bg-emerald-50 hover:text-brand transition">Theo ngành nghề</button>
                    </div>
                </div>

                <!-- Vùng render các nhóm danh mục sản phẩm chuẩn Flatsome -->
                <div id="serviceSectionsContainer" class="space-y-9"></div>
            </div>
        </section>

        <!-- =====================================================
             SECTION 4: DỰ ÁN ĐÃ LÀM (4 CÔNG TRÌNH THỰC TẾ)
             ===================================================== -->
        <section id="du-an" class="py-7 sm:py-10 bg-gray-50 border-t border-gray-100">
            <div class="flatsome-container">
                <div class="flatsome-section-title">
                    <h2>DỰ ÁN ĐÃ LÀM</h2>
                    <a href="#form-bao-gia" class="text-xs font-semibold text-brand hover:underline whitespace-nowrap">Đặt thi công →</a>
                </div>

                <!-- 2 cột trên điện thoại, 4 cột trên máy tính -->
                <div id="projectsGrid" class="grid grid-cols-2 lg:grid-cols-4 gap-3 sm:gap-5"></div>
            </div>
        </section>

        <!-- =====================================================
             SECTION 5: BẢNG GIÁ THAM KHẢO (DỄ DỰNG TRÊN UX BUILDER)
             ===================================================== -->
        <section id="bang-gia" class="py-7 sm:py-10 bg-white border-t border-gray-100">
            <div class="flatsome-container">
                <div class="flatsome-section-title">
                    <h2>BẢNG GIÁ THI CÔNG THAM KHẢO</h2>
                    <span class="text-xs text-gray-500 hidden sm:inline">Đơn giá có thể điều chỉnh theo kích thước thực tế</span>
                </div>

                <div class="overflow-x-auto rounded-lg border border-gray-200">
                    <table class="w-full text-left border-collapse text-xs sm:text-sm">
                        <thead>
                            <tr class="bg-brand text-white">
                                <th class="py-3 px-3 sm:px-4 font-semibold">Hạng mục thi công</th>
                                <th class="py-3 px-3 sm:px-4 font-semibold">Quy cách / Vật liệu</th>
                                <th class="py-3 px-3 sm:px-4 font-semibold whitespace-nowrap">Đơn vị</th>
                                <th class="py-3 px-3 sm:px-4 font-semibold whitespace-nowrap">Giá ưu đãi</th>
                                <th class="py-3 px-3 sm:px-4 font-semibold text-center whitespace-nowrap">Tư vấn</th>
                            </tr>
                        </thead>
                        <tbody class="divide-y divide-gray-200 bg-white">
                            <tr class="hover:bg-gray-50">
                                <td class="py-3 px-3 sm:px-4 font-semibold text-gray-900">Chữ nổi Mica viền Inox vàng gương</td>
                                <td class="py-3 px-3 sm:px-4 text-gray-600">Mica Đài Loan 3mm, viền Inox 304, LED Hàn Quốc</td>
                                <td class="py-3 px-3 sm:px-4 text-gray-600">m²</td>
                                <td class="py-3 px-3 sm:px-4 font-bold text-red-600 whitespace-nowrap">1.450.000₫</td>
                                <td class="py-3 px-3 sm:px-4 text-center">
                                    <button type="button" onclick="selectQuoteService('Chữ nổi mica vàng, viền inox vàng gương')"
                                        class="px-2.5 py-1 rounded bg-brand text-white text-xs font-semibold hover-bg-brand-dark">Báo giá</button>
                                </td>
                            </tr>
                            <tr class="hover:bg-gray-50">
                                <td class="py-3 px-3 sm:px-4 font-semibold text-gray-900">Chữ nổi Inox vàng đồng 304</td>
                                <td class="py-3 px-3 sm:px-4 text-gray-600">Inox 304 dày 1mm, chống gỉ sét ngoài trời</td>
                                <td class="py-3 px-3 sm:px-4 text-gray-600">m²</td>
                                <td class="py-3 px-3 sm:px-4 font-bold text-red-600 whitespace-nowrap">2.800.000₫</td>
                                <td class="py-3 px-3 sm:px-4 text-center">
                                    <button type="button" onclick="selectQuoteService('Chữ nổi inox vàng đồng 304')"
                                        class="px-2.5 py-1 rounded bg-brand text-white text-xs font-semibold hover-bg-brand-dark">Báo giá</button>
                                </td>
                            </tr>
                            <tr class="hover:bg-gray-50">
                                <td class="py-3 px-3 sm:px-4 font-semibold text-gray-900">Ốp mặt dựng tấm Alu ngoài trời</td>
                                <td class="py-3 px-3 sm:px-4 text-gray-600">Alu Alcorest / Triều Chen 3mm, khung sắt kẽm</td>
                                <td class="py-3 px-3 sm:px-4 text-gray-600">m²</td>
                                <td class="py-3 px-3 sm:px-4 font-bold text-red-600 whitespace-nowrap">580.000₫</td>
                                <td class="py-3 px-3 sm:px-4 text-center">
                                    <button type="button" onclick="selectQuoteService('Thi công tấm ALu')"
                                        class="px-2.5 py-1 rounded bg-brand text-white text-xs font-semibold hover-bg-brand-dark">Báo giá</button>
                                </td>
                            </tr>
                            <tr class="hover:bg-gray-50">
                                <td class="py-3 px-3 sm:px-4 font-semibold text-gray-900">Hộp đèn hút nổi Mica 40x60cm</td>
                                <td class="py-3 px-3 sm:px-4 text-gray-600">Mica hút nổi 2 mặt, khung nhôm định hình, đèn LED</td>
                                <td class="py-3 px-3 sm:px-4 text-gray-600">Cái</td>
                                <td class="py-3 px-3 sm:px-4 font-bold text-red-600 whitespace-nowrap">950.000₫</td>
                                <td class="py-3 px-3 sm:px-4 text-center">
                                    <button type="button" onclick="selectQuoteService('Hộp đèn hút nổi mica chữ nhật 40cmx60cm')"
                                        class="px-2.5 py-1 rounded bg-brand text-white text-xs font-semibold hover-bg-brand-dark">Báo giá</button>
                                </td>
                            </tr>
                            <tr class="hover:bg-gray-50">
                                <td class="py-3 px-3 sm:px-4 font-semibold text-gray-900">Biển LED ma trận / Đèn Neon Sign</td>
                                <td class="py-3 px-3 sm:px-4 text-gray-600">Module P10 Full Color hoặc LED Neon dẻo 12V</td>
                                <td class="py-3 px-3 sm:px-4 text-gray-600">m²</td>
                                <td class="py-3 px-3 sm:px-4 font-bold text-red-600 whitespace-nowrap">4.200.000₫</td>
                                <td class="py-3 px-3 sm:px-4 text-center">
                                    <button type="button" onclick="selectQuoteService('Biển LED ma trận')"
                                        class="px-2.5 py-1 rounded bg-brand text-white text-xs font-semibold hover-bg-brand-dark">Báo giá</button>
                                </td>
                            </tr>
                        </tbody>
                    </table>
                </div>
            </div>
        </section>

        <!-- =====================================================
             SECTION 6: DANH MỤC CÁC BÀI VIẾT / TIN TỨC TRANG CHỦ
             ===================================================== -->
        <section id="tin-tuc" class="py-7 sm:py-10 bg-gray-50 border-t border-gray-100">
            <div class="flatsome-container">
                <div class="flatsome-section-title">
                    <h2>TIN TỨC & BÀI VIẾT</h2>
                    <div id="blogCategoryTabs" class="hidden sm:flex items-center gap-1.5">
                        <button type="button" data-blog-cat="all"
                            class="blog-cat-btn px-2.5 py-1 rounded text-xs font-semibold bg-brand text-white">Tất cả</button>
                        <button type="button" data-blog-cat="kinh-nghiem"
                            class="blog-cat-btn px-2.5 py-1 rounded text-xs font-semibold bg-white border border-gray-200 text-gray-700 hover:text-brand">Kinh nghiệm</button>
                        <button type="button" data-blog-cat="thiet-ke"
                            class="blog-cat-btn px-2.5 py-1 rounded text-xs font-semibold bg-white border border-gray-200 text-gray-700 hover:text-brand">Mẫu thiết kế</button>
                        <button type="button" data-blog-cat="vat-lieu"
                            class="blog-cat-btn px-2.5 py-1 rounded text-xs font-semibold bg-white border border-gray-200 text-gray-700 hover:text-brand">Vật liệu & Giá</button>
                    </div>
                </div>

                <!-- Thanh lọc danh mục bài viết trên điện thoại -->
                <div class="flex sm:hidden items-center gap-1.5 overflow-x-auto no-scrollbar mb-4">
                    <button type="button" data-blog-cat="all"
                        class="blog-cat-btn shrink-0 px-2.5 py-1 rounded text-xs font-semibold bg-brand text-white">Tất cả</button>
                    <button type="button" data-blog-cat="kinh-nghiem"
                        class="blog-cat-btn shrink-0 px-2.5 py-1 rounded text-xs font-semibold bg-white border border-gray-200 text-gray-700">Kinh nghiệm</button>
                    <button type="button" data-blog-cat="thiet-ke"
                        class="blog-cat-btn shrink-0 px-2.5 py-1 rounded text-xs font-semibold bg-white border border-gray-200 text-gray-700">Mẫu thiết kế</button>
                    <button type="button" data-blog-cat="vat-lieu"
                        class="blog-cat-btn shrink-0 px-2.5 py-1 rounded text-xs font-semibold bg-white border border-gray-200 text-gray-700">Vật liệu & Giá</button>
                </div>

                <div id="blogPostsGrid" class="grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-4 gap-4"></div>
            </div>
        </section>

        <!-- =====================================================
             SECTION 7: FORM YÊU CẦU & BÁO GIÁ TRANG CHỦ
             ===================================================== -->
        <section id="form-bao-gia" class="py-7 sm:py-10 bg-white border-t border-gray-100">
            <div class="flatsome-container">
                <div class="flatsome-section-title">
                    <h2>YÊU CẦU TƯ VẤN & NHẬN BÁO GIÁ</h2>
                </div>

                <div class="grid grid-cols-1 lg:grid-cols-12 gap-6 items-start">
                    <!-- Cột trái: Quy trình & Cam kết -->
                    <div class="lg:col-span-5 bg-brand text-white rounded-xl p-5 sm:p-6 space-y-4">
                        <h3 class="text-base sm:text-lg font-bold uppercase text-amber-300">
                            QUY TRÌNH BÁO GIÁ NHANH TRONG 15 PHÚT
                        </h3>
                        <p class="text-xs sm:text-sm text-emerald-50 leading-relaxed">
                            Quý khách vui lòng để lại thông tin loại bảng hiệu và kích thước dự kiến. Kỹ thuật viên <strong>Quảng Cáo Trúc Linh</strong> sẽ liên hệ khảo sát và gửi bản thiết kế phối cảnh miễn phí.
                        </p>
                        <ul class="space-y-2.5 text-xs sm:text-sm">
                            <li class="flex items-start gap-2.5">
                                <span class="w-5 h-5 rounded-full bg-amber-400 text-gray-900 font-bold text-xs flex items-center justify-center shrink-0 mt-0.5">1</span>
                                <span>Tiếp nhận yêu cầu & tư vấn chất liệu tối ưu chi phí.</span>
                            </li>
                            <li class="flex items-start gap-2.5">
                                <span class="w-5 h-5 rounded-full bg-amber-400 text-gray-900 font-bold text-xs flex items-center justify-center shrink-0 mt-0.5">2</span>
                                <span>Khảo sát thực tế tận nơi & lên bản vẽ thiết kế.</span>
                            </li>
                            <li class="flex items-start gap-2.5">
                                <span class="w-5 h-5 rounded-full bg-amber-400 text-gray-900 font-bold text-xs flex items-center justify-center shrink-0 mt-0.5">3</span>
                                <span>Gia công tại xưởng, lắp đặt hoàn thiện & bảo hành.</span>
                            </li>
                        </ul>
                        <div class="pt-3 border-t border-white/20 text-xs sm:text-sm space-y-1.5">
                            <div><i class="fa-solid fa-phone mr-2 text-amber-300"></i>Hotline / Zalo: <strong>0977.737.199</strong></div>
                            <div><i class="fa-solid fa-globe mr-2 text-amber-300"></i>Website: <strong>quangcaotruclinh.com</strong></div>
                            <div><i class="fa-solid fa-location-dot mr-2 text-amber-300"></i>Thửa đất số 25, tờ bản đồ số 41, Thôn Tak Pỏ, Xã Nam Trà My, TP Đà Nẵng</div>
                        </div>
                    </div>

                    <!-- Cột phải: Form nhập yêu cầu báo giá -->
                    <div class="lg:col-span-7 bg-gray-50 border border-gray-200 rounded-xl p-5 sm:p-6">
                        <form id="quoteRequestForm" class="space-y-3.5">
                            <div class="grid grid-cols-1 sm:grid-cols-2 gap-3.5">
                                <div>
                                    <label for="qName" class="block text-xs font-semibold text-gray-700 mb-1">Họ và tên *</label>
                                    <input id="qName" type="text" required placeholder="Nhập họ tên của bạn"
                                        class="w-full h-10 px-3 text-sm bg-white border border-gray-300 rounded-lg focus:outline-none focus:border-emerald-700">
                                </div>
                                <div>
                                    <label for="qPhone" class="block text-xs font-semibold text-gray-700 mb-1">Số điện thoại / Zalo *</label>
                                    <input id="qPhone" type="tel" required placeholder="Ví dụ: 0977.737.199"
                                        class="w-full h-10 px-3 text-sm bg-white border border-gray-300 rounded-lg focus:outline-none focus:border-emerald-700">
                                </div>
                            </div>

                            <div class="grid grid-cols-1 sm:grid-cols-2 gap-3.5">
                                <div>
                                    <label for="qService" class="block text-xs font-semibold text-gray-700 mb-1">Dịch vụ / Loại bảng hiệu</label>
                                    <select id="qService"
                                        class="w-full h-10 px-3 text-sm bg-white border border-gray-300 rounded-lg focus:outline-none focus:border-emerald-700">
                                        <option value="Bảng hiệu chữ nổi (Mica / Inox / Alu / Tôn)">Bảng hiệu chữ nổi (Mica / Inox / Alu / Tôn)</option>
                                        <option value="Bảng hiệu hộp đèn (Hiflex / Mica hút nổi / Siêu mỏng / LED vẫy)">Bảng hiệu hộp đèn (Hiflex / Mica hút nổi / LED vẫy)</option>
                                        <option value="Bảng hiệu đèn LED ma trận / Neon Sign / Màn hình LED">Bảng hiệu LED ma trận / Neon Sign / Màn hình LED</option>
                                        <option value="Ốp mặt dựng Alu / Vách ngăn CNC / Tranh dán tường 3D">Ốp mặt dựng Alu / Vách ngăn CNC / Tranh 3D</option>
                                        <option value="Bảng hiệu Spa / Cafe / Shop thời trang / Công ty">Bảng hiệu Spa / Cafe / Shop / Công ty</option>
                                        <option value="Khác (Ghi chú chi tiết bên dưới)">Hạng mục khác</option>
                                    </select>
                                </div>
                                <div>
                                    <label for="qSize" class="block text-xs font-semibold text-gray-700 mb-1">Kích thước dự kiến (Ngang x Cao)</label>
                                    <input id="qSize" type="text" placeholder="Ví dụ: Ngang 4m x Cao 1.2m"
                                        class="w-full h-10 px-3 text-sm bg-white border border-gray-300 rounded-lg focus:outline-none focus:border-emerald-700">
                                </div>
                            </div>

                            <div>
                                <label for="qNote" class="block text-xs font-semibold text-gray-700 mb-1">Nội dung yêu cầu chi tiết</label>
                                <textarea id="qNote" rows="3" placeholder="Mô tả nội dung bảng hiệu, địa điểm lắp đặt hoặc yêu cầu thêm..."
                                    class="w-full p-3 text-sm bg-white border border-gray-300 rounded-lg focus:outline-none focus:border-emerald-700"></textarea>
                            </div>

                            <div class="flex flex-wrap items-center justify-between gap-3 pt-1">
                                <button type="submit"
                                    class="w-full sm:w-auto px-6 py-2.5 rounded-lg bg-brand hover-bg-brand-dark text-white font-bold text-sm shadow transition">
                                    <i class="fa-solid fa-paper-plane mr-1.5"></i>Gửi Yêu Cầu Báo Giá
                                </button>
                                <span class="text-[11px] text-gray-500">Hỗ trợ khảo sát & tư vấn hoàn toàn miễn phí.</span>
                            </div>
                        </form>
                    </div>
                </div>
            </div>
        </section>

        <!-- =====================================================
             SECTION 8: GOOGLE MAP & FANPAGE FACEBOOK RA NGOÀI TRANG CHỦ
             ===================================================== -->
        <section id="lien-he" class="py-7 sm:py-10 bg-gray-50 border-t border-gray-100">
            <div class="flatsome-container">
                <div class="flatsome-section-title">
                    <h2>BẢN ĐỒ GOOGLE MAP & FANPAGE FACEBOOK</h2>
                </div>

                <div class="grid grid-cols-1 lg:grid-cols-12 gap-5">
                    <!-- Cột trái: Google Map trực quan ra ngoài trang chủ -->
                    <div class="lg:col-span-7 bg-white rounded-xl border border-gray-200 overflow-hidden shadow-sm flex flex-col">
                        <div class="px-4 py-3 border-b border-gray-100 flex flex-wrap items-center justify-between gap-2">
                            <div class="flex items-center gap-2 text-sm font-bold text-gray-800">
                                <i class="fa-solid fa-map-location-dot text-brand"></i>
                                <span>Bản Đồ Chỉ Đường – Quảng Cáo Trúc Linh</span>
                            </div>
                            <a href="https://www.google.com/maps/search/?api=1&query=Th%C3%B4n+Tak+P%E1%BB%8F,+X%C3%A3+Nam+Tr%C3%A0+My,+%C4%90%C3%A0+N%E1%BA%B5ng"
                                target="_blank" rel="noopener"
                                class="text-xs font-semibold text-brand hover:underline">Mở Google Maps ↗</a>
                        </div>
                        <div class="w-full h-[300px] sm:h-[340px] bg-gray-100">
                            <iframe
                                title="Bản đồ CÔNG TY TNHH MTV QUẢNG CÁO TRÚC LINH"
                                src="https://maps.google.com/maps?q=Th%C3%B4n%20Tak%20P%E1%BB%8F,%20X%C3%A3%20Nam%20Tr%C3%A0%20My,%20%C4%90%C3%A0%20N%E1%BA%B5ng&t=&z=15&ie=UTF8&iwloc=&output=embed"
                                class="w-full h-full border-0"
                                loading="lazy"
                                referrerpolicy="no-referrer-when-downgrade">
                            </iframe>
                        </div>
                        <div class="px-4 py-2.5 bg-gray-50 text-xs text-gray-600 border-t border-gray-100">
                            <strong>Địa chỉ:</strong> Thửa đất số 25, tờ bản đồ số 41, Thôn Tak Pỏ, Xã Nam Trà My, TP Đà Nẵng
                        </div>
                    </div>

                    <!-- Cột phải: Fanpage Facebook ra ngoài trang chủ -->
                    <div class="lg:col-span-5 bg-white rounded-xl border border-gray-200 overflow-hidden shadow-sm flex flex-col">
                        <div class="px-4 py-3 border-b border-gray-100 flex items-center justify-between">
                            <div class="flex items-center gap-2 text-sm font-bold text-gray-800">
                                <i class="fa-brands fa-facebook text-[#1877F2] text-base"></i>
                                <span>Fanpage Chính Thức</span>
                            </div>
                            <a href="https://www.facebook.com/search/top?q=C%C3%B4ng%20Ty%20TNHH%20MTV%20Qu%E1%BA%A3ng%20C%C3%A1o%20Tr%C3%BAc%20Linh"
                                target="_blank" rel="noopener"
                                class="text-xs font-semibold text-[#1877F2] hover:underline">Xem trên Facebook ↗</a>
                        </div>

                        <!-- Khung hiển thị Fanpage chuẩn trực quan Facebook Page Card -->
                        <div class="p-4 flex-1 flex flex-col justify-between">
                            <div class="rounded-lg border border-gray-200 overflow-hidden bg-white shadow-sm">
                                <!-- Ảnh bìa Fanpage -->
                                <div class="relative h-36 bg-brand overflow-hidden">
                                    <img src="https://lh3.googleusercontent.com/d/1lrCUSWJyr4im-4BWgLAL5K9RCJRVKIFc=w800"
                                        onerror="this.onerror=null;this.src='https://drive.google.com/thumbnail?id=1lrCUSWJyr4im-4BWgLAL5K9RCJRVKIFc&sz=w800';"
                                        alt="Ảnh bìa Fanpage Quảng Cáo Trúc Linh"
                                        class="w-full h-full object-cover">
                                    <div class="absolute inset-0 bg-gradient-to-t from-black/80 via-black/30 to-transparent"></div>
                                    <div class="absolute bottom-3 left-3 right-3 flex items-center gap-3">
                                        <img src="https://lh3.googleusercontent.com/d/148SSDwwTJHLbvr5I9VKsHR9HX9TCNxrO=w200"
                                            onerror="this.onerror=null;this.src='https://drive.google.com/thumbnail?id=148SSDwwTJHLbvr5I9VKsHR9HX9TCNxrO&sz=w200';"
                                            alt="Avatar Fanpage Quảng Cáo Trúc Linh"
                                            class="w-12 h-12 rounded-lg border-2 border-white bg-white object-contain p-0.5 shrink-0">
                                        <div class="min-w-0 text-white">
                                            <div class="text-sm font-bold truncate">Quảng Cáo Trúc Linh</div>
                                            <div class="text-[11px] text-gray-200 truncate">Công ty quảng cáo & tiếp thị • Đà Nẵng</div>
                                        </div>
                                    </div>
                                </div>

                                <!-- Nút Theo dõi & Nhắn tin Fanpage -->
                                <div class="p-3 bg-gray-50 flex items-center justify-between gap-2 border-b border-gray-200">
                                    <a href="https://www.facebook.com/search/top?q=Qu%E1%BA%A3ng%20C%C3%A1o%20Tr%C3%BAc%20Linh"
                                        target="_blank" rel="noopener"
                                        class="flex-1 inline-flex items-center justify-center gap-1.5 bg-[#1877F2] hover:bg-[#145dbf] text-white text-xs font-semibold py-2 px-3 rounded-md transition">
                                        <i class="fa-solid fa-thumbs-up"></i> Thích Trang
                                    </a>
                                    <a href="https://zalo.me/0977737199" target="_blank" rel="noopener"
                                        class="flex-1 inline-flex items-center justify-center gap-1.5 bg-white hover:bg-gray-100 border border-gray-300 text-gray-800 text-xs font-semibold py-2 px-3 rounded-md transition">
                                        <i class="fa-solid fa-comment-dots text-[#1877F2]"></i> Nhắn Tin
                                    </a>
                                </div>

                                <!-- Bài đăng cập nhật mới nhất mô phỏng dòng thời gian Fanpage -->
                                <div class="p-3 space-y-2 text-xs text-gray-700">
                                    <div class="font-semibold text-gray-900">Cập nhật công trình thực tế mỗi ngày</div>
                                    <p class="leading-relaxed text-gray-600">
                                        Chuyên thi công bảng hiệu chữ nổi Mica, Inox 304, hộp đèn hút nổi, LED ma trận, mặt dựng Alu tại Nam Trà My & TP Đà Nẵng.
                                    </p>
                                    <div class="grid grid-cols-3 gap-1.5 pt-1">
                                        <img src="https://lh3.googleusercontent.com/d/1mR0MMFVFvYr_hPUG0iqEz0XckK0kWJBb=w300"
                                            onerror="this.onerror=null;this.src='https://drive.google.com/thumbnail?id=1mR0MMFVFvYr_hPUG0iqEz0XckK0kWJBb&sz=w300';"
                                            alt="Dự án hộp đèn LED" class="w-full h-16 object-cover rounded">
                                        <img src="https://lh3.googleusercontent.com/d/1WlWNV-dv9hnRqgMqlIOzysywYbw08w_6=w300"
                                            onerror="this.onerror=null;this.src='https://drive.google.com/thumbnail?id=1WlWNV-dv9hnRqgMqlIOzysywYbw08w_6&sz=w300';"
                                            alt="Backdrop quầy lễ tân" class="w-full h-16 object-cover rounded">
                                        <img src="https://lh3.googleusercontent.com/d/1_Ybj3TjwIs4Pt_HQz9I20V0a46Vo7R6e=w300"
                                            onerror="this.onerror=null;this.src='https://drive.google.com/thumbnail?id=1_Ybj3TjwIs4Pt_HQz9I20V0a46Vo7R6e&sz=w300';"
                                            alt="Chữ nổi nghệ thuật" class="w-full h-16 object-cover rounded">
                                    </div>
                                </div>
                            </div>
                        </div>
                    </div>
                </div>
            </div>
        </section>
    </main>

    <!-- =========================================================
         FOOTER CHUẨN FLATSOME GỌN ĐẸP
         ========================================================= -->
    <footer class="bg-[#082f20] text-gray-200 pt-9 pb-6">
        <div class="flatsome-container">
            <div class="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-4 gap-6 pb-7 border-b border-white/15 text-xs sm:text-sm">
                <!-- Cột 1: Thông tin công ty -->
                <div class="space-y-3">
                    <div class="inline-flex items-center gap-2.5 bg-white px-2.5 py-1.5 rounded-lg">
                        <img src="https://lh3.googleusercontent.com/d/148SSDwwTJHLbvr5I9VKsHR9HX9TCNxrO=w300"
                            onerror="this.onerror=null;this.src='https://drive.google.com/thumbnail?id=148SSDwwTJHLbvr5I9VKsHR9HX9TCNxrO&sz=w300';"
                            alt="Logo Quảng Cáo Trúc Linh" class="h-9 w-auto object-contain">
                    </div>
                    <h4 class="font-bold text-white uppercase text-xs sm:text-sm">CÔNG TY TNHH MTV QUẢNG CÁO TRÚC LINH</h4>
                    <p class="text-xs text-emerald-100/85 leading-relaxed">
                        Đơn vị thiết kế, gia công và lắp đặt bảng hiệu quảng cáo, chữ nổi, hộp đèn, đèn LED và mặt dựng Alu uy tín tại TP Đà Nẵng.
                    </p>
                </div>

                <!-- Cột 2: Liên hệ -->
                <div class="space-y-2">
                    <h4 class="font-bold text-amber-300 uppercase text-xs sm:text-sm mb-2">THÔNG TIN LIÊN HỆ</h4>
                    <p class="text-xs leading-relaxed">
                        <i class="fa-solid fa-location-dot mr-1.5 text-amber-300"></i>
                        Thửa đất số 25, tờ bản đồ số 41, Thôn Tak Pỏ, Xã Nam Trà My, TP Đà Nẵng
                    </p>
                    <p class="text-xs">
                        <i class="fa-solid fa-phone mr-1.5 text-amber-300"></i>
                        Hotline / Zalo: <a href="tel:0977737199" class="font-bold text-white hover:text-amber-300">0977.737.199</a>
                    </p>
                    <p class="text-xs">
                        <i class="fa-solid fa-globe mr-1.5 text-amber-300"></i>
                        Website: <a href="https://quangcaotruclinh.com" class="hover:text-amber-300">quangcaotruclinh.com</a>
                    </p>
                    <p class="text-xs">
                        <i class="fa-solid fa-id-card mr-1.5 text-amber-300"></i>
                        MST: 4001327809
                    </p>
                </div>

                <!-- Cột 3: Dịch vụ chính -->
                <div class="space-y-1.5">
                    <h4 class="font-bold text-amber-300 uppercase text-xs sm:text-sm mb-2">DỊCH VỤ NỔI BẬT</h4>
                    <ul class="space-y-1.5 text-xs">
                        <li><a href="#cat-chu-noi" class="hover:text-amber-300">• Bảng hiệu chữ nổi Mica, Inox, Alu</a></li>
                        <li><a href="#cat-hop-den" class="hover:text-amber-300">• Hộp đèn Hiflex, Mica hút nổi, LED vẫy</a></li>
                        <li><a href="#cat-led" class="hover:text-amber-300">• Biển LED ma trận, Neon Sign, Màn hình LED</a></li>
                        <li><a href="#cat-mat-dung" class="hover:text-amber-300">• Ốp mặt dựng Alu, Vách CNC, Tranh 3D</a></li>
                        <li><a href="#cat-nganh-nghe" class="hover:text-amber-300">• Bảng hiệu Spa, Cafe, Shop, Công ty</a></li>
                    </ul>
                </div>

                <!-- Cột 4: Hỗ trợ khách hàng -->
                <div class="space-y-1.5">
                    <h4 class="font-bold text-amber-300 uppercase text-xs sm:text-sm mb-2">CHÍNH SÁCH & HỖ TRỢ</h4>
                    <ul class="space-y-1.5 text-xs">
                        <li><a href="#bang-gia" class="hover:text-amber-300">• Bảng giá thi công minh bạch</a></li>
                        <li><a href="#du-an" class="hover:text-amber-300">• Dự án công trình đã thực hiện</a></li>
                        <li><a href="#form-bao-gia" class="hover:text-amber-300">• Yêu cầu khảo sát & báo giá miễn phí</a></li>
                        <li><a href="#tin-tuc" class="hover:text-amber-300">• Tin tức & kinh nghiệm làm bảng hiệu</a></li>
                    </ul>
                </div>
            </div>

            <div class="pt-4 flex flex-col sm:flex-row items-center justify-between gap-2 text-[11px] text-emerald-100/75">
                <div>© 2026 CÔNG TY TNHH MTV QUẢNG CÁO TRÚC LINH (quangcaotruclinh.com). All rights reserved.</div>
                <div>Thiết kế chuẩn Flatsome – Tối ưu máy tính & điện thoại</div>
            </div>
        </div>
    </footer>

    <!-- =========================================================
         CÁC NÚT LIÊN HỆ NỔI BẬT: ZALO, FACEBOOK, HOTLINE
         Tương thích gọn đẹp trên cả máy tính và điện thoại
         ========================================================= -->
    <div class="floating-contact-dock" aria-label="Liên hệ nhanh">
        <!-- Nút Zalo -->
        <a href="https://zalo.me/0977737199" target="_blank" rel="noopener" title="Nhắn Zalo 0977.737.199"
            class="contact-pill-btn bg-[#0068FF]">
            <span class="w-7 h-7 rounded-full bg-white text-[#0068FF] font-extrabold text-[11px] flex items-center justify-center shrink-0">Zalo</span>
            <span class="hidden md:inline">Chat Zalo</span>
        </a>

        <!-- Nút Facebook -->
        <a href="https://www.facebook.com/search/top?q=Qu%E1%BA%A3ng%20C%C3%A1o%20Tr%C3%BAc%20Linh" target="_blank" rel="noopener" title="Fanpage Facebook"
            class="contact-pill-btn bg-[#1877F2]">
            <span class="w-7 h-7 rounded-full bg-white text-[#1877F2] flex items-center justify-center shrink-0">
                <i class="fa-brands fa-facebook-f text-sm"></i>
            </span>
            <span class="hidden md:inline">Facebook</span>
        </a>

        <!-- Nút Hotline -->
        <a href="tel:0977737199" title="Gọi Hotline 0977.737.199"
            class="contact-pill-btn bg-red-600 hotline-pulse">
            <span class="w-7 h-7 rounded-full bg-white text-red-600 flex items-center justify-center shrink-0">
                <i class="fa-solid fa-phone-volume text-xs"></i>
            </span>
            <span class="hidden md:inline">0977.737.199</span>
        </a>

        <!-- Nút Lên đầu trang -->
        <button id="scrollTopBtn" type="button" aria-label="Lên đầu trang"
            class="hidden w-10 h-10 rounded-full bg-gray-800/85 hover:bg-gray-900 text-white shadow-lg items-center justify-center transition">
            <i class="fa-solid fa-arrow-up text-xs"></i>
        </button>
    </div>

    <!-- =========================================================
         NGĂN KÉO GIỎ HÀNG (CART DRAWER)
         ========================================================= -->
    <div id="cartOverlay" class="fixed inset-0 bg-black/50 z-[90] hidden"></div>
    <aside id="cartDrawer"
        class="fixed top-0 right-0 bottom-0 w-[90%] max-w-[380px] bg-white z-[95] transform translate-x-full transition-transform duration-300 flex flex-col shadow-2xl">
        <div class="px-4 py-3.5 bg-brand text-white flex items-center justify-between">
            <div class="font-bold text-sm uppercase flex items-center gap-2">
                <i class="fa-solid fa-cart-shopping"></i>
                Giỏ Hàng Của Bạn
            </div>
            <button id="closeCartBtn" type="button" aria-label="Đóng giỏ hàng"
                class="w-8 h-8 rounded-lg bg-white/15 flex items-center justify-center">
                <i class="fa-solid fa-xmark"></i>
            </button>
        </div>

        <div id="cartItemsList" class="flex-1 overflow-y-auto p-4 space-y-3"></div>

        <div class="p-4 border-t border-gray-200 bg-gray-50 space-y-3">
            <div class="flex items-center justify-between text-sm">
                <span class="text-gray-600 font-medium">Tạm tính:</span>
                <span id="cartTotalPrice" class="text-base font-extrabold text-red-600">0₫</span>
            </div>
            <button id="checkoutQuoteBtn" type="button"
                class="w-full py-2.5 rounded-lg bg-brand hover-bg-brand-dark text-white font-bold text-sm transition">
                Gửi Đơn Đặt Thi Công / Báo Giá
            </button>
        </div>
    </aside>

    <!-- =========================================================
         MODAL XEM CHI TIẾT SẢN PHẨM / DỰ ÁN / BÀI VIẾT
         ========================================================= -->
    <div id="detailModal" class="fixed inset-0 bg-black/60 z-[100] hidden items-center justify-center p-3 sm:p-5">
        <div class="bg-white rounded-xl max-w-2xl w-full max-h-[90vh] overflow-y-auto shadow-2xl relative">
            <button id="closeDetailModal" type="button" aria-label="Đóng"
                class="absolute top-3 right-3 z-10 w-8 h-8 rounded-full bg-gray-100 hover:bg-gray-200 text-gray-700 flex items-center justify-center">
                <i class="fa-solid fa-xmark"></i>
            </button>
            <div id="detailModalBody" class="p-4 sm:p-6"></div>
        </div>
    </div>

    <!-- =========================================================
         HỘP THÔNG BÁO (TOAST MESSAGE) - KHÔNG DÙNG alert()
         ========================================================= -->
    <div id="toastBox"
        class="fixed top-20 left-1/2 -translate-x-1/2 z-[110] hidden max-w-[92vw] sm:max-w-md bg-gray-900 text-white text-xs sm:text-sm font-medium px-4 py-3 rounded-lg shadow-xl items-center gap-2.5">
        <i class="fa-solid fa-circle-check text-emerald-400 text-base"></i>
        <span id="toastMessage"></span>
    </div>

    <!-- =========================================================
         JAVASCRIPT XỬ LÝ DỮ LIỆU, BANNER 3 GIÂY, TÌM KIẾM, GIỎ HÀNG
         ========================================================= -->
    <script>
        // =========================================================
        // 1. HÀM TẠO LINK ẢNH GOOGLE DRIVE ỔN ĐỊNH + FALLBACK AN TOÀN
        // =========================================================
        function driveImgUrl(fileId, width = 800) {
            return `https://lh3.googleusercontent.com/d/${fileId}=w${width}`;
        }

        function driveFallbackUrl(fileId, width = 800) {
            return `https://drive.google.com/thumbnail?id=${fileId}&sz=w${width}`;
        }

        function placeholderUrl(label) {
            return `https://placehold.co/600x600/0f6b47/ffffff?text=${encodeURIComponent(label)}`;
        }

        function handleImgError(imgEl, fileId, label) {
            try {
                if (!imgEl.dataset.fallbackStep) {
                    imgEl.dataset.fallbackStep = '1';
                    imgEl.src = driveFallbackUrl(fileId, 800);
                } else if (imgEl.dataset.fallbackStep === '1') {
                    imgEl.dataset.fallbackStep = '2';
                    imgEl.src = placeholderUrl(label);
                }
            } catch (e) {
                imgEl.src = placeholderUrl(label);
            }
        }

        function formatVND(amount) {
            return Number(amount).toLocaleString('vi-VN') + '₫';
        }

        // =========================================================
        // 2. DỮ LIỆU DANH MỤC & SẢN PHẨM ĐÚNG YÊU CẦU
        // =========================================================
        const SERVICE_CATEGORIES = [
            {
                key: 'chu-noi',
                anchor: 'cat-chu-noi',
                title: 'Bảng hiệu chữ nổi',
                items: [
                    {
                        id: 'sp-1',
                        subCategory: 'Chữ nổi Mica (có đèn / không đèn)',
                        name: 'Chữ nổi mica vàng, viền inox vàng gương',
                        fileId: '1eltuZPPzWU59Xlu4KUlzd0CXNowtyyut',
                        oldPrice: 1750000,
                        price: 1450000,
                        unit: '/m²',
                        desc: 'Chữ nổi mặt mica vàng Đài Loan cao cấp kết hợp viền inox vàng gương 304 sáng bóng, có thể lắp đèn LED hắt sáng mặt cực kỳ nổi bật vào ban đêm.'
                    },
                    {
                        id: 'sp-2',
                        subCategory: 'Chữ nổi Inox (vàng gương, trắng xước, đồng...)',
                        name: 'Chữ nổi inox vàng đồng 304',
                        fileId: '1Q6V9g-FSJEQVV14hkUCmHU_WAIRrFzmy',
                        oldPrice: 3200000,
                        price: 2800000,
                        unit: '/m²',
                        desc: 'Gia công từ inox 304 chuẩn chống oxy hóa, uốn chân nổi sắc nét, bề mặt vàng đồng sang trọng thích hợp cho công ty, khách sạn, showroom.'
                    },
                    {
                        id: 'sp-3',
                        subCategory: 'Chữ nổi Tôn sơn tĩnh điện',
                        name: 'Chữ Tôn Sơn Tĩnh Điện',
                        fileId: '1TshEeIrMXrAU_l5PWq8F-oRKmQSUlcOV',
                        oldPrice: 1600000,
                        price: 1350000,
                        unit: '/m²',
                        desc: 'Chữ nổi tôn dày sơn tĩnh điện bền màu ngoài trời, chịu mưa nắng tốt, tối ưu cho các bộ chữ kích thước lớn lắp trên nóc tòa nhà, nhà xưởng.'
                    },
                    {
                        id: 'sp-4',
                        subCategory: 'Chữ nổi Alu',
                        name: 'Chữ nổi Alu',
                        fileId: '11x4Xh18vRUX0F8TfJ6fsrQTIcqeaw48K',
                        oldPrice: 1150000,
                        price: 950000,
                        unit: '/m²',
                        desc: 'Chữ cắt CNC tấm hợp kim nhôm Aluminium nhẹ, độ bền cao, đa dạng màu sắc (vàng gương, đen bóng, đỏ, xanh), chi phí tiết kiệm.'
                    }
                ]
            },
            {
                key: 'hop-den',
                anchor: 'cat-hop-den',
                title: 'Bảng hiệu hộp đèn',
                items: [
                    {
                        id: 'sp-5',
                        subCategory: 'Hộp đèn bạt Hiflex / bạt 3M',
                        name: 'Hộp đèn in bạt Hiflex',
                        fileId: '1ZEvhtp7yak4WrE_QgIMjtqWc6b2pjO0i',
                        oldPrice: 750000,
                        price: 620000,
                        unit: '/m²',
                        desc: 'Khung sắt mạ kẽm chắc chắn, in UV bạt Hiflex xuyên sáng sắc nét, viền nhôm định hình, chiếu sáng rõ ràng cả ngày lẫn đêm.'
                    },
                    {
                        id: 'sp-6',
                        subCategory: 'Hộp đèn Mica hút nổi (tròn, vuông, elip)',
                        name: 'Hộp đèn hút nổi mica chữ nhật 40cmx60cm',
                        fileId: '1jjVZEZ9Ajv31dksuOGiv7a-4WKYAmNwk',
                        oldPrice: 1150000,
                        price: 950000,
                        unit: '/cái',
                        desc: 'Hộp đèn 2 mặt mica hút nổi 3D kích thước 40x60cm, viền khung nhôm sơn tĩnh điện, tích hợp sẵn LED siêu sáng và chân pát treo tường.'
                    },
                    {
                        id: 'sp-7',
                        subCategory: 'Hộp đèn siêu mỏng (tranh điện)',
                        name: 'Hộp đèn siêu mỏng',
                        fileId: '1yuCXyWds67pZro1BWb9Nutx4vB1TJnV_',
                        oldPrice: 1450000,
                        price: 1190000,
                        unit: '/cái',
                        desc: 'Thiết kế khung nhôm nắp bật/nắp hít siêu mỏng chỉ 1.5–2cm, ánh sáng phân bổ đều, dễ dàng thay đổi hình ảnh menu cho trà sữa, spa, showroom.'
                    },
                    {
                        id: 'sp-8',
                        subCategory: 'Hộp đèn LED vẫy',
                        name: 'Hộp Đèn LED Vẫy',
                        fileId: '1ytxsaMb693Imk16HhcQ5TDHgAbn2kpY8',
                        oldPrice: 1950000,
                        price: 1650000,
                        unit: '/bộ',
                        desc: 'Biển vẫy LED ruồi 2 mặt lập trình hiệu ứng nhấp nháy thu hút người đi đường từ hai chiều, tiết kiệm điện năng và chống nước tốt.'
                    }
                ]
            },
            {
                key: 'led',
                anchor: 'cat-led',
                title: 'Bảng hiệu đèn LED & Điện tử',
                items: [
                    {
                        id: 'sp-9',
                        subCategory: 'Bảng hiệu LED ma trận (chạy chữ)',
                        name: 'Biển LED ma trận',
                        fileId: '1-IwyYV303hzGkMaMufQrhDC9A6xWaV0E',
                        oldPrice: 4900000,
                        price: 4200000,
                        unit: '/m²',
                        desc: 'Bảng điện tử LED ma trận chạy chữ đổi nội dung linh hoạt qua điện thoại/Wi-Fi, độ sáng cao hiển thị rõ cả dưới ánh nắng ban ngày.'
                    },
                    {
                        id: 'sp-10',
                        subCategory: 'Đèn LED Neon Sign (uốn chữ nghệ thuật)',
                        name: 'Thi công đèn Neon Sign LED',
                        fileId: '1msNWGPQztOxk2t4fQT1_q1bUvFcmWx_z',
                        oldPrice: 1850000,
                        price: 1490000,
                        unit: '/bộ',
                        desc: 'Uốn chữ, logo nghệ thuật bằng ống LED Neon Silicon dẻo 12V an toàn, không tỏa nhiệt, nền mica trong suốt tạo điểm nhấn check-in cực đẹp.'
                    },
                    {
                        id: 'sp-11',
                        subCategory: 'Màn hình LED quảng cáo',
                        name: 'Màn hình LED quảng cáo',
                        fileId: '1USMMiH87hI6eHzomjhOg3mscwjYdpV3t',
                        oldPrice: 14500000,
                        price: 12500000,
                        unit: '/m²',
                        desc: 'Thi công màn hình LED Full Color trong nhà và ngoài trời (P2.5, P3, P4, P5), trình chiếu video sắc nét, vận hành bền bỉ liên tục.'
                    }
                ]
            },
            {
                key: 'mat-dung',
                anchor: 'cat-mat-dung',
                title: 'Mặt dựng & Trang trí nội ngoại thất',
                items: [
                    {
                        id: 'sp-12',
                        subCategory: 'Ốp mặt dựng Alu (Aluminium)',
                        name: 'thi công tấm ALu',
                        fileId: '1fP9zmgUXoK61CXrJ59WUcIhjqfBf77YN',
                        oldPrice: 680000,
                        price: 580000,
                        unit: '/m²',
                        desc: 'Ốp mặt dựng Alu ngoài trời/trong nhà kết hợp hệ khung sắt hộp mạ kẽm hàn chắc chắn, bắn silicon chống thấm, tạo diện mạo hiện đại cho mặt tiền.'
                    },
                    {
                        id: 'sp-13',
                        subCategory: 'Vách ngăn CNC / Cắt khắc Laser',
                        name: 'Vách ngăn CNC',
                        fileId: '1PJ9_XZlkv3TxRKt6_VQ69kOn0x-ayG3u',
                        oldPrice: 1450000,
                        price: 1200000,
                        unit: '/m²',
                        desc: 'Cắt khắc CNC hoa văn tinh xảo trên tấm Pima, MDF, Alu, gỗ nhựa phục vụ trang trí văn phòng, showroom, phòng thờ và không gian quán.'
                    },
                    {
                        id: 'sp-14',
                        subCategory: 'Tranh dán tường, decal kính văn phòng',
                        name: 'Tranh Dán Tường 3D',
                        fileId: '1gEF5dyPZVWtx-t0U232AD8dkFRMuYv0Z',
                        oldPrice: 320000,
                        price: 250000,
                        unit: '/m²',
                        desc: 'In UV tranh dán tường 3D vải lụa cao cấp và decal mờ cắt logo dán kính văn phòng, màu sắc sống động, bền màu và dễ vệ sinh.'
                    }
                ]
            },
            {
                key: 'nganh-nghe',
                anchor: 'cat-nganh-nghe',
                title: 'Dịch vụ theo ngành nghề',
                items: [
                    {
                        id: 'sp-15',
                        subCategory: 'Bảng hiệu Spa / Thẩm mỹ viện',
                        name: 'Bảng Quảng Cáo Spa',
                        fileId: '1yrluJrYy9eBha9EyjVqXCHSfitifufGi',
                        oldPrice: 5200000,
                        price: 4500000,
                        unit: '/trọn gói',
                        desc: 'Thiết kế bảng hiệu Spa, Thẩm mỹ viện phong cách tinh tế, sử dụng nền Alu/Lam sóng kết hợp chữ nổi Inox vàng gương phát sáng sang trọng.'
                    },
                    {
                        id: 'sp-16',
                        subCategory: 'Bảng hiệu Quán Cafe / Trà sữa / Nhà hàng',
                        name: 'Bảng hiệu Quán Cafe',
                        fileId: '1uFmzVZ9x3yK2OGv_9tN_Z2J33XV3Z8eC',
                        oldPrice: 4600000,
                        price: 3950000,
                        unit: '/trọn gói',
                        desc: 'Thi công bảng hiệu quán Cafe, Trà sữa, Nhà hàng ấn tượng kết hợp hộp đèn hút nổi, chữ nổi có đèn và đèn rọi thu hút khách hàng.'
                    },
                    {
                        id: 'sp-17',
                        subCategory: 'Bảng hiệu Shop thời trang / Showroom',
                        name: 'Bảng hiệu Shop thời trang',
                        fileId: '1TCAAv9Svq_kbrKWU32xEGsK7FveSN614',
                        oldPrice: 4900000,
                        price: 4200000,
                        unit: '/trọn gói',
                        desc: 'Bảng hiệu mặt tiền Shop thời trang, Showroom hiện đại, bố cục thẩm mỹ nổi bật thương hiệu và nhận diện sản phẩm.'
                    },
                    {
                        id: 'sp-18',
                        subCategory: 'Bảng hiệu Công ty / Văn phòng / Nhà xưởng',
                        name: 'Bảng hiệu Công ty',
                        fileId: '1C0Z2-gJ7DzmXoYHUz5zqADlBntYW5nOY',
                        oldPrice: 3800000,
                        price: 3250000,
                        unit: '/trọn gói',
                        desc: 'Làm bảng tên công ty Inox ăn mòn, Mica in UV, bảng hiệu mặt tiền văn phòng và nhà xưởng chuẩn quy định pháp lý, bền đẹp theo thời gian.'
                    }
                ]
            }
        ];

        // Dữ liệu 4 dự án đã thực hiện
        const COMPLETED_PROJECTS = [
            {
                id: 'da-1',
                category: 'Bảng hiệu mặt tiền / Mặt dựng Alu',
                name: 'Quán sữa chua cô Tây',
                fileId: '1lrCUSWJyr4im-4BWgLAL5K9RCJRVKIFc',
                location: 'TP Đà Nẵng',
                desc: 'Thi công hoàn thiện mặt dựng Alu kết hợp bộ chữ nổi mica phát sáng mặt tiền cho Quán sữa chua cô Tây, nổi bật thu hút khách hàng buổi tối.'
            },
            {
                id: 'da-2',
                category: 'Hộp đèn / LED vẫy',
                name: 'văn phòng bảo hiểm nhân thọ Hàn Quốc',
                fileId: '1mR0MMFVFvYr_hPUG0iqEz0XckK0kWJBb',
                location: 'TP Đà Nẵng',
                desc: 'Gia công và lắp đặt hệ thống bảng hiệu hộp đèn nhận diện chuẩn thương hiệu cho văn phòng bảo hiểm nhân thọ Hàn Quốc.'
            },
            {
                id: 'da-3',
                category: 'Backdrop lễ tân / Văn phòng',
                name: 'Backdrop Quầy Lễ Tân',
                fileId: '1WlWNV-dv9hnRqgMqlIOzysywYbw08w_6',
                location: 'Đà Nẵng',
                desc: 'Thiết kế và lắp đặt Backdrop quầy lễ tân văn phòng chuyên nghiệp, chữ nổi sắc nét tạo ấn tượng uy tín ngay từ lối vào.'
            },
            {
                id: 'da-4',
                category: 'Chữ nổi nghệ thuật / Neon Sign',
                name: 'Chữ nổi nghệ thuật',
                fileId: '1_Ybj3TjwIs4Pt_HQz9I20V0a46Vo7R6e',
                location: 'Nam Trà My, Đà Nẵng',
                desc: 'Gia công bộ chữ nổi nghệ thuật kết hợp ánh sáng LED trang trí không gian kinh doanh hiện đại và ấn tượng.'
            }
        ];

        // Dữ liệu bài viết tin tức trang chủ
        const BLOG_POSTS = [
            {
                id: 'post-1',
                category: 'kinh-nghiem',
                catLabel: 'Kinh nghiệm',
                date: '15/12/2026',
                title: 'Kinh nghiệm chọn vật liệu làm bảng hiệu bền đẹp ngoài trời 5–10 năm',
                summary: 'So sánh chi tiết độ bền và chi phí giữa chữ nổi Mica, Inox 304, Alu và Tôn sơn tĩnh điện giúp chủ cửa hàng chọn đúng giải pháp.',
                fileId: '1eltuZPPzWU59Xlu4KUlzd0CXNowtyyut',
                content: 'Khi làm bảng hiệu mặt tiền chịu mưa nắng trực tiếp, phần khung sắt mạ kẽm và chất liệu mặt chữ quyết định trực tiếp đến tuổi thọ công trình. Với khu vực nắng gắt và mưa nhiều tại miền Trung, mặt dựng Alu ngoài trời kết hợp chữ nổi Inox 304 hoặc Mica Đài Loan 3mm là lựa chọn tối ưu nhất cả về thẩm mỹ lẫn độ bền.'
            },
            {
                id: 'post-2',
                category: 'thiet-ke',
                catLabel: 'Mẫu thiết kế',
                date: '10/12/2026',
                title: 'Xu hướng bảng hiệu Quán Cafe, Spa và Shop thời trang thu hút khách',
                summary: 'Kết hợp mặt dựng thanh lam, hộp đèn hút nổi 2 mặt và đèn Neon Sign nghệ thuật giúp cửa hàng nổi bật cả ngày lẫn đêm.',
                fileId: '1uFmzVZ9x3yK2OGv_9tN_Z2J33XV3Z8eC',
                content: 'Một bảng hiệu đẹp cần bố cục tối giản, tên thương hiệu dễ đọc từ khoảng cách 20–30 mét và ánh sáng hài hòa. Quảng Cáo Trúc Linh luôn lên phương án phối cảnh 2D/3D trước khi thi công giúp khách hàng hình dung rõ diện mạo thực tế.'
            },
            {
                id: 'post-3',
                category: 'vat-lieu',
                catLabel: 'Vật liệu & Giá',
                date: '05/12/2026',
                title: 'Cách tính giá thi công ốp mặt dựng Alu và bảng hiệu chữ nổi chuẩn xưởng',
                summary: 'Hướng dẫn cách đo diện tích ngang x cao và các yếu tố ảnh hưởng đến báo giá trọn gói để tránh phát sinh chi phí.',
                fileId: '1fP9zmgUXoK61CXrJ59WUcIhjqfBf77YN',
                content: 'Đơn giá thi công thường phụ thuộc vào độ dày tấm Alu (3mm độ nhôm 0.10 hay 0.21), độ cao lắp đặt và loại nguồn LED sử dụng. Tại Quảng Cáo Trúc Linh, mọi báo giá đều bóc tách rõ ràng vật tư, bảo hành từ 12–24 tháng.'
            },
            {
                id: 'post-4',
                category: 'kinh-nghiem',
                catLabel: 'Kinh nghiệm',
                date: '28/11/2026',
                title: 'Lợi ích khi lắp đặt biển LED ma trận và hộp đèn hút nổi cho cửa hàng',
                summary: 'Tăng khả năng nhận diện từ xa vào ban đêm, dễ dàng cập nhật chương trình khuyến mãi ngay trên điện thoại.',
                fileId: '1-IwyYV303hzGkMaMufQrhDC9A6xWaV0E',
                content: 'Biển LED ma trận và hộp đèn vẫy đặt vuông góc mặt tiền giúp người đi đường từ cả hai hướng dễ dàng nhìn thấy cửa hàng của bạn. Chi phí đầu tư hợp lý nhưng mang lại hiệu quả thu hút khách hàng rất cao.'
            }
        ];

        // Gom toàn bộ sản phẩm để phục vụ tìm kiếm & giỏ hàng
        const ALL_PRODUCTS = SERVICE_CATEGORIES.flatMap(cat =>
            cat.items.map(item => ({ ...item, groupTitle: cat.title, groupKey: cat.key }))
        );

        // =========================================================
        // 3. RENDER DANH SÁCH SẢN PHẨM CHUẨN FLATSOME (2 CỘT MOBILE)
        // =========================================================
        function renderServiceSections(filterKey = 'all') {
            const container = document.getElementById('serviceSectionsContainer');
            if (!container) return;

            const filteredCats = filterKey === 'all'
                ? SERVICE_CATEGORIES
                : SERVICE_CATEGORIES.filter(c => c.key === filterKey);

            container.innerHTML = filteredCats.map(cat => {
                const cardsHtml = cat.items.map(item => {
                    const discountPct = Math.round(((item.oldPrice - item.price) / item.oldPrice) * 100);
                    return `
                        <article class="flatsome-product-card">
                            <div class="relative aspect-square bg-gray-100 overflow-hidden cursor-pointer" onclick="openProductModal('${item.id}')">
                                <span class="flatsome-badge-sale">-${discountPct}%</span>
                                <img
                                    src="${driveImgUrl(item.fileId, 600)}"
                                    onerror="handleImgError(this, '${item.fileId}', '${item.name.replace(/'/g, '')}')"
                                    alt="${item.name}"
                                    loading="lazy"
                                    class="w-full h-full object-cover transition duration-300 hover:scale-105">
                            </div>
                            <div class="p-2.5 sm:p-3.5 flex-1 flex flex-col justify-between gap-2">
                                <div>
                                    <div class="text-[10px] text-gray-400 uppercase tracking-tight mb-0.5 break-words">${item.subCategory}</div>
                                    <h3 class="flatsome-product-title cursor-pointer hover:text-brand transition" onclick="openProductModal('${item.id}')">
                                        ${item.name}
                                    </h3>
                                </div>
                                <div class="space-y-2 pt-1">
                                    <div class="flex flex-wrap items-baseline gap-x-1.5 gap-y-0.5">
                                        <span class="text-[11px] text-gray-400 line-through">${formatVND(item.oldPrice)}</span>
                                        <span class="text-[13px] sm:text-[14px] font-bold text-[#c81e1e]">${formatVND(item.price)}</span>
                                        <span class="text-[10px] text-gray-500">${item.unit}</span>
                                    </div>
                                    <div class="grid grid-cols-2 gap-1.5">
                                        <button type="button" onclick="addToCart('${item.id}')"
                                            class="py-1.5 px-2 rounded bg-brand hover-bg-brand-dark text-white text-[11px] font-semibold transition">
                                            Thêm giỏ
                                        </button>
                                        <button type="button" onclick="openProductModal('${item.id}')"
                                            class="py-1.5 px-2 rounded border border-gray-200 hover:border-emerald-700 text-gray-700 hover:text-brand text-[11px] font-semibold transition">
                                            Chi tiết
                                        </button>
                                    </div>
                                </div>
                            </div>
                        </article>
                    `;
                }).join('');

                return `
                    <div id="${cat.anchor}" class="scroll-mt-32">
                        <div class="flatsome-section-title">
                            <h2>${cat.title}</h2>
                            <span class="text-[11px] text-gray-400">${cat.items.length} mẫu</span>
                        </div>
                        <div class="grid grid-cols-2 md:grid-cols-3 lg:grid-cols-4 gap-3 sm:gap-5">
                            ${cardsHtml}
                        </div>
                    </div>
                `;
            }).join('');
        }

        // =========================================================
        // 4. RENDER DỰ ÁN ĐÃ LÀM (2 CỘT MOBILE / 4 CỘT PC)
        // =========================================================
        function renderProjects() {
            const grid = document.getElementById('projectsGrid');
            if (!grid) return;

            grid.innerHTML = COMPLETED_PROJECTS.map(p => `
                <article class="flatsome-product-card cursor-pointer" onclick="openProjectModal('${p.id}')">
                    <div class="relative aspect-[4/3] bg-gray-100 overflow-hidden">
                        <img
                            src="${driveImgUrl(p.fileId, 700)}"
                            onerror="handleImgError(this, '${p.fileId}', '${p.name.replace(/'/g, '')}')"
                            alt="${p.name}"
                            loading="lazy"
                            class="w-full h-full object-cover transition duration-300 hover:scale-105">
                    </div>
                    <div class="p-2.5 sm:p-3.5 space-y-1 flex-1 flex flex-col justify-between">
                        <div>
                            <div class="text-[10px] text-brand font-semibold uppercase break-words">${p.category}</div>
                            <h3 class="flatsome-product-title font-semibold mt-0.5">${p.name}</h3>
                        </div>
                        <div class="text-[11px] text-gray-500 pt-1">
                            <i class="fa-solid fa-location-dot text-brand mr-1"></i>${p.location}
                        </div>
                    </div>
                </article>
            `).join('');
        }

        // =========================================================
        // 5. RENDER BÀI VIẾT TIN TỨC TRANG CHỦ
        // =========================================================
        function renderBlogPosts(cat = 'all') {
            const grid = document.getElementById('blogPostsGrid');
            if (!grid) return;

            const list = cat === 'all' ? BLOG_POSTS : BLOG_POSTS.filter(p => p.category === cat);
            grid.innerHTML = list.map(post => `
                <article class="bg-white border border-gray-200 rounded-lg overflow-hidden flex flex-col hover:shadow-md transition cursor-pointer"
                    onclick="openBlogModal('${post.id}')">
                    <div class="aspect-[16/10] bg-gray-100 overflow-hidden">
                        <img
                            src="${driveImgUrl(post.fileId, 600)}"
                            onerror="handleImgError(this, '${post.fileId}', 'Tin tức Quảng Cáo')"
                            alt="${post.title}"
                            loading="lazy"
                            class="w-full h-full object-cover hover:scale-105 transition duration-300">
                    </div>
                    <div class="p-3.5 flex-1 flex flex-col justify-between space-y-2">
                        <div>
                            <div class="flex items-center justify-between text-[11px] text-gray-400 mb-1">
                                <span class="text-brand font-semibold">${post.catLabel}</span>
                                <span>${post.date}</span>
                            </div>
                            <h3 class="text-xs sm:text-sm font-bold text-gray-900 leading-snug hover:text-brand transition">
                                ${post.title}
                            </h3>
                            <p class="text-xs text-gray-600 mt-1.5 leading-relaxed">${post.summary}</p>
                        </div>
                        <div class="text-xs font-semibold text-brand pt-1">Đọc tiếp →</div>
                    </div>
                </article>
            `).join('');
        }

        // =========================================================
        // 6. BANNER SLIDER TỰ TRƯỢT 3 GIÂY (3000ms) + VUỐT CẢM ỨNG
        // =========================================================
        (function initHeroSlider() {
            const slider = document.getElementById('heroSlider');
            const slides = Array.from(document.querySelectorAll('.hero-slide'));
            const dots = Array.from(document.querySelectorAll('.hero-dot'));
            const prevBtn = document.getElementById('heroPrevBtn');
            const nextBtn = document.getElementById('heroNextBtn');

            let current = 0;
            let timer = null;
            let touchStartX = 0;

            function goToSlide(index) {
                current = (index + slides.length) % slides.length;
                slides.forEach((s, i) => s.classList.toggle('is-active', i === current));
                dots.forEach((d, i) => {
                    if (i === current) {
                        d.classList.add('w-6', 'bg-amber-400');
                        d.classList.remove('w-2.5', 'bg-white/50');
                    } else {
                        d.classList.remove('w-6', 'bg-amber-400');
                        d.classList.add('w-2.5', 'bg-white/50');
                    }
                });
            }

            function startAutoSlide() {
                stopAutoSlide();
                timer = setInterval(() => goToSlide(current + 1), 3000);
            }

            function stopAutoSlide() {
                if (timer) clearInterval(timer);
            }

            prevBtn.addEventListener('click', () => { goToSlide(current - 1); startAutoSlide(); });
            nextBtn.addEventListener('click', () => { goToSlide(current + 1); startAutoSlide(); });
            dots.forEach(dot => {
                dot.addEventListener('click', () => {
                    goToSlide(Number(dot.dataset.slide));
                    startAutoSlide();
                });
            });

            slider.addEventListener('mouseenter', stopAutoSlide);
            slider.addEventListener('mouseleave', startAutoSlide);

            slider.addEventListener('touchstart', e => {
                touchStartX = e.changedTouches[0].screenX;
                stopAutoSlide();
            }, { passive: true });

            slider.addEventListener('touchend', e => {
                const diff = e.changedTouches[0].screenX - touchStartX;
                if (Math.abs(diff) > 40) {
                    goToSlide(diff < 0 ? current + 1 : current - 1);
                }
                startAutoSlide();
            }, { passive: true });

            startAutoSlide();
        })();

        // =========================================================
        // 7. QUẢN LÝ GIỎ HÀNG & THÔNG BÁO (KHÔNG DÙNG alert)
        // =========================================================
        let cart = [];

        function showToast(message) {
            const box = document.getElementById('toastBox');
            const msg = document.getElementById('toastMessage');
            msg.textContent = message;
            box.classList.remove('hidden');
            box.classList.add('flex');
            clearTimeout(window.__toastTimer);
            window.__toastTimer = setTimeout(() => {
                box.classList.add('hidden');
                box.classList.remove('flex');
            }, 3000);
        }

        function addToCart(productId) {
            const prod = ALL_PRODUCTS.find(p => p.id === productId);
            if (!prod) return;
            const existing = cart.find(c => c.id === productId);
            if (existing) {
                existing.qty += 1;
            } else {
                cart.push({ ...prod, qty: 1 });
            }
            updateCartUI();
            showToast(`Đã thêm "${prod.name}" vào giỏ hàng`);
        }

        function updateCartQty(productId, delta) {
            const item = cart.find(c => c.id === productId);
            if (!item) return;
            item.qty += delta;
            if (item.qty <= 0) {
                cart = cart.filter(c => c.id !== productId);
            }
            updateCartUI();
        }

        function updateCartUI() {
            const badge = document.getElementById('cartCountBadge');
            const list = document.getElementById('cartItemsList');
            const totalEl = document.getElementById('cartTotalPrice');

            const totalQty = cart.reduce((sum, item) => sum + item.qty, 0);
            const totalMoney = cart.reduce((sum, item) => sum + item.price * item.qty, 0);

            badge.textContent = totalQty;
            totalEl.textContent = formatVND(totalMoney);

            if (cart.length === 0) {
                list.innerHTML = `
                    <div class="text-center py-12 text-gray-400 text-sm">
                        <i class="fa-solid fa-cart-arrow-down text-3xl mb-2 opacity-60"></i>
                        <p>Chưa có sản phẩm nào trong giỏ hàng.</p>
                    </div>
                `;
                return;
            }

            list.innerHTML = cart.map(item => `
                <div class="flex gap-3 p-2.5 bg-white border border-gray-200 rounded-lg">
                    <img src="${driveImgUrl(item.fileId, 200)}"
                        onerror="handleImgError(this, '${item.fileId}', 'SP')"
                        alt="${item.name}" class="w-16 h-16 rounded object-cover shrink-0 bg-gray-100">
                    <div class="flex-1 min-w-0">
                        <div class="text-xs font-semibold text-gray-800 break-words">${item.name}</div>
                        <div class="text-xs font-bold text-red-600 mt-0.5">${formatVND(item.price)} <span class="font-normal text-gray-400">${item.unit}</span></div>
                        <div class="flex items-center gap-2 mt-2">
                            <button type="button" onclick="updateCartQty('${item.id}', -1)"
                                class="w-6 h-6 rounded border border-gray-300 text-xs font-bold hover:bg-gray-100">-</button>
                            <span class="text-xs font-semibold min-w-[18px] text-center">${item.qty}</span>
                            <button type="button" onclick="updateCartQty('${item.id}', 1)"
                                class="w-6 h-6 rounded border border-gray-300 text-xs font-bold hover:bg-gray-100">+</button>
                        </div>
                    </div>
                </div>
            `).join('');
        }

        // Mở / đóng ngăn kéo giỏ hàng
        const cartDrawer = document.getElementById('cartDrawer');
        const cartOverlay = document.getElementById('cartOverlay');

        function openCart() {
            cartOverlay.classList.remove('hidden');
            cartDrawer.classList.remove('translate-x-full');
        }

        function closeCart() {
            cartOverlay.classList.add('hidden');
            cartDrawer.classList.add('translate-x-full');
        }

        document.getElementById('openCartBtn').addEventListener('click', openCart);
        document.getElementById('closeCartBtn').addEventListener('click', closeCart);
        cartOverlay.addEventListener('click', closeCart);

        document.getElementById('checkoutQuoteBtn').addEventListener('click', () => {
            if (cart.length === 0) {
                showToast('Vui lòng chọn ít nhất 1 sản phẩm trước khi gửi yêu cầu.');
                return;
            }
            const summary = cart.map(c => `${c.name} (SL: ${c.qty})`).join(', ');
            document.getElementById('qNote').value = `Yêu cầu báo giá các sản phẩm trong giỏ hàng: ${summary}`;
            closeCart();
            document.getElementById('form-bao-gia').scrollIntoView({ behavior: 'smooth' });
            showToast('Đã điền danh sách sản phẩm vào form báo giá!');
        });

        // =========================================================
        // 8. MODAL CHI TIẾT SẢN PHẨM, DỰ ÁN & BÀI VIẾT
        // =========================================================
        const detailModal = document.getElementById('detailModal');
        const detailModalBody = document.getElementById('detailModalBody');

        function closeModal() {
            detailModal.classList.add('hidden');
            detailModal.classList.remove('flex');
        }

        document.getElementById('closeDetailModal').addEventListener('click', closeModal);
        detailModal.addEventListener('click', e => {
            if (e.target === detailModal) closeModal();
        });

        function openProductModal(productId) {
            const item = ALL_PRODUCTS.find(p => p.id === productId);
            if (!item) return;
            const discountPct = Math.round(((item.oldPrice - item.price) / item.oldPrice) * 100);

            detailModalBody.innerHTML = `
                <div class="grid grid-cols-1 sm:grid-cols-2 gap-4 items-start">
                    <div class="relative rounded-lg overflow-hidden border border-gray-200 bg-gray-100">
                        <span class="flatsome-badge-sale">-${discountPct}%</span>
                        <img src="${driveImgUrl(item.fileId, 900)}"
                            onerror="handleImgError(this, '${item.fileId}', '${item.name.replace(/'/g, '')}')"
                            alt="${item.name}" class="w-full aspect-square object-cover">
                    </div>
                    <div class="space-y-3">
                        <div class="text-[11px] font-semibold uppercase text-brand">${item.groupTitle} • ${item.subCategory}</div>
                        <h3 class="text-base sm:text-lg font-bold text-gray-900 leading-snug">${item.name}</h3>
                        <div class="flex items-baseline gap-2">
                            <span class="text-xs text-gray-400 line-through">${formatVND(item.oldPrice)}</span>
                            <span class="text-lg font-extrabold text-red-600">${formatVND(item.price)}</span>
                            <span class="text-xs text-gray-500">${item.unit}</span>
                        </div>
                        <p class="text-xs sm:text-sm text-gray-600 leading-relaxed">${item.desc}</p>
                        <div class="text-xs text-gray-600 bg-gray-50 p-3 rounded-lg border border-gray-100 space-y-1">
                            <div>• Khảo sát, đo đạc và thiết kế mẫu miễn phí</div>
                            <div>• Bảo hành kỹ thuật & đèn LED từ 12 – 24 tháng</div>
                            <div>• Hotline/Zalo tư vấn nhanh: <strong class="text-brand">0977.737.199</strong></div>
                        </div>
                        <div class="flex flex-wrap gap-2 pt-1">
                            <button type="button" onclick="addToCart('${item.id}'); closeModal();"
                                class="flex-1 py-2.5 px-3 rounded-lg bg-brand hover-bg-brand-dark text-white text-xs sm:text-sm font-bold transition">
                                <i class="fa-solid fa-cart-plus mr-1"></i>Thêm vào giỏ
                            </button>
                            <button type="button" onclick="selectQuoteService('${item.name.replace(/'/g, '')}'); closeModal();"
                                class="flex-1 py-2.5 px-3 rounded-lg bg-amber-500 hover:bg-amber-600 text-gray-950 text-xs sm:text-sm font-bold transition">
                                Nhận báo giá
                            </button>
                        </div>
                    </div>
                </div>
            `;
            detailModal.classList.remove('hidden');
            detailModal.classList.add('flex');
        }

        function openProjectModal(projectId) {
            const p = COMPLETED_PROJECTS.find(x => x.id === projectId);
            if (!p) return;
            detailModalBody.innerHTML = `
                <div class="space-y-3">
                    <div class="rounded-lg overflow-hidden bg-gray-100 border border-gray-200">
                        <img src="${driveImgUrl(p.fileId, 1000)}"
                            onerror="handleImgError(this, '${p.fileId}', '${p.name.replace(/'/g, '')}')"
                            alt="${p.name}" class="w-full max-h-[380px] object-cover">
                    </div>
                    <div class="text-xs font-bold uppercase text-brand">${p.category}</div>
                    <h3 class="text-lg font-bold text-gray-900">${p.name}</h3>
                    <p class="text-sm text-gray-600 leading-relaxed">${p.desc}</p>
                    <div class="flex items-center justify-between pt-2 border-t border-gray-100 text-xs text-gray-500">
                        <span><i class="fa-solid fa-location-dot text-brand mr-1"></i>${p.location}</span>
                        <button type="button" onclick="selectQuoteService('${p.name.replace(/'/g, '')}'); closeModal();"
                            class="px-4 py-2 rounded-lg bg-brand text-white font-semibold hover-bg-brand-dark">Đặt làm mẫu tương tự</button>
                    </div>
                </div>
            `;
            detailModal.classList.remove('hidden');
            detailModal.classList.add('flex');
        }

        function openBlogModal(postId) {
            const post = BLOG_POSTS.find(x => x.id === postId);
            if (!post) return;
            detailModalBody.innerHTML = `
                <div class="space-y-3">
                    <div class="text-xs font-semibold text-brand uppercase">${post.catLabel} • ${post.date}</div>
                    <h3 class="text-lg sm:text-xl font-bold text-gray-900 leading-snug">${post.title}</h3>
                    <img src="${driveImgUrl(post.fileId, 900)}"
                        onerror="handleImgError(this, '${post.fileId}', 'Tin tức')"
                        alt="${post.title}" class="w-full max-h-[300px] object-cover rounded-lg border border-gray-200">
                    <p class="text-sm text-gray-700 leading-relaxed">${post.summary}</p>
                    <p class="text-sm text-gray-700 leading-relaxed">${post.content}</p>
                    <div class="pt-3 border-t border-gray-100 flex justify-end">
                        <a href="#form-bao-gia" onclick="closeModal()"
                            class="px-4 py-2 rounded-lg bg-brand text-white text-xs font-semibold hover-bg-brand-dark">Liên hệ tư vấn miễn phí</a>
                    </div>
                </div>
            `;
            detailModal.classList.remove('hidden');
            detailModal.classList.add('flex');
        }

        function selectQuoteService(serviceName) {
            const noteEl = document.getElementById('qNote');
            noteEl.value = `Tôi cần tư vấn & báo giá hạng mục: ${serviceName}`;
            document.getElementById('form-bao-gia').scrollIntoView({ behavior: 'smooth' });
            document.getElementById('qName').focus();
        }

        // =========================================================
        // 9. TÌM KIẾM SẢN PHẨM TRỰC TIẾP TRÊN HEADER
        // =========================================================
        (function initSearch() {
            const input = document.getElementById('headerSearchInput');
            const dropdown = document.getElementById('searchDropdown');
            const form = document.getElementById('headerSearchForm');

            function renderResults(keyword) {
                const q = keyword.trim().toLowerCase();
                if (!q) {
                    dropdown.classList.add('hidden');
                    return;
                }
                const matches = ALL_PRODUCTS.filter(p =>
                    p.name.toLowerCase().includes(q) ||
                    p.subCategory.toLowerCase().includes(q) ||
                    p.groupTitle.toLowerCase().includes(q)
                );

                if (matches.length === 0) {
                    dropdown.innerHTML = `<div class="p-3 text-xs text-gray-500 text-center">Không tìm thấy sản phẩm phù hợp với "${keyword}"</div>`;
                } else {
                    dropdown.innerHTML = matches.slice(0, 8).map(item => `
                        <button type="button" onclick="openProductModal('${item.id}'); document.getElementById('searchDropdown').classList.add('hidden');"
                            class="w-full text-left flex items-center gap-2.5 p-2.5 hover:bg-emerald-50 border-b border-gray-100 last:border-0 transition">
                            <img src="${driveImgUrl(item.fileId, 120)}"
                                onerror="handleImgError(this, '${item.fileId}', 'SP')"
                                alt="${item.name}" class="w-10 h-10 rounded object-cover shrink-0 bg-gray-100">
                            <div class="min-w-0 flex-1">
                                <div class="text-xs font-semibold text-gray-800 truncate">${item.name}</div>
                                <div class="text-[11px] font-bold text-red-600">${formatVND(item.price)} ${item.unit}</div>
                            </div>
                        </button>
                    `).join('');
                }
                dropdown.classList.remove('hidden');
            }

            input.addEventListener('input', e => renderResults(e.target.value));
            form.addEventListener('submit', e => {
                e.preventDefault();
                renderResults(input.value);
            });
            document.addEventListener('click', e => {
                if (!form.contains(e.target) && !dropdown.contains(e.target)) {
                    dropdown.classList.add('hidden');
                }
            });
        })();

        // =========================================================
        // 10. LỌC DANH MỤC SẢN PHẨM, BÀI VIẾT, FORM BÁO GIÁ & MOBILE MENU
        // =========================================================
        document.querySelectorAll('.cat-filter-btn').forEach(btn => {
            btn.addEventListener('click', () => {
                document.querySelectorAll('.cat-filter-btn').forEach(b => {
                    b.classList.remove('bg-brand', 'text-white');
                    b.classList.add('bg-gray-100', 'text-gray-700');
                });
                btn.classList.add('bg-brand', 'text-white');
                btn.classList.remove('bg-gray-100', 'text-gray-700');
                renderServiceSections(btn.dataset.filter);
            });
        });

        document.querySelectorAll('.blog-cat-btn').forEach(btn => {
            btn.addEventListener('click', () => {
                const cat = btn.dataset.blogCat;
                document.querySelectorAll('.blog-cat-btn').forEach(b => {
                    const active = b.dataset.blogCat === cat;
                    b.classList.toggle('bg-brand', active);
                    b.classList.toggle('text-white', active);
                    b.classList.toggle('bg-white', !active);
                    b.classList.toggle('text-gray-700', !active);
                });
                renderBlogPosts(cat);
            });
        });

        // Xử lý Form yêu cầu báo giá
        document.getElementById('quoteRequestForm').addEventListener('submit', function (e) {
            e.preventDefault();
            const name = document.getElementById('qName').value.trim();
            const phone = document.getElementById('qPhone').value.trim();
            if (!name || !phone) {
                showToast('Vui lòng nhập đầy đủ Họ tên và Số điện thoại.');
                return;
            }
            showToast(`Cảm ơn ${name}! Quảng Cáo Trúc Linh sẽ gọi lại số ${phone} ngay.`);
            this.reset();
        });

        // Mobile Drawer
        const mobileDrawer = document.getElementById('mobileDrawer');
        const mobileDrawerOverlay = document.getElementById('mobileDrawerOverlay');

        function openMobileDrawer() {
            mobileDrawerOverlay.classList.remove('hidden');
            mobileDrawer.classList.remove('-translate-x-full');
        }

        function closeMobileDrawer() {
            mobileDrawerOverlay.classList.add('hidden');
            mobileDrawer.classList.add('-translate-x-full');
        }

        document.getElementById('mobileMenuBtn').addEventListener('click', openMobileDrawer);
        document.getElementById('closeMobileDrawer').addEventListener('click', closeMobileDrawer);
        mobileDrawerOverlay.addEventListener('click', closeMobileDrawer);
        document.querySelectorAll('.mobile-nav-link').forEach(link => {
            link.addEventListener('click', closeMobileDrawer);
        });

        // Nút cuộn lên đầu trang
        const scrollTopBtn = document.getElementById('scrollTopBtn');
        window.addEventListener('scroll', () => {
            if (window.scrollY > 360) {
                scrollTopBtn.classList.remove('hidden');
                scrollTopBtn.classList.add('flex');
            } else {
                scrollTopBtn.classList.add('hidden');
                scrollTopBtn.classList.remove('flex');
            }
        });
        scrollTopBtn.addEventListener('click', () => window.scrollTo({ top: 0, behavior: 'smooth' }));

        // Tự động dò màu chủ đạo từ logo (chạy ngầm an toàn, không ảnh hưởng ảnh hiển thị nếu bị chặn CORS)
        function detectBrandColorFromLogo() {
            try {
                const probe = new Image();
                probe.crossOrigin = 'anonymous';
                probe.onload = function () {
                    try {
                        const canvas = document.createElement('canvas');
                        const ctx = canvas.getContext('2d');
                        canvas.width = 40;
                        canvas.height = 40;
                        ctx.drawImage(probe, 0, 0, 40, 40);
                        const data = ctx.getImageData(0, 0, 40, 40).data;
                        let rSum = 0, gSum = 0, bSum = 0, count = 0;
                        for (let i = 0; i < data.length; i += 4) {
                            const r = data[i], g = data[i + 1], b = data[i + 2], a = data[i + 3];
                            if (a < 180) continue;
                            const max = Math.max(r, g, b), min = Math.min(r, g, b);
                            if (max - min > 35 && max < 245 && min < 180) {
                                rSum += r; gSum += g; bSum += b; count++;
                            }
                        }
                        if (count > 20) {
                            const r = Math.max(15, Math.min(180, Math.round(rSum / count)));
                            const g = Math.max(15, Math.min(160, Math.round(gSum / count)));
                            const b = Math.max(15, Math.min(160, Math.round(bSum / count)));
                            document.documentElement.style.setProperty('--brand-primary', `rgb(${r}, ${g}, ${b})`);
                            document.documentElement.style.setProperty('--brand-primary-dark', `rgb(${Math.max(0, r - 25)}, ${Math.max(0, g - 25)}, ${Math.max(0, b - 25)})`);
                        }
                    } catch (err) { /* Giữ màu mặc định theo thương hiệu Trúc Linh */ }
                };
                probe.src = driveImgUrl('148SSDwwTJHLbvr5I9VKsHR9HX9TCNxrO', 120);
            } catch (e) { /* Bỏ qua an toàn */ }
        }

        // Khởi tạo toàn bộ nội dung khi tải trang
        window.addEventListener('DOMContentLoaded', () => {
            renderServiceSections('all');
            renderProjects();
            renderBlogPosts('all');
            updateCartUI();
            detectBrandColorFromLogo();
        });
    </script>
</body>
</html>
