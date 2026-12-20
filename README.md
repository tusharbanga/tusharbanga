<h1 align="center">Tushar Banga</h1>
<p align="center"><strong>Full-stack engineering & applied AI</strong></p>
<p align="center"><a href="https://tusharbanga.is-a.dev/"><img alt="Portfolio" src="https://img.shields.io/badge/Portfolio-076B68?style=for-the-badge"></a> <a href="https://www.linkedin.com/in/tushar-banga-175192236/"><img alt="LinkedIn" src="https://img.shields.io/badge/LinkedIn-076B68?style=for-the-badge"></a> <a href="mailto:tusharbanga2405@gmail.com"><img alt="Email" src="https://img.shields.io/badge/Email-076B68?style=for-the-badge"></a></p>
<p align="center">B.Tech. Computer Engineering · Class of 2027 · CGPA 8.797/10<br>J.C. Bose University of Science and Technology, YMCA · Faridabad, India</p>

I build browser tools and web apps with React, TypeScript and Python. The part I enjoy most is deciding what the user should see when an API returns incomplete data.

## JobLens AI · A job search assistant for Chrome

[Explore the extension](https://github.com/tusharbanga/JobLens) · [Read the matching logic](https://github.com/tusharbanga/JobLens/blob/HEAD/backend/app/services/matching.py) · [See the tests](https://github.com/tusharbanga/JobLens/blob/HEAD/backend/tests/test_matching.py)

Select a job description in Chrome and JobLens flags possible scam signals, compares the role with your résumé and shows which skills match or are missing.

**What happens when the model finds no skills?** An empty extraction could look like a zero match. I separated extraction from scoring so the FastAPI backend can look for known skills in the original posting, remove duplicates and calculate the score. The React panel shows the two skill lists behind that number.

I also used a conditional MongoDB update for scan credits. If two requests arrive when a user has one credit left, only one can spend it.

## More projects

| Project | Engineering work |
| --- | --- |
| [IPO Sense AI](https://github.com/tusharbanga/IPO-Sense-AI) · [Demo](https://ipo-sense-ai-u8nl.onrender.com) | Built Express endpoints for IPO filings and market data, then paired AI summaries with interactive Recharts views in React. |
| [AutiScan](https://github.com/tusharbanga/AutiScan) · [Demo](http://autiscan-8aq2.onrender.com/) | Connected YOLOv8 and OpenCV video processing to a Flask API and React interface for reviewing behavioral observations. |

## Experience

**Vision AI Intern · VaultStack AI** &nbsp; July – August 2026  
I built an OCR pipeline for government records across **12 Indian languages**. I used OpenCV to clean degraded scans and fine-tuned recognition models on annotated examples.

**Full Stack Development Intern · Ideal Medical Solutions** &nbsp; January – February 2025  
I built GST invoicing, transaction tracking and reporting features for a billing system, with Firestore keeping records in sync.

## Beyond projects

As **Senior Coordinator** at the University Computer Centre & Digital Affairs, I coordinate software deployments and technical operations for student services. I also volunteered with Youth Red Cross on health awareness and blood donation drives.

**Open to remote software engineering and applied AI internships.** [Get in touch](mailto:tusharbanga2405@gmail.com)
