import tkinter as tk
import tkinter.font as tkfont
from tkinter import ttk, messagebox
import json
import os
from datetime import datetime

FILE_DATA = "data_sikakul.json"

# Palet warna Modern Blue
NAVY = "#163A5F"
NAVY_DARK = "#1F3041"
BLUE = "#2878B5"
BLUE_LIGHT = "#EAF3FB"
BG = "#F4F7FB"
WHITE = "#FFFFFF"
TEXT = "#243447"
MUTED = "#718096"
BORDER = "#DCE5EF"
GREEN = "#23865B"
RED = "#C74646"
RED_LIGHT = "#FDECEC"
ORANGE = "#D98324"
NOTE_BG = "#FFF6E5"
NOTE_BORDER = "#F2D9A6"

BASE_DIR = os.path.dirname(os.path.abspath(__file__))
FILE_LOGO = os.path.join(BASE_DIR, "logo.png")   # taruh logo.png satu folder dengan file ini

KELAS_DASAR = ["A", "B", "C", "D"]
KELAS_WARNA = {"A": BLUE, "B": GREEN, "C": "#8B69B0", "D": ORANGE}
HARI_LIST = ["Senin", "Selasa", "Rabu", "Kamis", "Jumat", "Sabtu", "Minggu"]

# Teks catatan yang tampil di bawah tabel halaman "Jadwal per Kelas"
CATATAN_PERKELAS = (
    "ℹ  Catatan: Mata kuliah Pendidikan Agama menyesuaikan dengan "
    "agama masing-masing mahasiswa."
)


class Jadwal:
    """Mewakili satu data jadwal perkuliahan."""

    def __init__(self, kelas, mata_kuliah, hari, mulai, selesai, ruangan, dosen):
        self.kelas = kelas
        self.mata_kuliah = mata_kuliah
        self.hari = hari
        self.mulai = mulai
        self.selesai = selesai
        self.ruangan = ruangan
        self.dosen = dosen

    def ke_dict(self):
        return {
            "kelas": self.kelas,
            "mata_kuliah": self.mata_kuliah,
            "hari": self.hari,
            "mulai": self.mulai,
            "selesai": self.selesai,
            "ruangan": self.ruangan,
            "dosen": self.dosen
        }


class AplikasiSICAKUL:
    def __init__(self, root):
        self.root = root
        self.root.title("SICAKUL | Manajemen Jadwal Perkuliahan")
        self.root.geometry("1240x760")
        self.root.minsize(1000, 660)
        self.root.configure(bg=BG)

        try:
            self.ikon_jendela = tk.PhotoImage(file=FILE_LOGO)
            self.root.iconphoto(True, self.ikon_jendela)
        except tk.TclError:
            pass  # logo belum ada, pakai ikon bawaan

        self.daftar_jadwal = []
        self.indeks_dipilih = None
        self.halaman_aktif = None

        self.var_kelas = tk.StringVar()
        self.var_matkul = tk.StringVar()
        self.var_hari = tk.StringVar(value="Senin")
        self.var_mulai = tk.StringVar()
        self.var_selesai = tk.StringVar()
        self.var_ruangan = tk.StringVar()
        self.var_dosen = tk.StringVar()
        self.var_cari = tk.StringVar()
        self.var_filter_kelas = tk.StringVar(value="Semua")
        self.var_lintas = tk.BooleanVar(value=False)  # False = bentrok dihitung per kelas saja

        self.atur_style()
        self.buat_kerangka()
        self.muat_data()
        self.tampilkan_dashboard()
        self.root.after(60000, self.refresh_otomatis)

    # ------------------------------------------------------------------ STYLE
    def atur_style(self):
        style = ttk.Style()
        style.theme_use("clam")

        style.configure(
            "Treeview", background=WHITE, foreground=TEXT, fieldbackground=WHITE,
            rowheight=34, borderwidth=0, font=("Segoe UI", 9)
        )
        style.configure(
            "Treeview.Heading", background=BLUE_LIGHT, foreground=NAVY,
            font=("Segoe UI", 9, "bold"), relief="flat", padding=(8, 10)
        )
        style.map(
            "Treeview",
            background=[("selected", "#D7E9F8")],
            foreground=[("selected", NAVY_DARK)]
        )
        style.configure(
            "Modern.TCombobox", fieldbackground=WHITE, background=WHITE,
            foreground=TEXT, padding=7
        )
        style.configure("TNotebook", background=BG, borderwidth=0)
        style.configure(
            "TNotebook.Tab", background=BLUE_LIGHT, foreground=NAVY,
            padding=(18, 9), font=("Segoe UI", 9, "bold")
        )
        style.map(
            "TNotebook.Tab",
            background=[("selected", BLUE)],
            foreground=[("selected", WHITE)]
        )

    # --------------------------------------------------------------- KERANGKA
    def buat_kerangka(self):
        self.sidebar = tk.Frame(self.root, bg=NAVY_DARK, width=225)
        self.sidebar.pack(side="left", fill="y")
        self.sidebar.pack_propagate(False)

        logo = tk.Frame(self.sidebar, bg=NAVY_DARK)
        logo.pack(fill="x", padx=20, pady=(25, 30))
        try:
            self.img_logo = tk.PhotoImage(file=FILE_LOGO)
            # perkecil bila terlalu besar: subsample(2, 2) = setengah ukuran
            if self.img_logo.width() > 60:
                faktor = max(1, self.img_logo.width() // 48)
                self.img_logo = self.img_logo.subsample(faktor, faktor)
            tk.Label(logo, image=self.img_logo, bg=NAVY_DARK).pack(side="left", padx=(0, 10))
        except tk.TclError:
            pass  # tanpa logo, hanya teks

        tk.Label(
            logo, text="SICAKUL" if hasattr(self, "img_logo") else "▦  SICAKUL",
            bg=NAVY_DARK, fg=WHITE, font=("Segoe UI", 19, "bold")
        ).pack(anchor="w")
        tk.Label(
            logo, text="MANAJEMEN JADWAL KULIAH", bg=NAVY_DARK,
            fg="#B8CBE0", font=("Segoe UI", 7, "bold")
        ).pack(anchor="w", padx=3, pady=(5, 0))

        tk.Label(
            self.sidebar, text="MENU UTAMA", bg=NAVY_DARK, fg="#91A9C2",
            font=("Segoe UI", 8, "bold")
        ).pack(anchor="w", padx=20, pady=(0, 10))

        self.tombol_nav = {}
        menu = [
            ("dashboard", "⌂", "Dashboard"),
            ("jadwal", "▤", "Kelola Jadwal"),
            ("perkelas", "▣", "Jadwal per Kelas"),
            ("bentrok", "⚠", "Jadwal Bentrok"),
        ]
        for halaman, ikon, teks in menu:
            tombol = tk.Button(
                self.sidebar, text=f"  {ikon}     {teks}",
                command=lambda h=halaman: self.navigasi(h),
                anchor="w", bg=NAVY_DARK, fg="#E4EDF6",
                activebackground=BLUE, activeforeground=WHITE,
                relief="flat", bd=0, padx=15, pady=13,
                font=("Segoe UI", 10), cursor="hand2"
            )
            tombol.pack(fill="x", padx=10, pady=3)
            tombol.bind(
                "<Enter>",
                lambda e, h=halaman, t=tombol:
                    t.configure(bg="#1B4268") if self.halaman_aktif != h else None
            )
            tombol.bind(
                "<Leave>",
                lambda e, h=halaman, t=tombol:
                    t.configure(bg=NAVY_DARK) if self.halaman_aktif != h else None
            )
            self.tombol_nav[halaman] = tombol

        bagian_bawah = tk.Frame(self.sidebar, bg=NAVY_DARK)
        bagian_bawah.pack(side="bottom", fill="x", padx=20, pady=20)
        tk.Label(
            bagian_bawah, text="SICAKUL Desktop", bg=NAVY_DARK,
            fg="#B8CBE0", font=("Segoe UI", 9, "bold")
        ).pack(anchor="w")
        tk.Label(
            bagian_bawah, text="Python • Tkinter", bg=NAVY_DARK,
            fg="#91A9C2", font=("Segoe UI", 8)
        ).pack(anchor="w", pady=(3, 0))

        self.area_utama = tk.Frame(self.root, bg=BG)
        self.area_utama.pack(side="left", fill="both", expand=True)

        self.header = tk.Frame(self.area_utama, bg=WHITE, height=68)
        self.header.pack(fill="x")
        self.header.pack_propagate(False)

        self.label_halaman = tk.Label(
            self.header, text="Dashboard", bg=WHITE, fg=NAVY,
            font=("Segoe UI", 16, "bold")
        )
        self.label_halaman.pack(side="left", padx=28)

        self.label_tanggal = tk.Label(
            self.header, text=datetime.now().strftime("%d %B %Y"),
            bg=WHITE, fg=MUTED, font=("Segoe UI", 9)
        )
        self.label_tanggal.pack(side="right", padx=28)

        self.konten = tk.Frame(self.area_utama, bg=BG)
        self.konten.pack(fill="both", expand=True, padx=25, pady=22)

    def navigasi(self, halaman):
        if halaman == "dashboard":
            self.tampilkan_dashboard()
        elif halaman == "jadwal":
            self.tampilkan_halaman_jadwal()
        elif halaman == "perkelas":
            self.tampilkan_halaman_perkelas()
        elif halaman == "bentrok":
            self.tampilkan_halaman_bentrok()

    def atur_nav_aktif(self, halaman):
        for nama, tombol in self.tombol_nav.items():
            if nama == halaman:
                tombol.configure(bg=BLUE, fg=WHITE)
            else:
                tombol.configure(bg=NAVY_DARK, fg="#E4EDF6")

    def bersihkan_konten(self):
        # hapus referensi tabel lama agar tidak error saat pindah halaman
        if hasattr(self, "tabel"):
            del self.tabel
        for widget in self.konten.winfo_children():
            widget.destroy()

    def judul_bagian(self, judul, keterangan):
        tk.Label(
            self.konten, text=judul, bg=BG, fg=NAVY,
            font=("Segoe UI", 17, "bold")
        ).pack(anchor="w")
        tk.Label(
            self.konten, text=keterangan, bg=BG, fg=MUTED,
            font=("Segoe UI", 9)
        ).pack(anchor="w", pady=(4, 18))

    def buat_kartu_statistik(self, induk, judul, nilai, ikon, warna):
        kartu = tk.Frame(induk, bg=WHITE, highlightbackground=BORDER, highlightthickness=1)
        kartu.pack(side="left", fill="both", expand=True, padx=(0, 12))
        isi = tk.Frame(kartu, bg=WHITE)
        isi.pack(fill="both", padx=17, pady=16)

        tk.Label(
            isi, text=ikon, bg=BLUE_LIGHT, fg=warna,
            font=("Segoe UI", 17, "bold"), width=3, height=1
        ).pack(anchor="w")
        tk.Label(
            isi, text=nilai, bg=WHITE, fg=NAVY, font=("Segoe UI", 23, "bold")
        ).pack(anchor="w", pady=(10, 0))
        tk.Label(
            isi, text=judul, bg=WHITE, fg=MUTED, font=("Segoe UI", 9)
        ).pack(anchor="w", pady=(2, 0))

    def buat_tabel(self, induk, kolom, judul, lebar, tinggi=8, rata_kiri=()):
        """Membuat Treeview + scrollbar vertikal & horizontal, mengembalikan Treeview."""
        area = tk.Frame(induk, bg=WHITE)
        area.pack(fill="both", expand=True, padx=15, pady=(0, 10))
        area.grid_rowconfigure(0, weight=1)
        area.grid_columnconfigure(0, weight=1)

        tabel = ttk.Treeview(area, columns=kolom, show="headings", height=tinggi)
        for nama in kolom:
            tabel.heading(nama, text=judul[nama])
            tabel.column(
                nama, width=lebar.get(nama, 100),
                anchor="w" if nama in rata_kiri else "center"
            )
        tabel.grid(row=0, column=0, sticky="nsew")

        sb_y = ttk.Scrollbar(area, orient="vertical", command=tabel.yview)
        sb_x = ttk.Scrollbar(area, orient="horizontal", command=tabel.xview)
        tabel.configure(yscrollcommand=sb_y.set, xscrollcommand=sb_x.set)
        sb_y.grid(row=0, column=1, sticky="ns")
        sb_x.grid(row=1, column=0, sticky="ew")

        tabel.tag_configure("bentrok", background=RED_LIGHT, foreground=RED)
        return tabel

    def sesuaikan_lebar(self, tabel, minimum=60, maksimum=600):
        """Lebar kolom otomatis mengikuti teks terpanjang, dan tinggi baris
        otomatis mengikuti jumlah baris teks terbanyak (untuk sel multi-baris,
        misalnya beberapa nama dosen dalam satu jadwal)."""
        font_isi = tkfont.Font(font=("Segoe UI", 9))
        font_judul = tkfont.Font(font=("Segoe UI", 9, "bold"))
        maks_baris = 1

        for kol in tabel["columns"]:
            lebar = font_judul.measure(tabel.heading(kol)["text"]) + 36
            for item in tabel.get_children():
                baris_teks = str(tabel.set(item, kol)).splitlines() or [""]
                maks_baris = max(maks_baris, len(baris_teks))
                for teks in baris_teks:
                    lebar = max(lebar, font_isi.measure(teks.strip()) + 36)
            lebar = min(max(lebar, minimum), maksimum)
            # minwidth = lebar -> kolom tidak terpotong, muncul scroll horizontal bila perlu
            tabel.column(kol, width=lebar, minwidth=lebar)

        # tinggi baris mengikuti jumlah baris teks terbanyak
        tinggi = max(34, maks_baris * font_isi.metrics("linespace") + 16)
        nama_style = f"Baris{maks_baris}.Treeview"
        ttk.Style().configure(nama_style, rowheight=tinggi)
        tabel.configure(style=nama_style)

    # ---------------------------------------------------------------- UTILITAS
    @staticmethod
    def urutan_hari(hari):
        try:
            return HARI_LIST.index(hari)
        except ValueError:
            return 99

    @staticmethod
    def ubah_ke_menit(jam):
        waktu = datetime.strptime(jam, "%H:%M")
        return waktu.hour * 60 + waktu.minute

    def daftar_kelas(self):
        """Kelas dasar A-D + kelas lain yang ada di data."""
        kelas = list(KELAS_DASAR)
        for j in self.daftar_jadwal:
            k = j.kelas.strip().upper()
            if k and k not in kelas:
                kelas.append(k)
        return kelas

    def alasan_bentrok(self, a, b):
        """Alasan bentrok antara dua jadwal (kosong = tidak bentrok).

        Mode per kelas (default): hanya jadwal DALAM kelas yang sama yang
        dibandingkan. Mode lintas kelas (opsional): ruangan atau dosen yang
        sama di kelas berbeda juga dihitung bentrok.
        """
        if a.hari != b.hari:
            return []
        try:
            tumpang = (self.ubah_ke_menit(a.mulai) < self.ubah_ke_menit(b.selesai)
                       and self.ubah_ke_menit(b.mulai) < self.ubah_ke_menit(a.selesai))
        except ValueError:
            return []
        if not tumpang:
            return []

        kelas_sama = a.kelas.strip().upper() == b.kelas.strip().upper()
        if kelas_sama:
            return [f"Jam kuliah kelas {a.kelas.strip().upper()} tumpang tindih"]

        alasan = []
        if self.var_lintas.get():
            if a.ruangan.strip().lower() == b.ruangan.strip().lower():
                alasan.append(f"Ruangan {a.ruangan} dipakai bersamaan")
            if a.dosen.strip().lower() == b.dosen.strip().lower():
                alasan.append(f"Dosen {a.dosen} mengajar bersamaan")
        return alasan

    def deteksi_bentrok(self):
        """Daftar semua pasangan bentrok: (indeks_a, indeks_b, [alasan])."""
        hasil = []
        n = len(self.daftar_jadwal)
        for i in range(n):
            for j in range(i + 1, n):
                alasan = self.alasan_bentrok(self.daftar_jadwal[i], self.daftar_jadwal[j])
                if alasan:
                    hasil.append((i, j, alasan))
        return hasil

    def indeks_bentrok(self):
        semua = set()
        for i, j, _ in self.deteksi_bentrok():
            semua.add(i)
            semua.add(j)
        return semua

    # --------------------------------------------------------------- DASHBOARD
    def menit_sekarang(self):
        sekarang = datetime.now()
        return sekarang.hour * 60 + sekarang.minute

    def jadwal_hari_ini(self):
        """(semua jadwal hari ini, jadwal yang belum selesai) -- urut jam lalu kelas."""
        hari_ini = HARI_LIST[datetime.now().weekday()]
        sekarang = self.menit_sekarang()
        semua, aktif = [], []
        for i, j in enumerate(self.daftar_jadwal):
            if j.hari != hari_ini:
                continue
            semua.append((i, j))
            try:
                if self.ubah_ke_menit(j.selesai) > sekarang:   # sudah lewat jam selesai -> hilang
                    aktif.append((i, j))
            except ValueError:
                aktif.append((i, j))
        urut = lambda it: (it[1].mulai, it[1].kelas.strip().upper())
        return sorted(semua, key=urut), sorted(aktif, key=urut)

    def refresh_otomatis(self):
        """Segarkan dashboard tiap menit supaya jadwal yang selesai otomatis hilang."""
        if self.halaman_aktif == "dashboard":
            self.tampilkan_dashboard()
        self.root.after(60000, self.refresh_otomatis)

    def buat_banner(self):
        hari_ini = HARI_LIST[datetime.now().weekday()]
        _, sisa = self.jadwal_hari_ini()
        jml = len(sisa)

        banner = tk.Frame(self.konten, bg=NAVY, height=105)
        banner.pack(fill="x", pady=(0, 18))
        banner.pack_propagate(False)

        kiri = tk.Frame(banner, bg=NAVY)
        kiri.pack(side="left", padx=26, pady=18)
        tk.Label(
            kiri, text="Selamat datang di SICAKUL 👋", bg=NAVY, fg=WHITE,
            font=("Segoe UI", 16, "bold")
        ).pack(anchor="w")
        tk.Label(
            kiri, text=f"Hari ini {hari_ini} • {jml} jadwal kuliah tersisa",
            bg=NAVY, fg="#B8CBE0", font=("Segoe UI", 10)
        ).pack(anchor="w", pady=(4, 0))

        kanan = tk.Frame(banner, bg=NAVY)
        kanan.pack(side="right", padx=26)
        tk.Button(
            kanan, text="+ Tambah Jadwal", command=self.tampilkan_halaman_jadwal,
            bg=WHITE, fg=NAVY, activebackground=BLUE_LIGHT, relief="flat", bd=0,
            padx=14, pady=9, font=("Segoe UI", 9, "bold"), cursor="hand2"
        ).pack(side="left", padx=4)
        tk.Button(
            kanan, text="⚠ Cek Bentrok", command=self.tampilkan_halaman_bentrok,
            bg=BLUE, fg=WHITE, activebackground=NAVY_DARK, activeforeground=WHITE,
            relief="flat", bd=0, padx=14, pady=9,
            font=("Segoe UI", 9, "bold"), cursor="hand2"
        ).pack(side="left", padx=4)

    def gambar_grafik_kelas(self, induk):
        canvas = tk.Canvas(induk, bg=WHITE, height=190, highlightthickness=0)
        canvas.pack(fill="both", expand=True, padx=15, pady=(0, 15))

        kelas = self.daftar_kelas()
        jumlah = [
            sum(1 for j in self.daftar_jadwal if j.kelas.strip().upper() == k)
            for k in kelas
        ]
        maks = max(jumlah + [1])
        lebar_bar, jarak, dasar = 55, 30, 155

        canvas.create_line(15, dasar, 15 + len(kelas) * (lebar_bar + jarak) + 20, dasar, fill=BORDER)
        for n, (k, v) in enumerate(zip(kelas, jumlah)):
            x = 30 + n * (lebar_bar + jarak)
            tinggi = max(v / maks * 110, 3)  # minimal 3px supaya bar kosong tetap terlihat
            warna = KELAS_WARNA.get(k, BLUE) if v else BORDER
            canvas.create_rectangle(x, dasar - tinggi, x + lebar_bar, dasar, fill=warna, outline="")
            canvas.create_text(
                x + lebar_bar / 2, dasar - tinggi - 11, text=str(v),
                fill=NAVY, font=("Segoe UI", 10, "bold")
            )
            canvas.create_text(
                x + lebar_bar / 2, dasar + 15, text=f"Kelas {k}",
                fill=MUTED, font=("Segoe UI", 9)
            )

    def tampilkan_dashboard(self):
        self.halaman_aktif = "dashboard"
        self.label_halaman.config(text="Dashboard")
        self.atur_nav_aktif("dashboard")
        self.bersihkan_konten()
        self.buat_banner()

        total_jadwal = len(self.daftar_jadwal)
        jml_kelas = len(set(j.kelas.strip().upper() for j in self.daftar_jadwal))
        jml_matkul = len(set(j.mata_kuliah.lower() for j in self.daftar_jadwal))
        jml_bentrok = len(self.deteksi_bentrok())

        kartu = tk.Frame(self.konten, bg=BG)
        kartu.pack(fill="x", pady=(0, 18))
        self.buat_kartu_statistik(kartu, "Total Jadwal", total_jadwal, "▤", BLUE)
        self.buat_kartu_statistik(kartu, "Jumlah Kelas", jml_kelas, "▣", GREEN)
        self.buat_kartu_statistik(kartu, "Mata Kuliah", jml_matkul, "▧", "#8B69B0")
        self.buat_kartu_statistik(
            kartu, "Jadwal Bentrok", jml_bentrok, "⚠", RED if jml_bentrok else GREEN
        )

        hari_ini = HARI_LIST[datetime.now().weekday()]
        bentrok = self.indeks_bentrok()
        bawah = tk.Frame(self.konten, bg=BG)
        bawah.pack(fill="both", expand=True)

        # Kiri: jadwal hari ini
        kiri = tk.Frame(bawah, bg=WHITE, highlightbackground=BORDER, highlightthickness=1)
        kiri.pack(side="left", fill="both", expand=True, padx=(0, 12))
        tk.Label(
            kiri, text=f"Jadwal Hari Ini  •  {hari_ini}", bg=WHITE, fg=NAVY,
            font=("Segoe UI", 12, "bold")
        ).pack(anchor="w", padx=18, pady=(16, 8))

        semua_hari_ini, hari_ini_list = self.jadwal_hari_ini()
        sekarang = self.menit_sekarang()
        if not hari_ini_list:
            pesan = ("✅\nSemua kuliah hari ini sudah selesai" if semua_hari_ini
                     else "🎉\nTidak ada kuliah hari ini")
            tk.Label(
                kiri, text=pesan, bg=WHITE, fg=MUTED,
                font=("Segoe UI", 11), justify="center"
            ).pack(expand=True)
        for i, j in hari_ini_list[:5]:
            salah = i in bentrok
            try:
                berlangsung = self.ubah_ke_menit(j.mulai) <= sekarang < self.ubah_ke_menit(j.selesai)
            except ValueError:
                berlangsung = False
            warna_bg = RED_LIGHT if salah else BLUE_LIGHT
            baris = tk.Frame(kiri, bg=warna_bg)
            baris.pack(fill="x", padx=18, pady=4)
            tk.Label(
                baris, text=f"{j.mulai}\n{j.selesai}",
                bg=RED if salah else (GREEN if berlangsung else BLUE), fg=WHITE,
                font=("Segoe UI", 9, "bold"), width=7
            ).pack(side="left", fill="y")
            info = tk.Frame(baris, bg=warna_bg)
            info.pack(side="left", padx=12, pady=8)
            tk.Label(
                info, text=j.mata_kuliah + ("   ⚠ bentrok" if salah else "")
                          + ("   ● Sedang berlangsung" if berlangsung else ""),
                bg=warna_bg, fg=RED if salah else NAVY, font=("Segoe UI", 10, "bold")
            ).pack(anchor="w")
            tk.Label(
                info, text=f"Kelas {j.kelas} • {j.ruangan} • {j.dosen}",
                bg=warna_bg, fg=MUTED, font=("Segoe UI", 8), justify="left"
            ).pack(anchor="w")
        if len(hari_ini_list) > 5:
            tk.Label(
                kiri, text=f"+ {len(hari_ini_list) - 5} jadwal lainnya", bg=WHITE,
                fg=MUTED, font=("Segoe UI", 8)
            ).pack(anchor="w", padx=18, pady=(2, 10))

        # Kanan: grafik jadwal per kelas
        kanan = tk.Frame(bawah, bg=WHITE, highlightbackground=BORDER, highlightthickness=1)
        kanan.pack(side="left", fill="both", expand=True)
        tk.Label(
            kanan, text="Jadwal per Kelas", bg=WHITE, fg=NAVY, font=("Segoe UI", 12, "bold")
        ).pack(anchor="w", padx=18, pady=(16, 8))
        self.gambar_grafik_kelas(kanan)

    # ------------------------------------------------------------ KELOLA JADWAL
    def buat_label_entry(self, induk, teks, variabel, baris, kolom, lebar=24):
        tk.Label(
            induk, text=teks, bg=WHITE, fg=TEXT, font=("Segoe UI", 9, "bold")
        ).grid(row=baris, column=kolom, sticky="w", padx=8, pady=(8, 4))
        entry = tk.Entry(
            induk, textvariable=variabel, width=lebar,
            font=("Segoe UI", 9), bg="#FBFDFF", fg=TEXT,
            relief="solid", bd=1, highlightthickness=1,
            highlightbackground=BORDER, highlightcolor=BLUE, insertbackground=TEXT
        )
        entry.grid(row=baris + 1, column=kolom, sticky="ew", padx=8, pady=(0, 8), ipady=6)
        return entry

    def buat_tombol(self, induk, teks, perintah, warna=BLUE):
        return tk.Button(
            induk, text=teks, command=perintah, bg=warna, fg=WHITE,
            activebackground=NAVY, activeforeground=WHITE, relief="flat", bd=0,
            padx=13, pady=9, font=("Segoe UI", 9, "bold"), cursor="hand2"
        )

    def tampilkan_halaman_jadwal(self):
        self.halaman_aktif = "jadwal"
        self.label_halaman.config(text="Kelola Jadwal")
        self.atur_nav_aktif("jadwal")
        self.bersihkan_konten()
        self.judul_bagian(
            "Kelola Jadwal Perkuliahan",
            "Tambah, ubah, hapus, dan cari jadwal. Baris merah = jadwal bentrok."
        )

        form = tk.Frame(self.konten, bg=WHITE, highlightbackground=BORDER, highlightthickness=1)
        form.pack(fill="x", pady=(0, 16))
        tk.Label(
            form, text="Form Data Jadwal", bg=WHITE, fg=NAVY, font=("Segoe UI", 11, "bold")
        ).grid(row=0, column=0, columnspan=6, sticky="w", padx=15, pady=(12, 2))

        for kolom in range(6):
            form.grid_columnconfigure(kolom, weight=1)

        # Kelas sebagai combobox (A, B, C, D, bisa juga diketik)
        tk.Label(form, text="Kelas", bg=WHITE, fg=TEXT, font=("Segoe UI", 9, "bold")).grid(
            row=1, column=0, sticky="w", padx=8, pady=(8, 4)
        )
        ttk.Combobox(
            form, textvariable=self.var_kelas, values=self.daftar_kelas(),
            style="Modern.TCombobox", width=20
        ).grid(row=2, column=0, sticky="ew", padx=8, pady=(0, 8))

        self.buat_label_entry(form, "Mata Kuliah", self.var_matkul, 1, 1)

        tk.Label(form, text="Hari", bg=WHITE, fg=TEXT, font=("Segoe UI", 9, "bold")).grid(
            row=1, column=2, sticky="w", padx=8, pady=(8, 4)
        )
        ttk.Combobox(
            form, textvariable=self.var_hari, state="readonly", values=HARI_LIST,
            style="Modern.TCombobox", width=20
        ).grid(row=2, column=2, sticky="ew", padx=8, pady=(0, 8))

        self.buat_label_entry(form, "Jam Mulai (HH:MM)", self.var_mulai, 1, 3)
        self.buat_label_entry(form, "Jam Selesai (HH:MM)", self.var_selesai, 1, 4)
        self.buat_label_entry(form, "Ruangan", self.var_ruangan, 1, 5)
        self.buat_label_entry(form, "Dosen", self.var_dosen, 3, 0)

        tombol = tk.Frame(form, bg=WHITE)
        tombol.grid(row=5, column=0, columnspan=6, sticky="w", padx=8, pady=(3, 13))
        self.buat_tombol(tombol, "+ Tambah", self.tambah_jadwal, GREEN).pack(side="left", padx=4)
        self.buat_tombol(tombol, "✎ Simpan Edit", self.edit_jadwal, BLUE).pack(side="left", padx=4)
        self.buat_tombol(tombol, "Hapus", self.hapus_jadwal, RED).pack(side="left", padx=4)
        self.buat_tombol(tombol, "Kosongkan", self.kosongkan_form, "#718096").pack(side="left", padx=4)

        panel_tabel = tk.Frame(self.konten, bg=WHITE, highlightbackground=BORDER, highlightthickness=1)
        panel_tabel.pack(fill="both", expand=True)

        baris_atas = tk.Frame(panel_tabel, bg=WHITE)
        baris_atas.pack(fill="x", padx=15, pady=12)
        tk.Label(
            baris_atas, text="Daftar Jadwal", bg=WHITE, fg=NAVY, font=("Segoe UI", 11, "bold")
        ).pack(side="left")

        tk.Label(
            baris_atas, text="Kelas:", bg=WHITE, fg=MUTED, font=("Segoe UI", 9)
        ).pack(side="left", padx=(25, 6))
        combo_filter = ttk.Combobox(
            baris_atas, textvariable=self.var_filter_kelas, state="readonly",
            values=["Semua"] + self.daftar_kelas(), width=8
        )
        combo_filter.pack(side="left")
        combo_filter.bind("<<ComboboxSelected>>", lambda e: self.tampilkan_data())

        tk.Label(
            baris_atas, text="Cari mata kuliah:", bg=WHITE, fg=MUTED, font=("Segoe UI", 9)
        ).pack(side="left", padx=(20, 6))
        cari = tk.Entry(
            baris_atas, textvariable=self.var_cari, width=22,
            font=("Segoe UI", 9), relief="solid", bd=1,
            highlightthickness=1, highlightbackground=BORDER
        )
        cari.pack(side="left", ipady=5)
        cari.bind("<KeyRelease>", lambda event: self.tampilkan_data())

        kolom = ("kelas", "matkul", "hari", "mulai", "selesai", "ruangan", "dosen")
        judul = {"kelas": "Kelas", "matkul": "Mata Kuliah", "hari": "Hari",
                 "mulai": "Mulai", "selesai": "Selesai", "ruangan": "Ruangan", "dosen": "Dosen"}
        lebar = {"kelas": 75, "matkul": 175, "hari": 85, "mulai": 75,
                 "selesai": 75, "ruangan": 90, "dosen": 145}
        self.tabel = self.buat_tabel(panel_tabel, kolom, judul, lebar, tinggi=7, rata_kiri=("matkul", "ruangan", "dosen"))
        self.tabel.bind("<<TreeviewSelect>>", self.pilih_data)

        self.label_status = tk.Label(
            panel_tabel, text="", bg=WHITE, fg=MUTED, font=("Segoe UI", 8), anchor="w"
        )
        self.label_status.pack(fill="x", padx=16, pady=(0, 10))
        self.tampilkan_data()

    # ------------------------------------------------------ JADWAL PER KELAS
    def tampilkan_halaman_perkelas(self):
        self.halaman_aktif = "perkelas"
        self.label_halaman.config(text="Jadwal per Kelas")
        self.atur_nav_aktif("perkelas")
        self.bersihkan_konten()
        self.judul_bagian(
            "Jadwal per Kelas",
            "Jadwal dipisah berdasarkan kelas. Baris merah = jadwal yang bentrok."
        )

        # Catatan di BAWAH tabel. Harus di-pack dengan side="bottom" SEBELUM
        # notebook (yang expand=True), supaya tidak tertutup dan selalu terlihat.
        catatan = tk.Frame(
            self.konten, bg=NOTE_BG,
            highlightbackground=NOTE_BORDER, highlightthickness=1
        )
        catatan.pack(side="bottom", fill="x", pady=(12, 0))
        tk.Label(
            catatan, text=CATATAN_PERKELAS, bg=NOTE_BG, fg=ORANGE,
            font=("Segoe UI", 9, "bold"), anchor="w"
        ).pack(fill="x", padx=14, pady=8)

        notebook = ttk.Notebook(self.konten)
        notebook.pack(fill="both", expand=True)

        bentrok = self.indeks_bentrok()
        kolom = ("hari", "waktu", "matkul", "ruangan", "dosen", "status")
        judul = {"hari": "Hari", "waktu": "Waktu", "matkul": "Mata Kuliah",
                 "ruangan": "Ruangan", "dosen": "Dosen", "status": "Status"}
        lebar = {"hari": 90, "waktu": 120, "matkul": 230, "ruangan": 100,
                 "dosen": 170, "status": 90}

        for kelas in self.daftar_kelas():
            data = [(i, j) for i, j in enumerate(self.daftar_jadwal)
                    if j.kelas.strip().upper() == kelas]
            data.sort(key=lambda it: (self.urutan_hari(it[1].hari), it[1].mulai))
            jml_bentrok = sum(1 for i, _ in data if i in bentrok)

            tab = tk.Frame(notebook, bg=WHITE)
            teks_tab = f"Kelas {kelas} ({len(data)})"
            notebook.add(tab, text=teks_tab)

            info = f"{len(data)} jadwal"
            if jml_bentrok:
                info += f"  •  ⚠ {jml_bentrok} jadwal bentrok"
            tk.Label(
                tab, text=info, bg=WHITE, fg=RED if jml_bentrok else MUTED,
                font=("Segoe UI", 9, "bold"), anchor="w"
            ).pack(fill="x", padx=16, pady=(14, 8))

            tabel = self.buat_tabel(tab, kolom, judul, lebar, tinggi=12, rata_kiri=("matkul", "ruangan", "dosen"))
            for i, j in data:
                tabel.insert(
                    "", "end",
                    values=(j.hari, f"{j.mulai} - {j.selesai}", j.mata_kuliah,
                            j.ruangan, j.dosen, "⚠ Bentrok" if i in bentrok else "✓ Aman"),
                    tags=("bentrok",) if i in bentrok else ()
                )
            self.sesuaikan_lebar(tabel)
            if not data:
                tk.Label(
                    tab, text=f"Belum ada jadwal untuk kelas {kelas}.",
                    bg=WHITE, fg=MUTED, font=("Segoe UI", 9)
                ).pack(pady=10)

    # ------------------------------------------------------- JADWAL BENTROK
    def tampilkan_halaman_bentrok(self):
        self.halaman_aktif = "bentrok"
        self.label_halaman.config(text="Jadwal Bentrok")
        self.atur_nav_aktif("bentrok")
        self.bersihkan_konten()
        self.judul_bagian(
            "Jadwal Bentrok per Kelas",
            "Bentrok dicek di dalam masing-masing kelas. Jadwal kelas lain tidak ikut dibandingkan."
        )

        tk.Checkbutton(
            self.konten, text="Deteksi juga lintas kelas (ruangan atau dosen yang sama)",
            variable=self.var_lintas, command=self.tampilkan_halaman_bentrok,
            bg=BG, fg=TEXT, activebackground=BG, selectcolor=WHITE,
            font=("Segoe UI", 9), cursor="hand2"
        ).pack(anchor="w", pady=(0, 10))

        hasil = self.deteksi_bentrok()

        def kelas_dari(indeks):
            return self.daftar_jadwal[indeks].kelas.strip().upper()

        def ringkas(j):
            return f"{j.mata_kuliah} • {j.mulai}-{j.selesai} • {j.ruangan} • {j.dosen}"

        kolom = ("no", "kelas", "hari", "jadwal1", "jadwal2", "alasan")
        judul = {"no": "No", "kelas": "Kelas", "hari": "Hari", "jadwal1": "Jadwal 1",
                 "jadwal2": "Jadwal 2", "alasan": "Penyebab Bentrok"}
        lebar = {"no": 40, "kelas": 80, "hari": 75, "jadwal1": 250, "jadwal2": 250, "alasan": 230}

        def isi_tab(tab, pasangan):
            tk.Label(
                tab,
                text=(f"⚠ {len(pasangan)} pasangan jadwal bentrok." if pasangan
                      else "✓ Tidak ada jadwal bentrok."),
                bg=WHITE, fg=RED if pasangan else GREEN,
                font=("Segoe UI", 10, "bold"), anchor="w"
            ).pack(fill="x", padx=16, pady=(14, 8))
            tabel = self.buat_tabel(
                tab, kolom, judul, lebar, tinggi=12,
                rata_kiri=("jadwal1", "jadwal2", "alasan")
            )
            for no, (i, k, alasan) in enumerate(pasangan, start=1):
                a, b = self.daftar_jadwal[i], self.daftar_jadwal[k]
                label_kelas = kelas_dari(i) if kelas_dari(i) == kelas_dari(k) \
                    else f"{kelas_dari(i)} & {kelas_dari(k)}"
                tabel.insert(
                    "", "end",
                    values=(no, label_kelas, a.hari, ringkas(a), ringkas(b), "; ".join(alasan)),
                    tags=("bentrok",)
                )
            self.sesuaikan_lebar(tabel)

        notebook = ttk.Notebook(self.konten)
        notebook.pack(fill="both", expand=True)

        tab_semua = tk.Frame(notebook, bg=WHITE)
        notebook.add(tab_semua, text=f"Semua ({len(hasil)})")
        isi_tab(tab_semua, hasil)

        for kelas in self.daftar_kelas():
            pasangan = [h for h in hasil if kelas in (kelas_dari(h[0]), kelas_dari(h[1]))]
            tab = tk.Frame(notebook, bg=WHITE)
            notebook.add(tab, text=f"Kelas {kelas} ({len(pasangan)})")
            isi_tab(tab, pasangan)

    # ---------------------------------------------------------- VALIDASI & CRUD
    def validasi_form(self):
        kelas = self.var_kelas.get().strip().upper()
        matkul = self.var_matkul.get().strip()
        hari = self.var_hari.get().strip()
        mulai = self.var_mulai.get().strip()
        selesai = self.var_selesai.get().strip()
        ruangan = self.var_ruangan.get().strip()
        dosen = self.var_dosen.get().strip()

        if not all([kelas, matkul, hari, mulai, selesai, ruangan, dosen]):
            messagebox.showwarning("Data belum lengkap", "Semua kolom harus diisi.")
            return None

        try:
            menit_mulai = self.ubah_ke_menit(mulai)
            menit_selesai = self.ubah_ke_menit(selesai)
        except ValueError:
            messagebox.showerror(
                "Format waktu salah",
                "Gunakan format 24 jam HH:MM, contoh 08:00 atau 13:30."
            )
            return None

        if menit_mulai >= menit_selesai:
            messagebox.showerror("Waktu tidak valid", "Jam selesai harus setelah jam mulai.")
            return None

        return Jadwal(kelas, matkul, hari, mulai, selesai, ruangan, dosen)

    def cek_bentrok(self, jadwal_baru, abaikan_indeks=None):
        """Daftar pesan bentrok antara jadwal baru dan jadwal yang sudah ada."""
        pesan = []
        for indeks, lama in enumerate(self.daftar_jadwal):
            if indeks == abaikan_indeks:
                continue
            for alasan in self.alasan_bentrok(jadwal_baru, lama):
                pesan.append(f"• {alasan} dengan {lama.kelas.upper()} - {lama.mata_kuliah} "
                             f"({lama.mulai}-{lama.selesai})")
        return pesan

    def konfirmasi_bentrok(self, pesan):
        """True jika tidak bentrok atau user memilih tetap menyimpan."""
        if not pesan:
            return True
        return messagebox.askyesno(
            "Jadwal bentrok",
            "Jadwal ini bentrok:\n\n" + "\n".join(pesan) +
            "\n\nTetap simpan? (bisa dilihat di menu Jadwal Bentrok)"
        )

    def tambah_jadwal(self):
        jadwal = self.validasi_form()
        if jadwal is None:
            return
        if not self.konfirmasi_bentrok(self.cek_bentrok(jadwal)):
            return

        self.daftar_jadwal.append(jadwal)
        self.simpan_data()
        self.tampilkan_data()
        self.kosongkan_form()
        messagebox.showinfo("Berhasil", "Jadwal berhasil ditambahkan.")

    def edit_jadwal(self):
        if self.indeks_dipilih is None:
            messagebox.showwarning("Pilih data", "Pilih jadwal pada tabel yang ingin diedit.")
            return
        jadwal = self.validasi_form()
        if jadwal is None:
            return
        if not self.konfirmasi_bentrok(self.cek_bentrok(jadwal, self.indeks_dipilih)):
            return

        self.daftar_jadwal[self.indeks_dipilih] = jadwal
        self.simpan_data()
        self.tampilkan_data()
        self.kosongkan_form()
        messagebox.showinfo("Berhasil", "Jadwal berhasil diperbarui.")

    def hapus_jadwal(self):
        if self.indeks_dipilih is None:
            messagebox.showwarning("Pilih data", "Pilih jadwal pada tabel yang ingin dihapus.")
            return
        if messagebox.askyesno("Konfirmasi", "Yakin ingin menghapus jadwal ini?"):
            del self.daftar_jadwal[self.indeks_dipilih]
            self.simpan_data()
            self.tampilkan_data()
            self.kosongkan_form()
            messagebox.showinfo("Berhasil", "Jadwal berhasil dihapus.")

    def pilih_data(self, event=None):
        pilihan = self.tabel.selection()
        if not pilihan:
            return
        self.indeks_dipilih = int(pilihan[0])
        j = self.daftar_jadwal[self.indeks_dipilih]
        self.var_kelas.set(j.kelas)
        self.var_matkul.set(j.mata_kuliah)
        self.var_hari.set(j.hari)
        self.var_mulai.set(j.mulai)
        self.var_selesai.set(j.selesai)
        self.var_ruangan.set(j.ruangan)
        self.var_dosen.set(j.dosen)

    def kosongkan_form(self):
        self.var_kelas.set("")
        self.var_matkul.set("")
        self.var_hari.set("Senin")
        self.var_mulai.set("")
        self.var_selesai.set("")
        self.var_ruangan.set("")
        self.var_dosen.set("")
        self.indeks_dipilih = None
        if hasattr(self, "tabel"):
            for item in self.tabel.selection():
                self.tabel.selection_remove(item)

    def tampilkan_data(self):
        if not hasattr(self, "tabel") or not self.tabel.winfo_exists():
            return

        for item in self.tabel.get_children():
            self.tabel.delete(item)

        kata_kunci = self.var_cari.get().strip().lower()
        filter_kelas = self.var_filter_kelas.get()
        bentrok = self.indeks_bentrok()
        urutan = sorted(
            enumerate(self.daftar_jadwal),
            key=lambda item: (item[1].kelas.strip().upper(),
                              self.urutan_hari(item[1].hari), item[1].mulai)
        )

        for indeks, j in urutan:
            if filter_kelas != "Semua" and j.kelas.strip().upper() != filter_kelas:
                continue
            if kata_kunci and kata_kunci not in j.mata_kuliah.lower() \
                    and kata_kunci not in j.kelas.lower():
                continue
            self.tabel.insert(
                "", "end", iid=str(indeks),
                values=(j.kelas, j.mata_kuliah, j.hari, j.mulai, j.selesai, j.ruangan, j.dosen),
                tags=("bentrok",) if indeks in bentrok else ()
            )

        self.sesuaikan_lebar(self.tabel)
        self.label_status.config(
            text=(f"Menampilkan {len(self.tabel.get_children())} dari {len(self.daftar_jadwal)} jadwal"
                  f"  •  {len(bentrok)} jadwal terindikasi bentrok (baris merah).")
        )

    # ------------------------------------------------------------ PENYIMPANAN
    def simpan_data(self):
        try:
            with open(FILE_DATA, "w", encoding="utf-8") as file:
                json.dump(
                    [j.ke_dict() for j in self.daftar_jadwal],
                    file, indent=4, ensure_ascii=False
                )
        except OSError as error:
            messagebox.showerror("Gagal menyimpan", f"Data tidak dapat disimpan:\n{error}")

    def muat_data(self):
        if not os.path.exists(FILE_DATA):
            return
        try:
            with open(FILE_DATA, "r", encoding="utf-8") as file:
                data = json.load(file)
            for item in data:
                self.daftar_jadwal.append(
                    Jadwal(
                        item["kelas"], item["mata_kuliah"], item["hari"],
                        item["mulai"], item["selesai"], item["ruangan"], item["dosen"]
                    )
                )
        except (OSError, json.JSONDecodeError, KeyError, TypeError) as error:
            messagebox.showerror("Gagal membaca data", f"Data tidak dapat dibaca:\n{error}")


if __name__ == "__main__":
    root = tk.Tk()
    aplikasi = AplikasiSICAKUL(root)
    root.mainloop()
