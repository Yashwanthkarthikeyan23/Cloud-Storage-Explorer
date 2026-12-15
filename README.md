# Cloud Storage Explorer

A modern web-based cloud storage management platform built using **Node.js, Express, and Amazon S3 SDK**. It provides an intuitive interface to manage cloud storage buckets, organize files, upload and download objects, preview files, and generate secure sharing links.

## Features

- **Bucket Management** – Create, view, and delete storage buckets.
- **File Management** – Upload, download, rename, and delete files.
- **Folder Navigation** – Browse folders with breadcrumb navigation.
- **Storage Analytics** – View file counts, total storage usage, largest files, and file-type breakdowns.
- **File Preview** – Preview images, PDFs, videos, audio, and text files.
- **Search Functionality** – Search files across the entire bucket.
- **Bulk Operations** – Select and delete multiple files and folders.
- **Secure Sharing** – Generate temporary file-sharing links.
- **Drag & Drop Upload** – Upload multiple files with progress tracking.
- **Modern Interface** – List view, grid view, dark mode, and light mode.
- **Authentication** – Optional HTTP Basic Authentication.

## Tech Stack

| Technology | Purpose |
|---|---|
| Node.js | Backend Runtime |
| Express.js | Server Framework |
| Amazon S3 | Cloud Storage |
| AWS SDK v3 | AWS Integration |
| HTML5 | Frontend Structure |
| CSS3 | UI Styling |
| JavaScript | Frontend Functionality |
| Docker & MinIO | Local Storage Environment |

## Project Structure

```text
cloud-storage-explorer/
├── public/
│   ├── index.html
│   ├── styles.css
│   └── script.js
├── docs/
│   ├── screenshot-dark.png
│   ├── screenshot-grid.png
│   └── screenshot-share.png
├── server.js
├── package.json
├── docker-compose.yml
├── .env.example
├── .gitignore
├── LICENSE
└── README.md
```

## Installation & Setup

### Prerequisites

- Node.js 18 or above
- Docker (for local MinIO setup)

### 1. Clone the Repository

```bash
git clone https://github.com/Yashwanthkarthikeyan23/cloud-storage-explorer.git
```

### 2. Navigate to the Project

```bash
cd cloud-storage-explorer
```

### 3. Install Dependencies

```bash
npm install
```

### 4. Configure Environment Variables

Copy `.env.example` to `.env` and configure your storage credentials.

### 5. Start the Application

```bash
npm start
```

Open your browser:

```text
http://localhost:3000
```

## Local Development with MinIO

Start the local S3-compatible storage service:

```bash
docker compose up -d
```

Configure the environment variables using `.env.example`, then start the application.

MinIO Console:

```text
http://localhost:9001
```

## Screenshots

### Grid View
![Grid View](docs/screenshot-grid.png)

### Dark Theme
![Dark Theme](docs/screenshot-dark.png)

### File Sharing
![File Sharing](docs/screenshot-share.png)

## Security

- Environment credentials are stored in `.env`.
- `.env` is excluded through `.gitignore`.
- Optional HTTP Basic Authentication.
- Server-side validation for bucket names and object paths.
- Temporary presigned URLs for file access.

**Security Note:** Configure restricted AWS IAM permissions and HTTPS before exposing the application publicly.

## Author

**Yashwanth K**

- GitHub: [Yashwanthkarthikeyan23](https://github.com/Yashwanthkarthikeyan23)
- Email: yashtamilanta@gmail.com
- LinkedIn: Yashwanth Karthikeyan

## License

This project is licensed under the MIT License.
