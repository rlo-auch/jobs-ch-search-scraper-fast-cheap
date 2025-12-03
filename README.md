# Jobs.ch Search Scraper (Fast & Cheap)
> This tool pulls structured job listings from Switzerland’s largest job board based on a keyword, location, and desired count. It solves the hassle of manually scanning listings and delivers clean, ready-to-use data for research, automation, or recruitment workflows. The Jobs.ch search scraper gives you reliable, fast access to fresh job listings.


<p align="center">
  <a href="https://bitbash.dev" target="_blank">
    <img src="https://github.com/za2122/footer-section/blob/main/media/scraper.png" alt="Bitbash Banner" width="100%"></a>
</p>
<p align="center">
  <a href="https://t.me/Bitbash333" target="_blank">
    <img src="https://img.shields.io/badge/Chat%20on-Telegram-2CA5E0?style=for-the-badge&logo=telegram&logoColor=white" alt="Telegram">
  </a>&nbsp;
  <a href="https://wa.me/923249868488?text=Hi%20BitBash%2C%20I'm%20interested%20in%20automation." target="_blank">
    <img src="https://img.shields.io/badge/Chat-WhatsApp-25D366?style=for-the-badge&logo=whatsapp&logoColor=white" alt="WhatsApp">
  </a>&nbsp;
  <a href="mailto:sale@bitbash.dev" target="_blank">
    <img src="https://img.shields.io/badge/Email-sale@bitbash.dev-EA4335?style=for-the-badge&logo=gmail&logoColor=white" alt="Gmail">
  </a>&nbsp;
  <a href="https://bitbash.dev" target="_blank">
    <img src="https://img.shields.io/badge/Visit-Website-007BFF?style=for-the-badge&logo=google-chrome&logoColor=white" alt="Website">
  </a>
</p>




<p align="center" style="font-weight:600; margin-top:8px; margin-bottom:8px;">
  Created by Bitbash, built to showcase our approach to Scraping and Automation!<br>
  If you are looking for <strong>Jobs.ch Search Scraper (Fast & Cheap) 💼 🇨🇭</strong> you've just found your team — Let's Chat. 👆👆
</p>


## Introduction
This project captures targeted job listings data from Jobs.ch using a simple search query and location. Instead of sorting through pages manually, it compiles structured results you can analyze or plug directly into downstream systems.

### Why It Matters
- Helps automate job market monitoring and data collection.
- Reduces manual research time for frequent searches.
- Supports multilingual and location-based queries.
- Delivers consistent fields suitable for analytics and reporting.

## Features
| Feature | Description |
|--------|-------------|
| Search-based extraction | Fetch job listings based on keyword and location. |
| Multiple output formats | Export data in JSON, CSV, XML, HTML Table, and more. |
| Detailed job fields | Retrieve information such as title, company, location, publication dates, and additional metadata. |
| Fast execution | Designed for quick turnarounds even with large result sets. |
| Flexible configuration | Choose search query, place, sort type, and max items. |

---
## What Data This Scraper Extracts
| Field Name | Field Description |
|------------|-------------------|
| id | Unique identifier of the job posting. |
| title | Job title as displayed on the listing. |
| company_name | Full name of the hiring company. |
| company_logo | Direct link to the company’s logo asset. |
| link_to_offer | URL pointing to the job’s detail page. |
| place | City or region where the job is located. |
| initialPublicationDate | First time the listing appeared online. |
| publicationDate | Most recent publication timestamp. |
| employmentGrades | Employment percentage range. |
| isPaid | Indicates whether the listing is a paid placement. |
| employmentPositionIds | Internal identifiers for job function or role. |
| employmentTypeIds | Contract type identifiers. |
| benefitIds | Available benefits tied to the position. |
| languageIds | Languages required or mentioned in the listing. |
| listingTags | Additional flags or tags on the listing. |

---
## Example Output


    [
      {
        "id": "7d5597bc-9ec1-412a-9a81-33afacd9bb1c",
        "title": "Einkaufs- und Produktmanager 80-100% (m/w)",
        "company_name": "Neuenschwander R. + H. AG",
        "company_logo": "https://media.jobs.ch/images/569104b1-1c16-4989-ad98-2574ff2f39d8/248x88.png",
        "link_to_offer": "https://www.jobs.ch/en/vacancies/detail/7d5597bc-9ec1-412a-9a81-33afacd9bb1c/",
        "place": "Grafenried",
        "initialPublicationDate": "2025-02-26T16:07:22+01:00",
        "publicationDate": "2025-02-26T16:04:45+01:00",
        "employmentGrades": [80, 100],
        "isPaid": true,
        "employmentPositionIds": [3],
        "employmentTypeIds": ["5"],
        "benefitIds": [],
        "languageIds": [],
        "listingTags": [{"name": "quickApply"}]
      }
    ]

---
## Directory Structure Tree


    Jobs.ch Search Scraper (Fast & Cheap)/
    ├── src/
    │   ├── runner.py
    │   ├── extractors/
    │   │   ├── jobs_parser.py
    │   │   └── utils_datetime.py
    │   ├── outputs/
    │   │   └── exporters.py
    │   └── config/
    │       └── settings.example.json
    ├── data/
    │   ├── input.sample.json
    │   └── sample_output.json
    ├── requirements.txt
    └── README.md

---
## Use Cases
- **Researchers** gather job-market data to analyze hiring trends and employment patterns.
- **Recruiters** track fresh openings automatically so they can respond faster.
- **Developers** integrate listings into dashboards or internal tools to streamline workflows.
- **Job seekers** generate automated alerts for new roles in specific cities or skills.
- **Businesses** monitor competitor hiring activity for strategic insights.

---
## FAQs

**Does it work for all Swiss locations?**
Yes, any valid place or city on the platform can be used as input.

**How many listings can I extract?**
You can request any number, but extraction depends on how many results the search actually returns.

**What output formats are supported?**
JSON, CSV, XML, and HTML-table exports are available.

**Is sorting supported?**
Yes, you can control sort order using parameters like “Newest.”

---
### Performance Benchmarks and Results

**Primary Metric:**
Handles up to hundreds of listings per run with an average retrieval time under a few seconds per query.

**Reliability Metric:**
Maintains a high success rate across diverse keyword and location combinations due to stable navigation logic.

**Efficiency Metric:**
Processes structured listings with minimal computational overhead, making it suitable for repeated scheduled queries.

**Quality Metric:**
Produces consistently complete records for each job listing, including metadata fields often missing in manual exports.


<p align="center">
<a href="https://calendar.app.google/74kEaAQ5LWbM8CQNA" target="_blank">
  <img src="https://img.shields.io/badge/Book%20a%20Call%20with%20Us-34A853?style=for-the-badge&logo=googlecalendar&logoColor=white" alt="Book a Call">
</a>
  <a href="https://www.youtube.com/@bitbash-demos/videos" target="_blank">
    <img src="https://img.shields.io/badge/🎥%20Watch%20demos%20-FF0000?style=for-the-badge&logo=youtube&logoColor=white" alt="Watch on YouTube">
  </a>
</p>
<table>
  <tr>
    <td align="center" width="33%" style="padding:10px;">
      <a href="https://youtu.be/MLkvGB8ZZIk" target="_blank">
        <img src="https://github.com/za2122/footer-section/blob/main/media/review1.gif" alt="Review 1" width="100%" style="border-radius:12px; box-shadow:0 4px 10px rgba(0,0,0,0.1);">
      </a>
      <p style="font-size:14px; line-height:1.5; color:#444; margin:0 15px;">
        "Bitbash is a top-tier automation partner, innovative, reliable, and dedicated to delivering real results every time."
      </p>
      <p style="margin:10px 0 0; font-weight:600;">Nathan Pennington
        <br><span style="color:#888;">Marketer</span>
        <br><span style="color:#f5a623;">★★★★★</span>
      </p>
    </td>
    <td align="center" width="33%" style="padding:10px;">
      <a href="https://youtu.be/8-tw8Omw9qk" target="_blank">
        <img src="https://github.com/za2122/footer-section/blob/main/media/review2.gif" alt="Review 2" width="100%" style="border-radius:12px; box-shadow:0 4px 10px rgba(0,0,0,0.1);">
      </a>
      <p style="font-size:14px; line-height:1.5; color:#444; margin:0 15px;">
        "Bitbash delivers outstanding quality, speed, and professionalism, truly a team you can rely on."
      </p>
      <p style="margin:10px 0 0; font-weight:600;">Eliza
        <br><span style="color:#888;">SEO Affiliate Expert</span>
        <br><span style="color:#f5a623;">★★★★★</span>
      </p>
    </td>
    <td align="center" width="33%" style="padding:10px;">
      <a href="https://youtube.com/shorts/6AwB5omXrIM" target="_blank">
        <img src="https://github.com/Instagram-Automations/Footer-test/blob/main/media/review3.gif" alt="Review 3" width="100%" style="border-radius:12px; box-shadow:0 4px 10px rgba(0,0,0,0.1);">
      </a>
      <p style="font-size:14px; line-height:1.5; color:#444; margin:0 15px;">
        "Exceptional results, clear communication, and flawless delivery. Bitbash nailed it."
      </p>
      <p style="margin:10px 0 0; font-weight:600;">Syed
        <br><span style="color:#888;">Digital Strategist</span>
        <br><span style="color:#f5a623;">★★★★★</span>
      </p>
    </td>
  </tr>
</table>
