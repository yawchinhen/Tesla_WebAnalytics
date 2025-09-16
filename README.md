# 🚘 Tesla's Digital Pulse: Web and Social Media Analytics  

## 📌 Introduction  
This project is a **Web and Social Media Analytics study of Tesla**, a leading multinational in electric vehicles and sustainable energy solutions. The analysis explores Tesla’s digital presence across **web traffic, TikTok, and Instagram**, focusing on engagement, sentiment, and online discourse.  

By leveraging tools like **SimilarWeb, Ubersuggest, VADER (sentiment analysis), and NetworkX (social network analysis)**, this project uncovers how Tesla interacts with its online audience, manages its brand image, and responds to digital narratives.  

## 🎯 Objectives  
- Analyze Tesla’s **web traffic performance** (visits, bounce rate, conversions, SEO keywords).  
- Assess Tesla’s **social media activity** on Instagram and TikTok.  
- Perform **sentiment analysis** on user comments and captions using VADER.  
- Apply **social network analysis (SNA)** to uncover influencer and community dynamics.  
- Identify Tesla’s **strengths, weaknesses, and opportunities** in digital branding.  
- Provide **recommendations** for enhancing Tesla’s online presence.  

## 🌐 Part 1: Web Analytics  
- **Website Traffic**: ~24.9M monthly visits (June 2025), bounce rate of **29.15%**, and average visit duration of **3m 26s**.  
- **SEO & Keywords**: Tesla ranks strongly for product, investment, and leadership-related searches. Keywords include *“Tesla Model Y”*, *“Cybertruck”*, *“Tesla stock”*, etc.  
- **Interactivity**: Features like *vehicle customization*, *virtual test drives*, and *charging station locator* enhance user engagement and retention.  

## 📱 Part 2: Social Media Analytics  

### 🔹 Data Collection  
- **Instagram**: 600 posts collected using Apify (post captions, comments, hashtags, mentions).  
- **TikTok**: 550 posts under #Tesla extracted (captions, engagement metrics, mentions).  
- Dataset exceeded **1,000 entries**, ensuring robust analysis.  

### 🔹 Data Pre-Processing  
- Used **Python (pandas, regex)** for cleaning, removing duplicates, and extracting @mentions.  
- Exported datasets prepared for **sentiment analysis** and **network graphing**.  

### 🔹 Sentiment Analysis  
- **Instagram**: 65.6% Neutral, 24.9% Positive, 8.1% Negative.  
  - Positive: *Love, Dream Car, Perfect*  
  - Negative: *Complaint, Service, Horrible*  
- **TikTok**: 59.2% Neutral, 28.3% Positive, 12.5% Negative.  
  - Positive: *Funny, Beautiful, Good*  
  - Negative: *Fail, Wrong, Bored*  

✅ Both platforms lean positive/neutral, but service complaints and controversies drive negative sentiment.  

### 🔹 Social Network Analysis (SNA)  
- **Instagram**: 1,026 users, fragmented micro-communities. Key nodes: `@teslamotors`, `@elon_reeve_musk_space`.  
- **TikTok**: Smaller decentralized network, key influencers include `@tesla.flex` and `@Tesla`.  

## 📊 Key Insights  

### ✅ Strengths  
- Strong **visual engagement** on Instagram.  
- Organic **virality on TikTok** through memes and user content.  
- High **positive sentiment** keywords (*love, dream, success*).  
- Brand identity tied to **innovation & futurism**.  

### ⚠️ Weaknesses  
- **Negative complaints** on service and safety.  
- **Decentralized TikTok networks** reduce narrative control.  
- **CEO-image overlap**: Elon Musk’s polarizing presence impacts brand sentiment.  
- Weak **crisis communication** strategies.  

## 💡 Recommendations  
- **Differentiate content**: Polished campaigns on Instagram; community-driven, humorous content on TikTok.  
- **Strengthen real-time monitoring** on TikTok to manage viral narratives.  
- **Leverage micro-influencers** for niche community engagement.  
- **Address complaints transparently** via FAQs, reels, or TikTok responses.  
- **Separate executive vs. product branding** to reduce CEO-related brand risks.  

## 🏁 Conclusion  
Tesla’s **digital presence is strong**, with high visibility, engagement, and positive brand resonance across platforms.  
However, **service issues, negative narratives, and decentralized engagement** highlight areas for improvement.  

This project provides a **data-driven foundation** for enhancing Tesla’s content strategies, improving customer trust, and strengthening its digital influence across web and social platforms.  

## ⚙️ Tools & Libraries Used  
- **Web Analytics**: SimilarWeb, Ubersuggest  
- **Data Collection**: Apify (Instagram & TikTok scrapers)  
- **Data Preprocessing**: Python (pandas, regex)  
- **Sentiment Analysis**: VADER  
- **Social Network Analysis**: NetworkX, matplotlib, wordcloud  
