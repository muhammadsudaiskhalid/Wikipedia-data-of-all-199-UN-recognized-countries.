# Wikipedia Country Data - All 195 Nations

## Dataset Overview
This dataset contains comprehensive Wikipedia information for all 195 UN-recognized countries worldwide. Each country's Wikipedia page content has been extracted and saved as individual text files for easy access and analysis.

**Extraction Date:** April 18, 2026  
**Total Countries:** 195  
**Total Files:** One .txt file per country

---

## Dataset Contents

### File Structure
```
countries_data/
├── Afghanistan.txt
├── Albania.txt
├── Algeria.txt
│
└── Zimbabwe.txt
```

Each `.txt` file contains:
- Full Wikipedia article text for that country
- Complete sections (History, Geography, Government, Economy, Culture, etc.)
- Relevant information about the nation

### Countries Included
All 195 UN-recognized countries including:
- All sovereign states
- Observer states
- Countries with varying political status

Complete list available in the source code.

---

## Data Source

**Source:** Wikipedia (English Edition)  
**Extraction Method:** Python `wikipediaapi` library  
**Language:** English

### Citation
> Wikipedia contributors. (2026). *[Country Name]*. In Wikipedia, The Free Encyclopedia. Retrieved from Wikipedia API on April 18, 2026.

---

## License

This dataset is licensed under **CC-BY-SA 4.0 (Creative Commons Attribution-Share Alike 4.0)**.

### License Details:
- **Attribution Required:** You must credit Wikipedia and the original authors
- **Share-Alike:** Any derivative works must use the same CC-BY-SA 4.0 license
- **You are free to:**
  - Share the dataset
  - Adapt and create derivative works
  - Use for commercial purposes
- **You must:**
  - Provide appropriate credit
  - Include a link to the license
  - Indicate if changes were made
  - Apply the same license to derivative works

**License Text:** https://creativecommons.org/licenses/by-sa/4.0/

---

## Dataset Specifications

- **Format:** Plain Text (.txt)
- **Encoding:** UTF-8
- **Total Size:** Approximately 25-30 MB (varies)
- **File Count:** 195 files
- **Average File Size:** ~150-200 KB per country

---

## How to Use

### 1. **Load and Read Files**
```python
import os

# Read a single country's data
with open('countries_data/Pakistan.txt', 'r', encoding='utf-8') as file:
    content = file.read()
    print(content)
```

### 2. **Process All Countries**
```python
import os

countries_dir = 'countries_data'

for filename in os.listdir(countries_dir):
    if filename.endswith('.txt'):
        filepath = os.path.join(countries_dir, filename)
        with open(filepath, 'r', encoding='utf-8') as file:
            content = file.read()
            # Process content...
```

### 3. **NLP / Text Analysis**
```python
from collections import Counter
import re

# Extract all text from all countries
texts = []
for filename in os.listdir('countries_data'):
    if filename.endswith('.txt'):
        with open(f'countries_data/{filename}', 'r', encoding='utf-8') as f:
            texts.append(f.read())

# Perform analysis (word frequency, sentiment, etc.)
all_text = ' '.join(texts)
words = re.findall(r'\w+', all_text.lower())
word_freq = Counter(words)
```

---

## Use Cases

- **NLP & Text Analysis:** Text preprocessing, sentiment analysis, topic modeling
- **Educational Research:** Learning about world countries, geography, politics
- **Machine Learning:** Training models on country-specific information
- **Data Science Projects:** Feature extraction, text mining
- **Information Retrieval:** Building search indexes for country information
- **Comparative Analysis:** Analyzing similarities/differences between countries

---

## Data Quality Notes

- **Extraction Date:** April 18, 2026
- **Completeness:** All 195 countries successfully extracted
- **Potential Issues:**
  - Some countries may have shorter or longer articles based on Wikipedia coverage
  - Content accuracy depends on Wikipedia's editorial standards
  - Names follow Wikipedia's official page titles

---

## Update Information

- **Last Updated:** April 18, 2026
- **Dataset Version:** 1.0

For the most current information, consider re-running the extraction from Wikipedia using the provided Python script.

---

## Acknowledgments

- **Wikipedia Community:** For maintaining comprehensive country information
- **Data Extraction:** Python `wikipediaapi` library
- **Contributor:** Muhammad Sudais Khalid

---

## Questions & Support

For issues or questions about the dataset:
1. Check individual country Wikipedia pages for source information
2. Refer to the extraction script (Assignement_01.py) for methodology
3. Review CC-BY-SA 4.0 license terms for usage rights

---

## Disclaimer

This dataset is a derivative work of Wikipedia content. Users must comply with CC-BY-SA 4.0 licensing requirements when using, sharing, or modifying this data. The dataset creators are not responsible for the accuracy or completeness of Wikipedia content.

---

**Happy analyzing! 🌍**
