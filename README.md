# Xteink X4 — 70 Animal Sleep Wallpapers (CrossPoint / CrossInk)

A curated pack of **70 minimalist black-and-white animal wallpapers** formatted specifically for the **Xteink X4** e-reader running **CrossPoint** or **CrossInk** (tested on **CrossInk 2.0**).

> **Not compatible with Stock OS:** these files use `2-bit` BMP format and are intended for **CrossPoint / CrossInk** only.

![Preview](Previews/Preview.png)

## Specs

- **Device:** Xteink X4 / X4 Classic (portrait)
- **Resolution:** `480 × 800` pixels
- **Format:** `2-bit` BMP, **4 grayscale levels** (`4 grays`)
- **File size:** ~94 KB per image (`96,070` bytes) — **~6.4 MB total** (`01.bmp` to `70.bmp`)
- **Style:** Clean white backgrounds, minimal framing, side/full-body animal compositions anchored neatly to avoid awkward side cropping.

## Compatibility

- **Supported:** **CrossInk** (tested on CrossInk 2.0) and generally compatible with **CrossPoint**.
- **Not supported:** **Stock firmware** (requires `24-bit` BMP).

## ⚠️ Windows Shows "Corrupted File"?

**That is a false positive.** Standard Windows tools (Photos, Paint, and File Explorer thumbnails) do not natively decode `2-bit` BMP files (an older BMP variant) and display them as corrupted or unsupported. The files work normally on the Xteink X4 under CrossPoint / CrossInk.

If you want to preview them on desktop, use **IrfanView**, **XnView MP**, or **GIMP**.

---

## How to Add to Your microSD Card

### Expected SD Card Structure

```text
microSD (root)/
├── sleep/                # OR .sleep/ (use only one)
│   ├── 01.bmp
│   ├── 02.bmp
│   │   ...
│   └── 70.bmp
├── .crossink/            # Leave intact (firmware settings & data)
└── .crosspoint/          # Leave intact (if present)
```

### Step-by-Step Installation

1. **Download and extract the pack**
   **Copy the 70 new wallpapers**
   - Copy **`01.bmp` through `70.bmp`** into your existing **`sleep/`** or **`.sleep/`** folder on the microSD card root (or copy the **`.sleep/`** folder straight to the root if none exists yet).
   - Confirm the folder contains **70 `.bmp` files** (~6.4 MB total).

2. **Connect the microSD card and show hidden files**
   - Insert your Xteink X4 microSD card into your computer.
   - Turn on hidden files in your file manager (on Windows File Explorer: **View → Show → Hidden items**) so you can see `.sleep`, `.crossink`, `.crosspoint`, and any hidden system files.

3. **Clean up old wallpapers (without wiping firmware folders)**
   - Open your current wallpaper folder on the card root (`sleep/` or `.sleep/`) and delete the old `.bmp` files.
   - Check that you do **not** have **both** `sleep/` and `.sleep/` populated with different images.
   - Remove any loose **`sleep.bmp`** file from the root of the SD card, as it typically overrides folder rotation.
   - Delete hidden Windows metadata files such as **`Thumbs.db`** or **`desktop.ini`** if they appear inside the wallpaper folder.
   - **Important:** Do **not** delete the entire **`.crossink/`** or **`.crosspoint/`** folders — they may store reading progress, bookmarks, fonts, and settings.
   - *Optional:* If you see multiple old `.sleep` cache items inside `.crosspoint/` and want to test clearing them, **move only those `.sleep` items** to a backup folder on your PC first rather than deleting them directly.

4. **Copy the 70 new wallpapers**
   - Copy `01.bmp` through `70.bmp` into **`sleep/`** (or **`.sleep/`**) on the microSD card root.
   - Check the folder properties to confirm it contains **70 `.bmp` files** (~6.4 MB total).

5. **Safely eject and insert back into the X4**
   - Use **Safely Remove Hardware / Eject** before pulling out the microSD card so all file writes finish cleanly on the FAT32 filesystem.
   - Reinsert the card into your Xteink X4.

6. **Restart and enable Custom Sleep Screen**
   - Perform a **full restart** of the Xteink X4 so the firmware refreshes its folder list and clears in-memory references.
   - Go to **Settings → Display → Sleep Screen** and select **Custom**.

7. **Verify rotation**
   - Lock and unlock the screen 3 to 5 times. Only the new animal wallpapers should appear, loading quickly with clean white backgrounds.

### Quick Troubleshooting

- **An old wallpaper still shows up:** check for a leftover `sleep.bmp` in the SD card root, a second folder (`sleep/` vs. `.sleep/`), or confirm Sleep Screen isn't set to book cover mode.
- **Files look broken on Windows:** ignore the preview warning and test directly on the X4 (see the note above).
- **Won't load on Stock OS:** Stock firmware expects `24-bit` BMP; these files are formatted as `2-bit` BMP for **CrossPoint / CrossInk**.

---

## Credits, Attribution & License

- **Conversion:** Processed as `2-bit`, `480 × 800`, 4-gray BMP files using [einktools.com/xteink-wallpaper-converter](https://einktools.com/xteink-wallpaper-converter).
- **License:** Curation, organization, and converted pack distribution are shared under the **MIT License** (see `LICENSE`). If you redistribute, repackage, or build upon this collection, please keep the license notice and include credit with a link back to this GitHub repository.
- **AI Notice:** Individual images were generated/curated with AI for crisp e-ink contrast and readability, and remain subject to the original image generator's terms of use and applicable local rules.

---

## Community

If you enjoy independent publishing, DIY bookmaking, and open discussions covering both hands-on manual workflows and AI-assisted projects, come visit **[r/OficinaDoLivro](https://www.reddit.com/r/OficinaDoLivro/)** on Reddit *(Brazilian community, in Portuguese)*.
