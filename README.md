<!DOCTYPE html>
<html lang="id">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>Materi Reaksi Redoks</title>
  <style>
    * {
      box-sizing: border-box;
      margin: 0;
      padding: 0;
      font-family: "Segoe UI", Arial, sans-serif;
    }

    body {
      background: #f4f7fb;
      color: #222;
      line-height: 1.6;
    }

    header {
      background: linear-gradient(135deg, #1e3c72, #2a5298);
      color: white;
      text-align: center;
      padding: 50px 20px;
    }

    header h1 {
      font-size: 2.3rem;
      margin-bottom: 10px;
    }

    header p {
      opacity: 0.9;
    }

    main {
      max-width: 900px;
      margin: 30px auto;
      padding: 0 20px;
    }

    section {
      background: white;
      padding: 25px;
      border-radius: 12px;
      box-shadow: 0 3px 12px rgba(0, 0, 0, 0.08);
      margin-bottom: 25px;
    }

    h2 {
      color: #1e3c72;
      margin-bottom: 12px;
    }

    h3 {
      color: #2a5298;
      margin: 15px 0 8px;
    }

    p, li {
      margin-bottom: 8px;
    }

    ul {
      padding-left: 22px;
    }

    .formula {
      background: #eef4ff;
      border-left: 5px solid #2a5298;
      padding: 12px 15px;
      border-radius: 6px;
      font-family: "Courier New", monospace;
      font-size: 1.05rem;
      margin: 12px 0;
      overflow-x: auto;
    }

    table {
      width: 100%;
      border-collapse: collapse;
      margin-top: 12px;
    }

    th, td {
      border: 1px solid #d5dce8;
      padding: 10px;
      text-align: left;
    }

    th {
      background: #1e3c72;
      color: white;
    }

    tr:nth-child(even) {
      background: #f7f9fc;
    }

    .quiz label {
      display: block;
      margin: 8px 0;
      cursor: pointer;
    }

    button {
      background: #2a5298;
      color: white;
      border: none;
      padding: 10px 18px;
      border-radius: 6px;
      cursor: pointer;
      margin-top: 10px;
    }

    button:hover {
      background: #1e3c72;
    }

    #hasil {
      margin-top: 12px;
      font-weight: bold;
    }

    footer {
      text-align: center;
      padding: 20px;
      color: #666;
      font-size: 0.9rem;
    }

    @media (max-width: 600px) {
      header h1 {
        font-size: 1.7rem;
      }
    }
  </style>
</head>
<body>

  <header>
    <h1>Materi Reaksi Redoks</h1>
    <p>Oksidasi dan Reduksi dalam Kimia</p>
  </header>

  <main>
    <section>
      <h2>1. Pengertian Reaksi Redoks</h2>
      <p>
        <strong>Reaksi redoks</strong> adalah reaksi kimia yang melibatkan
        <strong>oksidasi</strong> dan <strong>reduksi</strong> secara bersamaan.
        Pada reaksi ini terjadi perpindahan elektron dari satu zat ke zat lain.
      </p>

      <div class="formula">
        Oksidasi: pelepasan elektron<br>
        Reduksi: penangkapan elektron
      </div>

      <p>
        Contoh sederhana:
      </p>

      <div class="formula">
        Zn + Cu²⁺ → Zn²⁺ + Cu
      </div>

      <p>
        Pada reaksi tersebut, Zn melepas elektron sehingga mengalami oksidasi,
        sedangkan Cu²⁺ menerima elektron sehingga mengalami reduksi.
      </p>
    </section>

    <section>
      <h2>2. Oksidasi dan Reduksi</h2>

      <table>
        <tr>
          <th>Istilah</th>
          <th>Perubahan Biloks</th>
          <th>Elektron</th>
        </tr>
        <tr>
          <td>Oksidasi</td>
          <td>Biloks naik</td>
          <td>Melepas elektron</td>
        </tr>
        <tr>
          <td>Reduksi</td>
          <td>Biloks turun</td>
          <td>Menerima elektron</td>
        </tr>
        <tr>
          <td>Reduktor</td>
          <td>Biloks naik</td>
          <td>Melepas elektron</td>
        </tr>
        <tr>
          <td>Oksidator</td>
          <td>Biloks turun</td>
          <td>Menerima elektron</td>
        </tr>
      </table>

      <p>
        <strong>Reduktor</strong> adalah zat yang menyebabkan zat lain mengalami reduksi.
        <strong>Oksidator</strong> adalah zat yang menyebabkan zat lain mengalami oksidasi.
      </p>
    </section>

    <section>
      <h2>3. Bilangan Oksidasi</h2>
      <p>
        <strong>Bilangan oksidasi (biloks)</strong> adalah bilangan yang menunjukkan
        muatan hipotetis suatu atom dalam senyawa atau ion.
      </p>

      <ul>
        <li>Unsur bebas memiliki biloks 0, contoh: \(O_2\), \(H_2\), dan \(Na\).</li>
        <li>Ion tunggal memiliki biloks sesuai muatannya, contoh: \(Na^+ = +1\).</li>
        <li>Oksigen umumnya memiliki biloks \(-2\).</li>
        <li>Hidrogen umumnya memiliki biloks \(+1\).</li>
        <li>Jumlah biloks senyawa netral adalah 0.</li>
      </ul>

      <div class="formula">
        Contoh: H₂O<br>
        H = +1<br>
        O = -2<br>
        Total: (+1 × 2) + (-2) = 0
      </div>
    </section>

    <section>
      <h2>4. Contoh Reaksi Redoks</h2>

      <h3>Contoh 1</h3>
      <div class="formula">
        2Na + Cl₂ → 2NaCl
      </div>
      <p>
        Na mengalami oksidasi karena biloksnya naik dari 0 menjadi +1.
        Cl mengalami reduksi karena biloksnya turun dari 0 menjadi -1.
      </p>

      <h3>Contoh 2</h3>
      <div class="formula">
        Zn + 2HCl → ZnCl₂ + H₂
      </div>
      <p>
        Zn mengalami oksidasi dari 0 menjadi +2.
        H mengalami reduksi dari +1 menjadi 0.
      </p>
    </section>

    <section class="quiz">
      <h2>5. Kuis Singkat</h2>

      <p><strong>1. Pada reaksi redoks, oksidasi terjadi ketika…</strong></p>
      <label><input type="radio" name="q1" value="a"> Biloks naik</label>
      <label><input type="radio" name="q1" value="b"> Biloks turun</label>
      <label><input type="radio" name="q1" value="c"> Tidak ada perubahan</label>

      <p><strong>2. Zat yang menerima elektron disebut…</strong></p>
      <label><input type="radio" name="q2" value="a"> Reduktor</label>
      <label><input type="radio" name="q2" value="b"> Oksidator</label>
      <label><input type="radio" name="q2" value="c"> Katalis</label>

      <button onclick="cekJawaban()">Periksa Jawaban</button>
      <p id="hasil"></p>
    </section>
  </main>

  <footer>
    &copy; 2026 Materi Reaksi Redoks | Dibuat untuk pembelajaran kimia
  </footer>

  <script>
    function cekJawaban() {
      const q1 = document.querySelector('input[name="q1"]:checked');
      const q2 = document.querySelector('input[name="q2"]:checked');
      const hasil = document.getElementById("hasil");

      if (!q1 || !q2) {
        hasil.textContent = "Silakan jawab semua pertanyaan terlebih dahulu.";
        hasil.style.color = "red";
        return;
      }

      let skor = 0;

      if (q1.value === "a") skor++;
      if (q2.value === "b") skor++;

      if (skor === 2) {
        hasil.textContent = "Benar! Skor kamu 2/2.";
        hasil.style.color = "green";
      } else {
        hasil.textContent = "Skor kamu " + skor + "/2. Pelajari kembali materinya.";
        hasil.style.color = "orange";
      }
    }
  </script>

</body>
</html>
