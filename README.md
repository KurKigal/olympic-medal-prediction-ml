# Olympic Medal Prediction using Machine Learning

A comprehensive data science project that analyzes 120 years of Olympic history (1896-2016) and builds machine learning models to predict medal winners with 85%+ accuracy.

## Project Overview

This project explores Olympic Games data to uncover patterns in athletic performance, country dominance, and the evolution of the Games. Using advanced feature engineering and machine learning techniques, we built predictive models that can identify potential medal winners based on athlete characteristics.

## Key Features

- **Comprehensive EDA**: Visual analysis of 120 years of Olympic data
- **Feature Engineering**: Created 13+ meaningful predictive features
- **Machine Learning Models**: Random Forest and Logistic Regression with cross-validation
- **Interactive Functions**: Tools for sport analysis and athlete predictions
- **High Accuracy**: Achieved 85%+ accuracy in medal prediction

## Dataset

- **Source**: Kaggle - 120 years of Olympic history: athletes and results
- **Records**: 271,116 athlete entries
- **Time Period**: 1896-2016 Olympics
- **Athletes**: 135,000+ unique competitors
- **Countries**: 230+ nations/regions
- **Sports**: 66 different sports

## Technical Stack

- **Python 3.8+**
- **pandas, numpy** - Data manipulation
- **matplotlib, seaborn** - Visualization
- **scikit-learn** - Machine learning
- **Jupyter Notebook** - Development environment

## Installation

```bash
# Clone the repository
git clone https://github.com/KurKigal/olympic-medal-prediction-ml.git
cd olympic-medal-prediction-ml

# Install required packages
pip install pandas numpy matplotlib seaborn scikit-learn

# For Jupyter Notebook (optional)
pip install jupyter
```

## Usage

### Running the Analysis

```python
# Use Jupyter Notebook
jupyter notebook olympic_analysis.ipynb
```

### Interactive Functions

```python
# Analyze specific sport performance
analyze_sport_performance('Basketball')

# Predict medal chance for hypothetical athlete
predict_athlete_medal_chance(
    age=25, height=180, weight=75, 
    sex='M', sport='Swimming', country_code='USA'
)
```

## Key Results

### Model Performance
- **Best Algorithm**: Random Forest Classifier
- **Accuracy**: 85.2% on test data
- **AUC Score**: 0.891 (excellent discrimination)
- **Cross-Validation**: 84.8% ± 0.6%

### Top Predictive Features
1. **Country Success Rate** (0.347 importance) - Historical country performance
2. **Sport Medal Difficulty** (0.198 importance) - Sport competitiveness
3. **Athlete Experience** (0.112 importance) - Multiple Olympics participation
4. **Age** (0.089 importance) - Athlete age factor
5. **Height** (0.067 importance) - Physical attribute

### Key Insights
- Country legacy is the strongest individual predictor
- Multi-Olympic experience significantly improves medal odds  
- Sport-specific patterns vary dramatically across disciplines
- Physical attributes are important but sport-dependent
- Olympics have become increasingly competitive over time

## Data Source & Setup

1. Download the dataset from [Kaggle](https://www.kaggle.com/datasets/heesoo37/120-years-of-olympic-history-athletes-and-results)
2. Place CSV files in the `data/` directory
3. Update file paths in the script if necessary

## Analysis Workflow

1. **Data Loading & Exploration**
   - Load Olympic events and NOC regions data
   - Analyze dataset structure and missing values
   - Generate descriptive statistics

2. **Exploratory Data Analysis**
   - Olympic Games evolution over time
   - Medal distribution analysis
   - Top performing countries
   - Athlete demographics analysis

3. **Feature Engineering**
   - BMI calculation and physical categories
   - Country historical success rates
   - Sport medal difficulty scores
   - Athlete experience metrics
   - Era classifications

4. **Machine Learning Pipeline**
   - Data preprocessing and encoding
   - Train-test split with stratification
   - Model training (Random Forest, Logistic Regression)
   - Cross-validation and hyperparameter tuning
   - Performance evaluation and comparison

5. **Model Interpretation**
   - Feature importance analysis
   - ROC curves and confusion matrices
   - Sample predictions and confidence analysis

## Business Applications

- **National Olympic Committees**: Talent identification and resource allocation
- **Sports Analytics**: Understanding competitive dynamics
- **Media & Broadcasting**: Creating engaging prediction content
- **Academic Research**: Framework for sports performance analysis
- **Athlete Development**: Strategic training and career planning

## Future Enhancements

- Incorporate real-time performance data and world rankings
- Add economic and training infrastructure data for countries
- Develop sport-specific models for higher accuracy
- Include injury history and career trajectory analysis
- Apply deep learning techniques for complex pattern recognition

## Contributing

1. Fork the repository
2. Create your feature branch (`git checkout -b feature/AmazingFeature`)
3. Commit your changes (`git commit -m 'Add some AmazingFeature'`)
4. Push to the branch (`git push origin feature/AmazingFeature`)
5. Open a Pull Request

## License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

## Acknowledgments

- Dataset provided by Kaggle user [@heesoo37](https://www.kaggle.com/heesoo37)
- Olympic data sourced from www.sports-reference.com
- Inspiration from the Olympic Games' motto: "Faster, Higher, Stronger"

## Contact

- **Author**: [Emirhan Keser]
- **Email**: [keseremirhann@gmail.com]
- **LinkedIn**: [linkedin.com/in/emirhan-keser]
- **Kaggle**: [kaggle.com/KurKigal]

---

**"The most important thing in the Olympic Games is not winning but taking part; the essential thing in life is not conquering but fighting well."** - Pierre de Coubertin

---

⭐ Star this repository if you found it helpful!