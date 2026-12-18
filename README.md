# Zoros Play (site + admin panel)

Public site `/`, admin panel `/admin`. Videos stay in your **private** Backblaze B2 bucket, so you do **not** need the $1 public-bucket fee.
The admin uploads the video straight from the browser to B2, and viewers watch through short-lived signed links (6 hours).

## 1. Backblaze B2 setup (one time)

1. **Application Keys -> Add a New Application Key**
   - Name: `zoros`, Bucket: `zoros-play-media`, Access: **Read and Write**
   - Copy **keyID** and **applicationKey** now (the key is shown only once).
2. **Buckets -> Bucket Settings -> CORS Rules** -> choose **Share everything in this bucket with every origin** -> Update.
   (Needed so the browser is allowed to upload.)
3. Keep the bucket **Private**.
4. Your S3 endpoint is the host of the "S3 URL" in file details, for example `https://s3.us-east-005.backblazeb2.com`.

## 2. Put the code on GitHub, deploy on Render

1. Upload this whole folder to a GitHub repo (`node_modules` is not needed).
2. Render -> your Web Service (or **New -> Web Service**) -> connect the repo.
   - Build command: `npm install`
   - Start command: `npm start`
3. **Environment** variables:

| Name | Value |
|---|---|
| `DATABASE_URL` | your Render Postgres URL |
| `ADMIN_PASSWORD` | a strong password for /admin |
| `SESSION_SECRET` | any long random text (40+ characters) |
| `B2_ENDPOINT` | `https://s3.us-east-005.backblazeb2.com` (use your region) |
| `B2_KEY_ID` | keyID from step 1 |
| `B2_APP_KEY` | applicationKey from step 1 |
| `B2_BUCKET` | `zoros-play-media` |

The table `catalog_titles` is created automatically. Your old tables are not touched.

## 3. Use it

Open `https://YOUR-SITE.onrender.com/admin`, log in, **+ Add title**. Pick type, fill details, choose the poster and video(s), tick the rights box, **Save**.
Keep the page open until the progress bar reaches 100%.

## Tips

- Upload **MP4 (H.264 video + AAC audio)**. MKV / HEVC usually will not play in a browser. Convert with HandBrake first.
- Large files: upload from a PC on good Wi-Fi.
- Several audio languages: use **+ Video / language** and add one file per language. The player gets a language menu.
- Subtitles must be **.vtt** files.
- Only publish content you own, are licensed to stream, or that is in the public domain.
