# Malawi Mobile User Engagement Analysis

## 📱 Project Overview

A comprehensive analysis of mobile user engagement patterns in Malawi, featuring a synthetically generated dataset of 3,000 users with realistic demographic distributions and behavioral metrics tailored to the Malawian telecommunications landscape.

**Research Question**: *How do device types, geographic location, and network providers influence user engagement and retention in the Malawian mobile market?*

## 👥 Research Team

| Role | Member | Registration | Responsibilities |
|------|---------|--------------|------------------|
| Project Lead | Richard Mnthali | BICT1823 | Coordination & Integration |
| Data Engineer | Praise Mwamlima | BICT2623 | Data Generation & Preprocessing |
| Modeller/Analyst | Ethel Lwinga | BICT1423 | Statistical Analysis & Modeling |
| Documentation Lead | Blessings Phiri | BICT3223 | Metadata & Reproducibility |
| Visualization Lead | Madalo Zaphuka | BICT1822 | Charts & Report Design |
| Data Analyst | Kelvin Lackson | BICT1323 | Data Validation & QA |

## 📊 Dataset

### Files
- `user_engagement_data.csv` - Primary dataset (3,000 records)
- `metadata.json` - Complete dataset provenance
- `data_generation.py` - Reproduction script
- `requirements.txt` - Environment specification

### Schema
| Column | Type | Description | Validation |
|--------|------|-------------|------------|
| `user_id` | Integer | Unique identifier | 0-2999, unique |
| `age` | Integer | User age | 18-65 years |
| `gender` | String | Gender | M (52%), F (48%) |
| `location` | String | Malawian district | 21 locations |
| `device` | String | Mobile device type | 6 categories |
| `network` | String | Telecom provider | Airtel, TNM, MTL |
| `clicks` | Integer | Session interactions | ≥ 0 |
| `session_duration` | Integer | Session length (seconds) | ≥ 30 |
| `feature_version` | String | A/B test group | A or B |
| `feedback_score` | Integer | Satisfaction (1-5) | 5% missing |
| `retention_flag` | Integer | User retention | 75% retained |
| `data_used_mb` | Float | Data consumption | ≥ 0 MB |

## 🚀 Quick Start

### Environment Setup
```bash
# Clone repository
git clone https://github.com/your-username/malawi-user-engagement.git
cd malawi-user-engagement

# Create virtual environment (optional)
python -m venv malawi_env
source malawi_env/bin/activate  # Linux/Mac
# malawi_env\Scripts\activate  # Windows

# Install dependencies
pip install -r requirements.txt
```

### Reproduce Dataset
```bash
python data_generation.py
```
*Output: `user_engagement_data.csv` and `metadata.json`*

### Verify Installation
```python
import pandas as pd
df = pd.read_csv('user_engagement_data.csv')
print(f"Dataset loaded: {df.shape[0]} users, {df.shape[1]} features")
print(f"Retention rate: {df.retention_flag.mean():.1%}")
```

## 🔬 Research Framework

### Step 1: Objectives & Requirements
**Primary Question**: Analyze how device types, geographic factors, and network providers impact user engagement metrics and retention in Malawi.

**Data Requirements**:
- Quantitative behavioral metrics (clicks, session duration, data usage)
- Demographic covariates (age, gender, location)
- Categorical factors (device type, network provider)
- 3,000+ records for statistical power

### Step 2: Method Selection
| Method | Cost | Time | Realism | Privacy | Validation | Score |
|--------|------|------|---------|---------|------------|-------|
| **Synthetic Generation** | Low | Low | Medium | None | High | **85** |
| Web Scraping | Medium | Medium | High | High | Medium | 65 |
| Surveys | Low | High | High | Low | High | 70 |
| Sensor Logging | High | High | High | Medium | Medium | 60 |

**Justification**: Synthetic generation balanced realism with zero privacy risk and full reproducibility for academic research.

### Step 3: Generation Plan
**Tools**: Python, pandas, numpy, Faker
**Timeline**: 1-week development cycle
**Protocol**: Device-specific engagement models with urban/rural multipliers

### Step 4: Execution
```python
# Key implementation details
np.random.seed(42)  # Reproducibility
Faker.seed(42)     # Consistent generation
malawi_locations = [...]  # 21 districts/cities
devices = ["Android", "Android", "iOS", ...]  # Market distribution
```

### Step 5: Validation
**Checks Performed**:
- No duplicate user IDs ✓
- Realistic age distribution (18-65) ✓
- Minimum session duration (30s) enforced ✓
- Categorical value validation ✓

### Step 6: Documentation
Complete metadata in `metadata.json` including:
- Generation parameters and random seeds
- License information (CC0)
- Contact and provenance

### Step 7: Analysis Directions
1. **Descriptive Analysis**: Engagement metrics by demographic segments
2. **A/B Testing**: Feature version performance comparison
3. **Predictive Modeling**: Retention prediction
4. **Geospatial Analysis**: Regional engagement patterns

## 📈 Key Insights & Metrics

### Dataset Statistics
- **Total Users**: 3,000
- **Overall Retention**: 75%
- **Average Session Duration**: 275 seconds
- **Average Clicks per Session**: 5.2
- **Average Data Usage**: 49.8 MB

### Device Distribution
| Device | Percentage | Avg Session (s) |
|--------|------------|-----------------|
| Android | 85% | 295 |
| iOS | 8% | 325 |
| KaiOS | 5% | 180 |
| Feature Phone | 2% | 165 |

### Network Market Share
- **Airtel**: 55%
- **TNM**: 40% 
- **MTL**: 5%

## 🛠️ Technical Implementation

### Dependencies
```txt
pandas>=2.3.3
numpy>=2.2.6
faker>=38.2.0
```

### Generation Algorithm
```python
# Pseudocode
for each user in 3000:
    assign demographic attributes (age, gender, location)
    assign device based on Malawian market distribution
    assign network provider based on market share
    calculate engagement metrics with:
        - device-specific base rates
        - urban/rural multipliers  
        - random variation
    assign retention based on engagement patterns
```

### Urban/Rural Classification
**Urban** (20% higher engagement): Lilongwe, Blantyre, Mzuzu  
**Rural** (20% lower engagement): All other districts

## 📝 License & Ethics

### Licensing
- **Dataset**: CC0 1.0 Universal (Public Domain)
- **Code**: MIT License
- **Contact**: richardmunthali016@gmail.com

### Ethical Considerations
✅ No real user data used  
✅ Synthetic generation avoids privacy risks  
✅ Realistic but anonymized demographics  
✅ Open access for research and education  

## ⚠️ Limitations & Biases

### Known Limitations
1. **Synthetic Nature**: Patterns are simulated, not observed
2. **Simplified Geography**: Binary urban/rural classification
3. **Market Assumptions**: Device shares based on regional estimates
4. **Temporal Scope**: Single time point analysis

### Mitigation Strategies
- Transparent documentation of assumptions
- Validation against available market reports
- Clear labeling as synthetic data
- Encouragement of real-data validation where possible

## 🔮 Future Work

### Extensions
- Temporal analysis with multiple time points
- Integration with real market data
- Advanced synthetic generation (GANs/VAE)
- Mobile money integration features

### Research Applications
- Telecommunications market analysis
- Digital inclusion studies
- Mobile app design optimization
- Emerging markets technology adoption

## 📞 Support & Contact

### Primary Contact
**Richard Mnthali**  
📧 richardmunthali016@gmail.com  
📅 Project Date: November 2025

### Issue Reporting
Please use GitHub Issues for:
- Bug reports in data generation
- Documentation improvements
- Analysis suggestions
- Reproduction problems

### Citation
```bibtex
@dataset{malawi2025engagement,
  title = {Malawi Mobile User Engagement Dataset},
  author = {Mnthali, Richard and Mwamlima, Praise and Lwinga, Ethel and Phiri, Blessings and Zaphuka, Madalo and Lackson, Kelvin},
  year = {2025},
  publisher = {Research Methods 2025},
  url = {https://github.com/your-username/malawi-user-engagement}
}
```

---

*This project was completed for Research Methods 2025, demonstrating end-to-end data generation and analysis methodology with specific application to Malawian mobile user behavior.*
