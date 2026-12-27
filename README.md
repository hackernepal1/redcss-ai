# REDCSS AI v1.1

Free, no-login image text editing starter for `jageshwarkushwaha.com.np/redcss-ai`.

## Working features
- Responsive PhoText-inspired original editor interface.
- Upload JPG, PNG and WEBP, including drag and drop.
- Browser OCR text recognition via open-source Tesseract.js (English language data is downloaded when OCR runs).
- Tap an OCR result to create an editable text overlay.
- Add, style, drag and remove text layers.
- Export edited image as PNG.
- No accounts, payments, subscriptions, credits, or payment gateway.

## Important limitations
This is not a full parity clone of PhoText.ai. OCR is implemented, but the detected words are overlaid as editable text; the original text pixels are not automatically erased. Seamless background reconstruction, automatic font matching, AI translation and generative object editing require additional models/services and compute. No API key is included. Browser OCR needs an internet connection to download the Tesseract worker/language data the first time.

## Run
Requires Node.js 18+.
1. `npm install`
2. `npm start`
3. Visit `http://localhost:3000`

## Deploy under existing domain path
Deploy this Node app to a Node-compatible host. To serve at `https://www.jageshwarkushwaha.com.np/redcss-ai`, the existing website host must support reverse-proxy/path routing to this app. If it is GitHub Pages or Blogger, it cannot run Express directly; deploy on a Node host and configure a reverse proxy, or use a subdomain such as `ai.jageshwarkushwaha.com.np`.

## Security / privacy
Image processing is client-side in this version. Files are not uploaded to this Express server. Do not put secret API keys in `public/`; future AI provider calls must go through server-side environment variables, with upload validation, limits, rate limiting and cleanup.
