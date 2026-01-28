# Gemini Flash API

API sederhana berbasis Express untuk mengakses Gemini dan mengolah teks, gambar, dokumen, dan audio.

## Fitur
- Generate teks dari prompt
- Generate dari gambar
- Generate dari dokumen
- Generate dari audio

## Prasyarat
- Node.js 18+
- API key Gemini

## Instalasi
```bash
npm install
```

## Konfigurasi
Salin `.env.example` ke `.env` lalu isi API key:
```
GEMINI_API_KEY=isi_api_key_kamu
```

## Menjalankan
```bash
node index.js
```

## Endpoint
Base URL: `http://localhost:3000`

- POST `/generate-text`
  - Body JSON: `{ "prompt": "..." }`
- POST `/generate-from-image`
  - Form-data: `image` (file), `prompt` (opsional)
- POST `/generate-from-document`
  - Form-data: `document` (file), `prompt` (opsional)
- POST `/generate-from-audio`
  - Form-data: `audio` (file), `prompt` (opsional)
