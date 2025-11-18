# Presensi-Sholat
<!DOCTYPE html>
<html lang="id">
<head>
  <meta charset="UTF-8">
  <title>Presensi Sholat MA 01 MA'ARIF BATU</title>
  <style>
    body { font-family: Arial, sans-serif; background: #f4f6f9; text-align: center; padding: 30px; }
    h1 { color: #2c3e50; }
    form, .filter { margin: 20px auto; padding: 20px; background: #fff; border-radius: 8px; width: 350px; box-shadow: 0 2px 6px rgba(0,0,0,0.1); }
    select, button { width: 100%; padding: 10px; margin: 8px 0; border-radius: 5px; border: 1px solid #ccc; }
    button { background: #27ae60; color: white; border: none; cursor: pointer; }
    button:hover { background: #219150; }
    table { margin: 20px auto; border-collapse: collapse; width: 90%; background: #fff; box-shadow: 0 2px 6px rgba(0,0,0,0.1); }
    th, td { border: 1px solid #ccc; padding: 10px; text-align: center; }
    th { background: #2c3e50; color: white; }
  </style>
</head>
<body>
  <h1>Presensi Sholat MA 01 MA'ARIF BATU</h1>
  
  <!-- Form Presensi -->
  <form id="presensiForm">
    <select id="kelas" required>
      <option value="">-- Pilih Kelas --</option>
      <option value="10">Kelas 10</option>
      <option value="11">Kelas 11</option>
      <option value="12">Kelas 12</option>
    </select>
    <select id="nama" required>
      <option value="">-- Pilih Nama Siswa --</option>
    </select>
    <select id="jenisSholat" required>
      <option value="">-- Pilih Sholat --</option>
      <option value="Sholat Dhuha">Sholat Dhuha</option>
      <option value="Sholat Dhuhur">Sholat Dhuhur</option>
    </select>
    <button type="submit">Presensi</button>
  </form>

  <!-- Filter Kelas -->
  <div class="filter">
    <label for="filterKelas"><strong>Filter Daftar Hadir:</strong></label>
    <select id="filterKelas">
      <option value="all">Semua Kelas</option>
      <option value="10">Kelas 10</option>
      <option value="11">Kelas 11</option>
      <option value="12">Kelas 12</option>
    </select>
    <button onclick="exportCSV()">Export ke Excel (CSV)</button>
  </div>

  <!-- Tabel Presensi -->
  <h2>Daftar Hadir</h2>
  <table id="daftarHadir">
    <thead>
      <tr>
        <th>Kelas</th>
        <th>Nama</th>
        <th>Sholat</th>
        <th>Waktu</th>
        <th>Status</th>
      </tr>
    </thead>
    <tbody></tbody>
  </table>

  <script>
    // Daftar nama siswa per kelas
    const siswa = {
      "10": ["Ajeng Larassati Ningrum","Chandra Anjar Wijaya","Divia Andini","Faqih Izzul Islam","Kharisma",
             "Kirana Radisti Catur Aura Putri","Mariyah Ulfa","Muhammad Rahmad Dani","Muhammad Zibran Akbar",
             "Nuril Rahmawati","Putri Aurora Kholidia Maghfiroh","Rozita Azyan","Sunaryo Purwito"],
      "11": ["Chinta Agus Firnanda Putri","Dianti Anggun Pratiwi","Elinda Windy Afrista","Gibran Arrasy Yudistira",
             "Gilang Chandra Permana","Kelfin Bayu Krisna","Keysa Qhotrunda Sakinah R","Laura Adinda Hanavisa",
             "Moch Tegar Wahyudi","M. Aditya Ferdiansyah","M. Chabibul Fatichudin","M. Rizky Rezzandi",
             "Pradita Afif Nindya Reva","Rian Dwi Putra Irfan","Sabrina Putri Yolanda","Shabreena Kamil Asy Syahida",
             "Sherly Putri Afifa","Surya Ahmad Andika M","Titi Ratu Al-Qoriah","Wahyu Tri Aditia"],
      "12": ["Adelia Putri Maulina","Adhelia Shelovika Kolik","Afdalul Naufal N. H","Devani Putri Reniyanto",
             "Febrian Tri Siswanto","Java Putra Andika","Lupita Sari","Muqqibatul Sovirroh","Odhi Dian Saputra",
             "Renata Isabel","Rima Khoirunnisak","Sa'ida Fika Ahshantu Zhahni","Seli Mega Lestari",
             "Ummu Rohmatin","Vanza Aisyah Nursafitri"]
    };

    // Data presensi tersimpan di localStorage
    let presensiData = JSON.parse(localStorage.getItem("presensiSMA")) || [];

    // Update dropdown nama sesuai kelas
    document.getElementById("kelas").addEventListener("change", function() {
      const kelas = this.value;
      const namaSelect = document.getElementById("nama");
      namaSelect.innerHTML = "<option value=''>-- Pilih Nama Siswa --</option>";
      if (siswa[kelas]) {
        siswa[kelas].forEach(n => {
          const opt = document.createElement("option");
          opt.value = n;
          opt.textContent = n;
          namaSelect.appendChild(opt);
        });
      }
    });

    // Render tabel presensi dengan filter
    function renderTable(filter="all") {
      const tbody = document.querySelector("#daftarHadir tbody");
      tbody.innerHTML = "";
      presensiData.forEach(item => {
        if (filter === "all" || item.kelas === filter) {
          const row = `<tr>
            <td>${item.kelas}</td>
            <td>${item.nama}</td>
            <td>${item.sholat}</td>
            <td>${item.waktu}</td>
            <td>Hadir ✅</td>
          </tr>`;
          tbody.innerHTML += row;
        }
      });
    }
    renderTable();

    // Event submit form
    document.getElementById("presensiForm").addEventListener("submit", function(e) {
      e.preventDefault();
      const kelas = document.getElementById("kelas").value;
      const nama = document.getElementById("nama").value;
      const jenisSholat = document.getElementById("jenisSholat").value;
      const waktu = new Date().toLocaleString("id-ID");

      presensiData.push({ kelas: kelas, nama: nama, sholat: jenisSholat, waktu: waktu });
      localStorage.setItem("presensiSMA", JSON.stringify(presensiData));

      renderTable(document.getElementById("filterKelas").value);
      document.getElementById("presensiForm").reset();
    });

    // Event filter kelas
    document.getElementById("filterKelas").addEventListener("change", function() {
      renderTable(this.value);
    });

    // Fungsi export ke CSV dengan rekap
    function exportCSV() {
      let csv = "=== Daftar Hadir ===\n";
      csv += "Kelas,Nama,Sholat,Waktu,Status\n";
      presensiData.forEach(item => {
        csv += `${item.kelas},${item.nama},${item.sholat},${item.waktu},Hadir\n`;
      });

      // Rekap per siswa
      csv += "\n=== Rekap Kehadiran ===\n";
      csv += "Kelas,Nama,Dhuha,Dhuhur,Total\n";

      // Hitung rekap
      let rekap = {};
      presensiData.forEach(item => {
        const key = item.kelas + "-" + item.nama;
        if (!rekap[key]) {
          rekap[key] = { kelas: item.kelas, nama: item.nama, dhuha: 0, dhuhur: 0 };
        }
        if (item.sholat === "Sholat Dhuha") rekap[key].dhuha++;
        if (item.sholat === "Sholat)
