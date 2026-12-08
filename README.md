# Quantitative Developer Roadmap

A six-month, reading-first programme for a computer science and data science graduate moving into quantitative development.

## Study format
- Suggested pace: 12–15 hours weekly.
- One notebook per month, with reading, worked examples, coding tasks, review questions and a monthly project.
- Use Python/Jupyter for research and numerical experiments. Use a C++ compiler and CMake for systems exercises from Month 2 onward.
- Keep a research log: assumptions, equations, implementation choices, tests, results and limitations.

## Curriculum

| Month | Focus | Main deliverable |
|---|---|---|
| 1 | Probability, statistics and calculus refresh | Distribution and risk simulation notebook |
| 2 | Modern C++ and numerical computing | Tested C++ numerical toolkit |
| 3 | Financial markets, derivatives and pricing | Derivatives pricing library |
| 4 | Stochastic processes and Monte Carlo | Monte Carlo pricing engine |
| 5 | Time-series, portfolios and market microstructure | Backtester and order-book simulator |
| 6 | Trading systems and performance engineering | Integrated research-to-execution prototype |

## Prior knowledge and scope
The learner has prior study in linear algebra, elementary statistics, numerical computation, algorithms, systems programming, operations research, AI and data science. Therefore this roadmap does not repeat introductory programming, SQL, databases, generic machine learning or general accounting. Refresh relevant mathematics as needed, then apply it to finance.

This is a quant developer pathway, not a promise of job readiness in six months. Research-heavy quant roles may require deeper probability, measure theory, optimisation and domain experience. HFT roles may require substantially more C++, networking and operating-systems depth.

## Free reading list
- Harvard, *Introduction to Probability*: https://probabilitybook.net/
- MIT 18.05, *Introduction to Probability and Statistics*: https://ocw.mit.edu/courses/18-05-introduction-to-probability-and-statistics-spring-2022/
- R. Pruim, *Engineering Statistics*: https://rpruim.github.io/Engineering-Statistics/
- LearnCpp: https://www.learncpp.com/
- cppreference: https://www.cppreference.com/
- MIT 18.642, *Topics in Mathematics with Applications in Finance*: https://ocw.mit.edu/courses/18-642-topics-in-mathematics-with-applications-in-finance-fall-2024/
- MIT 15.450, *Analytics of Finance*: https://ocw.mit.edu/courses/15-450-analytics-of-finance-fall-2010/
- Stanford, Boyd & Vandenberghe, *Convex Optimization*: https://web.stanford.edu/~boyd/cvxbook/
- C++ Core Guidelines: https://isocpp.github.io/CppCoreGuidelines/CppCoreGuidelines
- Beej's Guide to Network Programming: https://beej.us/guide/bgnet/
- QuantLib: https://github.com/lballabio/QuantLib

Read the relevant chapters/notes rather than trying to consume every page of every resource. Course pages may include videos; videos are not required for this programme.

## Notebook conventions
- Cells marked **TODO** are exercises. Write your own implementation before consulting references.
- Some cells use synthetic data. Do not interpret simulated results as evidence of a profitable real-world strategy.
- Install only the libraries needed for the relevant month. Core Python dependencies: numpy, pandas, scipy, matplotlib, statsmodels, pytest.
- Month 2 and Month 6 require a local C++ compiler. C++ snippets are provided as source-writing exercises, not Python cells.

## Suggested weekly routine
1. Read the assigned notes/textbook sections.
2. Derive key equations by hand.
3. Complete the notebook exercises.
4. Write tests and check edge cases.
5. Finish the monthly project and explain its assumptions.

## Completion standard
A month is complete when the learner can explain the core concepts without copying definitions, implement the practical tasks, test their code, and describe limitations. A passing MCQ score alone is not sufficient.
