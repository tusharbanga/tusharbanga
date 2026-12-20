# Hi, I’m Tushar Banga 👋

**Full-stack engineering · Applied AI · Computer vision**  
[Portfolio](https://tusharbanga.is-a.dev/) · [LinkedIn](https://www.linkedin.com/in/tushar-banga-175192236/) · [Email](mailto:tusharbanga2405@gmail.com)

I build web apps and browser extensions that help people make sense of messy data, from scanned records to job listings. I’m studying Computer Engineering at J.C. Bose University of Science and Technology, YMCA in Faridabad, India, graduating in 2027.

**Open to remote software engineering and AI/ML internships.**

## Featured project · JobLens AI

[Try JobLens](https://fake-job.vercel.app/) · [Source code](https://github.com/tusharbanga/JobLens) · [Matching tests](https://github.com/tusharbanga/JobLens/blob/HEAD/backend/tests/test_matching.py)

Highlight a job description in Chrome to review possible scam signals and see which skills your résumé covers. The React panel shows the evidence behind the assessment and lets you expand the matched and missing skills.

One design choice I made was to separate **skill extraction** from **scoring**. Groq extracts requirements, then Python normalizes and deduplicates them. If the model returns an empty list, the matcher looks for known terms in the posting. You can [run the matcher](https://github.com/tusharbanga/JobLens/blob/HEAD/backend/app/services/matching.py) without an API key.

I also built the FastAPI routes for authenticated scans and credit tracking. A conditional MongoDB update prevents two concurrent requests from spending the same final credit.

## More projects

| Project | What I built |
| --- | --- |
| [IPO Sense AI](https://github.com/tusharbanga/IPO-Sense-AI) · [Demo](https://ipo-sense-ai-u8nl.onrender.com) | A TypeScript dashboard that brings IPO filings, market data, news, and portfolio charts together. Express handles data ingestion and Recharts powers the visualizations. |
| [AutiScan](https://github.com/tusharbanga/AutiScan) · [Demo](http://autiscan-8aq2.onrender.com/) | A computer vision prototype that uses YOLOv8, OpenCV, and facial landmarks for real-time behavioral analysis, with Flask and React for the application. |

## Experience

- **VaultStack AI · Vision AI Intern** — Built an OCR pipeline for government records across 12 Indian languages. I preprocessed degraded scans with OpenCV and fine-tuned recognition models on annotated data.
- **Ideal Medical Solutions · Full Stack Development Intern** — Built GST invoicing, transaction tracking, and financial reporting features with Firestore synchronization.
- **University Computer Centre & Digital Affairs · Senior Coordinator** — Coordinate software deployments and technical operations for student-facing university services.

## Tools I use

**Languages** · Python, C++, TypeScript, JavaScript, SQL  
**Web and data** · React, Node.js, Express, FastAPI, Flask, MongoDB, Firestore, MySQL  
**Machine learning** · OpenCV, YOLOv8, scikit-learn, Groq API
