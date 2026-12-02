# MOTION-CHARACTER-KAK-SYAF[MOTION CHARACTER KAK SYAF .json](https://github.com/user-attachments/files/35718808/MOTION.CHARACTER.KAK.SYAF.json)
{
  "project": {
    "name": "KAK SYAF ANIMATION SERIES",
    "document": "Visual Direction & Production Rules",
    "language": "id",
    "purpose": "Membangun identitas visual animasi Kak Syaf yang konsisten, lucu, komunikatif, ekspresif, dan mudah dikenali.",
    "format": {
      "style": "3D/2.5D Puppet Stickman Animation dengan kepala manusia realistis dan tubuh karakter sederhana",
      "aspect_ratio": "9:16",
      "resolution": "1080x1920",
      "duration_seconds": {
        "min": 45,
        "target": 60,
        "max": 65
      },
      "frame_rate_fps": 30,
      "color_space": "Rec.709"
    }
  },
  "character_identity": {
    "priority": "highest",
    "rules": [
      "Gunakan wajah referensi Kak Syaf.",
      "Pertahankan proporsi kepala dan tubuh.",
      "Rambut, bentuk wajah, warna kulit, dan karakteristik wajah tidak boleh berubah.",
      "Kostum tetap: kemeja putih, rompi utility beige, celana cokelat, sepatu kuning.",
      "Bentuk tubuh sederhana mengikuti referensi 'kak-syaf-katalog'.",
      "Tangan dan kaki sederhana dengan warna dan proporsi konsisten.",
      "Karakter harus tetap terlihat seperti Kak Syaf, bukan manusia generik."
    ],
    "expressions": {
      "Smile": "tersenyum ramah",
      "Laugh": "tertawa lepas",
      "Think": "berpikir atau merenung",
      "Shock": "terkejut",
      "Khusyuk": "mata terpejam dengan ekspresi tenang",
      "Sad": "sedih",
      "Grin": "senyum lebar",
      "Worry": "khawatir",
      "Angry": "marah",
      "Wink": "mengedipkan satu mata",
      "Calm": "tenang"
    },
    "expression_rule": "Ekspresi mengikuti emosi narasi. Jangan gunakan wajah tersenyum ketika menyampaikan pesan serius, sedih, atau prihatin.",
    "body_poses": {
      "Idle": "posisi diam untuk dialog",
      "Explain": "menjelaskan sesuatu",
      "Point": "menunjuk objek atau tulisan",
      "Walk": "berjalan",
      "Run": "berlari",
      "Stand": "berdiri",
      "PointUp": "menunjuk ke atas",
      "Cheer": "merayakan",
      "Shock": "terkejut",
      "Think": "berpikir",
      "Hold": "memegang sesuatu",
      "Wave": "melambaikan tangan",
      "Hero": "pose percaya diri",
      "Hips": "tangan di pinggang",
      "Shrug": "mengangkat bahu",
      "Present": "memperkenalkan sesuatu",
      "Chest": "tangan di dada",
      "Jump": "melompat",
      "Read": "membaca"
    },
    "gesture_rule": "Jangan memaksakan gerakan yang tidak sesuai konteks. Setiap gesture harus memiliki alasan dalam cerita."
  },
  "visual_style": {
    "look": [
      "Kepala manusia realistis.",
      "Gerakan tubuh ekspresif.",
      "Komposisi visual bersih.",
      "Objek pendukung sederhana.",
      "Lingkungan 3D/2.5D tidak terlalu ramai."
    ],
    "intended_feel": "Karakter seperti boneka animasi yang hidup, bukan karakter game yang kaku.",
    "background": {
      "purpose": "Membantu menjelaskan cerita dan menjaga karakter utama tetap menjadi fokus.",
      "examples": {
        "Rumah": "suasana keluarga",
        "Masjid": "suasana religi",
        "Sekolah": "suasana edukasi",
        "Jalan": "suasana perjalanan",
        "Tempat kerja": "suasana profesional"
      },
      "rules": [
        "Background sederhana dan tidak mengalahkan karakter utama.",
        "Buat sedikit blur pada background agar karakter utama tetap fokus."
      ]
    },
    "composition_rules": [
      "Hindari terlalu banyak objek dalam satu frame.",
      "Jangan menempatkan teks di atas wajah karakter.",
      "Sediakan ruang kosong untuk teks dan elemen grafis.",
      "Variasikan ukuran karakter untuk variasi visual.",
      "Gunakan komposisi kiri, kanan, dan tengah sesuai kebutuhan; jangan selalu menempatkan karakter di tengah."
    ]
  },
  "canvas_and_safe_zone": {
    "main_canvas": {
      "aspect_ratio": "9:16",
      "resolution": "1080x1920",
      "fps": 30,
      "color_space": "Rec.709"
    },
    "display_references": {
      "overall_video": {
        "aspect_ratio": "9:16",
        "resolution": "1080x1920"
      },
      "feed_view": {
        "aspect_ratio": "4:5",
        "resolution": "1080x1350"
      },
      "instagram_profile_view": {
        "aspect_ratio": "1:1",
        "resolution": "1080x1080"
      },
      "safe_zone": {
        "resolution": "1010x1280",
        "purpose": "Area referensi teks dan informasi penting",
        "note": "Sesuaikan dengan ukuran layar perangkat."
      }
    },
    "rules": [
      "Informasi utama harus berada dalam safe zone.",
      "Judul tidak boleh terlalu dekat dengan tepi.",
      "Subtitle tidak boleh berada di area yang mudah tertutup interface platform.",
      "Wajah Kak Syaf dan objek penting tidak boleh terpotong ketika tampilan berubah.",
      "Elemen dekoratif boleh berada di luar safe zone selama tidak mengganggu informasi."
    ],
    "editing_overlay": "Gunakan overlay panduan safe zone saat editing, tetapi jangan render garis panduan ke video final."
  },
  "storytelling": {
    "sequence": [
      "HOOK",
      "PROBLEM",
      "EXPLANATION",
      "EXAMPLE",
      "MESSAGE",
      "CLOSING"
    ],
    "stages": [
      {
        "name": "Hook",
        "time": "00:00-00:05",
        "purpose": "Menghentikan penonton dari scrolling.",
        "rules": [
          "Mulai dengan kalimat menarik.",
          "Gunakan ekspresi kuat.",
          "Berikan gerakan visual dalam 1-2 detik pertama."
        ]
      },
      {
        "name": "Problem",
        "time": "00:05-00:15",
        "purpose": "Membuat penonton memahami masalah.",
        "rules": [
          "Hadirkan situasi dekat dengan kehidupan sehari-hari.",
          "Gunakan gesture Explain, Think, atau Worry.",
          "Tampilkan ilustrasi yang memperkuat cerita."
        ]
      },
      {
        "name": "Explanation",
        "time": "00:15-00:35",
        "purpose": "Menjelaskan inti pesan.",
        "rules": [
          "Gunakan bahasa sederhana.",
          "Pecah penjelasan menjadi beberapa bagian.",
          "Ubah pose atau komposisi secara berkala.",
          "Gunakan objek visual untuk menjelaskan konsep abstrak."
        ]
      },
      {
        "name": "Example",
        "time": "00:35-00:45",
        "purpose": "Membuat pesan mudah dipahami.",
        "rules": [
          "Gunakan contoh konkret.",
          "Buat karakter berinteraksi dengan objek.",
          "Gunakan humor ringan bila sesuai."
        ]
      },
      {
        "name": "Message",
        "time": "00:45-00:55",
        "purpose": "Menyampaikan kesimpulan atau hikmah.",
        "rules": [
          "Perlambat tempo sedikit.",
          "Gunakan ekspresi Calm, Think, atau Khusyuk sesuai pesan.",
          "Hindari terlalu banyak gerakan.",
          "Jika pesan berupa teks, fokuskan visual pada teks."
        ]
      },
      {
        "name": "Closing",
        "time": "00:55-01:00",
        "purpose": "Meninggalkan kesan.",
        "rules": [
          "Gunakan pose Hero, Wave, atau Smile.",
          "Berikan satu kalimat penutup.",
          "CTA singkat dan tidak memutus alur cerita."
        ]
      }
    ]
  },
  "animation_rules": {
    "principles": {
      "Anticipation": "Gerakan persiapan sebelum gerakan utama.",
      "Squash and Stretch": "Perubahan bentuk ringan untuk memberi kesan hidup.",
      "Follow Through": "Bagian tubuh mengikuti gerakan utama.",
      "Ease In and Ease Out": "Gerakan dimulai dan berhenti secara halus.",
      "Timing": "Kecepatan gerakan sesuai emosi dan konteks.",
      "Secondary Action": "Gerakan tambahan yang mendukung gerakan utama.",
      "Exaggeration": "Ekspresi boleh sedikit dilebihkan agar mudah terbaca."
    },
    "timing_seconds": [
      {
        "action": "Gesture kecil",
        "range": [
          0.2,
          0.4
        ]
      },
      {
        "action": "Menoleh",
        "range": [
          0.3,
          0.6
        ]
      },
      {
        "action": "Menunjuk",
        "range": [
          0.3,
          0.5
        ]
      },
      {
        "action": "Berjalan",
        "range": [
          0.5,
          1.5
        ]
      },
      {
        "action": "Terkejut",
        "range": [
          0.2,
          0.5
        ]
      },
      {
        "action": "Melompat",
        "range": [
          0.5,
          0.8
        ]
      },
      {
        "action": "Perubahan ekspresi",
        "range": [
          0.2,
          0.5
        ]
      }
    ],
    "timing_note": "Angka merupakan panduan, bukan aturan mutlak.",
    "avoid": [
      "Gerakan patah-patah tanpa alasan.",
      "Kepala bergerak tanpa mengikuti arah tubuh.",
      "Tangan menembus tubuh.",
      "Kaki melayang tanpa alasan.",
      "Karakter berpindah posisi secara tiba-tiba.",
      "Gerakan terlalu cepat sehingga tidak terbaca.",
      "Gerakan berulang tanpa fungsi cerita."
    ],
    "character_life": [
      "Karakter tidak boleh terlihat seperti gambar yang hanya berganti posisi.",
      "Gerakkan kepala sedikit saat berbicara.",
      "Buka-tutup mulut disesuaikan dengan kata per kata dalam narasi.",
      "Gerakkan tangan sesuai kebutuhan.",
      "Ubah posisi tubuh dan ekspresi sesuai kebutuhan.",
      "Berikan sedikit gerakan naik-turun tubuh saat bernapas.",
      "Jangan memberikan semua gerakan sekaligus; pilih sesuai kebutuhan."
    ]
  },
  "camera_and_motion": {
    "shots": {
      "Wide Shot": "Memperlihatkan lingkungan dan posisi karakter.",
      "Medium Shot": "Dialog dan penjelasan.",
      "Close Up": "Ekspresi wajah dan momen penting.",
      "Punch In": "Zoom cepat untuk menekankan kata atau kejadian.",
      "Pull Out": "Zoom keluar untuk memperlihatkan keseluruhan situasi.",
      "Tracking": "Kamera mengikuti karakter saat berjalan atau berlari.",
      "Pan": "Kamera bergerak ke kiri atau kanan untuk mengikuti perhatian penonton."
    },
    "rules": [
      "Jangan menggunakan zoom pada setiap kalimat.",
      "Perubahan shot harus memiliki tujuan.",
      "Hindari gerakan kamera yang membuat penonton pusing.",
      "Gerakan kamera harus halus.",
      "Gunakan close-up untuk momen emosional.",
      "Gunakan wide shot untuk pergantian situasi."
    ]
  },
  "transitions": {
    "types": {
      "Hard Cut": "Perpindahan langsung antarshot; cocok untuk dialog dan pergantian adegan cepat.",
      "Whip Pan": "Kamera bergerak cepat ke samping; cocok untuk pergantian lokasi atau perubahan situasi.",
      "Zoom Transition": "Kamera masuk ke objek lalu berpindah ke adegan berikutnya.",
      "Match Cut": "Gerakan atau bentuk pada adegan pertama disambungkan dengan adegan kedua.",
      "Object Wipe": "Objek melewati kamera dan menutupi layar sebelum adegan berubah.",
      "Pop Transition": "Objek atau teks muncul dengan efek scale dan overshoot.",
      "Fade": "Untuk pembukaan, penutup, atau perpindahan suasana yang lebih tenang."
    },
    "rules": [
      "Jangan menggunakan transisi berbeda pada setiap cut.",
      "Video harus terasa seperti satu project utuh, bukan kumpulan slide.",
      "Maksimal 2-3 jenis transisi dominan dalam satu video.",
      "Hard cut tetap menjadi transisi utama.",
      "Transisi mengikuti beat musik atau momen narasi.",
      "Hindari transisi terlalu panjang.",
      "Gunakan motion blur hanya ketika gerakannya memang cepat."
    ]
  },
  "typography": {
    "fonts": {
      "primary": "Comic Neue",
      "arabic": "Childos Arabic"
    },
    "rules": [
      "Gunakan Comic Neue yang mudah dibaca.",
      "Gunakan Childos Arabic untuk tulisan Arab jika ada, dan pastikan mudah dibaca.",
      "Gunakan ukuran besar untuk kata kunci.",
      "Hindari paragraf panjang di layar.",
      "Maksimal 3-7 kata untuk satu tampilan teks utama.",
      "Subtitle mengikuti ucapan narator.",
      "Gunakan kontras jelas terhadap background."
    ],
    "text_animation": [
      "Pop Up",
      "Slide In",
      "Typewriter",
      "Scale Up",
      "Bounce",
      "Highlight",
      "Word by Word"
    ],
    "animation_rule": "Jangan membuat animasi teks terlalu ramai. Kata penting dapat diperbesar atau diberi warna berbeda untuk penekanan."
  },
  "sound_design": {
    "voice_over": {
      "role": "Bagian penting untuk memulai pembuatan video.",
      "rule": "Semua gaya dan animasi menggunakan acuan voice over yang dikirim."
    },
    "background_music_and_ambience": {
      "primary_direction": "Video dibuat tanpa background music, tetapi didukung suara yang menggambarkan situasi tertentu.",
      "ambience_examples": {
        "Pagi hari": "Suara burung",
        "Suasana di jalan": "Suara motor, mobil, klakson, dan sebagainya",
        "Malam hari": "Suara jangkrik",
        "Suasana tenang": "Hembusan angin",
        "Hook": "Background ambience sound yang menarik perhatian",
        "Problem": "Background musik ringan dengan sedikit ketegangan",
        "Message": "Ambience sound yang hangat dan emosional"
      },
      "rule": "Jangan sampai musik mengalahkan voice over utama."
    },
    "sound_effects": {
      "Pop": "Kemunculan teks.",
      "Whoosh": "Gerakan cepat.",
      "Boing": "Gerakan lucu.",
      "Click": "Penekanan objek.",
      "Ding": "Munculnya ide.",
      "Thud": "Karakter mendarat.",
      "Record Scratch": "Kejadian mengejutkan.",
      "Soft Chime": "Momen reflektif."
    },
    "mixing": {
      "rules": [
        "Voice over harus menjadi audio utama.",
        "Musik harus berada di bawah suara narator.",
        "SFX tidak boleh menutupi dialog.",
        "Hindari lonjakan volume.",
        "Gunakan fade in dan fade out pada audio."
      ],
      "target_integrated_loudness_lufs": [
        -16,
        -14
      ],
      "true_peak_max_dbtp": -1
    }
  },
  "production_workflow": {
    "pre_production": [
      "Kirimkan voice over lengkap dengan narasinya.",
      "Buat hook.",
      "Pecah naskah menjadi scene.",
      "Buat storyboard.",
      "Tentukan pose dan ekspresi Kak Syaf.",
      "Tentukan objek pendukung.",
      "Tentukan transisi dan kebutuhan SFX."
    ],
    "production": [
      "Siapkan aset karakter.",
      "Siapkan background.",
      "Siapkan objek pendukung.",
      "Buat animatic berdasarkan voice over.",
      "Animasikan gerakan karakter.",
      "Animasikan kamera.",
      "Tambahkan teks dan motion graphic."
    ],
    "post_production": [
      "Edit seluruh scene.",
      "Tambahkan transisi.",
      "Tambahkan musik.",
      "Tambahkan sound effect.",
      "Lakukan color correction.",
      "Sinkronkan gerakan dengan narasi.",
      "Tambahkan subtitle.",
      "Lakukan quality control.",
      "Export video final."
    ]
  },
  "export": {
    "format": "MP4",
    "video_codec": "H.264",
    "resolution": "1080x1920",
    "aspect_ratio": "9:16",
    "frame_rate_fps": 30,
    "video_bitrate_mbps": [
      12,
      20
    ],
    "audio_codec": "AAC",
    "audio_sample_rate_hz": 48000,
    "audio_bitrate_kbps": 320,
    "audio_bitrate_note": "320 kbps jika tersedia.",
    "color_space": "Rec.709",
    "file_naming": {
      "pattern": "KAKSYAF_[JUDUL]_[VERSI]_[FORMAT]",
      "example": "KAKSYAF_JANGAN_SAKITI_V01_9x16.mp4"
    },
    "archive": "Simpan project file, aset karakter, audio, font, dan file master agar dapat diedit kembali."
  },
  "quality_control": {
    "checklist": [
      "Identitas wajah Kak Syaf konsisten.",
      "Kostum tidak berubah.",
      "Gerakan tubuh tidak patah-patah.",
      "Ekspresi sesuai dengan narasi.",
      "Tidak ada objek yang menembus karakter.",
      "Tidak ada teks terpotong.",
      "Semua informasi penting berada di safe zone.",
      "Subtitle sesuai dengan voice over.",
      "Musik dan SFX tidak menutupi suara.",
      "Transisi berjalan mulus.",
      "Tidak ada frame hitam yang tidak disengaja.",
      "Video dapat dipahami tanpa harus membaca caption.",
      "Hasil akhir terlihat sebagai satu cerita utuh."
    ],
    "principles": [
      "Setiap gerakan harus memiliki tujuan.",
      "Setiap ekspresi harus memiliki emosi.",
      "Setiap transisi harus memiliki alasan.",
      "Setiap visual harus membantu penonton memahami cerita.",
      "Kak Syaf bukan sekadar karakter yang bergerak, tetapi seorang pendongeng yang menghidupkan cerita melalui visual."
    ]
  },
  "source_analysis": {
    "basis": "Isi dokumen KAK SYAF ANIMATION SERIES.docx, 14 halaman.",
    "main_sections": 12,
    "observations": [
      "Dokumen bergerak dari identitas karakter dan visual menuju storytelling, teknis animasi, audio, workflow, export, dan quality control.",
      "Voice over merupakan acuan awal pembuatan video serta dasar gaya dan animasi.",
      "Konsistensi karakter merupakan prioritas tertinggi.",
      "Transisi harus menjaga kesinambungan video agar tidak terasa seperti kumpulan slide."
    ],
    "clarifications_needed": [
      {
        "topic": "Background music",
        "issue": "Dokumen menyatakan video tanpa background music, tetapi juga menyebut musik ringan untuk bagian problem, ambience hangat untuk message, musik di bawah voice over, dan penambahan musik pada post-production.",
        "action": "Konfirmasikan apakah musik latar ditiadakan seluruhnya atau boleh digunakan secara terbatas. Sementara itu, ambience dan SFX merupakan pendekatan utama."
      },
      {
        "topic": "Font Arabic",
        "issue": "Dokumen menyebut font Childos Arabic.",
        "action": "Pastikan file font tersedia dan mendukung karakter Arab serta harakat yang diperlukan."
      },
      {
        "topic": "Safe zone",
        "issue": "Safe zone 1010x1280 px merupakan area referensi dan perlu disesuaikan terhadap ukuran layar perangkat.",
        "action": "Gunakan diagram ATURAN SPACE sebagai overlay panduan dan cek hasil pada platform tujuan."
      }
    ]
  }
}
