# Praktikum 3: View Layout dan View Cell

## Nama: Syafarudiansya
## NIM: 312410381
## Kelas: I241A

---

## Cara Menjalankan Project


1. Membuat Layout Utama

```sql
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <title><?= $title ?? 'My Website' ?></title>
    <link rel="stylesheet" href="<?= base_url('/style.css');?>">
</head>
<body>
    <div id="container">
        <header>
            <h1>Layout Sederhana</h1>
        </header>
        <nav>
            <a href="<?= base_url('/');?>" class="active">Home</a>
            <a href="<?= base_url('/artikel');?>">Artikel</a>
            <a href="<?= base_url('/about');?>">About</a>
            <a href="<?= base_url('/contact');?>">Kontak</a>
        </nav>
        <section id="wrapper">
            <section id="main">
                <?= $this->renderSection('content') ?>
            </section>
            <aside id="sidebar">
                <?= view_cell('App\Cells\ArtikelTerkini::tampil') ?>
                <div class="widget-box">
                    <h3 class="title">Widget Header</h3>
                    <ul>
                        <li><a href="#">Widget Link</a></li>
                        <li><a href="#">Widget Link</a></li>
                    </ul>
                </div>
                <div class="widget-box">
                    <h3 class="title">Widget Text</h3>
                    <p>Vestibulum lorem elit, iaculis in nisl volutpat, 
                    malesuada tincidunt arcu. Proin in leo fringilla, 
                    vestibulum mi porta, 
                    faucibus felis. Integer pharetra est nunc, nec pretium 
                    nunc pretium ac.</p>
                </div>
            </aside>
        </section>
        <footer>
            <p>&copy; 2021 - Universitas Pelita Bangsa</p>
        </footer>
    </div>
</body>
</html>
```

2. Modifikasi File View
```sql
<?= $this->extend('layout/main') ?>
<?= $this->section('content') ?>

<h1><?= $title; ?></h1>
<hr>
<p><?= $content; ?></p>

<?= $this->endSection() ?>
```

3. Membuat Class View Cell
```sql
<?php

namespace App\Cells;

use CodeIgniter\View\Cell;
use App\Models\ArtikelModel;

class ArtikelTerkini extends Cell
{
    // Ubah dari render() menjadi tampil()
    public function tampil() 
    {
        $model = new ArtikelModel();
        $artikel = $model->orderBy('created_at', 'DESC')->limit(5)->findAll();

        return view('components/artikel_terkini', ['artikel' => $artikel]);
    }
}
```

4. Membuat View untuk View Cell
```sql
<h3>Artikel Terkini</h3>
<ul>
    <?php foreach ($artikel as $row): ?>
        <li><a href="<?= base_url('/artikel/' . $row['slug']) ?>"><?=
$row['judul'] ?></a></li>
    <?php endforeach; ?>
</ul>
```

---

## Jawaban Pertanyaan

### 1. 

<img src="gambar/1.png" width="500"/>

<img src="gambar/2.png" width="500"/>

<img src="gambar/3.png" width="500"/>

### 2. Apa manfaat View Layout?

* Menghindari duplikasi kode
* Mempermudah pengelolaan tampilan
* Struktur UI lebih rapi dan konsisten

---

### 3. Perbedaan View Cell dan View biasa

| View Biasa             | View Cell                  |
| ---------------------- | -------------------------- |
| Hanya menampilkan data | Bisa ambil data dari model |
| Tidak reusable         | Reusable                   |
| Dipanggil langsung     | Dipanggil seperti komponen |

---

### 4. Modifikasi View Cell (Kategori)

<img src="gambar/4.png" width="500"/>


---

