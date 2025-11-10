<!DOCTYPE html>
<html lang="id">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Absensi Perkantoran</title>
  <style>
    body {
      font-family: Arial, sans-serif;
      background-color: #f2f5f9;
      padding: 20px;
    }
    h1 {
      text-align: center;
      color: #333;
    }
    .container {
      max-width: 600px;
      margin: 0 auto;
      background: white;
      padding: 20px;
      border-radius: 10px;
      box-shadow: 0 3px 10px rgba(0,0,0,0.1);
    }
    input, button {
      padding: 10px;
      margin: 5px 0;
      width: 100%;
      border-radius: 5px;
      border: 1px solid #ccc;
    }
    button {
      cursor: pointer;
      background-color: #007bff;
      color: white;
      border: none;
      transition: 0.3s;
    }
    button:hover {
      background-color: #0056b3;
    }
    table {
      width: 100%;
      margin-top: 20px;
      border-collapse: collapse;
    }
    th, td {
      padding: 8px;
      border-bottom: 1px solid #ddd;
      text-align: center;
    }
    th {
      background-color: #007bff;
      color: white;
    }
  </style>
</head>
<body>

  <h1>Absensi Perkantoran</h1>
  <div class="container">
    <label for="nama">Nama Karyawan:</label>
    <input type="text" id="nama" placeholder="Masukkan nama">

    <button onclick="absenMasuk()">Absen Masuk</button>
    <button onclick="absenPulang()">Absen Pulang</button>

    <table id="tabelAbsensi">
      <thead>
        <tr>
          <th>Nama</th>
          <th>Tanggal</th>
          <th>Jam Masuk</th>
          <th>Jam Pulang</th>
        </tr>
      </thead>
      <tbody></tbody>
    </table>
  </div>

  <script>
    // Ambil data dari localStorage (jika ada)
    let dataAbsensi = JSON.parse(localStorage.getItem("dataAbsensi")) || [];

    function simpanData() {
      localStorage.setItem("dataAbsensi", JSON.stringify(dataAbsensi));
      tampilkanData();
    }

    function tampilkanData() {
      const tbody = document.querySelector("#tabelAbsensi tbody");
      tbody.innerHTML = "";
      dataAbsensi.forEach((item) => {
        const tr = document.createElement("tr");
        tr.innerHTML = `
          <td>${item.nama}</td>
          <td>${item.tanggal}</td>
          <td>${item.jamMasuk || "-"}</td>
          <td>${item.jamPulang || "-"}</td>
        `;
        tbody.appendChild(tr);
      });
    }

    function absenMasuk() {
      const nama = document.getElementById("nama").value.trim();
      if (!nama) return alert("Nama harus diisi!");

      const waktu = new Date();
      const tanggal = waktu.toLocaleDateString("id-ID");
      const jam = waktu.toLocaleTimeString("id-ID");

      dataAbsensi.push({ nama, tanggal, jamMasuk: jam, jamPulang: "" });
      simpanData();
      alert(`${nama} berhasil absen masuk pada ${jam}`);
    }

    function absenPulang() {
      const nama = document.getElementById("nama").value.trim();
      if (!nama) return alert("Nama harus diisi!");

      const waktu = new Date();
      const tanggal = waktu.toLocaleDateString("id-ID");
      const jam = waktu.toLocaleTimeString("id-ID");

      const record = dataAbsensi.reverse().find(
        (item) => item.nama === nama && item.tanggal === tanggal && !item.jamPulang
      );
      dataAbsensi.reverse(); // kembalikan urutan

      if (record) {
        record.jamPulang = jam;
        simpanData();
        alert(`${nama} berhasil absen pulang pada ${jam}`);
      } else {
        alert(`Tidak ditemukan absen masuk hari ini untuk ${nama}.`);
      }
    }

    // Tampilkan data saat halaman dibuka
    tampilkanData();
  </script>
</body>
</html>
