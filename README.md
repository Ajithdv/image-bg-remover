# AI Image Background Remover Studio

Neural AI & precision matting studio running 100% in the browser—built for **people, characters, products, icons, and logos**.

## How It Works
- **Primary Neural AI Engine (`briaai/RMBG-1.4` via `@huggingface/transformers`):** Segments complex scenes, people, characters, products, and shiny logos cleanly using WebGPU/WASM (cached locally after first run).
- **AI Portrait Fast Mode (`Xenova/modnet`):** Lightweight portrait & hair segmentation.
- **Logo / Solid BG Mode + Edge Decontamination:** Perimeter perceptual color flood-fill paired with morphological **Edge Halo Trim (1–4px)** and **Color Spill Decontamination** so logos have zero dark/white fringe.
- **Zoom & Pan Brush Workspace:** Mouse-wheel zoom (`20%–600%`), `Space + Drag` panning, interpolated soft-edge **Erase / Restore Brushes**, **Magic Wand**, `Ctrl+Z` undo, and **Hold to Compare Original**.

## Live Demo Setup (GitHub Pages)
Push to `Ajithdv/image-bg-remover` (`main`) and enable **Settings → Pages → Deploy from a branch (`main` / `/ (root)`)**.
