[Courtyard Io Scraper](https://apify.com/devcake/courtyard-io-scraper?fpr=data)

# 🃏 Courtyard.io Scraper - Extract Pokemon Card Prices & Sports Card Sales Data

**Courtyard.io Scraper** extracts **real-time collectible card sales data** from [Courtyard.io](https://courtyard.io), the premier **graded card marketplace**. **Track Pokemon card prices**, **monitor sports card market data**, and **analyze graded card sales** from PSA, BGS, and CGC - no coding needed.

Perfect for **card collectors** 🎴, **TCG investors** 📈, **dropshippers** 🚚, and **market researchers** 🔬 building **TCG market data** pipelines.

---

## 🎯 🏷️ What You Get

Courtyard.io Scraper is a **collectible card API** pulling live data from Courtyard.io's blockchain-powered marketplace:

| 🔹 | Data Type |
| --- | --- |
| 💵 | **Real-time sale prices** in USD |
| 📊 | **Price comparison** vs **Fair Market Value (FMV)** |
| 🃏 | **Pokemon card prices** with set & language (English, Japanese, Korean) |
| ⚾ | **Sports card market data**: Baseball, Basketball 🏀, Football 🏈, Soccer ⚽, Hockey 🥅 |
| 🏆 | **Graded card sales**: PSA, BGS, CGC grades & serial numbers |
| 💰 | **FMV estimates** & **price history** for similar grades |
| 🖼️ | High-quality slab scans (front & back) |
| 👤 | Seller usernames, vault status & blockchain verification |

---

## 💡 🤔 Why Use This Scraper?

| 🔹 | Use Case |
| --- | --- |
| 📈 | **Track Pokemon card prices** in real-time (Charizard, Pikachu, Base Set) |
| 📊 | Monitor **sports card market data** for investment decisions (Michael Jordan, LeBron James) |
| 🔬 | Analyze **graded card sales** patterns by PSA/BGS/CGC grades |
| 💎 | Find underpriced cards: **price_vs_fmv** negative = below market |
| 🗄️ | Build **historical price databases** for trend analysis |

---

## 📥 ⚙️ Input Parameters

| 🔹 | Parameter | 📋 | Type | 📝 | Description |
| --- | --- | --- | --- | --- | --- |
| 🎯 | `scrapeType` |  | Select |  | `latest` (recent sales), `keywords` (search), or `categories` |
| 🔑 | `keywords` |  | String List |  | "Charizard", "Michael Jordan", "LeBron James", "1999" |
| 📂 | `categories` |  | String List |  | Pokemon, Baseball, Basketball, Football, Soccer, Hockey |
| 📊 | `limit` |  | Number |  | Results per keyword (1-1000, default: 30) |

### 💻 📝 Example Input

```
{
  "scrapeType": "keywords",
  "keywords": ["Charizard", "Michael Jordan", "LeBron James"],
  "limit": 100,
  "dateFrom": "2025-01-01",
  "dateTo": "2025-12-31"
}
```

---

## 📤 📋 Output Data

Each **graded card sale** includes transaction hash, **price_usd**, **price_vs_fmv**, **card_title**, **card_category** (Pokemon/Baseball/etc), **card_year**, **card_set**, **grader** (PSA/BGS/CGC), **grade**, **serial_number**, **fmv_estimate**, **price_history**, images, and seller data.

---

## 🚀 ⚡ How to Scrape

| 🔢 | Step | 📝 | Action |
| --- | --- | --- | --- |
| 1️⃣ | 🎯 | Open Actor | Go to Courtyard.io Scraper on Apify Store |
| 2️⃣ | 📋 | Choose type | Select latest sales, keywords, or categories |
| 3️⃣ | ⚙️ | Configure | Set keywords, categories, date range, limit |
| 4️⃣ | ▶️ | Run | Click "Start" and wait for collection |
| 5️⃣ | 💾 | Download | Export JSON, CSV, HTML, or Excel |

---

## ✅ 💡 Pro Tips

| 🔹 | Tip |
| --- | --- |
| 🎯 | Use **keywords** for specific cards (Charizard, Jordan rookie cards) |
| 📅 | Filter by **date range** to build **Pokemon card price** history |
| 💰 | Monitor **price_vs_fmv** to find deals (negative = undervalued) |
| 📊 | Review **price_history** for market range analysis |
| 🖼️ | Check **asset_pictures** for slab scans (front/back) |
| 👤 | Track **seller usernames** for pricing strategies |

---

## ❓ 🤔 FAQ

**🎯 Can I track Pokemon card prices over time?**
Yes! Use date filters to build your **Pokemon card price database** and analyze trends.

**🃏 What categories can I scrape?**
Pokemon, Baseball, Basketball, Football, Soccer, Hockey, Magic: The Gathering.

**🏆 Can I use this for PSA card price research?**
Absolutely! Captures PSA, BGS, CGC grades. Search specific levels to analyze **PSA card price premiums**.

**⚖️ Is this legal for commercial use?**
Extracts publicly available data for **market research** and **business intelligence**. Review Courtyard.io's Terms.

**🔄 Can I scrape Courtyard.io and TCGplayer?**
Yes! Compare prices across marketplaces. Try **[TCGplayer Scraper](https://apify.com/devcake/tcgplayer-data-scraper)** for ungraded cards.

**💵 How much does it cost?**
Start free with Apify's $5 monthly credits.

---

## 🔗 Related Actors

| 🔹 | Actor | 📝 | Description |
| --- | --- | --- | --- |
| 🛒 | **[TCGplayer Data Scraper](https://apify.com/devcake/tcgplayer-data-scraper)** |  | Ungraded card prices from TCGplayer |

**🎯 Courtyard vs TCGplayer:**

- **Graded cards (PSA/BGS/CGC)** with sale history → **Courtyard.io Scraper**
- **Ungraded cards** (NM, LP, MP) → **[TCGplayer Scraper](https://apify.com/devcake/tcgplayer-data-scraper)**

---

**🎯 Start tracking card prices today! 🚀**

  Run your first scrape and build your market intelligence 💰