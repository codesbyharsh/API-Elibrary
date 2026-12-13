# 📚 ELibrary API

The backend for [ELibrary](https://github.com/codesbyharsh/elibrary), an online digital library. It stores book PDFs and thumbnails on **AWS S3**, keeps the catalogue in **MongoDB Atlas**, and serves it to the React frontend as JSON.

<p align="center">
  <a href="https://elibra.vercel.app/"><img src="https://img.shields.io/badge/Frontend-elibra.vercel.app-1F4E79?style=for-the-badge&logo=vercel&logoColor=white" alt="Frontend" /></a>
  <a href="https://github.com/codesbyharsh/elibrary"><img src="https://img.shields.io/badge/Frontend%20code-elibrary-181717?style=for-the-badge&logo=github&logoColor=white" alt="Frontend repo" /></a>
</p>

| Part | Where | Status |
| --- | --- | --- |
| Frontend (Vercel) | [elibra.vercel.app](https://elibra.vercel.app/) | Live |
| Admin pages | [elibra.vercel.app](https://elibra.vercel.app/), shown after signing in with the admin account | Live |
| Backend API (Render) | [api-elibrary.onrender.com](https://api-elibrary.onrender.com) · this repo | Offline: the hosting free tier ran out |
| S3 storage | AWS | Offline: the AWS free tier expired |

> Because the API and the bucket are offline, the live frontend shows the interface but cannot load or upload books. Run this API locally with your own MongoDB and S3 credentials to use the full app.

---

## Endpoints

| Method | Path | What it does |
| --- | --- | --- |
| `POST` | `/upload` | Multipart upload: `file1` is the PDF, `file2` the thumbnail, plus the book's metadata. Both files go to S3; the record goes to MongoDB. |
| `GET` | `/books` | The catalogue, with S3 URLs for each book |
| `DELETE` | `/books/:id` | Remove a book |

## Tech

Node.js, Express, Mongoose, Multer + multer-s3, AWS SDK (S3), CORS. Deployable to Render or Vercel (`vercel.json` included).

---

## Run locally

```bash
git clone https://github.com/codesbyharsh/API-Elibrary.git
cd API-Elibrary
npm install
```

`.env`:

```bash
PORT=5000
MONGODB_URI=
S3_UPLOAD_KEY=         # AWS access key with write access to the bucket
S3_UPLOAD_SECRET=
S3_UPLOAD_REGION=
```

```bash
npm start              # http://localhost:5000
```

Then point the [frontend](https://github.com/codesbyharsh/elibrary) at this URL.

---

**Harshal Jadhav** · [Portfolio](https://portfolio-harshal-jadhav.vercel.app) · [LinkedIn](https://linkedin.com/in/codesbyharsh) · jadhavh655@gmail.com
