# Azure App Service Web App Deployment

## 🌐 Live Application Link
* **Public URL:** [INSERT_YOUR_LIVE_AZURE_URL_HERE](https://YOUR-APP-NAME.azurewebsites.net)

---

## 🛠️ Project Architecture & Overview
This project demonstrates cloud-native application delivery using **Azure App Service (PaaS)**. By using a Platform as a Service model, we deployed a web application without managing underlying servers, network routing, or operating system patches.

### Core Resources Provisioned:
1. **Azure App Service Plan:** Acts as the dedicated compute engine (CPU, Memory) hosting our app.
2. **Azure App Service:** The fully managed platform running our live application code.

---

## 📸 Deployment Proof & Verification

### 1. Azure Portal App Service Overview
*This screenshot confirms that the web application is up, running, and healthy in the cloud.*
![Azure App Service Overview](screenshots/app_service_overview.png)

### 2. Configuration Settings Blade
*This screenshot proves the successful implementation of secure environment variables separated from our application code.*
![Azure Portal Configuration](screenshots/app_service_configuration.png)

---

## 🚀 Step-by-Step Deployment Guide

### Task 1: Resource Group & App Service Plan Creation
1. Logged into the **Azure Portal**.
2. Created a new **Resource Group** named `gl-app-prod-rg` to isolate our project assets.
3. Created an **App Service Plan**, choosing Linux as the Operating System and selecting the **Basic (B1)** or **Free (F1)** pricing tier.

### Task 2: Provisioning the Web App
1. Navigated to **Create a Resource > Web App**.
2. Selected our Runtime Stack (e.g., Python 3.x / Node.js).
3. Linked it to our pre-created App Service Plan.

### Task 3: Application Configuration & Deployment
1. Navigated to the **Deployment Center** blade within the App Service.
2. Connected our GitHub repository branch directly to allow automated deployments on push.
3. Configured necessary Environment Settings under the **Environment Variables / Configuration** blade to protect sensitive configuration flags.

### Task 4: Verification
* Checked the public URL over an explicit `https://` connection to verify structural accessibility and SSL operational efficiency.
