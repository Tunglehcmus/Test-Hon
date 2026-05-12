# Báo Giá Màn Hình — GEARVN

Static site hiển thị bảng báo giá màn hình với search + filter (hãng, size, tần số quét, phân khúc).

## Deploy lên Cloudflare Pages

1. Vào https://dash.cloudflare.com → **Workers & Pages** → **Create application** → **Pages** → **Connect to Git**
2. Chọn repo `Tunglehcmus/Test-Hon`
3. Build settings:
   - **Framework preset**: None
   - **Build command**: *(để trống)*
   - **Build output directory**: `/`
4. **Save and Deploy**

## Cấu trúc

- `index.html` — UI (Tailwind CDN + PapaParse)
- `data.csv` — Dữ liệu báo giá (1043 SKU)
