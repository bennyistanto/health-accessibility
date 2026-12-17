# Glossary of the Bahasa Indonesia edition

Started from the glossary of `basic-atlas` (QGIS Basics), whose conventions this tutorial keeps; the terms of
earthquakes and expressions below were added when the translation of this tutorial began (2026-12-15).

## Conventions

- Prose numbers: decimal comma, thousands dot (49,7%; 1.129.730 jiwa; 1:110.000; 7,5667° LS; 0,6 mm), also for a
  value the reader types into a QGIS field. Versions keep dots (QGIS 4.4.0, CC BY 4.0), and so do document numbers
  (Tabel 3.1) and TM-3 zone names (zona 49.1). Code, quoted map text and values quoted from a QGIS screen
  (**Preview**, the **Statistics** panel) stay as they are.
- Alt text: a number QGIS prints in a field, table or panel is quoted as the screen shows it (Distance 2000.000000,
  legend 402.318904 - 1366.187921); a number the alt text states itself uses the Indonesian format (sekitar 1:8.000,
  1,2 km).
- The reader is *Anda*.
- Chapter = Bab, section = bagian, Part = Bagian, ledger Lnn stays as it is ("ledger", a space, the row ID).
- Chapter titles: `Bab N: ` + `title.id` of the chapter in `tutorial.yml`, in the front matter and the heading.
- QGIS menu, tool, dialog and option names stay in English and in bold, as the reader sees them on screen. On first
  use in a chapter one short gloss may follow: **Processing Toolbox** (kotak alat pemrosesan).
- Quoted QGIS messages stay in English. Text quoted from an Indonesian source stays as it is (the region names of
  Keppres 41/1987 in Chapter 4).
- Section names: Tujuan pembelajaran, Sebelum menjalankan, Lihat dulu sebelum lanjut, Satu langkah tambahan di
  Windows, Checkpoint, Pemecahan masalah (Gejala, Penyebab, Solusi), Selanjutnya. "The mistake: ..." = "Kesalahan: ...".
- Glance: "about 60 minutes" = "sekitar 60 menit", "beginner" = "pemula".
- Compass directions in prose: BT/BB for longitude, LU/LS for latitude (110,4° BT, 7,8° LS). In the USGS `place`
  text (`36 km NW of Labuan Lombok`) the compass points stay in English, as in the data.
- Times: Indonesian time with a dot (06.47 WITA) in prose; times printed by QGIS or quoted from an expression result
  stay as printed (`5 Agustus 2018 19:46 WITA`, `2018-08-05 11:46:38`).
- Expressions, field names, layer names, function names and their arguments stay in English, in backticks, exactly
  as the reader types them. Comments or text values inside an expression may be translated only where the chapter
  does not measure or picture them.
- Credits that a provider words ("U.S. Geological Survey", the PB2002 and Slab2 citations) stay in English.
- Text typed onto a layout page, map tip HTML, constraint descriptions and action names stay in English where the
  chapter pictures them.

- Review of 2026-12-15: one word per idea across all chapters, and no word-for-word calques.
  *file* (not berkas), *filter* (not saringan), *tile* (not ubin), *bilah status* (not status bar),
  *khatulistiwa* (not ekuator), *galat* for an error (the QGIS label **Mean error** stays), *algoritme* (KBBI),
  *installer*; *brings / includes* = menyertakan, *carries* = memuat, *by eye* = secara visual, *keep* (a column,
  a file) = pertahankan / biarkan, *halo* (of a label) = halo, *harvest* (tiles) = mengunduh secara massal,
  *toy exercises* = latihan contoh, "What it is, and is not" = Cakupan dan batasan.

- Review of 2026-12-16 (Indonesian review): numbers in prose and in tables of results use the decimal comma even
  when QGIS computed them (`aggregate` gives 6,9; magnitudes 6,4 in the main-shock table; sizes 1,76 mm). Dots stay
  only in code and backticks, in values typed in or shown by a dialog field (**Values from** 4.5), in text quoted
  from a page or label, in alt text quoting the screen, and in the Ch 2 and Ch 3 tables of raw expression output
  (82.80999999999999), whose subject is how QGIS prints numbers.
- EYD: *bahasa Indonesia*, *bahasa Inggris* with a small b in running text; no space before % (70%);
  *tumpang tindih* without hyphen; *di mana* only as a question word or in *di mana pun / di mana saja*, never as a
  conjunction (use *ketika*, *bila*, *tempat*).
- Words settled by the review: double-click = klik dua kali; Duplicate (a layer) = gandakan; by hand = secara
  manual; keep (features, rows) = mempertahankan, never menyimpan (= save); at a glance = secara sekilas; leaves
  out = melewatkan; wins (takes precedence) = yang berlaku; runs (a line) = membentang; a question to take with
  you = pertanyaan untuk direnungkan; the ruler agrees = hasil pengukurannya sesuai; spend their time = menjadi
  fokus utama.

## Terms

| English | Indonesian |
|---|---|
| layer | layer |
| feature | fitur |
| field (of a table) | field (kolom) on first use, then field |
| attribute table | tabel atribut |
| project | proyek |
| map window / map canvas | jendela peta |
| join | join (penggabungan) on first use, then join |
| expression | ekspresi |
| buffer, clip, dissolve | buffer, clip, dissolve |
| selection, to select | seleksi, memilih |
| scale | skala |
| legend, label, symbol | legenda, label, simbol |
| choropleth map | peta koroplet |
| rate (people per km²) | rasio |
| map of counts | peta jumlah |
| basemap | peta dasar |
| credit (of a basemap) | atribusi |
| georeferencing | georeferensi |
| control point (GCP) | titik kontrol (GCP) |
| residual | residu (the column name **Residual (pixels)** stays) |
| digitizing | digitasi |
| snapping, tracing | snapping, tracing |
| resampling | resampling |
| height model (DEM) | model ketinggian (DEM) |
| slope | kemiringan lereng |
| hillshade | hillshade (bayangan relief) |
| contour | kontur |
| terrain | medan |
| land cover | tutupan lahan |
| print layout | layout cetak |
| atlas | atlas |
| export | ekspor |
| coordinate reference system | sistem referensi koordinat (CRS) |
| degree, metre | derajat, meter |
| mistake | kesalahan |
| population | penduduk |
| people per km² | jiwa per km² |
| registry (civil registry) | data kependudukan (Dukcapil) on first use, then data kependudukan |
| sex ratio | rasio jenis kelamin |
| field calculator (in running text) | kalkulator field |
| QGIS Intermediate: Health Accessibility | QGIS Menengah: Aksesibilitas Kesehatan |
| QGIS Basics: Mapping a Kabupaten | Dasar QGIS: Memetakan Kabupaten |

### Health care access (this tutorial)

| English | Indonesian |
|---|---|
| health facility | fasilitas kesehatan |
| health care (access to) | layanan kesehatan (akses ke) |
| puskesmas, pustu, hospital | puskesmas, pustu (puskesmas pembantu) on first use, rumah sakit |
| travel time | waktu tempuh |
| trip | perjalanan |
| the limit (60 / 120 minutes) | batas waktu; "the limit" alone = batas |
| beyond the limit | di luar batas waktu |
| within reach, out of reach | terjangkau, tidak terjangkau |
| remote, very remote (KMK class) | Terpencil, Sangat Terpencil (as in KMK); "remote puskesmas" = puskesmas terpencil |
| dry season, rainy season | musim kemarau, musim hujan |
| scenario | skenario |
| road network | jaringan jalan |
| straight-line distance | jarak garis lurus |
| catchment | wilayah layanan |
| nearest facility | fasilitas terdekat |
| network (graph) | jaringan |
| node, edge (of a network) | simpul, ruas |
| on foot, walking | berjalan kaki |
| off the road | di luar jalan |
| speed | kecepatan |
| cost surface | permukaan biaya |
| friction (seconds per cell) | friksi |
| cell (of a raster) | sel |
| grid (population grid) | grid (grid penduduk) |
| knight's move | knight's move (langkah kuda) on first use, then knight's move |
| barrier | penghalang |
| bridge, ford, river crossing | jembatan, arungan, perlintasan sungai |
| people (counted on the grid) | penduduk; "6,720 people" = 6.720 jiwa |
| zonal statistics | statistik zonal (tool names stay: **Zonal statistics**) |
| independent source | sumber independen |
| model, Model Designer | model, **Model Designer** |
| input, output (of a tool or model) | input, output |
| iterate, run (a model) | iterasi, menjalankan |
| round (of greedy upgrades) | putaran |
| upgrade (a pustu to a puskesmas) | meningkatkan (pustu menjadi puskesmas) |
| loss, lost (a facility) | kehilangan, hilang |
| allocation (cost allocation) | alokasi (**Cost allocation map** stays) |
| bivariate map | peta bivariat |
| package (of results) | paket |
| decision makers | pengambil keputusan |
| check (the check of a chapter) | pemeriksaan; "Check:" in a heading = "Pemeriksaan:" |
| checklist | daftar periksa |
| print layout | layout cetak |
| page (of an atlas) | halaman |
| chart (layout item) | grafik (the item name **Chart** stays) |
| dry run, check by hand | secara manual |
| desa, kecamatan, kabupaten | desa, kecamatan, kabupaten (not translated) |
| village (in English prose) | desa |
| route, path (GRASS output) | rute, jalur |
| fastest, shortest (route) | tercepat, terpendek (the option values **Fastest**, **Shortest** stay) |
| service area (in prose) | area layanan (the tool **Service area (from point)** stays) |
| tool, native tool | tool, tool bawaan QGIS ("kotak alat pemrosesan" only as the gloss of **Processing Toolbox**) |
| threshold (snap distance) | threshold |
| prefix (of joined fields) | prefiks |
| piece of the network (connected component) | kepingan; the largest piece = kepingan terbesar |
| junction, gap, dead end, overshoot | persimpangan, celah, jalan buntu, overshoot |
| extent | extent (batas cakupan) on first use, then extent |
| no data (raster) | no data (the dialog value **NoData** stays) |
| road class | kelas jalan |
| km/h | km/jam |
| track (OSM) in prose | jalan tanah |
| footpath | jalan setapak |
| Tobler's hiking function | fungsi pendakian Tobler |
| uphill, downhill | mendaki, menurun |
| neighbours (8, 16) | tetangga |
| start points (r.cost) | titik awal |
| rasterize | rasterisasi |
| by road and foot | lewat jalan dan berjalan kaki |
| weighted by people | dibobot dengan penduduk |
| mean trip | rata-rata perjalanan |
| share (column) | persentase |
| difference (raster) | selisih |
| margin (seconds past a limit) | selisih terhadap batas waktu |
| arc seconds | detik busur |
| a run (of a tool or model) | proses, also for one batch row ("satu proses"); not "kali jalan" or "kali menjalankan" |
| candidate | kandidat (the input **Candidate** stays) |
| greedy (choice) | greedy (rakus) on first use |
| brought within reach | menjadi terjangkau |
| upgrade (noun) | peningkatan |
| zone (allocation) | zona; CRS names stay English (SRGI2013 / UTM zone 50S) |
| load (on a puskesmas) | beban |
| wade, ferry, detour | mengarungi, perahu penyeberangan, memutar |
| scale bar | skala batang |
| landscape, portrait | lanskap, potret (the options **Landscape**, **Portrait** stay) |
| centroid | sentroid (the tool **Centroids** stays) |
| Weiss et al. | Weiss dkk. |
| motorized map, walking-only map | peta kendaraan bermotor, peta berjalan kaki |

Agreed on 2026-12-17, when all 16 chapters were first translated. Where the first drafts differed (prefiks or awalan,
tool or alat, threshold or ambang), the choice above was applied to every chapter. A sentence does not begin with a
numeral: "Sebanyak 26 dari 71 ...". Add terms here as chapters are revised.

No em dashes: use " - " or ":".
