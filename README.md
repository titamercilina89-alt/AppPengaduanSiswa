import gradio as gr
import pandas as pd
from datetime import datetime

# ================= ==========================================
# 1. DATABASE SEDERHANA (CSV)
# ============================================================
DATABASE_FILE = "data_pengaduan.csv"

# Inisialisasi file CSV jika belum ada (ditambahkan kolom Catatan_BK)
try:
    df_existing = pd.read_csv(DATABASE_FILE)
    # Pastikan kolom baru ada jika menggunakan file lama
    if "Catatan BK" not in df_existing.columns:
        df_existing["Catatan BK"] = "Belum ada catatan dari Guru BK."
        df_existing.to_csv(DATABASE_FILE, index=False)
except FileNotFoundError:
    df_init = pd.DataFrame(columns=[
        "ID Laporan", "Tanggal", "Nama Siswa", "Kelas",
        "Kategori", "Detail Kejadian", "Lokasi", "Urgensi",
        "Status", "Catatan BK"
    ])
    df_init.to_csv(DATABASE_FILE, index=False)

# ================= ==========================================
# 2. LOGIKA & FUNGSI APLIKASI
# ============================================================
def simpan_pengaduan(nama, kelas, anonim, kategori, deskripsi, lokasi, urgensi):
    if not deskripsi.strip():
        return "❌ *Mohon isi deskripsi kejadian terlebih dahulu!*", None

    nama_final = "Anonim (Rahasia)" if anonim else (nama if nama.strip() else "Siswa (Tanpa Nama)")
    kelas_final = "-" if anonim else (kelas if kelas.strip() else "-")

    timestamp = datetime.now().strftime("%Y-%m-%d %H:%M:%S")
    id_laporan = f"RPT-{datetime.now().strftime('%m%d%H%M%S')}"

    data_baru = {
        "ID Laporan": id_laporan,
        "Tanggal": timestamp,
        "Nama Siswa": nama_final,
        "Kelas": kelas_final,
        "Kategori": kategori,
        "Detail Kejadian": deskripsi,
        "Lokasi": lokasi,
        "Urgensi": urgensi,
        "Status": "🟡 Baru (Menunggu Respon BK)",
        "Catatan BK": "Laporan telah diterima. Guru BK sedang mempelajari kasus ini."
    }

    df = pd.read_csv(DATABASE_FILE)
    df = pd.concat([df, pd.DataFrame([data_baru])], ignore_index=True)
    df.to_csv(DATABASE_FILE, index=False)

    pesan_sukses = f"✅ *Laporan Berhasil Terkirim!\n\n🆔 **KODE UNIK LAPORAN:* {id_laporan}\n\n*(Simpan ID Laporan di atas untuk mengecek status tindak lanjut dari Guru BK di tab 'Cek Status Laporan')*"
    return pesan_sukses, df

def cek_status_siswa(id_cari):
    """Fungsi untuk Siswa mengecek status laporan menggunakan ID"""
    if not id_cari.strip():
        return "⚠️ *Harap masukkan ID Laporan kamu!*"

    df = pd.read_csv(DATABASE_FILE)
    hasil = df[df["ID Laporan"].astype(str).str.strip() == id_cari.strip()]

    if hasil.empty:
        return f"❌ *ID Laporan {id_cari} tidak ditemukan!*\nPastikan kamu memasukkan kode ID dengan benar (Contoh: RPT-0728103015)."

    data = hasil.iloc[0]

    # Menentukan ikon warna status
    status = data["Status"]
    catatan_bk = data.get("Catatan BK", "Belum ada catatan.")

    tampilan_res = f"""
    ### 📌 *Hasil Pencarian Laporan: {data['ID Laporan']}*

    * *Tanggal Lapor:* {data['Tanggal']}
    * *Kategori:* {data['Kategori']}
    * *Tingkat Urgensi:* {data['Urgensi']}

    ---

    ### 📊 *Status Tindak Lanjut Guru BK:*
    # {status}

    💬 *Pesan/Catatan dari Guru BK:*
    > "{catatan_bk}"
    """
    return tampilan_res

def update_status_bk(id_target, status_baru, catatan_baru):
    """Fungsi untuk Guru BK memperbarui status & catatan laporan"""
    if not id_target.strip():
        return "⚠️ Pilih ID Laporan terlebih dahulu!", muat_data_bk()

    df = pd.read_csv(DATABASE_FILE)
    idx = df[df["ID Laporan"].astype(str).str.strip() == id_target.strip()].index

    if len(idx) == 0:
        return "❌ ID Laporan tidak ditemukan!", muat_data_bk()

    # Update data
    df.loc[idx, "Status"] = status_baru
    df.loc[idx, "Catatan BK"] = catatan_baru
    df.to_csv(DATABASE_FILE, index=False)

    return f"✅ *Status laporan {id_target} berhasil diperbarui menjadi: {status_baru}*", df

def muat_data_bk():
    """Membaca data laporan terbaru untuk tabel Guru BK"""
    return pd.read_csv(DATABASE_FILE)

def dapatkan_daftar_id():
    """Mengambil list ID untuk dropdown Guru BK"""
    df = pd.read_csv(DATABASE_FILE)
    return list(df["ID Laporan"].unique()) if not df.empty else []

# ================= ==========================================
# 3. KUSTOMISASI DESAIN TAMPILAN (CSS WARNA-WARNI)
# ============================================================
custom_css = """
.gradio-container {
    background: linear-gradient(135deg, #a8edd8 0%, #fed6e3 100%) !important;
    font-family: 'Poppins', sans-serif;
}

#header-banner {
    background: linear-gradient(90deg, #87CEEB 0%, #ADD8E6 100%);
    color: white;
    padding: 20px;
    border-radius: 15px;
    text-align: center;
    box-shadow: 0px 4px 10px rgba(0,0,0,0.15);
    margin-bottom: 20px;
}

#header-banner h1 {
    color: #FFD700; /* New color for the main title */
}

.input-card {
    background-color: rgba(255, 255, 255, 0.95);
    border-radius: 15px;
    padding: 20px;
    box-shadow: 0px 4px 12px rgba(0, 0, 0, 0.08);
}

#btn-kirim {
    background: linear-gradient(90deg, #ff758c 0%, #ff7eb3 100%) !important;
    color: white !important;
    font-weight: bold !important;
    border-radius: 10px !important;
    border: none !important;
}

#btn-cek {
    background: linear-gradient(90deg, #42e695 0%, #3bb2b8 100%) !important;
    color: white !important;
    font-weight: bold !important;
    border-radius: 10px !important;
}

#btn-update {
    background: linear-gradient(90deg, #f12711 0%, #f5af19 100%) !important;
    color: white !important;
    font-weight: bold !important;
}
"""

# ================= ==========================================
# 4. ANTARMUKA GRADIO (UI DESIGN)
# ============================================================
with gr.Blocks(css=custom_css, theme=gr.themes.Soft()) as app:

    gr.HTML("""
        <div id=\"header-banner\">
            <h1>🏫 Aplikasi Pengaduan Siswa</h1>
            <p>CURHAT AMAN & CEPAT</p>
        </div>
    """)

    with gr.Tabs():
        # TAB 1: FORM PENGADUAN SISWA
        with gr.TabItem("🛡️ Form Pengaduan Siswa"):
            gr.Markdown("### 💬 Kirimkan Pengaduan atau Curahan Hati Kamu")

            with gr.Row():
                with gr.Column(elem_classes=["input-card"]):
                    gr.Markdown("#### 1. Identitas Pelapor")
                    anonim_check = gr.Checkbox(label="🔒 Kirim Secara Anonim (Rahasiakan Identitas)", value=False)
                    nama_input = gr.Textbox(label="Nama Lengkap", placeholder="Ketik nama kamu...")
                    kelas_input = gr.Textbox(label="Kelas / Jurusan", placeholder="Contoh: X IPA 2")

                    gr.Markdown("#### 2. Kategori Kejadian")
                    kategori_input = gr.Dropdown(
                        choices=["Perundungan (Bullying) Fisik", "Perundungan (Bullying) Verbal", "Cyberbullying (Medsos)", "Fasilitas Sekolah", "Lainnya"],
                        label="Pilih Kategori",
                        value="Perundungan (Bullying) Verbal"
                    )
                    urgensi_input = gr.Radio(
                        choices=["🟢 Biasa", "🟡 Perlu Perhatian", "🔴 DARURAT / Butuh Pertolongan"],
                        label="Tingkat Urgensi",
                        value="🟡 Perlu Perhatian"
                    )

                with gr.Column(elem_classes=["input-card"]):
                    gr.Markdown("#### 3. Detail Kejadian")
                    lokasi_input = gr.Textbox(label="Lokasi Kejadian", placeholder="Contoh: Kantin, Kelas, Lapangan, Instagram")
                    deskripsi_input = gr.Textbox(
                        label="Ceritakan Kronologi Kejadian",
                        placeholder="Tuliskan secara jelas apa yang terjadi dan siapa yang terlibat...",
                        lines=6
                    )

                    submit_btn = gr.Button("🚀 Kirim Laporan Sekarang", elem_id="btn-kirim")

            output_box = gr.Markdown(label="Status Pengiriman")

        # TAB 2: FITUR BARU - CEK STATUS LAPORAN UNTUK SISWA
        with gr.TabItem("🔍 Cek Status Laporan Saya"):
            with gr.Row():
                with gr.Column(elem_classes=["input-card"]):
                    gr.Markdown("### 🔍 Pelacak Status Tindak Lanjut")
                    gr.Markdown("Masukkan Kode *ID Laporan* unik yang kamu dapatkan saat mengirim aduan untuk melihat progres dari Guru BK.")

                    id_search_input = gr.Textbox(label="Masukkan ID Laporan", placeholder="Contoh: RPT-0728103015")
                    cek_btn = gr.Button("🔎 Cek Status Laporan", elem_id="btn-cek")

                with gr.Column(elem_classes=["input-card"]):
                    status_siswa_output = gr.Markdown("Hasil pencarian status akan muncul di sini...")

        # TAB 3: PANEL DASHBOARD & TINDAK LANJUT GURU BK
        with gr.TabItem("📋 Panel Guru BK"):
            gr.Markdown("### 📂 Pusat Kelola Pengaduan & Tindak Lanjut")

            with gr.Row():
                # Form Update Status oleh BK
                with gr.Column(scale=1, elem_classes=["input-card"]):
                    gr.Markdown("#### ✍️ Update Tindak Lanjut Kasus")
                    id_update_input = gr.Dropdown(choices=dapatkan_daftar_id(), label="Pilih ID Laporan yang Ditangani", interactive=True)

                    status_update_input = gr.Dropdown(
                        choices=[
                            "🟡 Baru (Menunggu Respon BK)",
                            "🔵 Diproses / Sedang Investigasi",
                            "🟣 Dalam Pendampingan BK",
                            "🟢 Selesai / Kasus Tuntas",
                            "⚪ Laporan Ditolak / Tidak Valid"
                        ],
                        label="Ubah Status Laporan",
                        value="🔵 Diproses / Sedang Investigasi"
                    )

                    catatan_update_input = gr.Textbox(
                        label="Catatan Balasan untuk Siswa",
                        placeholder="Tuliskan pesan penanganan atau instruksi untuk siswa (misal: 'Silahkan datang ke ruang BK saat jam istirahat')...",
                        lines=4
                    )

                    update_btn = gr.Button("💾 Simpan Perubahan Status", elem_id="btn-update")
                    update_msg = gr.Markdown()

                # Tabel Data Utama
                with gr.Column(scale=2, elem_classes=["input-card"]):
                    gr.Markdown("#### 📊 Seluruh Data Laporan Masuk")
                    refresh_btn = gr.Button("🔄 Refresh Tabel Data", variant="secondary")
                    data_table = gr.DataFrame(value=muat_data_bk(), interactive=False)

    # ================= ==========================================
    # 5. EVENT HANDLERS (INTERAKSI TOMBOL)
    # ============================================================

    # Event Kirim Laporan
    submit_btn.click(
        fn=simpan_pengaduan,
        inputs=[nama_input, kelas_input, anonim_check, kategori_input, deskripsi_input, lokasi_input, urgensi_input],
        outputs=[output_box, data_table]
    ).then(
        fn=lambda: gr.Dropdown(choices=dapatkan_daftar_id()),
        outputs=[id_update_input]
    )

    # Event Cek Status oleh Siswa
    cek_btn.click(
        fn=cek_status_siswa,
        inputs=[id_search_input],
        outputs=[status_siswa_output]
    )

    # Event Update Status oleh Guru BK
    update_btn.click(
        fn=update_status_bk,
        inputs=[id_update_input, status_update_input, catatan_update_input],
        outputs=[update_msg, data_table]
    )

    # Event Refresh Tabel
    refresh_btn.click(
        fn=muat_data_bk,
        outputs=[data_table]
    ).then(
        fn=lambda: gr.Dropdown(choices=dapatkan_daftar_id()),
        outputs=[id_update_input]
    )
# Jalankan Aplikasi
app.launch(share=True, debug=True)
