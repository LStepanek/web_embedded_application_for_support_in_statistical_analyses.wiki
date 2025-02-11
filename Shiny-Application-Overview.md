# **Shiny Application Overview**

## **1. Language**
Due to the focus of the application on statistics, where **R** is the most used language, we chose it also because of the possible addition of community libraries.

## **2. Framework Comparison**

| Feature            | Shiny (R)                | Dash (Python)          | Streamlit (Python)      | Flask (Python)         | FastAPI (Python)       | Django (Python)        |
|--------------------|------------------------|------------------------|------------------------|------------------------|------------------------|------------------------|
| **Primary Language** | R                      | Python                 | Python                 | Python                 | Python                 | Python                 |
| **Ease of Use**     | ⭐⭐⭐ (Simple for R users) | ⭐⭐⭐ (Similar to Shiny) | ⭐⭐⭐⭐ (Easiest for ML apps) | ⭐⭐ (Requires HTML/JS) | ⭐⭐ (API-based, not UI) | ⭐⭐ (Complex setup)     |
| **Interactivity**   | ⭐⭐⭐⭐ (Reactivity)       | ⭐⭐⭐⭐ (Callbacks)       | ⭐⭐⭐ (Widgets only)     | ⭐ (Requires JS for UI) | ⭐ (API only)          | ⭐⭐ (Django templates) |
| **Performance**     | ⭐⭐ (Single-threaded)    | ⭐⭐⭐ (Multi-threaded)   | ⭐⭐⭐ (Lightweight)      | ⭐⭐⭐⭐ (Efficient)      | ⭐⭐⭐⭐ (Fast ASGI)      | ⭐⭐⭐ (Heavy but scalable) |
| **Backend/Frontend** | Integrated (R only)    | Integrated (Python)    | Integrated (Python)    | Separate (Python + JS) | API-only (Python)     | Separate (Python + JS) |
| **Customizability** | ⭐⭐ (Limited UI control) | ⭐⭐⭐ (More flexible)   | ⭐⭐ (Simple UI, less control) | ⭐⭐⭐⭐ (Full control) | ⭐⭐⭐⭐ (Full control) | ⭐⭐⭐⭐ (Full control) |
| **Deployment**      | ⭐⭐ (Shiny Server, Posit Connect, Docker) | ⭐⭐⭐ (Heroku, Kubernetes) | ⭐⭐⭐ (Cloud hosting easy) | ⭐⭐⭐⭐ (Flexible) | ⭐⭐⭐⭐ (Serverless, containers) | ⭐⭐⭐⭐ (Full enterprise stack) |
| **Best for**       | Data scientists, reports | Dashboards, ML apps | Quick ML prototypes | Web apps with API backend | High-performance APIs | Large-scale web apps |

We prefer **R** as a language, so we chose **Shiny**.

---

## **3. Summary of the Shiny Framework**

### **3.1 Core Functionality**
- **Interactive Web Applications** – Build interactive dashboards and data-driven web apps directly in **R**.
- **Reactive Programming** – Automatically updates outputs when inputs change.
- **No HTML/JS Required** – All UI and logic are written in pure **R**.

### **3.2 UI & Visualization**
- **Pre-built UI Components** – Sliders, dropdowns, tables, plots, etc.
- **Custom HTML & CSS Support** – Extend Shiny with **Bootstrap, CSS, JavaScript** for advanced customization.
- **Seamless Integration with R Libraries** – Supports **ggplot2, dplyr, leaflet, plotly**, etc.

### **3.3 Backend & Performance**
- **Single-threaded by Default** – Handles one request at a time (can be scaled with **Shiny Server Pro** or **Docker**).
- **Session-based User Handling** – Each user session runs independently.
- **Can Use External Databases** – Connects to **MySQL, PostgreSQL, SQLite**, etc.

### **3.4 Deployment & Hosting**
- **Local Deployment** – Run apps in **RStudio** or command line (`shinyApp()`).
- **Cloud Hosting** – Supports **ShinyApps.io, Posit Connect, AWS, Google Cloud, Docker**.
- **On-Premise Deployment** – Can run on **Shiny Server (Open Source & Pro)**.

### **3.5 Extensions & Scalability**
- **Modular Development** – Build large apps with **Shiny modules**.
- **APIs & Integration** – Can integrate with **Plumber (REST APIs), JavaScript, Flask**.
- **Scalability Options** – Load balancing and **Docker-based scaling** for high-performance apps.

### **3.6 Security & Access Control**
- **User Authentication** – Built-in authentication in **Shiny Server Pro & Posit Connect**.
- **Data Protection** – Supports **HTTPS, secure databases, and user role management**.
- **Restricted Access** – Control access to apps via **login or API keys**.

---

## **4. Platform Comparison**

| Platform           | Application Type         | Deployment Complexity  | Scalability             | Security               | Cost                   | Best For               |
|--------------------|------------------------|------------------------|------------------------|------------------------|------------------------|------------------------|
| **ShinyApps.io**   | Shiny                   | Easy (GUI/RStudio)     | Automatic              | Limited control        | Freemium ($)           | Quick public deployment |
| **Posit Connect**  | Shiny, Plumber, Markdown | Medium (Linux installation) | Good (user management) | Advanced authentication | Paid                   | Enterprise solutions |
| **Shiny Server OS** | Shiny                   | Medium (requires Linux server) | Limited (no scaling) | No authentication      | Free                   | Internal applications |
| **Docker + AWS/GCP/Azure** | Shiny, Plumber, R scripts | Advanced (Docker image) | High (Kubernetes, autoscaling) | Full control | Variable ($) | Large applications, developers |
| **Plumber + Cloud** | Plumber REST API        | Medium (Docker or cloud functions) | Very good | Cloud authentication | Variable ($) | Microservices, APIs |
| **Heroku**         | Shiny, Plumber          | Medium (Git + buildpack) | Medium | Limited control | Freemium ($) | Development, small applications |

For the needs of the project, **ShinyApps.io** is sufficient. Additionally, most platforms use the **Shiny framework**, so any changes will be possible.

---

## **5. Deployment**

### **5.1 Via script using `{rsconnect}` package for ShinyApps.io**
```r
install.packages("rsconnect")

rsconnect::setAccountInfo(name = "your_username",
                          token = "your_secure_token",
                          secret = "your_secret_key")

library(rsconnect)
deployApp(appDir = "/path/to/your/app")
```

### **5.2 Via SSH (For self-hosted Shiny Server)**
```sh
ssh user@your-server-ip
scp -r /path/to/your/app user@your-server-ip:/srv/shiny-server/myapp
sudo systemctl restart shiny-server
```

---

## **6. Final Notes**
- **ShinyApps.io** is sufficient for deployment.
- **Shiny is the preferred framework** for its **ease of use, interactivity, and ecosystem**.
- Future **scalability options** include **Docker, AWS, or Kubernetes**.
