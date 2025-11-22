<!DOCTYPE html>
<html lang="id">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>TWKery - Try Out Online</title>
    <style>
        :root {
            --primary: #8e44ad;
            --secondary: #9b59b6;
            --success: #27ae60;
            --danger: #e74c3c;
            --warning: #f39c12;
            --info: #3498db;
            --light: #f8f9fa;
            --dark: #2c3e50;
            --gradient-primary: linear-gradient(135deg, #8e44ad, #9b59b6);
            --gradient-success: linear-gradient(135deg, #27ae60, #2ecc71);
            --gradient-danger: linear-gradient(135deg, #e74c3c, #e67e22);
            --gradient-warning: linear-gradient(135deg, #f39c12, #f1c40f);
        }
        
        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
            font-family: 'Poppins', 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
        }
        
        body {
            background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
            color: #333;
            line-height: 1.6;
            min-height: 100vh;
            padding: 20px;
        }
        
        .container {
            max-width: 1200px;
            margin: 0 auto;
            padding: 20px;
        }
        
        .card {
            background: white;
            border-radius: 15px;
            box-shadow: 0 10px 30px rgba(0, 0, 0, 0.1);
            padding: 30px;
            margin-bottom: 25px;
            transition: transform 0.3s, box-shadow 0.3s;
        }
        
        .card:hover {
            transform: translateY(-5px);
            box-shadow: 0 15px 35px rgba(0, 0, 0, 0.15);
        }
        
        .btn {
            display: inline-block;
            padding: 12px 25px;
            background: var(--gradient-primary);
            color: white;
            border: none;
            border-radius: 50px;
            cursor: pointer;
            font-size: 16px;
            font-weight: 600;
            transition: all 0.3s;
            box-shadow: 0 4px 15px rgba(142, 68, 173, 0.3);
            margin: 5px;
        }
        
        .btn:hover {
            transform: translateY(-3px);
            box-shadow: 0 7px 20px rgba(142, 68, 173, 0.4);
        }
        
        .btn-success {
            background: var(--gradient-success);
            box-shadow: 0 4px 15px rgba(39, 174, 96, 0.3);
        }
        
        .btn-danger {
            background: var(--gradient-danger);
            box-shadow: 0 4px 15px rgba(231, 76, 60, 0.3);
        }
        
        .btn-warning {
            background: var(--gradient-warning);
            box-shadow: 0 4px 15px rgba(243, 156, 18, 0.3);
        }
        
        .btn-info {
            background: var(--info);
            box-shadow: 0 4px 15px rgba(52, 152, 219, 0.3);
        }
        
        .form-group {
            margin-bottom: 25px;
        }
        
        label {
            display: block;
            margin-bottom: 8px;
            font-weight: 600;
            color: var(--dark);
        }
        
        input[type="text"], input[type="password"] {
            width: 100%;
            padding: 12px 15px;
            border: 2px solid #e0e0e0;
            border-radius: 10px;
            font-size: 16px;
            transition: border-color 0.3s, box-shadow 0.3s;
        }
        
        input[type="text"]:focus, input[type="password"]:focus {
            border-color: var(--primary);
            box-shadow: 0 0 0 3px rgba(142, 68, 173, 0.2);
            outline: none;
        }
        
        .timer {
            font-size: 32px;
            font-weight: bold;
            text-align: center;
            margin: 20px 0;
            color: var(--danger);
            background: rgba(231, 76, 60, 0.1);
            padding: 10px;
            border-radius: 10px;
            border: 2px solid rgba(231, 76, 60, 0.2);
        }
        
        .question-container {
            margin-bottom: 30px;
        }
        
        .question-number {
            font-size: 18px;
            font-weight: bold;
            margin-bottom: 10px;
            color: var(--primary);
        }
        
        .question-text {
            font-size: 16px;
            margin-bottom: 20px;
            background: rgba(142, 68, 173, 0.05);
            padding: 15px;
            border-radius: 10px;
            border-left: 4px solid var(--primary);
        }
        
        .options {
            margin-left: 10px;
        }
        
        .option {
            margin-bottom: 10px;
            padding: 12px 15px;
            border-radius: 8px;
            cursor: pointer;
            transition: all 0.2s;
            border: 2px solid transparent;
        }
        
        .option:hover {
            background-color: rgba(142, 68, 173, 0.1);
            transform: translateX(5px);
        }
        
        .option.selected {
            background-color: rgba(142, 68, 173, 0.15);
            border-left: 4px solid var(--primary);
            font-weight: 600;
        }
        
        .navigation {
            display: flex;
            justify-content: space-between;
            margin-top: 20px;
        }
        
        .result-container {
            text-align: center;
        }
        
        .score {
            font-size: 48px;
            font-weight: bold;
            color: var(--primary);
            margin: 20px 0;
            text-shadow: 2px 2px 4px rgba(0, 0, 0, 0.1);
        }
        
        .stats-table {
            width: 100%;
            border-collapse: collapse;
            margin: 20px 0;
            border-radius: 10px;
            overflow: hidden;
            box-shadow: 0 5px 15px rgba(0, 0, 0, 0.05);
        }
        
        .stats-table th, .stats-table td {
            padding: 15px;
            text-align: center;
            border-bottom: 1px solid #e0e0e0;
        }
        
        .stats-table th {
            background: var(--gradient-primary);
            color: white;
            font-weight: 600;
        }
        
        .stats-table tr:nth-child(even) {
            background-color: #f8f9fa;
        }
        
        .stats-table tr:hover {
            background-color: #e9f7fe;
        }
        
        .leaderboard {
            width: 100%;
            border-collapse: collapse;
            margin-top: 20px;
            border-radius: 10px;
            overflow: hidden;
            box-shadow: 0 5px 15px rgba(0, 0, 0, 0.05);
        }
        
        .leaderboard th, .leaderboard td {
            padding: 15px;
            text-align: left;
            border-bottom: 1px solid #e0e0e0;
        }
        
        .leaderboard th {
            background: var(--gradient-primary);
            color: white;
            font-weight: 600;
        }
        
        .leaderboard tr:nth-child(even) {
            background-color: #f8f9fa;
        }
        
        .leaderboard tr:hover {
            background-color: #e9f7fe;
        }
        
        .leaderboard tr:first-child {
            background: linear-gradient(135deg, #ffd700, #ffed4e);
            font-weight: bold;
        }
        
        .leaderboard tr:nth-child(2) {
            background: linear-gradient(135deg, #c0c0c0, #e0e0e0);
            font-weight: bold;
        }
        
        .leaderboard tr:nth-child(3) {
            background: linear-gradient(135deg, #cd7f32, #e59e5c);
            font-weight: bold;
        }
        
        .hidden {
            display: none;
        }
        
        .error-message {
            color: var(--danger);
            font-size: 14px;
            margin-top: 5px;
            display: none;
            font-weight: 500;
        }
        
        .token-hint {
            font-size: 12px;
            color: #666;
            margin-top: 5px;
        }
        
        .header {
            text-align: center;
            margin-bottom: 30px;
        }
        
        .header h1 {
            color: white;
            font-size: 2.5rem;
            margin-bottom: 10px;
            text-shadow: 2px 2px 4px rgba(0, 0, 0, 0.2);
        }
        
        .header p {
            color: rgba(255, 255, 255, 0.8);
            font-size: 1.1rem;
        }
        
        .result-table {
            width: 100%;
            border-collapse: collapse;
            margin: 20px 0;
            border-radius: 10px;
            overflow: hidden;
            box-shadow: 0 5px 15px rgba(0, 0, 0, 0.05);
        }
        
        .result-table th, .result-table td {
            padding: 15px;
            text-align: left;
            border-bottom: 1px solid #e0e0e0;
        }
        
        .result-table th {
            background: var(--gradient-primary);
            color: white;
            font-weight: 600;
        }
        
        .result-table tr:nth-child(even) {
            background-color: #f8f9fa;
        }
        
        .result-table tr:hover {
            background-color: #e9f7fe;
        }
        
        .explanation {
            background: rgba(52, 152, 219, 0.1);
            padding: 15px;
            border-radius: 8px;
            margin-top: 10px;
            border-left: 4px solid var(--info);
        }
        
        .explanation-title {
            font-weight: 600;
            color: var(--info);
            margin-bottom: 5px;
        }
        
        .correct-answer {
            color: var(--success);
            font-weight: 600;
        }
        
        .wrong-answer {
            color: var(--danger);
            font-weight: 600;
        }
        
        .medal {
            display: inline-block;
            width: 25px;
            height: 25px;
            border-radius: 50%;
            text-align: center;
            line-height: 25px;
            margin-right: 10px;
            font-weight: bold;
        }
        
        .gold {
            background: linear-gradient(135deg, #ffd700, #ffed4e);
            color: #b8860b;
        }
        
        .silver {
            background: linear-gradient(135deg, #c0c0c0, #e0e0e0);
            color: #696969;
        }
        
        .bronze {
            background: linear-gradient(135deg, #cd7f32, #e59e5c);
            color: #8b4513;
        }
        
        .explanation-page {
            max-height: 80vh;
            overflow-y: auto;
        }
        
        .explanation-item {
            margin-bottom: 25px;
            padding-bottom: 20px;
            border-bottom: 1px solid #e0e0e0;
        }
        
        .explanation-item:last-child {
            border-bottom: none;
        }
        
        .question-explanation {
            font-weight: 600;
            color: var(--primary);
            margin-bottom: 10px;
        }
        
        .user-answer {
            margin: 8px 0;
            padding: 8px;
            border-radius: 5px;
        }
        
        .user-correct {
            background: rgba(39, 174, 96, 0.1);
            border-left: 3px solid var(--success);
        }
        
        .user-wrong {
            background: rgba(231, 76, 60, 0.1);
            border-left: 3px solid var(--danger);
        }
        
        .correct-explanation {
            background: rgba(39, 174, 96, 0.1);
            padding: 10px;
            border-radius: 5px;
            margin-top: 8px;
            border-left: 3px solid var(--success);
        }
        
        @media (max-width: 768px) {
            .container {
                padding: 10px;
            }
            
            .card {
                padding: 20px;
            }
            
            .header h1 {
                font-size: 2rem;
            }
            
            .navigation {
                flex-direction: column;
                gap: 10px;
            }
            
            .navigation button {
                width: 100%;
            }
            
            .result-table, .leaderboard, .stats-table {
                font-size: 14px;
            }
            
            .result-table th, .result-table td, 
            .leaderboard th, .leaderboard td,
            .stats-table th, .stats-table td {
                padding: 10px;
            }
        }
    </style>
    <link href="https://fonts.googleapis.com/css2?family=Poppins:wght@300;400;500;600;700&display=swap" rel="stylesheet">
</head>
<body>
    <!-- Halaman Utama -->
    <div id="home-page" class="container">
        <div class="header">
            <h1>Selamat Datang, Sahabat TWKery!</h1>
            <p>Siapkan diri Anda untuk mengikuti try out online yang akan menguji pengetahuan Anda tentang Tes Wawasan Kebangsaan.</p>
        </div>
        
        <div class="card">
            <div class="form-group">
                <label for="token">Token Try Out</label>
                <input type="password" id="token" placeholder="Masukkan token yang diberikan oleh admin">
                <div class="token-hint">Token bersifat rahasia dan hanya diberikan oleh administrator</div>
                <div class="error-message" id="token-error">Token tidak valid! Silakan hubungi administrator.</div>
            </div>
            
            <div class="form-group">
                <label for="name">Nama Peserta</label>
                <input type="text" id="name" placeholder="Masukkan nama lengkap Anda">
                <div class="error-message" id="name-error">Nama peserta harus diisi!</div>
            </div>
            
            <button id="start-btn" class="btn" style="width: 100%;">Mulai Try Out</button>
        </div>
    </div>

    <!-- Halaman Soal -->
    <div id="quiz-page" class="container hidden">
        <div class="header">
            <h1>Try Out TWK</h1>
            <p>Jawablah soal-soal berikut dengan tepat!</p>
        </div>
        
        <div class="card">
            <div class="timer" id="timer">30:00</div>
            
            <div class="question-container">
                <div class="question-number" id="question-number">Soal 1 dari 30</div>
                <div class="question-text" id="question-text"></div>
                
                <div class="options" id="options">
                    <!-- Opsi jawaban akan diisi oleh JavaScript -->
                </div>
            </div>
            
            <div class="navigation">
                <button id="prev-btn" class="btn">Sebelumnya</button>
                <button id="next-btn" class="btn">Selanjutnya</button>
            </div>
        </div>
    </div>

    <!-- Halaman Hasil -->
    <div id="result-page" class="container hidden">
        <div class="header">
            <h1>Hasil Try Out TWK</h1>
            <p>Lihat performa dan peringkat Anda di bawah ini</p>
        </div>
        
        <!-- Papan Peringkat -->
        <div class="card">
            <h2 style="color: var(--primary); margin-bottom: 20px; text-align: center;">🏆 Papan Peringkat</h2>
            <table class="leaderboard" id="leaderboard">
                <thead>
                    <tr>
                        <th width="10%">Peringkat</th>
                        <th width="40%">Nama</th>
                        <th width="25%">Skor</th>
                        <th width="25%">Waktu</th>
                    </tr>
                </thead>
                <tbody id="leaderboard-body">
                    <!-- Data peringkat akan diisi oleh JavaScript -->
                </tbody>
            </table>
        </div>
        
        <!-- Hasil Try Out dalam Tabel -->
        <div class="card">
            <h2 style="color: var(--primary); margin-bottom: 20px; text-align: center;">📊 Hasil Try Out Anda</h2>
            <p id="participant-name" style="font-size: 18px; margin-bottom: 20px; text-align: center; font-weight: 600;"></p>
            
            <!-- Tabel Statistik Hasil -->
            <table class="stats-table">
                <thead>
                    <tr>
                        <th>Jawaban Benar</th>
                        <th>Jawaban Salah</th>
                        <th>Total Skor</th>
                        <th>Waktu Tersisa</th>
                    </tr>
                </thead>
                <tbody>
                    <tr>
                        <td id="correct-answers" class="correct-answer">0</td>
                        <td id="wrong-answers" class="wrong-answer">0</td>
                        <td id="final-score">0</td>
                        <td id="time-left">0:00</td>
                    </tr>
                </tbody>
            </table>
            
            <div style="margin-top: 30px; text-align: center;">
                <button id="explanation-btn" class="btn btn-info">Lihat Pembahasan Soal</button>
                <button id="restart-btn" class="btn">Mulai Lagi</button>
            </div>
        </div>
    </div>

    <!-- Halaman Pembahasan -->
    <div id="explanation-page" class="container hidden">
        <div class="header">
            <h1>Pembahasan Soal Try Out TWK</h1>
            <p>Pelajari jawaban yang benar dan pemahaman mendalam untuk setiap soal</p>
        </div>
        
        <div class="card explanation-page">
            <div id="explanation-content">
                <!-- Konten pembahasan akan diisi oleh JavaScript -->
            </div>
            
            <div style="margin-top: 30px; text-align: center;">
                <button id="back-to-results" class="btn">Kembali ke Hasil</button>
                <button id="restart-from-explanation" class="btn">Mulai Lagi</button>
            </div>
        </div>
    </div>

    <script>
        // Data soal lengkap dengan pembahasan
        const questions = [
            {
                question: "Gerakan penggunaan produk dalam negeri semakin digalakkan untuk memperkuat ekonomi nasional. Banyak warga kini mulai menyadari bahwa membeli produk lokal berarti ikut membantu meningkatkan daya saing industri nasional. Namun, sebagian lainnya masih membandingkan kualitas dan manfaat sebelum menentukan pilihan, sehingga keputusan membeli tidak hanya didasarkan pada harga semata. Berdasarkan narasi tersebut, sikap nasionalisme yang paling tepat dalam hal penggunaan produk dalam negeri adalah …",
                options: [
                    "memilih produk lokal karena kualitasnya semakin bersaing",
                    "membeli produk lokal untuk mendukung UMKM nasional",
                    "mempertimbangkan manfaat produk lokal sebelum membeli",
                    "mengutamakan barang dalam negeri selama memenuhi kebutuhan",
                    "menggunakan produk lokal sebagai bentuk cinta tanah air"
                ],
                correctAnswer: 3,
                explanation: "Semua opsi tampak positif, tetapi narasi menekankan bahwa keputusan membeli seharusnya berbasis kebutuhan dan kualitas, bukan sekadar simbolis. Pilihan D paling konsisten dengan narasi karena mencerminkan dukungan yang rasional dan berkelanjutan terhadap produk dalam negeri."
            },
            {
                question: "Di sekolah, penanaman nilai nasionalisme dilakukan melalui kegiatan rutin seperti upacara, kerja bakti, diskusi kebangsaan, dan pemanfaatan media digital untuk mengenalkan budaya lokal. Guru berharap siswa tidak hanya aktif mengikuti kegiatan, tetapi juga memahami pentingnya menjaga harmoni sosial dan menghargai identitas bangsa. Perilaku nasionalisme siswa yang paling sesuai dengan pernyataan diatas adalah …",
                options: [
                    "aktif mengikuti kegiatan sekolah yang menumbuhkan kecintaan pada bangsa",
                    "menghargai keberagaman budaya teman-temannya",
                    "memanfaatkan media digital untuk mengenalkan budaya Indonesia",
                    "menjaga harmoni sosial di lingkungan sekolah",
                    "memahami makna setiap kegiatan kebangsaan yang dilakukan"
                ],
                correctAnswer: 4,
                explanation: "Kelima opsi positif, tetapi narasi menekankan bahwa output utama bukan hanya partisipasi, melainkan pemahaman makna kegiatan. Oleh karena itu, E menjadi pilihan yang paling tepat."
            },
            {
                question: "ASN memiliki peran strategis dalam menjaga kepercayaan publik. Profesionalitas, integritas, dan loyalitas terhadap kepentingan negara menjadi indikator nasionalisme birokrasi. ASN dituntut mampu bekerja secara objektif, transparan, serta memberikan pelayanan terbaik tanpa membedakan latar belakang masyarakat. Bentuk nasionalisme ASN yang paling sesuai dengan tuntutan adalah …",
                options: [
                    "memberikan pelayanan kepada masyarakat secara profesional",
                    "bekerja dengan transparan dan bebas dari konflik kepentingan",
                    "menunjukkan loyalitas terhadap kepentingan negara",
                    "menjaga integritas sebagai pelayan publik",
                    "bersikap objektif terhadap semua masyarakat"
                ],
                correctAnswer: 1,
                explanation: "Semua jawaban baik, tetapi narasi secara kuat menekankan aspek objektivitas dan transparansi sebagai bagian dari profesionalitas modern ASN. Transparansi adalah inti dari kepercayaan publik dalam konteks birokrasi, sehingga B paling tepat."
            },
            {
                question: "Pemuda desa kini berperan sebagai motor penggerak kemajuan daerah. Mereka mengembangkan inovasi lokal, membuat komunitas kreatif, mempromosikan pariwisata desa, serta menciptakan jejaring pemasaran digital untuk meningkatkan nilai ekonomi lokal. Kepedulian mereka terhadap pembangunan desa menunjukkan bentuk nasionalisme berbasis kemandirian lokal. Sikap nasionalisme pemuda desa yang paling menggambarkan inti pernyataan diatas adalah …",
                options: [
                    "mengembangkan inovasi untuk memajukan potensi desa",
                    "mempromosikan budaya dan produk lokal melalui media digital",
                    "membentuk komunitas kreatif sebagai wadah pengembangan diri",
                    "meningkatkan nilai ekonomi desa melalui jejaring pemasaran",
                    "berkontribusi aktif dalam pembangunan desa secara mandiri"
                ],
                correctAnswer: 4,
                explanation: "Pernyataan diatas menyiratkan gagasan sentral: kemandirian lokal sebagai wujud nasionalisme. Opsi E paling mencerminkan keseluruhan gagasan karena mencakup inovasi, promosi, serta kontribusi aktif yang berkelanjutan."
            },
            {
                question: "Atlet nasional bukan hanya bertanding untuk meraih medali, tetapi juga menjadi representasi bangsa di mata dunia. Mereka menjaga disiplin, menjunjung sportifitas, dan selalu menunjukkan sikap hormat terhadap lawan maupun pendukung. Semangat nasionalisme atlet terlihat dari tekad mereka memberikan yang terbaik demi kehormatan negara. Wujud nasionalisme atlet yang paling selaras dengan pernyataan diatas adalah …",
                options: [
                    "berlatih disiplin agar dapat mengharumkan nama bangsa",
                    "menjunjung sportifitas dalam setiap pertandingan internasional",
                    "menunjukkan sikap hormat kepada lawan dan pendukung",
                    "memberikan performa terbaik demi martabat bangsa",
                    "menjaga perilaku sebagai representasi negara"
                ],
                correctAnswer: 3,
                explanation: "Memberikan yang terbaik demi kehormatan negara. Meskipun semua pilihan sangat positif, D paling sesuai karena paling mencerminkan tujuan inti atlet nasional."
            },
            {
                question: "Bela negara di lingkungan sekolah dapat diwujudkan melalui kedisiplinan, partisipasi dalam kegiatan kebangsaan, serta kepedulian terhadap lingkungan belajar. Sekolah berharap siswa tidak sekadar mengikuti peraturan, tetapi juga memahami bahwa tindakan kecil yang konsisten dapat memperkuat karakter cinta tanah air. Sikap bela negara siswa yang paling sesuai dengan pernyataan tersebut adalah …",
                options: [
                    "menjaga kebersihan kelas secara teratur",
                    "menaati tata tertib sekolah dengan penuh kesadaran",
                    "mengikuti kegiatan upacara bendera setiap minggu",
                    "menunjukkan sikap hormat kepada guru dan teman",
                    "berpartisipasi dalam kegiatan kebangsaan di sekolah"
                ],
                correctAnswer: 1,
                explanation: "Kesadaran dan konsistensi dalam tindakan kecil. Ketaatan penuh kesadaran terhadap tata tertib adalah bentuk bela negara yang paling menyeluruh dan sesuai dengan narasi."
            },
            {
                question: "ASN memegang peran penting dalam menjaga stabilitas negara melalui pelayanan publik yang berkualitas. Mereka dituntut untuk bekerja profesional, bebas dari korupsi, serta menjaga kerahasiaan informasi negara. Integritas mereka menentukan kepercayaan masyarakat kepada pemerintah. Sikap bela negara ASN yang paling mencerminkan adalah …",
                options: [
                    "memberikan pelayanan publik secara profesional",
                    "menjaga kerahasiaan informasi negara yang dikelolanya",
                    "bekerja bebas dari praktik korupsi dan pungutan liar",
                    "menjalankan tugas sesuai standar administrasi negara",
                    "menunjukkan loyalitas terhadap kepentingan nasional"
                ],
                correctAnswer: 2,
                explanation: "Semua opsi positif, tetapi menekankan bahwa integritas adalah fondasi utama kepercayaan publik. Bekerja bebas dari korupsi menjadi inti bela negara ASN dalam narasi."
            },
            {
                question: "Pemuda memiliki peran strategis dalam menjaga keberlanjutan negara. Dengan kreativitas dan energi yang mereka miliki, pemuda dapat berkontribusi dalam inovasi, pengembangan teknologi lokal, dan pemberdayaan masyarakat. Sikap aktif mereka akan menentukan daya saing bangsa di masa depan. Bentuk bela negara pemuda yang paling selaras adalah …",
                options: [
                    "mengembangkan kreativitas untuk kemajuan bangsa",
                    "mengikuti kegiatan organisasi kepemudaan daerah",
                    "melakukan inovasi dalam memanfaatkan teknologi",
                    "berkontribusi aktif dalam kegiatan masyarakat",
                    "meningkatkan kemampuan diri untuk daya saing nasional"
                ],
                correctAnswer: 0,
                explanation: "Kreativitas dan kontribusi strategis pemuda. Pilihan A paling mencerminkan inti narasi bahwa kreativitas pemuda adalah kunci keberlanjutan bangsa."
            },
            {
                question: "Di era digital, bela negara tidak hanya berkaitan dengan pertahanan fisik, tetapi juga kemampuan menjaga ruang digital dari penyebaran hoaks, ujaran kebencian, dan radikalisme. Warga negara diharapkan memiliki literasi digital yang baik agar mampu memfilter informasi dan menjaga keamanan ruang publik digital. Tindakan bela negara di era digital yang paling sesuai adalah …",
                options: [
                    "menyaring informasi sebelum menyebarkannya",
                    "meningkatkan literasi digital melalui pelatihan",
                    "melaporkan konten berbahaya kepada pihak berwenang",
                    "mengedukasi orang lain agar lebih kritis terhadap informasi",
                    "menggunakan media sosial secara bijak dan bertanggung jawab"
                ],
                correctAnswer: 0,
                explanation: "Bela negara di era digital adalah mencegah penyebaran hoaks. Menyaring informasi sebelum menyebarkan adalah tindakan paling fundamental."
            },
            {
                question: "Atlet nasional menjadi representasi bangsa dalam kompetisi internasional. Kedisiplinan, kerja keras, dan sportifitas menjadi nilai utama yang mereka bawa sebagai bentuk bela negara. Prestasi mereka bukan hanya soal medali, tetapi juga tentang menjaga kehormatan bangsa di mata dunia. Bentuk bela negara atlet yang paling mencerminkan adalah …",
                options: [
                    "menjaga sportifitas dalam setiap pertandingan",
                    "berlatih keras demi meningkatkan kemampuan",
                    "menunjukkan perilaku terpuji sebagai duta bangsa",
                    "berusaha meraih prestasi untuk mengharumkan nama negara",
                    "menghormati aturan pertandingan internasional"
                ],
                correctAnswer: 3,
                explanation: "Atlet berjuang bukan sekadar untuk prestasi pribadi, tetapi mengharumkan nama bangsa. Pilihan D paling sesuai dengan fokus narasi."
            },
            {
                question: "Pancasila menjadi dasar negara yang memandu perilaku setiap warga negara. Nilai-nilainya harus diterapkan dalam kehidupan sehari-hari, terutama dalam menjaga keadilan, menghormati sesama, serta memperkuat persatuan bangsa. Berdasarkan hal tersebut, perilaku yang paling mencerminkan penerapan pilar Pancasila adalah …",
                options: [
                    "menghormati perbedaan pendapat dalam diskusi kelas",
                    "menjaga lingkungan agar tetap bersih dan sehat",
                    "bekerja sama dalam kegiatan sekolah",
                    "menaati aturan yang berlaku di masyarakat",
                    "membantu teman yang sedang mengalami kesulitan"
                ],
                correctAnswer: 0,
                explanation: "Semua positif, tetapi narasi menekankan nilai menghormati sesama dan keadilan, yang paling tampak pada sikap menghormati perbedaan pendapat (sila ke-4 dan ke-2)."
            },
            {
                question: "UUD 1945 menjadi landasan konstitusional penyelenggaraan negara. Warga negara dituntut memahami bahwa setiap tindakan pemerintah maupun masyarakat harus berpedoman pada konstitusi sebagai hukum tertinggi yang menjaga hak dan kewajiban. Sikap warga negara yang paling sesuai dengan pilar UUD 1945 adalah …",
                options: [
                    "menghormati proses hukum yang berlaku",
                    "menjalankan kewajiban sebagai warga negara",
                    "memahami hak konstitusional dalam kehidupan sehari-hari",
                    "mendukung pemerintah yang bekerja sesuai konstitusi",
                    "mematuhi aturan yang ditetapkan lembaga negara"
                ],
                correctAnswer: 2,
                explanation: "Pemahaman hak dan kewajiban berdasarkan konstitusi, sehingga C paling mencerminkan inti UUD 1945."
            },
            {
                question: "Negara Kesatuan Republik Indonesia menuntut adanya kesatuan wilayah dan kesatuan pemerintahan. Warga negara perlu menjunjung tinggi persatuan, menjaga keutuhan wilayah, dan menghindari tindakan yang dapat memecah belah bangsa. Berdasarkan hal tersebut, tindakan yang paling menggambarkan dukungan terhadap NKRI adalah …",
                options: [
                    "menjaga kerukunan di lingkungan tempat tinggal",
                    "menghargai keragaman budaya antar daerah",
                    "mendukung kebijakan pemerintah pusat untuk pembangunan merata",
                    "ikut serta dalam kegiatan persatuan antarwilayah",
                    "menghindari tindakan yang dapat memecah belah masyarakat"
                ],
                correctAnswer: 2,
                explanation: "Kesatuan pemerintahan dan pembangunan, sehingga mendukung kebijakan pusat untuk pemerataan paling relevan dengan NKRI."
            },
            {
                question: "Semboyan Bhinneka Tunggal Ika menegaskan bahwa keberagaman adalah kekuatan. Masyarakat yang mampu menerima perbedaan budaya, agama, dan suku akan membangun harmoni sosial yang lebih stabil. Bentuk dukungan warga negara terhadap pilar Bhinneka Tunggal Ika yang paling sesuai adalah …",
                options: [
                    "menghormati perbedaan keyakinan antarwarga",
                    "mengikuti kegiatan lintas budaya di masyarakat",
                    "menghargai perbedaan cara hidup tiap kelompok",
                    "menjaga toleransi dalam kehidupan sosial",
                    "bekerja sama tanpa membedakan latar belakang"
                ],
                correctAnswer: 0,
                explanation: "Keberagaman terutama agama dan budaya; menghormati perbedaan keyakinan menjadi bentuk paling kuat dari penerapan semboyan tersebut."
            },
            {
                question: "Pemerintahan yang sah adalah pemerintahan yang dipilih secara demokratis dan menjalankan kekuasaan berdasarkan hukum. Partisipasi masyarakat dalam menjaga legitimasi pemerintahan menjadi bagian penting dari pilar kehidupan bernegara. Perilaku bela negara yang paling mendukung pilar pemerintahan yang sah adalah …",
                options: [
                    "berpartisipasi dalam pemilu secara bertanggung jawab",
                    "menaati kebijakan pemerintah yang legal",
                    "mengikuti sosialisasi program pemerintah",
                    "mendukung proses demokrasi di tingkat lokal",
                    "memahami peran lembaga negara dalam pemerintahan"
                ],
                correctAnswer: 0,
                explanation: "Legitimasi demokratis, dan pilihan A secara langsung mencerminkan inti pilar: partisipasi dalam pemilu sebagai bentuk dukungan terhadap pemerintahan sah."
            },
            {
                question: "Dalam lingkungan kerja profesional, integritas menjadi dasar kepercayaan antara rekan kerja. Seorang pegawai diharapkan mampu menjalankan tugas dengan jujur, tidak memanipulasi data, dan menjaga kerahasiaan informasi penting perusahaan. Perilaku yang paling mencerminkan integritas adalah …",
                options: [
                    "menjalankan tugas sesuai prosedur",
                    "menjaga kerahasiaan data perusahaan",
                    "bekerja sama dengan rekan secara profesional",
                    "memberikan laporan kerja tepat waktu",
                    "memastikan hasil pekerjaan sesuai standar"
                ],
                correctAnswer: 1,
                explanation: "Meskipun semua pilihan baik, kejujuran dan kerahasiaan informasi penting. Menjaga kerahasiaan data perusahaan paling memenuhi inti integritas yang disoroti."
            },
            {
                question: "Pegawai pelayanan publik harus menunjukkan integritas tinggi karena mereka berinteraksi langsung dengan masyarakat. Mereka wajib memberikan pelayanan tanpa diskriminasi, tidak menerima hadiah, dan bekerja sesuai aturan. Sikap integritas pegawai pelayanan publik yang paling sesuai adalah …",
                options: [
                    "memberikan pelayanan secara ramah kepada masyarakat",
                    "melaksanakan prosedur sesuai standar yang berlaku",
                    "menolak segala bentuk gratifikasi dalam pelayanan",
                    "membantu warga menyelesaikan administrasi dengan cepat",
                    "menjelaskan informasi publik dengan jelas dan terbuka"
                ],
                correctAnswer: 2,
                explanation: "Integritas sangat berkaitan dengan anti-gratifikasi. Menolak gratifikasi merupakan inti dari integritas pegawai publik."
            },
            {
                question: "Di sekolah, integritas siswa ditunjukkan melalui kejujuran dalam belajar, tanggung jawab terhadap tugas, serta komitmen untuk tidak melakukan kecurangan apa pun. Guru menekankan bahwa nilai tinggi tanpa kejujuran tidak memiliki makna. Perilaku siswa yang paling mencerminkan integritas adalah …",
                options: [
                    "belajar secara rutin untuk menghadapi ujian",
                    "mengerjakan tugas tanpa menyalin milik teman",
                    "mengikuti aturan sekolah dengan disiplin",
                    "mengembalikan barang yang dipinjam tepat waktu",
                    "membantu teman memahami materi pelajaran"
                ],
                correctAnswer: 1,
                explanation: "Kejujuran dan anti-kecurangan, sehingga mengerjakan tugas tanpa menyalin jawaban teman paling tepat."
            },
            {
                question: "Pemimpin dengan integritas selalu konsisten antara ucapan dan tindakan. Ia tidak hanya membuat keputusan, tetapi memastikan keputusan tersebut berdasarkan nilai moral, kejujuran, dan keberpihakan kepada kepentingan publik. Tindakan pemimpin yang paling mencerminkan integritas adalah …",
                options: [
                    "membuat keputusan berdasarkan data yang akurat",
                    "menjelaskan kebijakan kepada publik secara terbuka",
                    "menjalankan kebijakan yang telah ia putuskan secara konsisten",
                    "menerima kritik sebagai bahan evaluasi",
                    "memberikan contoh perilaku yang baik kepada bawahannya"
                ],
                correctAnswer: 2,
                explanation: "Konsistensi antara ucapan dan tindakan, sehingga tindakan menjalankan kebijakan secara konsisten paling sesuai."
            },
            {
                question: "Era digital memberikan tantangan baru bagi pegawai dalam menjaga integritas, terutama terkait penggunaan data, media sosial, dan teknologi kerja. Pegawai harus mampu menjaga etika digital, tidak menyebarkan informasi sembarangan, dan tetap profesional dalam ruang digital. Sikap integritas pegawai di era digital yang paling sesuai adalah …",
                options: [
                    "menggunakan media sosial dengan bijak",
                    "tidak menyebarkan informasi internal perusahaan",
                    "menjaga sopan santun dalam komunikasi digital",
                    "memanfaatkan teknologi untuk meningkatkan kinerja",
                    "berhati-hati saat mengakses data sensitif"
                ],
                correctAnswer: 1,
                explanation: "Tantangan utama berupa penjagaan informasi digital. Tidak menyebarkan informasi internal merupakan inti integritas digital."
            },
            {
                question: "Sekolah mendorong siswa menerapkan nilai Pancasila melalui kerja sama, sikap saling menghargai, dan kepedulian terhadap lingkungan. Guru berharap siswa tidak hanya tahu nilai Pancasila, tetapi juga menghidupkannya dalam tindakan sehari-hari. Bentuk implementasi Pancasila yang paling sesuai adalah …",
                options: [
                    "membantu teman yang mengalami kesulitan pelajaran",
                    "menjaga kebersihan kelas secara rutin",
                    "menghargai perbedaan pendapat saat diskusi",
                    "berpartisipasi dalam kegiatan kerja bakti sekolah",
                    "bersikap sopan terhadap guru dan staf sekolah"
                ],
                correctAnswer: 2,
                explanation: "Kerja sama dan penghargaan terhadap sesama. Menghargai perbedaan pendapat paling mencerminkan nilai Pancasila, khususnya sila ke-4 dan 2."
            },
            {
                question: "Masyarakat multikultural membutuhkan penerapan nilai Pancasila agar kerukunan tetap terjaga. Warga perlu menghormati keberagaman, mengutamakan musyawarah, dan membangun hubungan sosial yang harmonis. Tindakan warga yang paling mencerminkan implementasi Pancasila adalah …",
                options: [
                    "ikut serta dalam kegiatan musyawarah warga",
                    "menjaga hubungan baik dengan tetangga",
                    "menghargai tradisi dari daerah lain",
                    "membantu warga ketika ada kegiatan gotong royong",
                    "memberikan pendapat secara sopan dan santun"
                ],
                correctAnswer: 0,
                explanation: "Multikulturalisme dan musyawarah. Pilihan A langsung mengarah pada nilai sila ke-4 (musyawarah)."
            },
            {
                question: "Aparatur Sipil Negara dituntut menerapkan nilai Pancasila melalui sikap adil, profesional, dan transparan. Pelayanan publik harus mencerminkan nilai kemanusiaan, tanggung jawab, dan loyalitas kepada kepentingan negara. Sikap implementasi Pancasila ASN yang paling selaras adalah …",
                options: [
                    "memberikan pelayanan publik secara ramah",
                    "bekerja profesional sesuai standar yang berlaku",
                    "bersikap transparan dalam pengelolaan administrasi",
                    "melayani masyarakat tanpa membeda-bedakan latar belakang",
                    "menjalankan tugas sesuai aturan perundang-undangan"
                ],
                correctAnswer: 3,
                explanation: "Nilai kemanusiaan dan keadilan, yang paling tercermin dalam pelayanan tanpa diskriminasi (sila ke-2)."
            },
            {
                question: "Pemuda memiliki peran besar dalam menjaga persatuan bangsa. Kreativitas, inovasi, serta kemampuan bekerja sama lintas budaya menjadi bentuk penerapan nilai Pancasila dalam konteks kekinian. Perilaku pemuda yang paling mencerminkan implementasi Pancasila adalah …",
                options: [
                    "aktif mengikuti organisasi yang membangun persatuan",
                    "mempromosikan budaya Indonesia melalui platform digital",
                    "menghargai perbedaan budaya dalam pergaulan",
                    "mengembangkan inovasi yang bermanfaat bagi masyarakat",
                    "bekerja sama dalam kegiatan sosial lintas komunitas"
                ],
                correctAnswer: 4,
                explanation: "Persatuan dan kerja sama lintas perbedaan. Pilihan E memuat unsur persatuan secara paling lengkap (sila ke-3)."
            },
            {
                question: "Di era digital, penerapan nilai Pancasila terlihat dari etika bermedia, penggunaan teknologi secara bertanggung jawab, serta upaya menjaga ruang digital dari hoaks dan ujaran kebencian. Warga negara perlu berperilaku bijak agar suasana digital tetap aman. Sikap yang paling sesuai dengan implementasi Pancasila dalam konteks digital adalah …",
                options: [
                    "menggunakan media sosial secara bijak dan sopan",
                    "menyaring informasi sebelum membagikannya",
                    "mengedukasi teman tentang literasi digital",
                    "menghindari komentar negatif yang memicu konflik",
                    "melaporkan konten berbahaya ke pihak berwenang"
                ],
                correctAnswer: 1,
                explanation: "Menegaskan bahwa inti masalah era digital adalah hoaks dan ujaran kebencian, sehingga menyaring informasi menjadi langkah paling fundamental, sesuai sila ke-2 dan 3."
            },
            {
                question: "Perhatikan paragraf berikut! Setiap musim hujan tiba, beberapa wilayah di Indonesia selalu mengalami banjir. Kondisi ini disebabkan oleh berbagai faktor seperti buruknya sistem drainase, kebiasaan membuang sampah sembarangan, dan berkurangnya daerah resapan air akibat alih fungsi lahan. Jika tidak segera ditangani secara serius, banjir akan terus berulang dan menimbulkan kerugian besar bagi masyarakat. Ide pokok paragraf tersebut adalah …",
                options: [
                    "Alih fungsi lahan membuat daerah resapan berkurang",
                    "Buruknya sistem drainase menyebabkan banjir",
                    "Kebiasaan masyarakat membuang sampah sembarangan",
                    "Banjir terjadi setiap musim hujan di beberapa wilayah Indonesia",
                    "Banjir terjadi akibat berbagai faktor dan perlu penanganan serius"
                ],
                correctAnswer: 4,
                explanation: "Ide pokok harus mencakup keseluruhan isi paragraf. Pilihan E menegaskan bahwa banjir terjadi karena berbagai faktor dan harus ditangani serius-ini yang paling mewakili semua kalimat dalam paragraf."
            },
            {
                question: "Ketika guru selesai menjelaskan materi, para siswa diminta untuk … agar memahami isi pelajaran dengan lebih baik.",
                options: [
                    "bermain di luar kelas",
                    "mengabaikan arahan",
                    "mencatat poin penting",
                    "berbicara dengan teman",
                    "pulang lebih awal"
                ],
                correctAnswer: 2,
                explanation: "Kalimat menuntut bagian yang logis dan relevan dengan konteks pembelajaran. 'Mencatat poin penting' adalah pilihan yang paling sesuai."
            },
            {
                question: "Manakah kalimat berikut yang paling efektif?",
                options: [
                    "Para siswa semuanya diwajibkan untuk mengikuti ujian sekolah yang sudah dijadwalkan.",
                    "Siswa-siswa semuanya diwajibkan mengikuti ujian sekolah yang dijadwalkan.",
                    "Semua para siswa diwajibkan untuk mengikuti ujian sekolah yang sudah dijadwalkan.",
                    "Para siswa diwajibkan mengikuti ujian sekolah yang telah dijadwalkan.",
                    "Siswa diwajibkan untuk semuanya mengikuti ujian yang sudah dijadwalkan sekolah."
                ],
                correctAnswer: 3,
                explanation: "Kalimat D tidak memiliki pengulangan makna, menggunakan struktur yang ringkas, dan tetap jelas sehingga paling memenuhi kaidah kalimat efektif."
            },
            {
                question: "Perhatikan Paragraf Berikut! Radikalisme di kalangan pelajar muncul karena kombinasi faktor lingkungan, pengaruh media digital, serta kurangnya penguatan nilai moderasi beragama di sekolah. Banyak pelajar yang mudah terpapar gagasan ekstrem karena tidak memiliki keterampilan literasi digital dan kemampuan berpikir kritis yang baik. Jika sekolah dan keluarga tidak aktif memberikan pendampingan, pelajar dapat dengan cepat terjebak pada paham yang menyimpang. Kesimpulan yang tepat dari paragraf tersebut adalah …",
                options: [
                    "Pelajar tidak boleh menggunakan media digital dalam kehidupan sehari-hari.",
                    "Radikalisme tumbuh di kalangan pelajar karena lemahnya pendampingan dan literasi.",
                    "Semua pelajar mudah terpapar radikalisme dari lingkungan sekitar.",
                    "Radikalisme hanya disebabkan oleh kurangnya moderasi beragama.",
                    "Media digital harus dilarang penggunaannya untuk pelajar."
                ],
                correctAnswer: 1,
                explanation: "Kesimpulan harus menangkap inti paragraf. Paragraf menekankan penyebab utama: lemahnya literasi, kurangnya pendampingan, dan pengaruh lingkungan. Pilihan B adalah ringkasan paling tepat."
            },
            {
                question: "Manakah kalimat berikut yang menggunakan kata hubung sebab-akibat?",
                options: [
                    "Ia belajar dengan giat dan rajin setiap hari.",
                    "Andi tidak masuk sekolah karena demam tinggi.",
                    "Mereka bermain bola tetapi hujan turun.",
                    "Siswa itu datang ketika bel berbunyi.",
                    "Ia tetap berangkat walaupun cuaca buruk."
                ],
                correctAnswer: 1,
                explanation: "Kata 'karena' menunjukkan hubungan sebab dari suatu keadaan, sehingga B adalah pilihan yang benar."
            }
        ];

        // Variabel global
        const VALID_TOKEN = "ADER123"; // Token rahasia, hanya admin yang tahu
        let currentQuestion = 0;
        let userAnswers = new Array(questions.length).fill(null);
        let timer;
        let timeLeft = 30 * 60; // 30 menit dalam detik
        let participantName = "";
        
        // Data peserta untuk leaderboard (disimpan di localStorage)
        let leaderboardData = JSON.parse(localStorage.getItem('twkeryLeaderboard')) || [];

        // Elemen DOM
        const homePage = document.getElementById('home-page');
        const quizPage = document.getElementById('quiz-page');
        const resultPage = document.getElementById('result-page');
        const explanationPage = document.getElementById('explanation-page');
        
        const startBtn = document.getElementById('start-btn');
        const prevBtn = document.getElementById('prev-btn');
        const nextBtn = document.getElementById('next-btn');
        const restartBtn = document.getElementById('restart-btn');
        const explanationBtn = document.getElementById('explanation-btn');
        const backToResults = document.getElementById('back-to-results');
        const restartFromExplanation = document.getElementById('restart-from-explanation');
        
        const tokenInput = document.getElementById('token');
        const nameInput = document.getElementById('name');
        
        const timerDisplay = document.getElementById('timer');
        const questionNumber = document.getElementById('question-number');
        const questionText = document.getElementById('question-text');
        const optionsContainer = document.getElementById('options');
        
        const participantNameDisplay = document.getElementById('participant-name');
        const finalScore = document.getElementById('final-score');
        const correctAnswersDisplay = document.getElementById('correct-answers');
        const wrongAnswersDisplay = document.getElementById('wrong-answers');
        const timeLeftDisplay = document.getElementById('time-left');
        const leaderboardBody = document.getElementById('leaderboard-body');
        const explanationContent = document.getElementById('explanation-content');
        
        const tokenError = document.getElementById('token-error');
        const nameError = document.getElementById('name-error');

        // Event Listeners
        startBtn.addEventListener('click', startQuiz);
        prevBtn.addEventListener('click', showPreviousQuestion);
        nextBtn.addEventListener('click', showNextQuestion);
        restartBtn.addEventListener('click', restartQuiz);
        explanationBtn.addEventListener('click', showExplanationPage);
        backToResults.addEventListener('click', backToResultsPage);
        restartFromExplanation.addEventListener('click', restartQuiz);

        // Fungsi untuk memulai kuis
        function startQuiz() {
            const token = tokenInput.value.trim();
            participantName = nameInput.value.trim();
            
            // Reset error messages
            tokenError.style.display = 'none';
            nameError.style.display = 'none';
            
            let hasError = false;
            
            if (!token) {
                tokenError.textContent = 'Token harus diisi!';
                tokenError.style.display = 'block';
                hasError = true;
            } else if (token !== VALID_TOKEN) {
                tokenError.textContent = 'Token tidak valid! Silakan hubungi administrator.';
                tokenError.style.display = 'block';
                hasError = true;
            }
            
            if (!participantName) {
                nameError.textContent = 'Nama peserta harus diisi!';
                nameError.style.display = 'block';
                hasError = true;
            }
            
            if (hasError) {
                return;
            }
            
            homePage.classList.add('hidden');
            quizPage.classList.remove('hidden');
            
            startTimer();
            showQuestion(currentQuestion);
        }

        // Fungsi untuk menampilkan soal
        function showQuestion(index) {
            const question = questions[index];
            
            questionNumber.textContent = `Soal ${index + 1} dari ${questions.length}`;
            questionText.textContent = question.question;
            
            optionsContainer.innerHTML = '';
            
            question.options.forEach((option, i) => {
                const optionElement = document.createElement('div');
                optionElement.className = 'option';
                if (userAnswers[index] === i) {
                    optionElement.classList.add('selected');
                }
                
                optionElement.innerHTML = `<strong>${String.fromCharCode(65 + i)}.</strong> ${option}`;
                optionElement.addEventListener('click', () => selectAnswer(i));
                
                optionsContainer.appendChild(optionElement);
            });
            
            // Atur status tombol navigasi
            prevBtn.disabled = index === 0;
            nextBtn.textContent = index === questions.length - 1 ? 'Selesai' : 'Selanjutnya';
        }

        // Fungsi untuk memilih jawaban
        function selectAnswer(answerIndex) {
            userAnswers[currentQuestion] = answerIndex;
            
            // Update tampilan opsi yang dipilih
            const options = document.querySelectorAll('.option');
            options.forEach((option, i) => {
                if (i === answerIndex) {
                    option.classList.add('selected');
                } else {
                    option.classList.remove('selected');
                }
            });
        }

        // Fungsi untuk menampilkan soal sebelumnya
        function showPreviousQuestion() {
            if (currentQuestion > 0) {
                currentQuestion--;
                showQuestion(currentQuestion);
            }
        }

        // Fungsi untuk menampilkan soal berikutnya
        function showNextQuestion() {
            if (currentQuestion < questions.length - 1) {
                currentQuestion++;
                showQuestion(currentQuestion);
            } else {
                // Jika sudah di soal terakhir, selesaikan kuis
                finishQuiz();
            }
        }

        // Fungsi untuk memulai timer
        function startTimer() {
            timer = setInterval(() => {
                timeLeft--;
                
                const minutes = Math.floor(timeLeft / 60);
                const seconds = timeLeft % 60;
                timerDisplay.textContent = `${minutes.toString().padStart(2, '0')}:${seconds.toString().padStart(2, '0')}`;
                
                if (timeLeft <= 0) {
                    clearInterval(timer);
                    finishQuiz();
                }
            }, 1000);
        }

        // Fungsi untuk menyelesaikan kuis
        function finishQuiz() {
            clearInterval(timer);
            
            // Hitung skor
            let correctCount = 0;
            userAnswers.forEach((answer, index) => {
                if (answer === questions[index].correctAnswer) {
                    correctCount++;
                }
            });
            
            const score = correctCount * 5;
            const wrongCount = questions.length - correctCount;
            
            // Format waktu tersisa
            const minutesLeft = Math.floor(timeLeft / 60);
            const secondsLeft = timeLeft % 60;
            const timeLeftFormatted = `${minutesLeft.toString().padStart(2, '0')}:${secondsLeft.toString().padStart(2, '0')}`;
            
            // Simpan hasil ke leaderboard
            const result = {
                name: participantName,
                score: score,
                timeLeft: timeLeft,
                timestamp: new Date().toISOString()
            };
            
            leaderboardData.push(result);
            
            // Urutkan leaderboard berdasarkan skor (tertinggi) dan waktu tersisa (tercepat)
            leaderboardData.sort((a, b) => {
                if (b.score !== a.score) {
                    return b.score - a.score;
                }
                return b.timeLeft - a.timeLeft; // Waktu tersisa lebih besar = lebih cepat selesai
            });
            
            // Simpan ke localStorage
            localStorage.setItem('twkeryLeaderboard', JSON.stringify(leaderboardData));
            
            // Tampilkan hasil
            showResults(score, correctCount, wrongCount, timeLeftFormatted);
        }

        // Fungsi untuk menampilkan hasil
        function showResults(score, correctCount, wrongCount, timeLeftFormatted) {
            quizPage.classList.add('hidden');
            resultPage.classList.remove('hidden');
            
            participantNameDisplay.textContent = participantName;
            finalScore.textContent = score;
            correctAnswersDisplay.textContent = correctCount;
            wrongAnswersDisplay.textContent = wrongCount;
            timeLeftDisplay.textContent = timeLeftFormatted;
            
            // Tampilkan leaderboard
            updateLeaderboard();
        }

        // Fungsi untuk memperbarui papan peringkat
        function updateLeaderboard() {
            leaderboardBody.innerHTML = '';
            leaderboardData.forEach((participant, index) => {
                const row = document.createElement('tr');
                
                // Format waktu
                const minutes = Math.floor(participant.timeLeft / 60);
                const seconds = participant.timeLeft % 60;
                const timeFormatted = `${minutes.toString().padStart(2, '0')}:${seconds.toString().padStart(2, '0')}`;
                
                let rankDisplay = `${index + 1}`;
                if (index === 0) {
                    rankDisplay = `<span class="medal gold">1</span>`;
                } else if (index === 1) {
                    rankDisplay = `<span class="medal silver">2</span>`;
                } else if (index === 2) {
                    rankDisplay = `<span class="medal bronze">3</span>`;
                }
                
                row.innerHTML = `
                    <td>${rankDisplay}</td>
                    <td>${participant.name}</td>
                    <td>${participant.score}</td>
                    <td>${timeFormatted}</td>
                `;
                
                leaderboardBody.appendChild(row);
            });
        }

        // Fungsi untuk menampilkan halaman pembahasan
        function showExplanationPage() {
            resultPage.classList.add('hidden');
            explanationPage.classList.remove('hidden');
            
            explanationContent.innerHTML = '';
            
            questions.forEach((question, index) => {
                const userAnswer = userAnswers[index];
                const isCorrect = userAnswer === question.correctAnswer;
                const userAnswerText = userAnswer !== null ? 
                    `${String.fromCharCode(65 + userAnswer)}. ${question.options[userAnswer]}` : 
                    'Tidak dijawab';
                const correctAnswerText = `${String.fromCharCode(65 + question.correctAnswer)}. ${question.options[question.correctAnswer]}`;
                
                const explanationItem = document.createElement('div');
                explanationItem.className = 'explanation-item';
                
                explanationItem.innerHTML = `
                    <div class="question-explanation">Soal ${index + 1}: ${question.question}</div>
                    <div class="user-answer ${isCorrect ? 'user-correct' : 'user-wrong'}">
                        <strong>Jawaban Anda:</strong> ${userAnswerText} 
                        ${isCorrect ? '<span class="correct-answer">(Benar)</span>' : '<span class="wrong-answer">(Salah)</span>'}
                    </div>
                    <div class="correct-explanation">
                        <strong>Jawaban Benar:</strong> ${correctAnswerText}
                    </div>
                    <div class="explanation">
                        <div class="explanation-title">Pembahasan:</div>
                        ${question.explanation}
                    </div>
                `;
                
                explanationContent.appendChild(explanationItem);
            });
        }

        // Fungsi untuk kembali ke halaman hasil
        function backToResultsPage() {
            explanationPage.classList.add('hidden');
            resultPage.classList.remove('hidden');
        }

        // Fungsi untuk memulai ulang kuis
        function restartQuiz() {
            currentQuestion = 0;
            userAnswers = new Array(questions.length).fill(null);
            timeLeft = 30 * 60;
            
            resultPage.classList.add('hidden');
            explanationPage.classList.add('hidden');
            homePage.classList.remove('hidden');
            
            // Reset form
            tokenInput.value = '';
            nameInput.value = '';
            
            // Reset error messages
            tokenError.style.display = 'none';
            nameError.style.display = 'none';
        }
    </script>
</body>
</html>
