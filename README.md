# 🏏 IPL Data Analysis & Insights

## 📌 Project Overview
The Indian Premier League (IPL) generates a huge amount of match and ball-by-ball data each season.  
This project focuses on transforming **raw IPL data** into **actionable insights** using **Power BI**.

The goal is to:
- Identify **top-performing teams and players**.
- Analyze **winning factors** (like the toss impact).
- Build an **interactive dashboard** for fans, teams, and analysts.
- Provide **data-driven recommendations** for strategy and engagement.

---

## 🎯 Objectives
- **Identify Top Performers** → Highlight successful teams and players (batsmen, bowlers, fielders).  
- **Analyze Winning Factors** → Understand how toss decisions and strategies impact outcomes.  
- **Visualize Performance** → Create interactive charts and dashboards for better storytelling.  
- **Generate Actionable Insights** → Use analytics to support auctions, coaching, and fan engagement.  

---

## ⚙️ Methodology & Approach
1. **Data Collection**
   - `matches.csv` → Match-level data  
   - `deliveries.csv` → Ball-by-ball data  

2. **Data Cleaning & Preparation**
   - Handled missing values (e.g., replaced null city names).  
   - Standardized team names (`Delhi Daredevils` → `Delhi Capitals`).  
   - Converted date column to proper format.  

3. **Data Modeling**
   - Linked `matches` and `deliveries` datasets on `match_id`.  
   - Enabled season-wise and player-wise analysis.  

4. **Data Visualization**
   - Built **interactive Power BI dashboard** with insights like:  
     - Top run scorers  
     - Most sixes hitters  
     - Leading wicket-takers  
     - Toss decisions & strategies  

---

## 📊 Key Insights
- **Team Dominance** → *Mumbai Indians* have the highest wins.  
- **Batting Powerhouses** → *Virat Kohli* & *Suresh Raina* dominate run charts; *Chris Gayle* leads in sixes.  
- **Bowling Legends** → *Lasith Malinga* is the top wicket-taker.  
- **Toss Advantage** → 57% of teams prefer to field first after winning the toss.  
- **Strategic Preferences** → Some teams consistently prefer chasing.  

---

## 🚀 Strategic Use Cases
- **Player Selection & Auction** → Identify top run-scorers, six-hitters, and wicket-takers.  
- **Performance Optimization** → Coaches use toss/strategy insights for match planning.  
- **Fan Engagement** → Broadcasters highlight data-driven stories during matches.  
- **Augmented Coaching** → Tailored training based on opponent & conditions.  

---
