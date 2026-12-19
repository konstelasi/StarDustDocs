# Membaca entry

Ada tiga cara membaca: `get()` mengambil satu entry berdasarkan id, `getMany()` mengambil beberapa sekaligus, dan `read()` mengembalikan satu halaman hasil yang difilter, diurutkan, dan dipaginasi. Keduanya terisolasi per tenant di setiap query, dan keduanya membaca sebuah field dari slot terindeks bila ada dan dari payload JSON bila tidak, sehingga field tanpa slot tetap ikut kembali. Bila Anda punya query sendiri dan ingin menyaring barisnya berdasarkan field StarDust, lihat [Menyaring query Anda sendiri](#menyaring-query-anda-sendiri).

## Membaca satu entry dengan get()

```php
$entry = $engine->get(tenantId: 42, entryId: $someEntryId);

$entry?->id;
$entry?->fields;     // nama field => nilai
$entry?->createdAt;
```

`get()` mengembalikan `null` bila entry tidak ada untuk tenant ini, atau sudah di-soft-delete. Entry milik tenant lain tidak bisa dibedakan dari yang memang tidak ada.

## Membaca beberapa entry dengan getMany()

```php
$entries = $engine->getMany(tenantId: 42, entryIds: [$firstId, $secondId, $thirdId]);
// array<int, Entry>, dengan id entry sebagai key, berurutan seperti id yang diberikan

$name = $entries[$secondId]->fields['name'] ?? null;
```

Pakai ini bila Anda sudah memegang daftar id, misalnya entry yang ditunjuk sebuah field relasi. Hanya satu statement yang dikirim, berapa pun panjang daftarnya, sedangkan perulangan `get()` mengirim satu statement untuk setiap id.

Setiap entry sama persis dengan yang dikembalikan `get()`. Id yang tidak ada, milik tenant lain, atau sudah di-soft-delete tidak ikut dikembalikan, jadi cari entry berdasarkan id dan siapkan diri bahwa sebagian tidak ada. Id yang muncul berulang hanya dikembalikan sekali. Id boleh berasal dari model yang berbeda, dan model yang sedang dihapus tidak menyumbang apa pun.

Satu panggilan menerima paling banyak 1000 id, dihitung dari daftar apa adanya, termasuk yang berulang. Daftar yang lebih panjang memunculkan `TooManyEntryIdsException` sebelum statement apa pun dikirim. Elemen yang bukan integer memunculkan `InvalidArgumentException`, jadi ubah dulu ke integer id yang datang sebagai string. Daftar kosong mengembalikan array kosong tanpa menyentuh database.

Search driver kustom tidak perlu diubah. Driver yang tidak mengimplementasikan `StarDust\Search\BatchPointReadInterface` ditanyai untuk setiap id yang berbeda lewat `get()`-nya sendiri, dan hanya biayanya yang berbeda. Lihat [Driver pencarian kustom](/id/extending/custom-search-drivers).

## Query dengan read()

`read()` menerima `EntryQuery` dan mengembalikan `EntryPage`:

```php
use StarDust\Filter\Ast\LeafNode;
use StarDust\Read\EntryQuery;

$page = $engine->read(new EntryQuery(
    tenantId:     42,
    modelId:      $modelId,
    filter:       LeafNode::local('name', 'eq', 'Acme'),
    selectFields: ['name', 'employees'],
    pageSize:     100,
));

$page->rows;        // list<Entry>
$page->nextCursor;  // Cursor|null; null berarti ini halaman terakhir
$page->pageSize;    // ukuran halaman yang diminta
```

| Argumen `EntryQuery` | Artinya |
| :-- | :-- |
| `filter` | Sebuah filter tree, atau abaikan untuk mencocokkan semua entry dalam model. |
| `selectFields` | Nama field yang diisi pada setiap baris. Abaikan untuk semua field terdaftar. |
| `pageSize` | Jumlah baris per halaman, dari 1 sampai 1 000. Bawaannya 100. |
| `cursor` | `nextCursor` dari halaman sebelumnya. |
| `sort` | Sebuah `SortSpec`. Lihat [Pengurutan](#pengurutan). |

Filter berbentuk pohon. Leaf membawa operator, field, dan nilai, lalu `AndNode`, `OrNode`, dan `NotNode` menggabungkannya:

```php
use StarDust\Filter\Ast\AndNode;
use StarDust\Filter\Ast\NotNode;
use StarDust\Filter\Ast\OrNode;

$filter = new AndNode([
    new OrNode([
        LeafNode::local('region', 'eq', 'eu'),
        LeafNode::local('region', 'eq', 'us'),
    ]),
    new NotNode(LeafNode::local('status', 'eq', 'archived')),
]);
```

Pohon yang hanya berisi AND dijalankan sebagai join terindeks. Pohon yang memuat OR atau NOT otomatis beralih ke bentuk eksekusi yang berbeda, tanpa perubahan apa pun di sisi Anda. Daftar operator ada di [Wire format QueryFilter](/id/usage/query-filter#operator), dan [Pencarian](/id/usage/searching) membahas cara menyusun filter dari JSON.

**Filter pada field yang tidak dikenal, tidak filterable, atau belum indexed ditolak sebelum SQL apa pun dijalankan**, dengan exception bertipe. Lihat [Filterable vs. indexed](/id/concepts/filterable-vs-indexed).

### Biaya sebuah filter

Halaman hasil yang Anda terima selalu berisi paling banyak `pageSize` entry, tetapi seberapa banyak kerja database untuk menemukannya bergantung pada filter. Filter `eq` pada field integer, numeric, atau datetime menemukan halamannya dengan menelusuri index field itu menurut urutan entry, sehingga database memeriksa kira-kira sebanyak isi satu halaman, berapa pun jumlah entry yang cocok. Untuk `eq` pada field teks, hal yang sama berlaku di page yang dibuat sejak field teks diindeks lewat key yang dihitung (lihat entri <Term id="slot">slot</Term>). Di page yang lebih lama, database mungkin harus memeriksa setiap entry yang cocok.

Gabungkan sebuah `eq` dengan kondisi lain memakai `and`, dan kerjanya tetap sebanding dengan jumlah entry yang cocok dengan satu `eq` itu. Pembacaan dimulai dari `eq` pertama pada field integer, numeric, atau datetime menurut urutan Anda menulis filter, dan memakai `eq` pada teks hanya bila filter tidak punya satu pun yang lain. Karena itu, tulis yang paling selektif lebih dulu. Dalam uji pada 200 000 entry, sebuah `eq` yang cocok dengan 50 008 entry dan ditulis sebelum `eq` yang cocok dengan 10 entry membuat pembacaan memeriksa 150 025 baris. Setelah urutannya ditukar, pembacaan hanya memeriksa 31 baris.

Rentang seperti `gt` atau `between`, prefix teks, daftar `in`, atau apa pun yang memuat `or` atau `not` mungkin harus memeriksa setiap entry yang cocok untuk menghasilkan satu halaman, sehingga biayanya tumbuh seiring ukuran himpunan yang cocok. Di page dengan key yang dihitung, batas prefix atau rentang teks hanya mempersempit index untuk 16 huruf Latin pertamanya, atau sekitar 8 karakter CJK. Pada kolom yang semua nilainya diawali teks panjang yang sama, misalnya URL satu situs, batas yang lebih panjang tidak bisa mempersempit index lagi, dan pembacaan mungkin memeriksa setiap entry milik tenant itu. Page yang dibuat lebih awal mengindeks 766 karakter pertama setiap nilai, dan tidak diubah.

## Paginasi cursor

Halaman ditelusuri dengan <Term id="cursor">cursor</Term> yang opaque. Oper `nextCursor` setiap halaman kembali untuk mendapat halaman berikutnya, dan berhenti ketika nilainya `null`:

```php
$cursor = null;
do {
    $page = $engine->read(new EntryQuery(
        tenantId:     42,
        modelId:      $modelId,
        filter:       $filter,
        selectFields: ['name', 'employees'],
        pageSize:     100,
        cursor:       $cursor,
    ));

    foreach ($page->rows as $entry) {
        // ... pakai $entry
    }

    $cursor = $page->nextCursor;
} while ($cursor !== null);
```

Dua aturan penting di sini:

- **Perlakukan cursor sebagai opaque.** Oper kembali apa adanya dan jangan pernah memeriksa atau membuatnya sendiri.
- **Cursor menandai posisi, bukan query.** Kirim filter, `selectFields`, dan ukuran halaman yang sama pada setiap halaman. Sort yang berubah ditolak mentah-mentah, tetapi filter yang hilang atau berubah *tidak*: halaman setelah yang pertama diam-diam kembali tanpa filter, atau dengan filter yang berbeda. Simpan objek query-nya dan ubah hanya cursor-nya.

### Mengapa tidak ada nomor halaman atau jumlah total

Memang sengaja tidak ada offset dan tidak ada jumlah total. Keduanya memaksa database membaca seluruh himpunan yang cocok, sehingga query yang cepat hari ini akan melambat hanya karena tenant-nya bertambah besar. Setiap pembacaan menghabiskan dua query terbatas berapa pun besar tenant-nya: satu mencari id untuk satu halaman, satu lagi mengambil baris hanya untuk id tersebut.

Konsekuensi bagi UI Anda:

- Infinite scroll dan tombol Next bekerja dengan wajar.
- Tombol Back berarti Anda menyimpan cursor yang sudah dipakai.
- "Halaman 7 dari 214", melompat ke halaman sembarang, dan "menampilkan 1 sampai 20 dari 4 310" tidak bisa dilayani.

Jika Anda memerlukan jumlah total atau nomor halaman, [search driver](/id/extending/custom-search-drivers) kustom yang ditopang index eksternal bisa menyediakannya.

## Pengurutan

Pembacaan kembali dalam urutan penyisipan (id entry menaik) kecuali Anda menentukan lain. Berikan `SortSpec` untuk mengubahnya:

```php
use StarDust\Read\EntryQuery;
use StarDust\Read\NullPlacement;
use StarDust\Read\SortDirection;
use StarDust\Read\SortSpec;

// Terbaru dulu: kasus yang paling umum, dan yang paling murah.
$page = $engine->read(new EntryQuery(
    tenantId: 42,
    modelId:  $modelId,
    sort:     SortSpec::byId(SortDirection::Desc),
));

SortSpec::byCreatedAt(SortDirection::Desc);
SortSpec::byField('title');                        // menaik
SortSpec::byField('price', SortDirection::Desc);

// Entry tanpa nilai untuk field itu muncul paling awal pada urutan menaik
// dan paling akhir pada urutan menurun. NullPlacement memindahkannya ke ujung lain.
SortSpec::byField('price', SortDirection::Asc, NullPlacement::Last);
```

Pengurutan bisa dipadukan dengan filter dan paginasi cursor. Teruslah mengoper `nextCursor` kembali, bersama filter dan sort yang sama. Anda hanya bisa mengurutkan berdasarkan **satu key**. Mengurutkan berdasarkan dua field sekaligus tidak didukung.

### Target pengurutan

Anda bisa mengurutkan berdasarkan id entry, waktu pembuatan, atau salah satu field Anda sendiri. Field harus filterable **dan** punya slot aktif, persyaratan yang sama seperti untuk memfilter. Mengurutkan berdasarkan hal lain memunculkan `FieldNotSortableException`, dan pada nama yang tidak terdaftar `UnknownFieldException`. `describeModel()` memberi tahu field mana yang memenuhi syarat saat ini lewat `ModelDescription::indexedFields()`.

Entry yang tidak punya nilai untuk field pengurut tidak pernah dibuang dari halaman. Mereka muncul paling awal pada urutan menaik dan paling akhir pada urutan menurun, kecuali Anda memberikan `NullPlacement` untuk menaruhnya di ujung lain. Di antara mereka sendiri, urutannya mengikuti id entry searah dengan pengurutan.

### Biaya pengurutan berdasarkan field

Mengurutkan berdasarkan id entry atau waktu pembuatan menyusuri index yang sudah ada dan tidak menambah biaya pada kedalaman halaman berapa pun. **Mengurutkan berdasarkan salah satu field Anda sendiri membuat database mengurutkan seluruh himpunan yang cocok di setiap halaman.** Biayanya tetap terbatas, dan tetap dua query, tetapi terukur lebih mahal pada model yang besar. Pilih urutan bawaan bila salah satunya sudah cukup.

### Pengurutan dan cursor

Cursor milik urutan yang menghasilkannya. Ubah key, arah, atau null placement pengurutan dan cursor lama ditolak dengan `InvalidCursorException`, jadi mulai lagi dari halaman pertama. Itu pengaman, bukan keterbatasan yang perlu dicari jalan pintasnya: memakai ulang cursor akan diam-diam menelusuri urutan yang berbeda.

Di MariaDB, pengurutan berdasarkan field menempatkan karakter supplementary-plane, kebanyakan emoji dan jauh di luar teks sehari-hari, di ujung yang berlawanan dari MySQL. Semua perbandingan lain, dan teks biasa dalam bahasa apa pun, terurut identik di kedua engine.

## Menyaring query Anda sendiri

`entryIdSubquery()` untuk aplikasi yang menyimpan tabelnya sendiri dengan kolom berisi id entry, misalnya tabel `products` yang setiap barisnya menunjuk ke satu entry StarDust. Method ini mengompilasi sebuah filter menjadi SQL yang memilih id dari entry yang cocok, dan query Anda sendiri menaruh SQL itu di dalam `WHERE ... IN (...)`. Urutan, ukuran hasil, dan kolom lain tetap ditentukan query Anda, sedangkan StarDust hanya menjawab entry mana yang cocok.

```php
use StarDust\Filter\Ast\AndNode;
use StarDust\Filter\Ast\LeafNode;

$fragment = $engine->entryIdSubquery(
    tenantId: 42,
    modelId:  $modelId,
    filter:   new AndNode([
        LeafNode::local('status', 'eq', 'active'),
        LeafNode::local('employees', 'gt', 100),
    ]),
);

// $fragment->sql       memilih entry_data.id, dengan placeholder posisional
// $fragment->bindings  nilai untuk placeholder itu, berurutan
$stmt = $pdo->prepare(
    'SELECT products.sku FROM products'
    . ' WHERE products.entry_id IN (' . $fragment->sql . ')'
    . ' ORDER BY products.id LIMIT 20'
);
$stmt->execute($fragment->bindings);
```

Placeholder-nya posisional, jadi bila query Anda punya placeholder sendiri, nilainya dimasukkan sesuai urutan tanda tanya muncul di statement akhir. Filter yang datang sebagai JSON harus melewati decoder lebih dulu, seperti dijelaskan di [Menerima filter dalam bentuk JSON](/id/usage/searching#menerima-filter-dalam-bentuk-json). Mengoper `null` sebagai filter mencocokkan setiap entry model itu yang belum dihapus.

Filter melewati pre-flight yang sama dengan `search()`. Filter pada field yang tidak dikenal melempar `UnknownFieldException`, dan filter pada field yang tidak filterable atau belum terindeks melempar `FieldNotFilterableException`, keduanya sebelum SQL apa pun dibuat. Tenant id yang bukan bilangan bulat positif melempar `InvalidTenantIdException`. Fragmen ini hanya mencocokkan entry milik tenant dan model yang Anda sebut, dan tidak pernah entry yang sudah di-soft-delete.

Ada empat hal yang perlu diketahui sebelum memakainya.

- Fragmen ini menyebut tabel milik StarDust sendiri, lengkap dengan table prefix bila Anda mengaturnya, jadi query yang memuatnya harus berjalan di database yang sama.
- Fragmen tidak punya urutan dan batas, jadi biayanya bergantung pada query Anda dan pada banyaknya entry yang cocok. Pembacaan terbatas seperti di atas tidak berlaku untuknya.
- Kompilasi satu fragmen untuk setiap query. Fragmen diawali pemeriksaan terhadap schema version saat ia dikompilasi, sehingga begitu registry berubah, misalnya saat sebuah field ditambahkan atau sebuah page disediakan, fragmen yang Anda simpan tidak cocok dengan apa pun. Anda mendapat hasil kosong, bukan nilai yang dibaca dari slot yang kini milik field lain.
- Fragmen selalu membaca page slot bawaan, jadi search driver kustom di `Config` tidak dilibatkan. Model yang sedang dihapus tidak cocok dengan apa pun.

### Memilih plan

Argumen keempat adalah `StarDust\Search\Mysql\SubqueryPlan`, yang memberi tahu MySQL cara menjalankan subquery di dalam query Anda.

```php
use StarDust\Search\Mysql\SubqueryPlan;

$fragment = $engine->entryIdSubquery(
    tenantId: 42,
    modelId:  $modelId,
    filter:   LeafNode::local('employees', 'gt', 100),
    plan:     SubqueryPlan::HostDrives,
);
```

`SubqueryPlan::Optimizer` adalah bawaan dan tidak menambahkan apa pun, jadi MySQL yang memilih. Untuk filter yang selektif itulah plan yang cepat, karena MySQL mulai dari index field. Untuk filter yang mencocokkan hampir semua entry, MySQL membaca dan mengurutkan setiap yang cocok sebelum `LIMIT` Anda berlaku.

`SubqueryPlan::HostDrives` menambahkan hint `/*+ NO_SEMIJOIN() */`, sehingga query Anda membaca barisnya sendiri dengan urutannya sendiri dan memeriksa setiap baris terhadap subquery. Query yang menelusuri index pada `ORDER BY`-nya lalu berhenti di `LIMIT`. Dalam satu pengukuran di MySQL 8.0 dengan 20.000 entry dan satu baris host untuk masing-masing, rentang yang mencocokkan 90% dari semuanya di bawah `ORDER BY id LIMIT 20` memakan 53 ms dengan plan bawaan dan 0,2 ms dengan `HostDrives`. Harganya beberapa milidetik lebih lambat untuk filter yang selektif, dan lebih lambat lagi bila query Anda memang harus membaca semua barisnya, jadi pilih plan ini untuk filter yang luas pada query dengan urutan terindeks dan `LIMIT`.

Hint itu sintaks MySQL. MariaDB 10.11 membacanya sebagai komentar dan merencanakan subquery persis seperti pada `Optimizer`, sehingga di MariaDB pilihan ini tidak membuat perbedaan.

## Cache versi skema

Setiap pembacaan butuh skema model: field apa saja yang ada dan mana yang punya slot aktif. Agar tidak memuatnya di setiap pemanggilan, jalur baca menyimpan cache dalam proses dan memeriksa satu penghitung schema version untuk tahu apakah cache-nya masih segar. Pemeriksaannya murah dan dirancang di bawah satu milidetik.

Artinya bagi Anda:

- **Perubahan skema terbaca otomatis.** Saat Anda atau sebuah daemon mengubah skema, penghitungnya bergerak dan pembacaan berikutnya menyegarkan cache-nya. Anda tidak perlu me-restart aplikasi. Penyegaran dicatat sebagai event `cache_miss`, yang wajar terjadi setelah perubahan skema dan bukan alasan untuk khawatir.
- **Cache-nya per proses.** Setiap worker PHP-FPM atau proses CLI memegang cache-nya sendiri dan menyegarkannya secara mandiri.
- **Proses yang berjalan lama tidak butuh penanganan khusus.** Daemon atau queue worker melihat perubahan skema pada pembacaan berikutnya seperti proses lainnya.

## Pembacaan pertama dalam sebuah proses

Objek `StarDust` yang belum pernah membaca sebuah model akan memuat skema model itu lebih dulu, lalu menyimpannya selama objek tersebut hidup. Pada proses yang berjalan lama, itu hanya terjadi sekali. Pada proses yang dimulai untuk setiap request, misalnya PHP-FPM yang membangun objek `StarDust` per request, setiap request menanggungnya pada pembacaan pertama setiap model, karena engine tidak menyimpan skema di antara proses.

Pada pembacaan pertama itu, pembacaan satu entry mengirim dua statement, yaitu entry-nya dan satu statement untuk field, slot, dan page milik model. Pembacaan beberapa id sekaligus mengirim dua statement yang sama, ditambah satu statement jenis kedua untuk setiap model lain di antara id itu. Pembacaan dengan filter mengirim empat, yaitu pemeriksaan schema version, statement model yang sama tadi, dan dua query yang menemukan lalu mengambil halamannya. Filter dengan `eq` pada field integer, numeric, atau datetime, atau dengan kondisi teks apa pun, juga membaca definisi tabel dari page milik model itu lewat `information_schema`, satu query untuk index-nya dan, untuk kondisi teks di page yang mengindeks lewat key yang dihitung, satu lagi untuk kolom key-nya.
