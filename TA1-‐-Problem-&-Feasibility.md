TA1 - Problem & Feasibility
Defense: 2026-05-14
Repo: https://github.com/xgvfhf/OfferFit

## 1. Business & Industry Description

OfferFit operates in the HR technology sector, specifically the recruitment and job matching market. The global ATS market is growing from $2.7 billion (2022) to an estimated $4.1 billion by 2030.

Target users: job seekers, career coaches, university career centres.

Competitors:
Jobscan | ATS resume scanner | Requires resume upload, subscription-based 
Resume Worded | AI resume feedback | No real-time job URL matching 
LinkedIn | Job recommendations | Black box scoring, no transparency 

## 2. Three Major Challenges

| Market disruption | AI-powered hiring tools are replacing traditional keyword-based ATS, shifting candidate expectations
| Technological change | Rapid evolution of LLMs and embedding models means the baseline can quickly become outdated
| Competitive pressure | Large platforms (LinkedIn, Indeed) have resources to build similar features at scale

## 3. Problem Statement

Candidates lack visibility into ATS compatibility before applying, resulting in wasted effort and low callback rates. We define this as a semantic text matching problem: given a candidate profile and a job description, predict a compatibility score (0-100) and classify the match as No Fit, Potential Fit, or Good Fit using cosine similarity between sentence embeddings.

- Input: skills, education, work experience, personal projects + job description (or URL)
- Output: score (0-100) + label
- Method: cosine similarity between sentence embeddings
- No Fit < 40 | Potential Fit 40-70 | Good Fit > 70

## 4. AI Use Cases

1 ATS compatibility scoring | Predict semantic match between candidate profile and job description |
2 Job recommendation | Given a candidate profile, rank and recommend best-fit job postings |
3 Profile gap analysis | Identify missing skills or experience compared to a target job description |

## 5. Dataset Analysis

| Source | 0xnbk/resume-ats-score-v1-en (HuggingFace) |
| License | Apache 2.0 |
| Total examples | 6,374 |
| Train split | 5,099 (80%) |
| Validation split | 1,275 (20%) |
| ATS score range | 18.3 - 90.7 |
| Mean score | 47.2 |
| Median score | 29.9 |
| Format | resume [SEP] job_description -> score -> label |

Label distribution:
| No Fit (< 40) | 3,457 | 54% |
| Potential Fit (40-70) | 1,716 | 27% |
| Good Fit (> 70) | 1,692 | 27% |

## 6. Feasibility Analysis

- Pre-trained model exists: 0xnbk/nbk-ats-semantic-v1-en, fine-tuned on this exact dataset
- Baseline metrics: RMSE < 8.0 / R2 > 0.85 / Pearson > 0.9
- Sentence transformers are well-established for semantic similarity (Laurim et al., 2025)
- All tools open source, no proprietary data needed
- Goal: understand the baseline, then beat it

Risks:
| Job URL scraping blocked | Allow manual paste fallback |
| Model weak on niche roles | Fine-tune on domain-specific data |
| Long descriptions exceed token limits | Chunk and average embeddings |
| Team bandwidth | Use baseline first, improve iteratively |

## 7. OKR / KPI

| Objective | Key Result |
|---|---|
| Build a working ATS scorer | RMSE < 8.0 on validation set |
| Beat the baseline model | R2 > 0.85, Pearson > 0.9 |
| Deliver a usable interface | User can get a score in under 10 seconds |

## 8. Task List (Backlog)

Tracked on GitHub Projects: https://github.com/xgvfhf/OfferFit

| Task | Status |

| #1 | Develop initial model | Backlog |
| #2 | Prepare HW1 report | In Progress |
| #3 | Develop the frontend | Backlog |

## References

Lacroux, A., & Martin-Lacroux, C. (2022). Should I trust the artificial intelligence to recruit? Frontiers in Psychology, 13, 895997. https://doi.org/10.3389/fpsyg.2022.895997

Lookadoo, K., & Moore, S. (2024). Is your resume/textbook up-to-date? Business and Professional Communication Quarterly, 87(1). https://doi.org/10.1177/23294906231223101

Laurim, N., et al. (2025). Resume2Vec: Transforming applicant tracking systems with intelligent resume embeddings. Electronics, 14(4), 794. https://doi.org/10.3390/electronics14040794

Jobscan. (2025). 2025 applicant tracking system (ATS) usage report. https://www.jobscan.co/blog/fortune-500-use-applicant-tracking-systems/
