# images-webp

Place optimised WebP versions of all images here.
For each original, create TWO files:

  img1.webp     desktop  — crop to 2× display size, compress with compressor.io
  img1-m.webp   mobile   — narrower centre crop for portrait/small screens

Target sizes:
  Gallery images   ≤ 80 KB desktop  /  ≤ 30 KB mobile
  Hero/bg images   ≤ 100 KB desktop /  ≤ 40 KB mobile

Recommended tools:
  Compress → https://compressor.io
  Convert  → https://cloudconvert.com  (batch JPEG → WebP)

Until WebP files are added the site falls back gracefully to the originals in images-raw/.
