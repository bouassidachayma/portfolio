# Chayma Bouassida — Portfolio

Personal portfolio of **Chayma Bouassida**, final-year Software Engineering and Information Systems student (Faculté des Sciences de Sfax), Full-Stack Developer & UI/UX Designer, seeking a **PFE internship** in AI-powered applications or full-stack software development.

🔗 **Live site:** [bouassidachayma.github.io/portfolio](https://bouassidachayma.github.io/portfolio/)

## Features

- Responsive single-page layout for desktop, tablet and mobile, with a collapsible mobile menu
- Light / dark mode toggle, remembered between visits
- Smooth scroll-reveal animations
- Project cards with a detail popup (full image, description, tech stack, GitHub link)
- "Download CV" button (PDF) in the hero section
- Photo switch in the popup for projects that exist in several versions (PayInsight: Web / App, HDFS HA: Prometheus / Grafana)
- Contact form powered by [Formspree](https://formspree.io), with no backend required
- SEO basics: meta description, Open Graph tags, JSON-LD `Person` schema, custom SVG favicon

## Sections

| Section | Content |
| --- | --- |
| Hero | Introduction, internship objective and CV download |
| Tech & Tools | Languages, Web & Mobile, AI / Backend, Distributed Systems & Web Services, Databases, Tools & IDEs |
| Featured Projects | 10 projects, each with screenshot, description, stack and a GitHub or report link |
| Experience | TELNET INC internship |
| Education | Bachelor's in Génie Logiciel & Systèmes d'Information, CPGE MP, Baccalauréat; Gomycode and CSF Formation certifications |
| Contact | Contact form, phone, email, GitHub, LinkedIn, Instagram |

## Featured Projects

| Project | Stack |
| --- | --- |
| **Personal Portfolio** — this site | HTML5, CSS3, JavaScript |
| **Business Casual** — meal platform built in an agile team (I designed and implemented the user questionnaire) | Angular, Node.js, SQLite, Postman |
| **Smart Diet Planner** — personalized 7-day meal plans | Jakarta EE (Servlets, JSP), JDBC, MySQL |
| **Smart Workout Builder** — weekly workout split generator | Jakarta EE (Servlets, JSP), CSS Grid |
| **PayAssist AI** — Android app with a RAG service for payment-terminal support (TELNET internship) | Kotlin, Jetpack Compose, FastAPI, LangChain, ChromaDB, Ollama, Hilt, Room |
| **Facial Expression Robustness** — comparison of 11 ML/DL models on RAF-DB under five image degradations, with a real-time webcam app | Python, HOG, SVM, ResNet18, OpenCV, YuNet, Jupyter |
| **PayInsight** — multi-channel payment monitoring platform (web and app versions) | XML/XSD/XPath, SOAP, JAXB, REST, MySQL |
| **Nabdh Campus** — distributed campus fault radar | Java, RMI, JNDI, JMS, TCP/TLS, UDP, Swing, Maven, Docker, JUnit |
| **HDFS High Availability** — highly available Hadoop cluster (HDFS and YARN HA, migration to Hadoop 3.3.6), documented in a PDF report | Hadoop, HDFS HA, YARN HA, ZooKeeper, Prometheus, Grafana |
| **MedTracker** — home pharmacy manager with multi-device sync | Java, Android, SQLite, TCP Sockets, JUnit |

## Tech Stack of the Site

- HTML5, CSS3 (custom properties for theming), vanilla JavaScript
- No build step and no framework: the whole site is a single `index.html`
- [Google Fonts](https://fonts.google.com): Inter and Playfair Display
- [Formspree](https://formspree.io) for form submissions
- Hosted on GitHub Pages

## Project Structure

```
├── index.html                       # Site (structure, styles and scripts)
├── favicon.svg                      # Favicon
├── profile-photo.jpg                # Hero photo
├── personal-portfolio.png           # Project screenshots
├── business-casual.png
├── smart-diet-planner.png
├── smart-workout-builder.png
├── payassist-ai.jpg
├── facial-expression-recognition.png
├── payinsight-web.png               # PayInsight, web version
├── payinsight-app.png               # PayInsight, app version
├── nabdh-campus.png
├── medtracker.png
├── hdfs-ha-prometheus.png           # HDFS HA, Prometheus targets
├── hdfs-ha-grafana.png              # HDFS HA, Grafana dashboard
├── hdfs-ha-report.pdf               # HDFS HA project report
├── CV_Bouassida_Chayma.pdf          # CV (Download CV button)
└── README.md
```

## Contact

- Email: [bouassidachayma@gmail.com](mailto:bouassidachayma@gmail.com)
- LinkedIn: [linkedin.com/in/chayma-bouassida](https://www.linkedin.com/in/chayma-bouassida)
- GitHub: [github.com/bouassidachayma](https://github.com/bouassidachayma)

## License

© 2026 Chayma Bouassida. All rights reserved.
