# Review Paper dan GitHub: Automated Hate Speech Detection and the Problem of Offensive Language

**Nama:** Gharsyatul Mutaqin  
**NPM:** 1052600018 
**Mata kuliah:** Implementasi AI – Pertemuan 11

---

## 1. Permasalahan

Perkembangan media sosial mendorong meningkatnya interaksi publik setiap hari, tetapi di saat yang sama juga memicu penyebaran ujaran kebencian (*hate speech*) dan bahasa kasar (*offensive language*) secara masif. Moderasi konten secara manual oleh manusia tidak lagi sebanding dengan kecepatan jutaan unggahan baru setiap menitnya. Jika platform dapat mengenali ujaran kebencian secara otomatis dari teks menggunakan *Machine Learning*, tindakan moderasi bisa dilakukan lebih cepat dan akurat.

**Jenis data:** teks (cuitan media sosial / *tweets*)

## 2. Referensi

| | |
|---|---|
**Judul paper** | Automated Hate Speech Detection and the Problem of Offensive Language |
| **Penulis & tahun** | Thomas Davidson, Dana Warmsley, Michael Macy, Ingmar Weber (2017) |
| **Jurnal/konferensi** | Proceedings of the International AAAI Conference on Web and Social Media (ICWSM), Vol. 11, No. 1, hlm. 512–515 |
| **DOI / link paper** | https://doi.org/10.1609/icwsm.v11i1.14955 |
| **Repositori GitHub** | https://github.com/t-davidson/hate-speech-and-offensive-language |

## 3. Metode

Paper ini memakai *Supervised Machine Learning* untuk klasifikasi teks multi-kelas yang membagi teks ke dalam tiga kategori: *Hate Speech*, *Offensive Language* (bukan *hate speech*), dan *Neither* (netral). Penulis membandingkan beberapa algoritma klasik—seperti *Logistic Regression*, *Naïve Bayes*, *Decision Trees*, *Random Forests*, dan *Linear SVM*—dan memilih **Logistic Regression dengan regularisasi L2** karena memberikan performa terbaik dan stabil saat digabung dengan fitur linguistik seperti TF-IDF *n-gram* dan *Part-of-Speech (POS) tagging*.

## 4. Alur Proses

1. **Data:** Dataset publik berisi **24.802 cuitan** berbahasa Inggris dari Twitter yang dikumpulkan berdasarkan kamus kata *Hatebase.org*, lalu dilabeli secara manual oleh pekerja *crowdsourcing* (CrowdFlower) menjadi tiga kelas: *Hate Speech* (5,77%), *Offensive Language* (77,43%), dan *Neither* (16,80%).
2. **Pra-pemrosesan:** Teks diubah ke huruf kecil (*lowercasing*), dibersihkan dari URL, tanda baca, dan simbol khusus, lalu diubah menjadi fitur numerik menggunakan **TF-IDF** (unigram, bigram, trigram) serta ekstraksi label kelas kata (**POS-tag**) memakai pustaka NLTK.
3. **Pemodelan:** Fitur yang dihasilkan dilatih dengan beberapa algoritma klasifikasi (*Logistic Regression*, *Linear SVM*, *Random Forest*, *Naïve Bayes*) menggunakan validasi silang **5-fold cross-validation** dan pembobotan kelas seimbang (*balanced class weights*).
4. **Evaluasi:** Model diuji menggunakan metrik *Precision*, *Recall*, dan *F1-Score*. Model terbaik (*Logistic Regression* L2) mencapai **precision 0,91**, **recall 0,90**, dan **F1-score 0,90**.

## 5. Kelebihan

- Memisahkan secara jelas antara *hate speech* dengan *offensive language* biasa sehingga mengurangi risiko salah blokir pada percakapan kasual.
- Kombinasi fitur *TF-IDF n-gram* dan *POS tagging* membuat proses keputusan model lebih mudah dianalisis dibanding model *black-box*.
- Dataset dan kode eksperimen tersedia terbuka di GitHub sehingga mudah direplikasi dan diuji ulang.

## 6. Keterbatasan

- Distribusi kelas sangat tidak seimbang (*hate speech* murni hanya sekitar **5,77%**), sehingga hampir 40% cuitan *hate speech* masih keliru terklasifikasi sebagai *offensive language* biasa.
- Model masih bergantung pada daftar kata dari kamus awal dan belum sepenuhnya menangkap sarkasme atau konteks budaya tertentu.
- Dataset dan *POS tagger* dirancang khusus untuk bahasa Inggris sehingga tidak bisa langsung dipakai untuk bahasa Indonesia tanpa penyesuaian korpus.

## 7. Insight

Dari review paper ini, saya memahami bahwa dalam proyek klasifikasi teks, kualitas pelabelan dan definisi kelas sering kali lebih menentukan daripada sekadar memakai algoritma yang rumit. Model *Logistic Regression* yang relatif ringan mampu mencapai *F1-score* 0,90 karena didukung rekayasa fitur yang tepat. Untuk mini project ke depan, saya perlu memperhatikan ketimpangan jumlah data antar-kelas (*class imbalance*) sejak awal agar model tetap peka terhadap kelas minoritas.

## 8. Uji Coba di Google Colab

**Notebook yang dicoba:** `classifier/HateSpeechDetection.ipynb` dari repositori `t-davidson/hate-speech-and-offensive-language` yang dibuka langsung di Google Colab.

<img width="1366" height="768" alt="image" src="https://github.com/user-attachments/assets/3d76fd60-e044-4cca-9400-228ff4a9fdda" />

**Catatan uji coba:**
Saat saya mencoba menjalankan sel evaluasi dan visualisasi (`plt.rc('pdf', fonttype=42)`) pada notebook `Automated Hate Speech Detection and the Problem of Offensive Language.ipynb` di Google Colab, muncul pesan error `NameError: name 'plt' is not defined`. Hal ini terjadi karena sel-sel sebelumnya (impor pustaka, pemuatan data, dan pelatihan model) belum selesai dijalankan atau mengalami kendala kompatibilitas pustaka lama. Saya sudah mencoba menjalankan ulang menggunakan menu **Runtime → Jalankan semua (Run all)** untuk memastikan variabel dan pustaka seperti `matplotlib` terdefinisi terlebih dahulu.

## 9. Sumber

1. Davidson, T., Warmsley, D., Macy, M., & Weber, I. (2017). Automated Hate Speech Detection and the Problem of Offensive Language. *Proceedings of the International AAAI Conference on Web and Social Media*, 11(1), 512–515. https://doi.org/10.1609/icwsm.v11i1.14955
2. Repositori GitHub Hate Speech and Offensive Language: https://github.com/t-davidson/hate-speech-and-offensive-language
