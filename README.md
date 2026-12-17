# Azure Static Website Hosting

## Project Overview

This project demonstrates how to host a static website using **Microsoft Azure Storage Account – Static Website Hosting**.

The website is developed using HTML and CSS and hosted through Azure Blob Storage. The objective of this project is to gain practical experience with Azure Storage configuration, static website hosting, file management, and cloud-based website deployment.

## Technologies Used

- Microsoft Azure
- Azure Storage Account
- Azure Blob Storage
- Static Website Hosting
- HTML5
- CSS3
- GitHub

## Architecture

The project follows a simple cloud hosting architecture:

1. A website is developed using HTML and CSS.
2. An Azure Storage Account is created.
3. Static website hosting is enabled in the Storage Account.
4. Website files are uploaded to the `$web` container.
5. Azure provides a static website endpoint to access the hosted website.

## Project Structure

```text
azure-static-website/
│
├── index.html
├── style.css
├── 404.html
├── Sharath_Pulakurthy_Resume.pdf
└── README.md
```

## Azure Implementation Steps

### 1. Create an Azure Storage Account

- Created a Storage Account through the Azure Portal.
- Configured the required storage settings.

### 2. Enable Static Website Hosting

- Opened the Storage Account.
- Navigated to the Static Website configuration.
- Enabled static website hosting.
- Configured `index.html` as the index document.
- Configured `404.html` as the error document.

### 3. Upload Website Files

- Opened the `$web` container.
- Uploaded the HTML, CSS, and website files.

### 4. Access the Website

- Retrieved the Primary Endpoint from the Static Website configuration.
- Opened the endpoint in a browser to verify website accessibility.

## Key Learning Outcomes

Through this project, I gained practical exposure to:

- Azure Storage Account configuration.
- Static website hosting using Azure.
- Blob container and file management.
- Uploading and managing website files in Azure.
- Understanding Azure static website endpoints.
- Basic website deployment and troubleshooting.

## Live Website

**[Visit My Live Azure Website](https://sharathazureweb01.z9.web.core.windows.net/)**

<img width="1901" height="966" alt="image" src="https://github.com/user-attachments/assets/483ab264-c6eb-4643-99e7-a9e10c48060d" />


Hosted using Microsoft Azure Storage Static Website Hosting.

## GitHub Repository

**[View Source Code on GitHub](https://github.com/sharathimp22-sys/azure-static-website)**

## Future Enhancements

- Configure a custom domain.
- Implement HTTPS with a custom domain and appropriate Azure services.
- Automate website deployment using GitHub Actions.
- Integrate a CI/CD workflow for future updates.

---

## Author

**Sharath Pulakurthy**

Cloud & Azure Enthusiast

- **Live Website:** https://sharathazureweb01.z9.web.core.windows.net/
- **GitHub:** https://github.com/sharathimp22-sys

**Project:** Azure Static Website Hosting  
**Cloud Platform:** Microsoft Azure
