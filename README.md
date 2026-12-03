```html
<!DOCTYPE html>
<html lang="vi" class="scroll-smooth">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>IndieDev Store — Cửa Hàng Ứng Dụng Độc Lập</title>
    <!-- Tailwind CSS -->
    <script src="https://cdn.tailwindcss.com"></script>
    <!-- Google Fonts: Inter & Plus Jakarta Sans -->
    <link rel="preconnect" href="https://fonts.googleapis.com">
    <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
    <link href="https://fonts.googleapis.com/css2?family=Inter:wght@400;500;600;700&family=Plus+Jakarta+Sans:wght@600;700;800&display=swap" rel="stylesheet">
    <!-- Lucide Icons -->
    <script src="https://unpkg.com/lucide@latest"></script>
    
    <script>
        tailwind.config = {
            darkMode: 'class',
            theme: {
                extend: {
                    fontFamily: {
                        sans: ['Inter', 'sans-serif'],
                        display: ['Plus Jakarta Sans', 'sans-serif'],
                    },
                    colors: {
                        brand: {
                            50: '#eef2ff',
                            100: '#e0e7ff',
                            500: '#6366f1',
                            600: '#4f46e5',
                            700: '#4338ca',
                            900: '#312e81',
                        }
                    },
                    animation: {
                        'fade-in': 'fadeIn 0.25s ease-out forwards',
                        'slide-up': 'slideUp 0.3s cubic-bezier(0.16, 1, 0.3, 1) forwards',
                        'slide-left': 'slideLeft 0.3s cubic-bezier(0.16, 1, 0.3, 1) forwards',
                    },
                    keyframes: {
                        fadeIn: {
                            '0%': { opacity: '0' },
                            '100%': { opacity: '1' },
                        },
                        slideUp: {
                            '0%': { opacity: '0', transform: 'translateY(16px) scale(0.98)' },
                            '100%': { opacity: '1', transform: 'translateY(0) scale(1)' },
                        },
                        slideLeft: {
                            '0%': { transform: 'translateX(100%)' },
                            '100%': { transform: 'translateX(0)' },
                        }
                    }
                }
            }
        }
    </script>
    <style>
        /* Custom scrollbar for sleek UI */
        ::-webkit-scrollbar {
            width: 6px;
            height: 6px;
        }
        ::-webkit-scrollbar-track {
            background: transparent;
        }
        ::-webkit-scrollbar-thumb {
            background: rgba(156, 163, 175, 0.4);
            border-radius: 9999px;
        }
        ::-webkit-scrollbar-thumb:hover {
            background: rgba(156, 163, 175, 0.7);
        }
        .no-scrollbar::-webkit-scrollbar {
            display: none;
        }
        .no-scrollbar {
            -ms-overflow-style: none;
            scrollbar-width: none;
        }
    </style>
</head>
<body class="bg-slate-50 text-slate-900 dark:bg-slate-950 dark:text-slate-100 transition-colors duration-200 antialiased selection:bg-brand-500 selection:text-white">

    <!-- Toast Notification Container (Thay thế cho alert()) -->
    <div id="toast-container" class="fixed bottom-5 right-5 z-[100] flex flex-col gap-2.5 pointer-events-none max-w-sm w-full px-4 sm:px-0"></div>

    <!-- Navigation Bar -->
    <header class="sticky top-0 z-40 w-full backdrop-blur-xl bg-white/80 dark:bg-slate-950/80 border-b border-slate-200/80 dark:border-slate-800/80 transition-colors">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
            <div class="flex items-center justify-between h-16 gap-3">
                <!-- Brand Logo -->
                <a href="#" onclick="resetFilters(event)" class="flex items-center gap-2.5 shrink-0 group">
                    <div class="w-9 h-9 rounded-xl bg-gradient-to-tr from-brand-600 to-violet-500 flex items-center justify-center text-white shadow-md shadow-brand-500/25 group-hover:scale-105 transition-transform">
                        <i data-lucide="layers" class="w-5 h-5"></i>
                    </div>
                    <div class="flex flex-col">
                        <span class="font-display font-bold text-lg tracking-tight leading-none text-slate-900 dark:text-white">Indie<span class="text-brand-600 dark:text-brand-500">Store</span></span>
                        <span class="text-[10px] font-medium text-slate-500 dark:text-slate-400 tracking-wider uppercase mt-0.5">By Creator</span>
                    </div>
                </a>

                <!-- Search Bar (Desktop & Tablet) -->
                <div class="hidden md:flex flex-1 max-w-md mx-4">
                    <div class="relative w-full">
                        <i data-lucide="search" class="w-4 h-4 text-slate-400 absolute left-3.5 top-1/2 -translate-y-1/2 pointer-events-none"></i>
                        <input type="text" id="search-input" oninput="handleSearch(this.value)" placeholder="Tìm kiếm ứng dụng, công cụ, nền tảng..." 
                            class="w-full pl-10 pr-4 py-2 text-sm bg-slate-100/80 dark:bg-slate-900 border border-transparent focus:border-brand-500 focus:bg-white dark:focus:bg-slate-900 rounded-xl outline-none transition-all placeholder:text-slate-400 dark:placeholder:text-slate-500">
                    </div>
                </div>

                <!-- Right Actions -->
                <div class="flex items-center gap-2 sm:gap-3">
                    <!-- My Purchases / Licenses Button -->
                    <button onclick="openLibraryModal()" class="p-2.5 rounded-xl text-slate-600 dark:text-slate-300 hover:bg-slate-100 dark:hover:bg-slate-800/80 transition-colors relative" title="Ứng dụng đã mua">
                        <i data-lucide="key-round" class="w-5 h-5"></i>
                        <span id="library-badge" class="hidden absolute top-1.5 right-1.5 w-2 h-2 rounded-full bg-emerald-500"></span>
                    </button>

                    <!-- Dark Mode Toggle -->
                    <button onclick="toggleDarkMode()" class="p-2.5 rounded-xl text-slate-600 dark:text-slate-300 hover:bg-slate-100 dark:hover:bg-slate-800/80 transition-colors" title="Chuyển giao diện Sáng/Tối">
                        <i data-lucide="moon" class="w-5 h-5 dark:hidden"></i>
                        <i data-lucide="sun" class="w-5 h-5 hidden dark:block text-amber-400"></i>
                    </button>

                    <!-- Shopping Cart Trigger -->
                    <button onclick="toggleCartDrawer(true)" class="relative p-2.5 rounded-xl text-slate-600 dark:text-slate-300 hover:bg-slate-100 dark:hover:bg-slate-800/80 transition-colors" title="Giỏ hàng">
                        <i data-lucide="shopping-bag" class="w-5 h-5"></i>
                        <span id="cart-count" class="absolute -top-0.5 -right-0.5 min-w-[18px] h-[18px] px-1 rounded-full bg-brand-600 text-white text-[11px] font-bold flex items-center justify-center shadow-sm">0</span>
                    </button>

                    <!-- Publish App CTA (Creator Mode) -->
                    <button onclick="openPublishModal()" class="flex items-center gap-1.5 px-3.5 py-2 rounded-xl bg-slate-900 dark:bg-white text-white dark:text-slate-900 hover:bg-slate-800 dark:hover:bg-slate-100 text-sm font-semibold shadow-sm transition-all active:scale-95">
                        <i data-lucide="plus" class="w-4 h-4"></i>
                        <span class="hidden sm:inline">Đăng bán App</span>
                    </button>
                </div>
            </div>

            <!-- Mobile Search Bar -->
            <div class="pb-3 md:hidden">
                <div class="relative w-full">
                    <i data-lucide="search" class="w-4 h-4 text-slate-400 absolute left-3.5 top-1/2 -translate-y-1/2 pointer-events-none"></i>
                    <input type="text" id="mobile-search-input" oninput="handleSearch(this.value)" placeholder="Tìm kiếm ứng dụng..." 
                        class="w-full pl-10 pr-4 py-2 text-sm bg-slate-100 dark:bg-slate-900 border border-transparent focus:border-brand-500 rounded-xl outline-none transition-all">
                </div>
            </div>
        </div>
    </header>

    <!-- Main Content -->
    <main class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 pt-6 pb-20">
        
        <!-- Hero Banner -->
        <section class="relative overflow-hidden rounded-3xl bg-gradient-to-br from-slate-900 via-indigo-950 to-slate-900 text-white p-6 sm:p-10 lg:p-12 mb-10 shadow-xl border border-slate-800">
            <!-- Decorative Glows -->
            <div class="absolute -top-24 -right-24 w-72 h-72 bg-brand-500/30 rounded-full blur-3xl pointer-events-none"></div>
            <div class="absolute -bottom-24 -left-24 w-72 h-72 bg-violet-600/20 rounded-full blur-3xl pointer-events-none"></div>

            <div class="relative z-10 grid lg:grid-cols-12 gap-8 items-center">
                <div class="lg:col-span-7 space-y-5">
                    <div class="inline-flex items-center gap-2 px-3 py-1 rounded-full bg-white/10 border border-white/15 backdrop-blur-md text-xs font-medium text-indigo-200">
                        <span class="w-2 h-2 rounded-full bg-emerald-400 animate-pulse"></span>
                        Phiên bản 2026 • Trực tiếp từ Nhà Phát Triển Độc Lập
                    </div>
                    <h1 class="font-display text-3xl sm:text-4xl lg:text-5xl font-extrabold tracking-tight leading-[1.15]">
                        Phần mềm tinh gọn, <br class="hidden sm:inline">
                        <span class="text-transparent bg-clip-text bg-gradient-to-r from-indigo-300 via-purple-300 to-pink-300">giải quyết vấn đề thực tế.</span>
                    </h1>
                    <p class="text-slate-300 text-sm sm:text-base max-w-xl leading-relaxed">
                        Khám phá bộ sưu tập ứng dụng, công cụ AI và tiện ích đa nền tảng được thiết kế tỉ mỉ, không quảng cáo rác, mua một lần dùng trọn đời hoặc tải miễn phí.
                    </p>
                    <div class="flex flex-wrap items-center gap-3 pt-1">
                        <a href="#app-catalog" class="px-5 py-3 rounded-xl bg-brand-600 hover:bg-brand-500 text-white font-semibold text-sm shadow-lg shadow-brand-600/30 transition-all flex items-center gap-2">
                            <span>Khám phá ứng dụng</span>
                            <i data-lucide="arrow-down-right" class="w-4 h-4"></i>
                        </a>
                        <button onclick="openPublishModal()" class="px-5 py-3 rounded-xl bg-white/10 hover:bg-white/15 border border-white/15 text-white font-semibold text-sm backdrop-blur-md transition-all flex items-center gap-2">
                            <i data-lucide="sparkles" class="w-4 h-4 text-amber-300"></i>
                            <span>Đăng sản phẩm của bạn</span>
                        </button>
                    </div>
                </div>

                <!-- Featured App Spotlight Card -->
                <div class="lg:col-span-5">
                    <div id="hero-featured-card" class="rounded-2xl bg-white/10 backdrop-blur-xl border border-white/15 p-5 shadow-2xl hover:border-white/25 transition-all">
                        <!-- Populated dynamically by JS -->
                    </div>
                </div>
            </div>
        </section>

        <!-- Catalog Controls & Category Filter -->
        <section id="app-catalog" class="space-y-6">
            <div class="flex flex-col sm:flex-row sm:items-center justify-between gap-4">
                <!-- Category Pills -->
                <div id="category-filters" class="flex items-center gap-2 overflow-x-auto no-scrollbar pb-1">
                    <!-- Buttons injected via JS -->
                </div>

                <!-- Sort & Platform Filter -->
                <div class="flex items-center gap-2 self-start sm:self-auto shrink-0">
                    <select id="platform-filter" onchange="handlePlatformFilter(this.value)" class="px-3 py-2 text-xs sm:text-sm font-medium rounded-xl bg-white dark:bg-slate-900 border border-slate-200 dark:border-slate-800 text-slate-700 dark:text-slate-300 outline-none focus:border-brand-500 cursor-pointer">
                        <option value="ALL">Mọi nền tảng</option>
                        <option value="iOS">iOS</option>
                        <option value="Android">Android</option>
                        <option value="Web">Web App</option>
                        <option value="macOS">macOS</option>
                        <option value="Windows">Windows</option>
                    </select>

                    <select id="sort-filter" onchange="handleSortFilter(this.value)" class="px-3 py-2 text-xs sm:text-sm font-medium rounded-xl bg-white dark:bg-slate-900 border border-slate-200 dark:border-slate-800 text-slate-700 dark:text-slate-300 outline-none focus:border-brand-500 cursor-pointer">
                        <option value="featured">Nổi bật nhất</option>
                        <option value="newest">Mới cập nhật</option>
                        <option value="price-asc">Giá: Thấp đến Cao</option>
                        <option value="price-desc">Giá: Cao đến Thấp</option>
                    </select>
                </div>
            </div>

            <!-- Stats & Active Filter Info -->
            <div class="flex items-center justify-between text-xs sm:text-sm text-slate-500 dark:text-slate-400">
                <p>Hiển thị <strong id="app-count-label" class="text-slate-900 dark:text-white font-semibold">0</strong> ứng dụng</p>
                <button id="reset-filter-btn" onclick="resetFilters()" class="hidden text-brand-600 dark:text-brand-400 hover:underline font-medium flex items-center gap-1">
                    <i data-lucide="rotate-ccw" class="w-3.5 h-3.5"></i> Xóa bộ lọc
                </button>
            </div>

            <!-- App Showcase Grid -->
            <div id="apps-grid" class="grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-3 gap-6">
                <!-- App Cards injected via JS -->
            </div>

            <!-- Empty State -->
            <div id="empty-state" class="hidden py-16 text-center rounded-3xl border border-dashed border-slate-300 dark:border-slate-800 bg-white/50 dark:bg-slate-900/30">
                <div class="w-14 h-14 rounded-2xl bg-slate-100 dark:bg-slate-800 text-slate-400 flex items-center justify-center mx-auto mb-4">
                    <i data-lucide="package-search" class="w-7 h-7"></i>
                </div>
                <h3 class="font-display font-bold text-lg text-slate-900 dark:text-white mb-1">Không tìm thấy ứng dụng nào</h3>
                <p class="text-sm text-slate-500 dark:text-slate-400 max-w-md mx-auto mb-5">Thử thay đổi từ khóa tìm kiếm, chọn danh mục khác hoặc tự tay đăng bán ứng dụng mới của bạn ngay bây giờ.</p>
                <button onclick="resetFilters()" class="px-4 py-2 rounded-xl bg-brand-600 text-white text-sm font-semibold hover:bg-brand-500 transition-colors">
                    Xem tất cả ứng dụng
                </button>
            </div>
        </section>
    </main>

    <!-- Footer -->
    <footer class="border-t border-slate-200 dark:border-slate-800/80 bg-white dark:bg-slate-950 py-10">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 flex flex-col sm:flex-row items-center justify-between gap-4 text-sm text-slate-500 dark:text-slate-400">
            <div class="flex items-center gap-2">
                <div class="w-7 h-7 rounded-lg bg-brand-600 flex items-center justify-center text-white">
                    <i data-lucide="layers" class="w-4 h-4"></i>
                </div>
                <span class="font-display font-bold text-slate-900 dark:text-white">IndieStore</span>
                <span>• Cửa hàng ứng dụng chính chủ.</span>
            </div>
            <div class="flex items-center gap-6">
                <button onclick="openLibraryModal()" class="hover:text-brand-600 dark:hover:text-brand-400 transition-colors">Kho License đã mua</button>
                <button onclick="openPublishModal()" class="hover:text-brand-600 dark:hover:text-brand-400 transition-colors">Creator Studio</button>
                <button onclick="resetDemoData()" class="hover:text-rose-500 transition-colors text-xs">Khôi phục dữ liệu mẫu</button>
            </div>
        </div>
    </footer>

    <!-- ===================================================================== -->
    <!-- MODAL 1: APP DETAILS MODAL                                            -->
    <!-- ===================================================================== -->
    <div id="details-modal" class="fixed inset-0 z-50 hidden items-center justify-center p-4 sm:p-6 bg-slate-950/70 backdrop-blur-sm animate-fade-in">
        <div class="relative w-full max-w-3xl max-h-[90vh] overflow-y-auto rounded-3xl bg-white dark:bg-slate-900 border border-slate-200 dark:border-slate-800 shadow-2xl animate-slide-up">
            <!-- Top Sticky Close Bar -->
            <div class="sticky top-0 z-20 flex items-center justify-between px-6 py-4 bg-white/90 dark:bg-slate-900/90 backdrop-blur-md border-b border-slate-100 dark:border-slate-800">
                <span id="modal-category-badge" class="px-3 py-1 rounded-full text-xs font-semibold bg-brand-50 text-brand-600 dark:bg-brand-500/15 dark:text-brand-400">Danh mục</span>
                <div class="flex items-center gap-2">
                    <button id="modal-delete-app-btn" onclick="" class="hidden p-2 rounded-xl text-rose-500 hover:bg-rose-50 dark:hover:bg-rose-500/10 transition-colors" title="Xóa ứng dụng này">
                        <i data-lucide="trash-2" class="w-4 h-4"></i>
                    </button>
                    <button onclick="closeDetailsModal()" class="p-2 rounded-xl text-slate-400 hover:text-slate-700 dark:hover:text-white hover:bg-slate-100 dark:hover:bg-slate-800 transition-colors">
                        <i data-lucide="x" class="w-5 h-5"></i>
                    </button>
                </div>
            </div>

            <div id="details-modal-body" class="p-6 sm:p-8 space-y-8">
                <!-- Content injected dynamically -->
            </div>
        </div>
    </div>

    <!-- ===================================================================== -->
    <!-- MODAL 2: PUBLISH NEW APP MODAL (CREATOR DASHBOARD)                    -->
    <!-- ===================================================================== -->
    <div id="publish-modal" class="fixed inset-0 z-50 hidden items-center justify-center p-4 sm:p-6 bg-slate-950/70 backdrop-blur-sm animate-fade-in">
        <div class="relative w-full max-w-2xl max-h-[90vh] overflow-y-auto rounded-3xl bg-white dark:bg-slate-900 border border-slate-200 dark:border-slate-800 shadow-2xl animate-slide-up">
            <div class="sticky top-0 z-20 flex items-center justify-between px-6 py-4 bg-white/90 dark:bg-slate-900/90 backdrop-blur-md border-b border-slate-100 dark:border-slate-800">
                <div class="flex items-center gap-2.5">
                    <div class="w-8 h-8 rounded-xl bg-brand-600 text-white flex items-center justify-center">
                        <i data-lucide="rocket" class="w-4 h-4"></i>
                    </div>
                    <div>
                        <h2 class="font-display font-bold text-base sm:text-lg text-slate-900 dark:text-white">Đăng Bán Ứng Dụng Mới</h2>
                        <p class="text-xs text-slate-500 dark:text-slate-400">Phát hành trực tiếp lên cửa hàng của bạn</p>
                    </div>
                </div>
                <button onclick="closePublishModal()" class="p-2 rounded-xl text-slate-400 hover:t
