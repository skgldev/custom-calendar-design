# A3 Wall Calendar Studio

Design your own printable **A3 portrait (297 × 420 mm)** wall calendar in the browser: family photos on top, a month grid with your birthdays and special days below.

**▶ Open the app: https://skgldev.github.io/custom-calendar-design/**

No install, no account, no build step. It is one self-contained `index.html`, so you can also download it and open it locally. Works on desktop, tablets and phones.

## Features

**Photos**
- 1–10 photos per month, layout presets, or *Custom Arrange* (drag to move / resize on a snap grid, layer order)
- Upload your own photos (or drag & drop), swap photos by dragging, per-photo zoom & pan framing
- 12 photo themes (Dogs, Mountains, Ocean, …) with 120 photos each, so all 12 months can be filled without repeats
- Adjustable photo gap and corner rounding, applicable to all months

**Dates & events**
- **Events & Dates manager** for adding many dates at once:
  - *Quick add*: a row per event, press Enter for the next row
  - *Paste a list*: one event per line, straight from your notes or a spreadsheet, e.g. `12.03 Mom's birthday`, `5 May – Grandpa`, `Anna; 24/12; birthday` (month names in all five languages, CSV, live preview)
  - *All events*: search, edit, re-date or delete any event; tick several (or *Select all*) to change type, icon or style, delete or hide them in one go; export to CSV
- **Saved styles**: save any event's look (icon, badge style, font, size, colour) under a name, reuse it in the day editor, apply it to many events at once, or pick it for new events in Quick add / Paste
- Per-day styling: emoji, badge style, font, size and colour, plus patterned or photo backgrounds for special days
- Public holidays for **Poland, Turkey, Spain, Ukraine and the USA** (or none), calculated for the chosen year
- Each country's own special days, e.g. Mother's Day (26 May in Poland, 2nd Sunday of May in Turkey/Ukraine/USA, 1st Sunday in Spain), Father's Day, Valentine's, Grandparents' Day, Teachers' Day, Halloween…
- Built-in holidays and special days work like your own events: rename, restyle, move or hide any of them (and restore them later), or switch either category off

**Calendar**
- Choose the year (2026–2030); your events move with it
- Interface in **English, Polish, Turkish, Spanish and Ukrainian**; on first visit the language and holidays follow your browser
- Weeks start on Monday or Sunday (switches automatically to Sunday for the USA)
- Choose which months to include and export them as A3 pages

**Your work is saved**
- Everything (including uploaded photos) is saved automatically in your browser
- *Save Project* downloads a single file you can open later or on another computer with *Open Project*

## Exporting to PDF

Click **Export Selected to A3 PDF**. This opens the browser's print dialog, where you should:

1. Choose **Save as PDF** as the destination
2. Make sure the paper size is **A3**
3. Enable **Background graphics**

Chrome / Edge give the most reliable results. For sharp prints, use your own photos at least ~2500 px wide.

## Notes

- **Spain:** national holidays only. Regional and local holidays differ between autonomous communities; add yours via *Events & Dates*.
- **Ukraine:** holidays follow the Labour Code as amended in 2023 (Christmas on 25 December, Defenders Day on 1 October). Easter and Trinity use the Orthodox date. Under martial law these days are currently not days off, but they are still marked on the calendar.
- **USA:** federal holidays. When one falls on a weekend, the weekday it's observed on is marked too.
- Dates typed as `12.03` are read day-first everywhere. `3/12` is read month-first when the holidays are set to the USA, and day-first otherwise.

- Turkish religious holidays (Ramazan / Kurban Bayramı) follow the lunar calendar and are included for years with officially published dates (currently 2026 and 2027). For later years, add them via *Events & Dates* once announced.
- Theme photos come from [LoremFlickr](https://loremflickr.com/) (Flickr photos by keyword); quality varies, so replace any you don't like.
