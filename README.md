<!DOCTYPE html>
<html lang="id">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Admin Dashboard</title>
    <script src="https://cdn.tailwindcss.com"></script>
    <script src="https://unpkg.com/lucide@latest"></script>
</head>
<body class="bg-slate-900 text-slate-100 font-sans flex min-h-screen">

    <!-- Sidebar -->
    <aside class="w-64 border-r border-slate-800 p-6 flex flex-col justify-between hidden md:flex">
        <div class="space-y-8">
            <div class="flex items-center space-x-3">
                <div class="w-8 h-8 bg-indigo-500 rounded-lg"></div>
                <span class="font-bold text-xl tracking-wider">ControlHub</span>
            </div>
            <nav class="space-y-2 text-sm text-slate-400">
                <a href="#" class="flex items-center space-x-3 bg-slate-800 text-white px-4 py-3 rounded-xl font-medium">
                    <i data-lucide="layout-dashboard" class="w-5 h-5 text-indigo-400"></i>
                    <span>Overview</span>
                </a>
                <a href="#" class="flex items-center space-x-3 hover:bg-slate-800/50 px-4 py-3 rounded-xl transition">
                    <i data-lucide="users" class="w-5 h-5"></i>
                    <span>Pengguna</span>
                </a>
                <a href="#" class="flex items-center space-x-3 hover:bg-slate-800/50 px-4 py-3 rounded-xl transition">
                    <i data-lucide="settings" class="w-5 h-5"></i>
                    <span>Pengaturan</span>
                </a>
            </nav>
        </div>
        <div class="text-xs text-slate-500">Status Sistem: <span class="text-emerald-400">Normal</span></div>
    </aside>

    <!-- Main Content -->
    <main class="flex-1 p-8">
        <!-- Header Top -->
        <div class="flex justify-between items-center mb-8">
            <div>
                <h1 class="text-2xl font-bold">Ringkasan Sistem</h1>
                <p class="text-slate-400 text-sm">Pantau statistik dan performa secara realtime.</p>
            </div>
            <button class="bg-indigo-600 hover:bg-indigo-700 text-white text-sm px-4 py-2 rounded-lg font-medium transition">
                + Tambah Data
            </button>
        </div>

        <!-- Metric Cards -->
        <div class="grid grid-cols-1 sm:grid-cols-3 gap-6 mb-8">
            <div class="bg-slate-800 p-6 rounded-2xl border border-slate-700">
                <span class="text-xs font-semibold text-slate-400">TOTAL TRAFIK</span>
                <p class="text-3xl font-extrabold mt-2">128,420</p>
                <span class="text-xs text-emerald-400 mt-2 inline-block">↑ +12.5% minggu ini</span>
            </div>
            <div class="bg-slate-800 p-6 rounded-2xl border border-slate-700">
                <span class="text-xs font-semibold text-slate-400">PENGGUNA AKTIF</span>
                <p class="text-3xl font-extrabold mt-2">1,430</p>
                <span class="text-xs text-emerald-400 mt-2 inline-block">↑ +4.2% hari ini</span>
            </div>
            <div class="bg-slate-800 p-6 rounded-2xl border border-slate-700">
                <span class="text-xs font-semibold text-slate-400">RATA-RATA LATENSI</span>
                <p class="text-3xl font-extrabold mt-2">24 ms</p>
                <span class="text-xs text-indigo-400 mt-2 inline-block">Sangat Stabil</span>
            </div>
        </div>

        <!-- Simple Table Placeholder -->
        <div class="bg-slate-800 rounded-2xl border border-slate-700 p-6">
            <h3 class="font-bold mb-4">Aktivitas Terakhir</h3>
            <div class="space-y-4 text-sm">
                <div class="flex justify-between items-center py-2 border-b border-slate-700">
                    <div>
                        <p class="font-medium">Pembaruan Server v2.4</p>
                        <p class="text-xs text-slate-400">Sistem berhasil dikonfigurasi</p>
                    </div>
                    <span class="text-xs bg-emerald-500/10 text-emerald-400 px-2.5 py-1 rounded-full">Selesai</span>
                </div>
                <div class="flex justify-between items-center py-2 border-b border-slate-700">
                    <div>
                        <p class="font-medium">Pengguna Baru Terdaftar</p>
                        <p class="text-xs text-slate-400">user_6021 bergabung ke platform</p>
                    </div>
                    <span class="text-xs bg-blue-500/10 text-blue-400 px-2.5 py-1 rounded-full">Baru</span>
                </div>
            </div>
        </div>
    </main>

    <script>lucide.createIcons();</script>
</body>
</html>
