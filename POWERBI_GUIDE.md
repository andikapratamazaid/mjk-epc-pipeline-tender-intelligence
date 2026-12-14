# PT MJK Business Intelligence — Power BI Dashboard (Detail)

Dashboard ini dibangun sebagai **Power BI Project (PBIP)** asli, bukan dashboard AI:
semantic model (TMDL), DAX measures, tema warna logo PT MJK, dan 4 halaman report
(PBIR) yang dibuka langsung di **Power BI Desktop**.

## Cara membuka
1. Unzip `MJK_BI_PowerBI.zip`.
2. Buka file `powerbi/MJK_BI.pbip` dengan Power BI Desktop
   (aktifkan dulu: File > Options > Preview features > "Power BI Project (.pbip)
   save option" dan "Store reports using enhanced metadata format (PBIR)").
3. Data sudah tertanam di model (partisi M `#table`), jadi dashboard langsung
   terisi tanpa koneksi. Untuk produksi, ganti partisi tiap tabel ke sumber data
   asli (Excel/SharePoint/database) lewat Transform data; measures tidak berubah.

## Semantic model (3 tabel)
- **Pipeline** (22 peluang): Opp ID, Project Owner, Sector, Project Type, Location,
  Stage, Value (IDR B), Win Probability, Expected Margin, Procurement Channel,
  Tender Deadline, Days in Stage, Weighted Value, Expected Gross Profit.
  Calculated columns: `Client Type` (Repeat/New), `Priority Score`
  (Value x Win Probability x Expected Margin).
- **BidHistory** (18 bid): Bid ID, Sector, Bid Value, Bid Margin, Outcome, Year.
- **TrackRecord** (9 project compro 2023-sekarang, verbatim): Year, Project, Sector, Place,
  Client, Region, Singapura Group.

## DAX measures
Pipeline: Total Pipeline (IDR B), Weighted Pipeline (IDR B),
Expected Gross Profit (IDR B), Coverage Ratio (vs target IDR 150B),
Late-Stage Share, Tenders Due 30D, Stalled Opportunities, Repeat-Client Share.
BidHistory: Win Rate, Avg Bid Margin.
Rumus lengkap ada di `powerbi_dax_measures.txt` dan tertanam di model TMDL.

## Halaman dashboard
1. **Pipeline Visibility** — 4 KPI card (Total, Weighted, Expected GP, Coverage),
   bar Pipeline Value by Stage, column Pipeline Value by Sector, donut Repeat vs
   New Client, slicer Sector dan Stage.
2. **Tender Tracking** — card Tenders Due 30D, Stalled >= 45 Days, Late-Stage
   Share; tabel tracker lengkap (project, lokasi, sektor, tahap, nilai, deadline,
   hari di tahap, priority score); slicer Stage.
3. **Commercial Performance** — card Win Rate dan Avg Bid Margin; scatter Bid
   Margin vs Bid Value berwarna Outcome (pagar margin 14%); bar Expected Gross
   Profit by Sector.
4. **Director Summary** — 4 KPI card termasuk Repeat-Client Share; tabel Priority
   Opportunities; tabel Track Record compro.

## Tema
`powerbi_theme_mjk.json` / BaseThemes/MJKBrand.json: biru #11648A, magenta
#EB008B, biru langit #00ADEE, turunan dan netralnya, disampel dari logo PT MJK.

## Catatan data
TrackRecord adalah data asli company profile dari 2023 sampai sekarang (PT MJK kontraktor EPC sejak 2023). Pipeline dan BidHistory adalah
sampel ilustratif yang dimodelkan dari jenis project, tipe klien, dan wilayah
compro, dengan ukuran mengikuti rentang yang dinyatakan Business Development.
Ganti dengan data live untuk pemakaian produksi; struktur model dan measures
tetap sama.

## Verifikasi
Struktur PBIP, TMDL, dan seluruh JSON report divalidasi saat build. Verifikasi
visual final dilakukan di Power BI Desktop saat file dibuka (sesuai pola kerja
portofolio Power BI sebelumnya). Bila versi Desktop Bapak menolak format PBIR,
paket cadangan lengkap ada di ZIP utama: workbook Excel, DAX measures, tema,
dan panduan halaman ini untuk membangun ulang visualnya dalam hitungan menit.
