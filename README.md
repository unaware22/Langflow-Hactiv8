# Security Awareness & Incident Report Assistant

**Developer:** Aditya Nur Lintang  
**Institusi:** Universitas Pancasila  

Project ini merupakan otomatisasi asisten keamanan berbasis AI yang dibangun menggunakan **Langflow** dan metodologi **Retrieval-Augmented Generation (RAG)**. Asisten ini dirancang untuk membantu karyawan mendeteksi email/pesan **phishing** (baik dalam bentuk teks maupun tangkapan layar/gambar), mengecek kepatuhan terhadap kebijakan keamanan perusahaan, serta memandu penanganan insiden (*incident response*).

---

## 1. Arsitektur Workflow Langflow

Workflow pada Langflow terbagi menjadi dua alur utama (*flow*):
1. **Flow 1 (Data Ingestion & Vector Storage):** Memuat dokumen pedoman internal, memotong teks (*chunking*), mengubahnya menjadi vektor embedding, dan menyimpannya ke database vektor.
2. **Flow 2 (RAG & Interactive Assistant):** Menerima pesan/gambar dari pengguna, mengambil konteks pedoman relevan dari database vektor, dan menghasilkan jawaban teranalisis menggunakan LLM.

<p align="center">
  <img src="Assets/workflow.png" width="700" alt="Langflow Architecture Diagram" />
</p>
<p>
  <b>Penjelasan gambar diatas:</b> Tampilan canvas Langflow yang memuat Flow 1 (penyimpanan data kebijakan ke database vektor Astra DB menggunakan model Google Generative AI Embeddings) dan Flow 2 (asisten AI interaktif berbasis Gemini 1.5 Flash yang terhubung dengan Astra DB untuk RAG, Prompt Template, serta Chat Input/Output).
</p>

---

## 2. Knowledge Base & Basis Pengetahuan

Asisten ini dibekali dengan 3 dokumen acuan internal yang dimasukkan ke dalam Astra DB:
* **`Phishing_Identification_Guide.txt`**: Berisi definisi phishing, *red flags* (ketidaksesuaian domain pengirim, urgensi palsu, permintaan kredensial, tautan mencurigakan, lampiran berbahaya), serta kewajiban pelaporan.
* **`Incident_Response_SOP.txt`**: Berisi langkah penanganan awal (*containment*) bagi karyawan, alur eskalasi pelaporan (Jira Service Desk, Slack `#it-support`, email IT), dan tindakan pemantauan oleh tim SOC/SIEM (Wazuh).
* **`Company_Security_Policy.txt`**: Berisi kebijakan klasifikasi data (Public, Internal, Confidential), aturan penggunaan perangkat kerja/VPN, serta larangan pengiriman data sensitif ke email pribadi.

---

## 3. Hasil Pengujian & Skenario Penggunaan

### Skenario 1: Analisis Pelanggaran Kebijakan Keamanan (Data Leakage)
Pengujian untuk mengecek respon AI ketika karyawan bertanya mengenai pengiriman *source code* ke email pribadi.

<p align="center">
  <img src="Assets/skenario1.png" width="700" alt="Skenario Pelanggaran Kebijakan" />
</p>
<p>
  <b>Penjelasan gambar diatas:</b> AI berhasil mendeteksi potensi kebocoran data (Data Leakage) sesuai dengan <code>Company_Security_Policy.txt</code>, menjelaskan risiko keamanan akun pribadi, melarang pengiriman source code ke email pribadi, serta menawarkan pembuatan tiket laporan insiden ke tim IT/SOC.
</p>

---

### Skenario 2: Identifikasi Email Phishing Teks (Spoofing & Urgensi Palsu)
Pengujian analisis pesan teks berisi permintaan reset password mendesak dengan link shortener (`bit.ly`).

<p align="center">
  <img src="Assets/skenario2.png" width="700" alt="Skenario Phishing Teks" />
</p>
<p>
  <b>Penjelasan gambar diatas:</b> AI mengidentifikasi pesan sebagai indikasi phishing berdasarkan dua kriteria dalam <code>Phishing_Identification_Guide.txt</code>: penggunaan domain tak resmi/link shortener dan taktik intimidasi/urgensi palsu. AI memberikan instruksi penanganan awal (jangan klik link, putuskan koneksi internet jika terlanjur) serta penawaran eskalasi tiket insiden.
</p>

---

### Skenario 3: Analisis Gambar Screenshot Email (Email Legitim Kelas / Training)
Pengujian multimodal di mana karyawan mengunggah tangkapan layar (screenshot) email pengingat kelas IT Programming.

<p align="center">
  <img src="Assets/skenario3.png" width="700" alt="Skenario Screenshot Email Legitim" />
</p>
<p>
  <b>Penjelasan gambar diatas:</b> AI menganalisis gambar email yang diunggah dan menyimpulkan bahwa email tersebut AMAN (Legitim). AI memverifikasi domain pengirim (<code>@hacktiv8.com</code>) dan tautan Zoom (<code>us0web.zoom.us</code>) serta memberikan tips cara memeriksa tautan pendek secara aman.
</p>

---

### Skenario 4: Analisis Gambar Screenshot Email (Undangan Google Family)
Pengujian multimodal untuk memeriksa screenshot email undangan grup keluarga dari Google.

<p align="center">
  <img src="Assets/skenario4.png" width="700" alt="Skenario Undangan Google Family" />
</p>
<p>
  <b>Penjelasan gambar diatas:</b> AI menganalisis gambar email dan mengonfirmasi bahwa email berasal dari domain resmi Google (<code>families-noreply@google.com</code>) dan merupakan fitur resmi. AI juga memberikan saran penggunaan email kantor dan panduan jika pengirim tidak dikenal.
</p>

---

## 4. Spesifikasi Komponen & Teknologi

* **Automation Engine:** Langflow (`Starter Project / Security Awareness & Incident Report Assistant`)
* **LLM Engine:** Google Generative AI (`gemini-1.5-flash`)
* **Embedding Model:** Google Generative AI Embeddings (`text-embedding-004`)
* **Vector Store:** DataStax Astra DB
* **Text Splitter:** Recursive Character Text Splitter (`Chunk Size: 1000`, `Overlap: 200`)
