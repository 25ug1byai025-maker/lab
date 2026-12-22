# 📊 Probability and Statistics for Machine Learning

### 1BMATAI301 | Statistical Analysis, Probability Distributions & Visualization

\<p align="center">
&#x20; \<strong>Academic Laboratory Project\</strong>\<br>
&#x20; Artificial Intelligence and Machine Learning | Semester III
\</p>

---

## 📌 1. Project Overview

This repository contains a collection of laboratory programs, interactive web applications, and Jupyter Notebook implementations developed as part of the **Probability and Statistics for Machine Learning** coursework.

The project focuses on understanding and implementing fundamental statistical concepts, probability distributions, mathematical computations, and data visualization techniques through practical programming exercises.

It includes interactive web-based applications for exploring discrete and continuous probability distributions, calculating statistical measures, solving probability problems, and visualizing distribution behaviour.

The repository also contains Jupyter Notebook exercises that provide practical exposure to statistical programming and mathematical problem-solving.

## 🎯 2. Project Objectives

- Understand the mathematical foundations of probability and statistics.
- Study discrete and continuous random variables.
- Implement probability distributions using JavaScript and Python.
- Calculate Probability Mass Functions (PMF) and Cumulative Distribution Functions (CDF).
- Compute statistical measures such as mean, variance, and standard deviation.
- Apply the Normal Distribution and Central Limit Theorem.
- Visualize probability distributions using interactive graphs.
- Solve practical statistical problems related to engineering and quality control.
- Develop programming and analytical skills relevant to Artificial Intelligence and Machine Learning.

## 🚀 3. Interactive Web Applications

The repository contains two major interactive HTML applications.

### A. Discrete Probability Distributions

**File:** `index1.html`

An interactive application for understanding and analysing discrete probability distributions.

**Implemented distributions:**

**1. Binomial Distribution**

Models the number of successes in a fixed number of independent trials.

Features:

- Input parameters: Number of trials (n), success probability (p), and number of successes (k).
- Probability Mass Function (PMF) calculation.
- Cumulative Distribution Function (CDF) calculation.
- Upper-tail probability calculation.
- Mean, variance, and standard deviation.
- Second moment and skewness.
- Interactive probability distribution graph.
- Reset and calculation functionality.

**2. Poisson Distribution**

Models the number of events occurring within a specified interval at a known average rate.

Features:

- Average event rate (λ) as an input parameter.
- Exact probability calculation.
- Cumulative probability calculation.
- Complementary probability calculation.
- Statistical measures.
- Distribution visualization.
- Comparison of distributions for different λ values.

**3. Geometric Distribution**

Models the number of independent trials required to achieve the first success.

Features:

- Input parameters: Success probability (p) and trial number (k).
- Exact probability calculation.
- Cumulative and upper-tail probabilities.
- Mean, variance, and standard deviation.
- Second moment and skewness.
- Comparison of probabilities across different attempts.

**Additional functionality:**

- Interactive navigation between distributions.
- Laboratory exercise section.
- Parameter validation.
- Graphical representation using HTML Canvas.

### B. Continuous Probability Distributions

**File:** `index2.html`

An interactive statistical analysis application designed to solve continuous probability problems and demonstrate engineering applications.

**Implemented modules:**

**1. Normal Distribution**

Provides an interactive probability solver using the mean (μ) and standard deviation (σ).

Features:

- Probability between two values.
- Probability below a specified value.
- Probability above a specified value.
- Probability outside a given interval.
- Z-score calculation.
- Normal CDF-based probability calculations.
- Step-by-step Z-table method.
- Interactive normal distribution curve.
- Visualization of probability regions.

**2. Exponential Distribution**

Models waiting times between consecutive events under a constant-rate Poisson process.

Features:

- Arrival rate (λ) input.
- Time interval-based probability calculations.
- Exponential probability density visualization.
- Cumulative probability calculations.
- Survival probability calculations.
- Mean and variance calculations.
- Conditional probability analysis.

**3. Manufacturing Quality Control**

Applies normal probability concepts to a manufacturing shaft-diameter problem.

Features:

- Target diameter and process mean inputs.
- Process variance and specification limits.
- Standard deviation calculation.
- Probability of measurements within acceptable limits.
- Probability of measurements outside specification limits.
- Expected defective percentage.
- Graphical visualization of acceptable and defective regions.

**4. Central Limit Theorem (CLT)**

An additional module demonstrating the Central Limit Theorem and its role in statistical analysis.

The application includes a dedicated CLT interface for exploring the concept of sampling distributions.

**Additional functionality:**

- Interactive dashboard.
- Multiple statistical analysis modules.
- Parameter-based calculations.
- Formula and Z-table methodology.
- Graphical probability representations.
- Responsive interface.

## 📐 4. Mathematical Concepts

The applications demonstrate important mathematical concepts used in probability and statistical analysis.

### Discrete Probability Distributions

**Binomial Distribution**

For (X \sim Binomial(n,p)):

- PMF: (P(X=k)=\binom{n}{k}p^k(1-p)^{n-k})
- Mean: (E[X]=np)
- Variance: (Var(X)=np(1-p))
- Standard deviation: (\sigma=\sqrt{np(1-p)})

**Poisson Distribution**

For (X \sim Poisson(\lambda)):

- PMF: (P(X=k)=\frac{e^{-\lambda}\lambda^k}{k!})
- Mean: (E[X]=\lambda)
- Variance: (Var(X)=\lambda)

**Geometric Distribution**

For the trial number on which the first success occurs:

- PMF: (P(X=k)=(1-p)^{k-1}p)
- Mean: (E[X]=\frac{1}{p})
- Variance: (Var(X)=\frac{1-p}{p^2})

### Continuous Probability Distributions

**Normal Distribution**

For (X \sim N(\mu,\sigma^2)):

- Standardization: (Z=\frac{X-\mu}{\sigma})
- Probability between two values:

  (P(a\leq X\leq b)=\Phi(z_b)-\Phi(z_a))

**Exponential Distribution**

For an exponential random variable with rate λ:

- PDF: (f(t)=\lambda e^{-\lambda t},\ t\geq0)
- CDF: (P(T\leq t)=1-e^{-\lambda t})
- Survival probability: (P(T>t)=e^{-\lambda t})
- Mean: (E[T]=\frac{1}{\lambda})
- Variance: (Var(T)=\frac{1}{\lambda^2})

**Central Limit Theorem**

For independent and identically distributed random variables with population mean μ and finite variance σ², the sampling distribution of the sample mean approaches a normal distribution as the sample size increases.

[
\bar X \approx N\left(\mu,\frac{\sigma^2}{n}\right)
]

## 🛠️ 5. Technologies Used

| Technology         | Purpose                                                |
| ------------------ | ------------------------------------------------------ |
| HTML5              | Structure of interactive web applications              |
| CSS3               | Styling, layouts, and responsive interfaces            |
| JavaScript         | Probability calculations and interactive functionality |
| Python             | Statistical programming and laboratory exercises       |
| Jupyter Notebook   | Execution of laboratory programs                       |
| HTML Canvas API    | Discrete distribution graphs                           |
| SVG                | Continuous probability visualizations                  |
| Git                | Version control                                        |
| GitHub             | Repository hosting and project management              |
| Visual Studio Code | Development environment                                |

## 📁 6. Repository Structure

The repository is organized into interactive applications, laboratory notebooks, and academic documentation.

```text
lab/
│
├── index1.html
│   └── Binomial, Poisson and Geometric Distributions
│
├── index2.html
│   └── Normal, Exponential, Quality Control and CLT
│
├── Lab_program_1.ipynb
├── Lab_Pgm_2.ipynb
|__ Lab_program_3.ipynb
├── Lab_Pgm_4.ipynb
├── Lab_Pgm_5.ipynb
├── Lab_Pgm_6.ipynb
|__ Lab_Pgm_7.ipynb
|__ Lab_Pgm_8.ipynb
|
│
├── Lab_Pgm_1_Exercise_Qs.ipynb
|
│
├── Untitled1.ipynb
├── Untitled5.ipynb
│
├── PROBABILITY AND STATISTICS FOR
│   MACHINE LEARNING.docx
│
└── README.md
```

### File Descriptions

| File                          | Description                                                              |
| ----------------------------- | ------------------------------------------------------------------------ |
| `index1.html`                 | Interactive discrete probability distribution application.               |
| `index2.html`                 | Interactive continuous probability and statistical analysis application. |
| `Lab_Pgm_1_Exercise_Qs.ipynb` | Laboratory exercise questions and notebook work.                         |
| `Lab_Pgm_2.ipynb`             | Laboratory programming notebook.                                         |
| `Lab_Pgm_4.ipynb`             | Laboratory programming notebook.                                         |
| `Lab_Pgm_5.ipynb`             | Laboratory programming notebook.                                         |
| `Lab_Pgm_6.ipynb`             | Laboratory programming notebook.                                         |
| `Lab_program_1.ipynb`         | Additional laboratory programming notebook.                              |
| `Lab_Pgm_7.ipynb`             | Laboratory programming notebook.                                         |
| `Lab_Pgm_8.ipynb`             | Laboratory programming notebook.                                         |
| `Lab_program_3.ipynb`         | Additional laboratory programming notebook.                              |
| `Untitled1.ipynb`             | Additional Jupyter Notebook.                                             |
| `Untitled5.ipynb`             | Additional Jupyter Notebook.                                             |
| `.docx` document              | Subject-related academic reference document.                             |
| `README.md`                   | Project overview and documentation.                                      |

## ▶️ 7. Installation and Execution

### Prerequisites

- Python 3.x (for Jupyter Notebook exercises).
- Jupyter Notebook or JupyterLab.
- A modern web browser.
- Visual Studio Code (recommended).
- Git (for cloning the repository).

### Step 1: Clone the Repository

```bash
git clone https://github.com/25ug1byai025-maker/lab.git
```

### Step 2: Navigate to the Project Directory

```bash
cd lab
```

### Step 3: Run the Interactive Web Applications

Open the project folder in Visual Studio Code.

Select the required HTML file:

- `index1.html` – Discrete Probability Distributions.
- `index2.html` – Continuous Probability Distributions.

Open the selected file in your browser.

You can also use the Live Server extension in Visual Studio Code.

### Step 4: Run Jupyter Notebook Programs

Launch Jupyter Notebook:

```bash
jupyter notebook
```

Open any required `.ipynb` file and execute the cells.

**Note:** The HTML applications can be opened directly in a modern browser. Python and Jupyter are required for the notebook exercises.

## 📚 8. Practical Applications

The project demonstrates how probability distributions can be applied to practical problems.

| Application            | Probability Model     | Practical Context             |
| ---------------------- | --------------------- | ----------------------------- |
| Success-count analysis | Binomial              | Product inspection            |
| Event-count analysis   | Poisson               | Monitoring and alert systems  |
| First-success analysis | Geometric             | Repeated attempts             |
| Measurement analysis   | Normal                | Manufacturing processes       |
| Waiting-time analysis  | Exponential           | Event arrival intervals       |
| Sampling distribution  | Central Limit Theorem | Statistical inference         |
| Defect analysis        | Normal Distribution   | Manufacturing quality control |

## 🎓 9. Learning Outcomes

Through these laboratory exercises and interactive applications, the project provides practical experience in:

- Understanding probability distributions and random variables.
- Implementing mathematical formulas through programming.
- Performing statistical calculations using Python and JavaScript.
- Analysing discrete and continuous probability models.
- Understanding the relationship between probability and statistical inference.
- Applying the Central Limit Theorem.
- Developing interactive statistical applications.
- Visualizing and interpreting mathematical results.
- Applying statistical techniques to engineering and machine learning problems.

## 🔮 10. Future Enhancements

Potential improvements to the project include:

- Adding more probability distributions.
- Expanding statistical analysis capabilities.
- Introducing additional interactive visualizations.
- Adding more real-world engineering case studies.
- Improving the Central Limit Theorem module.
- Providing downloadable statistical reports.
- Adding more detailed mathematical explanations.
- Improving accessibility and responsive design.

## 🏫 11. Academic Information

| Particular     | Details                                                   |
| -------------- | --------------------------------------------------------- |
| Subject        | Probability and Statistics for Machine Learning           |
| Subject Code   | 1BMATAI301                                                |
| Department     | Artificial Intelligence and Machine Learning              |
| Semester       | III                                                       |
| Project Type   | Undergraduate Laboratory Project                          |
| Implementation | Interactive Web Applications and Jupyter Notebooks        |
| Repository     | [GitHub – lab](https://github.com/25ug1byai025-maker/lab) |

---

\<p align="center">   \<strong>Developed as part of the Academic Laboratory Coursework\</strong>   \<br>\<br>   \<em>Learning through mathematical implementation, statistical analysis, programming, and interactive visualization.\</em> \</p>
