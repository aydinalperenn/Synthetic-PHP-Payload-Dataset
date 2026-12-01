# Synthetic PHP Payload Dataset (PHP-1000)

A synthetic cybersecurity dataset containing 1,000 labeled PHP payloads (800 malicious and 200 benign) for machine learning-based malicious code detection, web shell detection research, and binary classification.

## Overview

The Synthetic PHP Payload Dataset (PHP-1000) is a synthetically generated and labeled cybersecurity dataset designed for the binary classification of malicious and benign PHP code snippets. The dataset aims to support research and development in machine learning, deep learning, natural language processing, source code analysis, and automated malicious code detection.

The dataset contains 1,000 PHP payload samples, including 800 malicious and 200 benign samples. Malicious samples represent various potentially harmful PHP code patterns, while benign samples represent legitimate PHP programming operations.

## Dataset Generation

As no suitable publicly available dataset of PHP code-injection payloads could be identified during the study, this dataset was synthetically generated using Claude Sonnet 4.6 (Anthropic) on April 23, 2026. The generation process focused on producing PHP code snippets representing both malicious and benign programming patterns.

The generated samples were organized into a structured CSV dataset containing PHP payloads and their corresponding binary class labels. The exact prompt used during the generation process was not retained.

The dataset does not contain real-world attack traffic, production application logs, or code collected from compromised systems. Due to its AI-generated nature, the dataset may contain repetitive patterns, generation biases, and limited representation of real-world cybersecurity scenarios. These limitations should be considered when interpreting experimental results and evaluating the generalizability of trained models.

## Dataset Characteristics

| Property | Description |
|---|---|
| File name | php_payloads_1000.csv |
| File format | CSV |
| Data generation | Synthetic (LLM-generated) |
| AI model | Claude Sonnet 4.6 |
| Model provider | Anthropic |
| Data generation date | April 23, 2026 |
| Programming language | PHP |
| Total samples | 1,000 |
| Malicious samples | 800 (80%) |
| Benign samples | 200 (20%) |
| Unique samples | 529 |
| Duplicate records | 471 |
| Number of columns | 2 |
| Number of classes | 2 |
| Missing values | 0 |
| Classification type | Binary classification |
| Learning paradigm | Supervised learning |
| Class distribution | Imbalanced (4:1) |
| Version | 1.0.0 |
| Release date | December 1, 2026 |
| License | CC BY 4.0 |

## Download

The complete dataset is available in CSV format:

[Download PHP-1000 Dataset](https://raw.githubusercontent.com/aydinalperenn/Synthetic-PHP-Payload-Dataset/main/php_payloads_1000.csv)

## Dataset Structure

The dataset consists of two columns:

- **payload:** A textual representation of a PHP code snippet.
- **label:** A binary integer representing the assigned class of the PHP payload.

## Class Labels

| Label | Class | Description |
|---|---|---|
| 0 | Benign | Legitimate or non-malicious PHP code patterns. |
| 1 | Malicious | Potentially harmful or malicious PHP code patterns. |

## Payload Characteristics

The malicious samples include patterns associated with command execution, dynamic code evaluation, code obfuscation, file operations, and web shell behavior.

The benign samples include legitimate PHP programming operations, input and output processing, database interactions, data serialization, and standard application functionality.

The length of the payloads ranges from 8 to 133 characters, with an average length of approximately 54.93 characters.

## Potential Applications

- Malicious PHP code detection
- Web shell detection research
- Machine learning-based cybersecurity
- Deep learning-based source code classification
- Natural language processing for source code
- Static code analysis
- Feature extraction and selection
- Classification algorithm benchmarking
- Imbalanced data classification research

## Limitations

This dataset was synthetically generated and does not represent a collection of real-world attack traffic or production application logs. Therefore, its ability to represent real-world threats is limited.

The dataset contains duplicate records and an imbalanced class distribution. Researchers are encouraged to consider duplicate removal, data leakage prevention, class imbalance handling, and appropriate evaluation metrics before training and evaluating classification models.

The assigned labels represent the intended classification of synthetic samples rather than independently verified runtime behavior.

Differences in payload length and recurring synthetic code patterns may introduce classification biases. Researchers should consider these potential biases when designing experiments and interpreting model performance.

To prevent data leakage, identical payloads should not appear in both training and test sets. Duplicate removal or grouped data splitting based on unique payloads is recommended.

## Disclaimer

This dataset is provided for academic research, educational purposes, and defensive cybersecurity applications. The PHP payloads should be treated as untrusted text and should not be executed in production or uncontrolled environments.

## License

This dataset is licensed under the Creative Commons Attribution 4.0 International (CC BY 4.0) License.

For more information, see the [LICENSE](LICENSE) file or visit https://creativecommons.org/licenses/by/4.0/.

## Citation

If you use this dataset in your research, please cite it as follows:

**APA (7th Edition)**

Aydın, A., Deveci, T. F., Işık, M., & Yalçınkaya, M. A. (2026). *Synthetic PHP Payload Dataset (PHP-1000)* (Version 1.0.0) [Data set]. GitHub. https://github.com/aydinalperenn/Synthetic-PHP-Payload-Dataset

Citation metadata is also available in the [CITATION.cff](CITATION.cff) file.

## Authors

- Alperen Aydın
- Tolga Fatih Deveci
- Murat Işık
- Mehmet Ali Yalçınkaya

**Affiliation:** Kırşehir Ahi Evran University, Kırşehir, Türkiye.
