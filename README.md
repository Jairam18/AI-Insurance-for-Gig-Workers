#  AI-Powered Insurance Platform for Gig Workers

> Smart, AI-driven income protection for delivery partners against real-world disruptions.

##  Problem Statement
India’s gig economy delivery partners (Swiggy, Zomato, etc.) depend on daily earnings. However, their income is highly affected by external disruptions such as heavy rain, extreme heat, pollution, curfews, and platform outages.

These disruptions reduce working hours and cause **20–30% income loss**. Currently, there is no insurance system that protects gig workers from such losses.

###  Objective
To build an **AI-powered parametric insurance platform** that:
- Detects disruptions in real-time
- Automatically triggers claims
- Provides instant payouts
- Uses a flexible **weekly premium model**

##  Key Features
- AI-based dynamic premium calculation  
- Automated parametric insurance triggers  
- Real-time weather & disruption monitoring  
- Fraud detection using ML models  
- Instant claim settlement via UPI  

>  Coverage: ONLY income loss (No health, accident, or vehicle insurance)

---

##  Persona
- Name: Arjun Kumar  
- Role: Delivery Partner  
- Platforms: Swiggy / Zomato  
- Problem: Income loss due to rain, pollution, and disruptions  

---

##  System Workflow

1. User registers via mobile OTP  
2. AI performs risk profiling based on:
   - Location
   - Weather history
   - Work patterns  
3. Weekly premium is calculated dynamically  
4. System monitors real-time data (weather, traffic, etc.)  
5. Disruption detected → Claim triggered automatically  
6. AI fraud detection verifies claim  
7. Instant payout via UPI  
8. Dashboard updates with claim details  

---

##  Weekly Premium Model

### Formula:
Weekly Premium = Base Rate + Weather Risk + Location Risk + Pollution Risk  

### Example:
- Base Rate = ₹25  
- Weather Risk = ₹10  
- Location Risk = ₹7  
- Pollution Risk = ₹5  

Final Premium = **₹47/week**

###  Payment Cycle:
- Weekly (Monday – Sunday)  
- Auto-renewal reminder  

---

##  Parametric Triggers

| Trigger | Condition | Payout |
|--------|----------|--------|
| Heavy Rain | >20 mm/hr | ₹400 |
| Extreme Heat | >40°C | ₹350 |
| Pollution | AQI >300 | ₹300 |
| Zone Closure | Curfew | ₹500 |
| Platform Down | App outage | ₹350 |

Claims are **automatic (no manual request)**

---

##  AI Integration

### AI Modules:
- Risk Prediction Model  
- Dynamic Premium Calculation  
- Fraud Detection  
- Context Awareness (weather monitoring)  
- Automated Claim Engine  

### Risk Score Formula:
Risk Score =  
(0.25 × Work Hours) +  
(0.20 × Delivery Frequency) +  
(0.20 × Weather Exposure) +  
(0.20 × Location Risk) +  
(0.15 × Claim History)

---

##  Fraud Detection

AI checks:
- GPS location validation  
- Activity tracking  
- Duplicate claims  
- Device verification  

Fraud score determines:
- Approve  
- Manual check  
- Reject  

---

##  User Journey

1. Login via OTP  
2. View dashboard  
3. Select plan  
4. Pay weekly premium  
5. Coverage activated  
6. Disruption detected  
7. Instant payout  

---

##  Automated Claims Process

- Weather API monitored every 10 minutes  
- If rainfall ≥ threshold → trigger claim  
- GPS verification ensures authenticity  
- Payment sent instantly  

---

##  Dashboard Features

### For Users:
- Weekly coverage status  
- Claim history  
- Risk alerts  

### For Admin:
- Claim analytics  
- Risk predictions  
- System performance  

---

##  Technology Stack

- Frontend: React.js / HTML CSS  
- Backend: Node.js / Java  
- AI/ML: Python (Scikit-learn)  
- Database: MongoDB / MySQL  
- APIs: OpenWeather API  
- Payments: Razorpay / UPI  
- Hosting: AWS / Azure  

---

##  Platform Choice

We use a **mobile-optimized web application**:
- No installation required  
- Works on all devices  
- Faster access for gig workers  
- Easy onboarding  

---
##  Figma Prototype
[View Figma Design](https://www.figma.com/make/K6SfmOouDyJmTfeG36a5O0/Insurance-Management-System-UI?fullscreen=1&t=Bg2E8HNqPhjzh9bM-1)

---

##  Demo Video
[Watch Demo Video](https://drive.google.com/file/d/1j9MwwxsEy3yaQ-pMoCIAyMROt9j-Vv-o/view?usp=drive_link)

---

##  Detailed Documentation

For complete details of the project, refer to the documents below:

-  [Problem Statement](https://docs.google.com/document/d/1qWEw_QRkzsyUP4B_lePJFVqVxiTb5Fc2/edit?usp=drive_link&ouid=109533830739357118954&rtpof=true&sd=true)
-  [Workflow](https://docs.google.com/document/d/18iBNIrmLNnRc59iYik06AsVfjmAcdsP_/edit?usp=sharing&ouid=109533830739357118954&rtpof=true&sd=true)
-  [Weekly Premium Model](https://docs.google.com/document/d/1wL-Kw1nW3ejJUGuZQdDIvTfWT1GVPhvb/edit?usp=sharing&ouid=109533830739357118954&rtpof=true&sd=true)
- [AI Integration](https://docs.google.com/document/d/1YKMbAYaZJlY3R1oAqi8e0gyBjWi30rn1/edit?usp=sharing&ouid=109533830739357118954&rtpof=true&sd=true)
-  [User Journey](https://docs.google.com/document/d/1edtRRtQPNtBDbQDT1wbSDCUrhN8OQlw1/edit?usp=sharing&ouid=109533830739357118954&rtpof=true&sd=true)
-  [Persona](https://docs.google.com/document/d/1o9UyqQ8zd1ZymJajqI4eCMqav5DViUWW/edit?usp=sharing&ouid=109533830739357118954&rtpof=true&sd=true)
-  [Automated Claims Process](https://docs.google.com/document/d/18bmElNsagDjsrx3IZ_5bFipYOrgnnQYs/edit?usp=sharing&ouid=109533830739357118954&rtpof=true&sd=true)
-  [Application Screens Flow](https://docs.google.com/document/d/1UiSkCsHf9KCXElMPyfkNlaGFnYs3skXM/edit?usp=sharing&ouid=109533830739357118954&rtpof=true&sd=true)


##  Future Enhancements
- Integration with real delivery platforms (Swiggy/Zomato APIs)  
- Predictive income protection using advanced ML models  
- Expansion to other gig workers (drivers, freelancers)  
- Mobile app / PWA support  
## Conclusion
This platform provides a **smart, AI-driven insurance solution** that ensures:
- Real-time income protection  
- Automated claims  
- Instant payouts  
- Affordable weekly pricing  

This solution represents the future of parametric insurance, enabling scalable and real-time financial protection for gig workers.

It creates a financial safety net for gig workers and improves their stability and trust.
