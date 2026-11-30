# Pasang REA di Gemini CLI (laptop)

REA (Reverse Engineer Anything) versi 7.0.0. Skill di Muse tetap kepasang dan tidak dihapus — paket ini hanya buat laptopmu.

## Isi paket

- `reverse-engineer-anything/` — folder skill REA (format standar: `SKILL.md` + `references/`). Versi skill 63, dari repo morluto/rea.
- File panduan ini.

## Cara 1 — otomatis (disarankan)

Di terminal laptop:

```bash
npm install --global rea-agents
rea setup --client gemini_cli
```

`rea setup` akan menampilkan dulu rencana perubahannya (file apa yang ditulis, MCP server apa yang didaftarkan) — setujui dulu sebelum dia menulis apa-apa. Setelah selesai, restart Gemini CLI.

Cek hasilnya:

```bash
rea doctor --client gemini_cli --json
```

Kalau sudah benar, di Gemini CLI kamu bisa minta analisis, misalnya: "analisis APK ini" atau "decompile method onCreate di class ini".

## Cara 2 — manual

Kalau mau pasang sendiri tanpa `setup`:

1. Copy folder `reverse-engineer-anything/` ke `~/.gemini/skills/reverse-engineer-anything/`
   (Mac/Linux: `~/.gemini/skills/`; Windows: `%USERPROFILE%\.gemini\skills\`).
2. Daftarkan MCP server REA di `~/.gemini/settings.json`:

```json
{
  "mcpServers": {
    "rea": {
      "command": "npx",
      "args": ["-y", "rea-agents@7.0.0", "mcp"]
    }
  }
}
```

3. Restart Gemini CLI.

## Biar bisa bongkar APK Android di laptop

REA butuh dua hal tambahan (gratis, tidak diinstall otomatis oleh REA):

1. **Java 17** — unduh Temurin JDK 17: https://adoptium.net/temurin/releases/?version=17
2. **JADX** — unduh `jadx-headless-mcp-0.8.0-all.jar` dari https://github.com/1013503897/jadx-headless-mcp/releases/tag/v0.8.0
   lalu set environment variable (sesuaikan path-nya):

```bash
export JAVA_HOME="/path/ke/jdk-17"
export REA_JADX_MCP_JAR="/path/ke/jadx-headless-mcp-0.8.0-all.jar"
```

   Di Windows, set lewat System Properties > Environment Variables. Supaya permanen, taruh di `~/.zshrc` / `~/.bashrc` (Mac/Linux) atau set permanen di Windows.
   SHA-256 JAR yang benar: `4b9a01c23845c123c217840182d2b5f2c26a7ca20dec3d08810b310fc80a2372`

3. **apktool (opsional)** — buat decode manifest/resource APK: https://github.com/iBotPeaches/Apktool/releases

Cek kesiapan Android:

```bash
rea doctor --provider jadx --json
```

Harus muncul `"healthy": true` dan jadx `configured: true, available: true`.

## Catatan

- Jangan install Hopper (mesin analisis native berbayar) kalau tidak diminta — REA tidak pernah menginstallnya sendiri.
- Tanpa JADX, REA tetap bisa analisis aplikasi JavaScript/Electron dan .NET secara statis; yang belum bisa hanya decompile APK sampai ke kode sumber.
- Kalau nanti mau cek instalasi lokalmu, kirim ke Muse output `rea doctor --client gemini_cli --json` dan `rea doctor --provider jadx --json`.
