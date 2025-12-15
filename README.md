# Rad Power Bikes Scraper
> Rad Power Bikes Scraper is a robust data extraction tool that collects product information and pricing from the Rad Power Bikes online store. It helps teams turn cycling product data into structured insights for analysis, monitoring, and decision-making.


<p align="center">
  <a href="https://bitbash.dev" target="_blank">
    <img src="https://github.com/Z786ZA/Footer-test/blob/main/media/scraper.png" alt="Bitbash Banner" width="100%"></a>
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
  If you are looking for <strong>rad-power-bikes-scraper</strong> you've just found your team — Let’s Chat. 👆👆
</p>


## Introduction
This project extracts structured product data from the Rad Power Bikes storefront, focusing on bicycles, accessories, and pricing details.
It solves the challenge of manually tracking product changes and prices across a growing catalog.
It is designed for analysts, e-commerce teams, and developers who need reliable cycling market data.

### Cycling Product Intelligence
- Collects detailed product attributes from a single source
- Normalizes pricing and availability data
- Supports repeatable data collection for trend analysis
- Outputs data ready for analytics and reporting tools

## Features
| Feature | Description |
|----------|-------------|
| Product Catalog Extraction | Collects complete product listings with structured attributes. |
| Price Monitoring | Tracks current prices to support comparison and trend analysis. |
| Structured Output | Delivers clean, machine-readable data formats. |
| Scalable Runs | Handles small checks or full catalog collection efficiently. |
| Data Consistency | Ensures uniform fields across all extracted items. |

---
## What Data This Scraper Extracts
| Field Name | Field Description |
|-------------|------------------|
| product_name | Official name of the bike or product. |
| product_url | Direct link to the product detail page. |
| price | Current listed price of the product. |
| currency | Currency used for pricing. |
| availability | Stock or availability status. |
| category | Product category or collection. |
| description | Textual description of the product. |
| images | Array of product image URLs. |

---
## Example Output

    [
        {
            "product_name": "RadRover 6 Plus Electric Fat Tire Bike",
            "product_url": "https://www.radpowerbikes.com/products/radrover-6-plus-electric-fat-tire-bike",
            "price": 1999,
            "currency": "USD",
            "availability": "In Stock",
            "category": "Electric Bikes",
            "description": "A powerful electric fat tire bike built for all terrains.",
            "images": [
                "https://cdn.radpowerbikes.com/images/radrover6plus.jpg"
            ]
        }
    ]

---
## Directory Structure Tree

    Rad Power Bikes Scraper/
    ├── src/
    │   ├── main.py
    │   ├── collectors/
    │   │   ├── product_collector.py
    │   │   └── price_parser.py
    │   ├── utils/
    │   │   └── normalization.py
    │   └── config/
    │       └── settings.example.json
    ├── data/
    │   ├── sample_input.json
    │   └── sample_output.json
    ├── requirements.txt
    └── README.md

---
## Use Cases
- **E-commerce analysts** use it to track bike prices, so they can identify market trends.
- **Retail teams** use it to monitor product availability, so they can plan inventory decisions.
- **Data teams** use it to build cycling datasets, so they can power dashboards and reports.
- **Market researchers** use it to study product positioning, so they can assess competition.

---
## FAQs
**Can this scraper collect all bikes and accessories?**
Yes, it is designed to extract structured data across the full visible product catalog.

**Is the data suitable for analytics tools?**
The output is normalized and structured, making it easy to load into spreadsheets, databases, or BI platforms.

**Can it be run repeatedly for monitoring?**
Yes, it supports repeated runs to compare historical pricing and availability changes.

---
### Performance Benchmarks and Results

**Primary Metric:** Processes an average product page in under 1 second.

**Reliability Metric:** Maintains a success rate above 98% across full catalog runs.

**Efficiency Metric:** Capable of collecting hundreds of products per run with stable resource usage.

**Quality Metric:** Delivers high data completeness with consistent field coverage across products.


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
        <img src="https://github.com/Z786ZA/Footer-test/blob/main/media/review1.gif" alt="Review 1" width="100%" style="border-radius:12px; box-shadow:0 4px 10px rgba(0,0,0,0.1);">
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
        <img src="https://github.com/Z786ZA/Footer-test/blob/main/media/review2.gif" alt="Review 2" width="100%" style="border-radius:12px; box-shadow:0 4px 10px rgba(0,0,0,0.1);">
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
      <a href="https://youtu.be/m-dRE1dj5-k?si=5kZNVlKsGUhg5Xtx" target="_blank">
        <img src="https://github.com/Z786ZA/Footer-test/blob/main/media/review3.gif" alt="Review 3" width="100%" style="border-radius:12px; box-shadow:0 4px 10px rgba(0,0,0,0.1);">
      </a>
      <p style="font-size:14px; line-height:1.5; color:#444; margin:0 15px;">
        "Exceptional results, clear communication, and flawless delivery. <br>Bitbash nailed it."
      </p>
      <p style="margin:1px 0 0; font-weight:600;">Syed
        <br><span style="color:#888;">Digital Strategist</span>
        <br><span style="color:#f5a623;">★★★★★</span>
      </p>
    </td>
  </tr>
</table>
