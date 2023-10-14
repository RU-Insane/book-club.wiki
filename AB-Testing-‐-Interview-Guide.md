| **Name**       | **Email**            | **GitHub**                        |
| --------------- | -------------------- | --------------------------------- |
| Ayush Oturkar  | ayushoturkar@gmail.com | [Ayush Oturkar](https://github.com/ayush1695) |


- [A/B Testing: An Overview](#ab-testing-an-overview)
  - [Why A/B Testing is Used?](#why-ab-testing-is-used)
  - [Example 1: Designing an A/B Test](#example-1-designing-an-ab-test)
    - [Step 1: Clarifying Questions](#step-1-clarifying-questions)
    - [Step 2: Define Key Metrics](#step-2-define-key-metrics)
    - [Step 3: Define Hypothesis](#step-3-define-hypothesis)
    - [Step 4: Randomization Unit](#step-4-randomization-unit)
    - [Step 5: Define Statistical Parameters](#step-5-define-statistical-parameters)
    - [Step 6: Sample Size and Power Analysis](#step-6-sample-size-and-power-analysis)
    - [Step 7: Define Experimentation Time](#step-7-define-experimentation-time)
    - [Step 8: Statistical Test](#step-8-statistical-test)
    - [Outcome](#outcome)
  - [A/B Testing for Email Campaign Effectiveness](#ab-testing-for-email-campaign-effectiveness)
    - [Step 1: Clarifying Questions](#step-1-clarifying-questions-1)
    - [Step 2: Define Key Metrics](#step-2-define-key-metrics-1)
    - [Step 3: Define Hypothesis](#step-3-define-hypothesis-1)
    - [Step 4: Randomization Unit](#step-4-randomization-unit-1)
    - [Step 5: Define Statistical Parameters](#step-5-define-statistical-parameters-1)
    - [Step 6: Sample Size and Power Analysis](#step-6-sample-size-and-power-analysis-1)
    - [Step 7: Experimentation Time](#step-7-experimentation-time)
    - [Step 8: Statistical Test](#step-8-statistical-test-1)
    - [Outcome](#outcome-1)
  - [Common Errors in Interpreting A/B Results](#common-errors-in-interpreting-ab-results)
  - [References](#references)


***

# A/B Testing: An Overview

A/B testing, also known as split testing, is a method used to evaluate the effectiveness of changes or variations to a particular feature or algorithm. It involves comparing two groups:

- **A (Test/Treatment Group):** This group experiences the change, such as a modified feature or algorithm.
- **B (Control Group):** This group remains unchanged and serves as a baseline for comparison.

A/B testing is widely used in various industries, including e-commerce, to make data-driven decisions and determine whether a change has a statistically significant and practically meaningful impact.


***

## Why A/B Testing is Used?

A/B testing is employed to:

1. **Test Hypotheses:** It allows you to test whether a specific change (A) results in a statistically significant improvement compared to the current state (B).

2. **Statistical Testing:** By conducting rigorous statistical tests, you can determine whether the hypothesis holds true or not.

3. **Consider External Factors:** A/B testing considers external factors, biases, and seasonality to ensure that observed results are accurate and not influenced by confounding variables.


***

## Example 1: Designing an A/B Test

Let's consider a simple problem: testing a newly developed feature or algorithm on an e-commerce homepage. Here's a step-by-step approach:

### Step 1: Clarifying Questions

- Who is the audience for this test?
- What is the existing feature and customer journey?
- What is different in the new feature or algorithm?

### Step 2: Define Key Metrics

- Daily Active Users (DAU), Weekly Active Users (WAU), or Monthly Active Users (MAU) could be potential metrics.
- For this example, we'll use DAU as our primary metric.

### Step 3: Define Hypothesis

- Null Hypothesis (Ho): The new feature doesn't improve the DAU.
- Alternative Hypothesis (H1): The new feature will improve the DAU.

### Step 4: Randomization Unit

- Define the participants in the study.
- Clarify whether the test will cover the entire user base or specific regions/states.

### Step 5: Define Statistical Parameters

- Power (e.g., 0.8): The probability to correctly reject the null hypothesis, minimizing Type II errors.
- Statistical Significance Level (alpha, e.g., 0.05): A p-value from the test below alpha rejects the Ho in favor of H1.
- Minimum Detectable Effect (MDE): A measure of practical significance, typically close to 2%.

### Step 6: Sample Size and Power Analysis

- Calculate the required sample size using the appropriate formula.

### Step 7: Define Experimentation Time

- Choose a time frame that captures any seasonality and external factors, often around 2 weeks for reliable results.

### Step 8: Statistical Test

- Select the appropriate statistical test (e.g., two-sided t-test).

### Outcome

- If the test is statistically significant, the alternative hypothesis (H1) is supported.
- Consider external factors (e.g., holidays, promotions) for a comprehensive interpretation.
- Evaluate practical significance by comparing the Minimum Detectable Effect (MDE) and the monetary value.

This structured approach to A/B testing ensures that decisions are data-driven and provide meaningful insights into the efficacy of new features or algorithms.


***

## A/B Testing for Email Campaign Effectiveness

In this scenario, we want to determine which email campaign, if any, is effective in persuading patients to choose a non-hospital service center over a hospital service center for knee surgery. We also consider a third case where no email is sent to insurance-enrolled customers.

### Step 1: Clarifying Questions

- **Type of Email Campaigns:** Define the types of email campaigns and how they differ.
- **Stakeholders:** Identify the key individuals interested in measuring this, such as the Campaign Manager, CFO, or CEO.
- **Current User Journey:** Understand the current user journey to provide context.

### Step 2: Define Key Metrics

We'll define the following key metrics to track:

- **Number of Users:** The total number of patients in the study.
- **Fraction of People Visiting Non-Hospital Service Center (Frac):** The percentage of patients who choose a non-hospital service center.
- **Average Revenue per Patient:** The revenue generated from each patient.

### Step 3: Define Hypothesis

We will implement a paired chi-squared test to assess the effectiveness of each email campaign. The hypotheses for both email campaigns are:

**Email Campaign 1:**

- Null Hypothesis (Ho): The fraction (Frac) for Email Campaign 1 is smaller than for the "No Email Campaign."
- Alternative Hypothesis (H1): The fraction (Frac) for Email Campaign 1 is greater than for the "No Email Campaign."

**Email Campaign 2:**

- Null Hypothesis (Ho): The fraction (Frac) for Email Campaign 2 is smaller than for the "No Email Campaign."
- Alternative Hypothesis (H1): The fraction (Frac) for Email Campaign 2 is greater than for the "No Email Campaign."

### Step 4: Randomization Unit

Define the participants in the study. Consider whether the study will cover the entire USA or specific states.

### Step 5: Define Statistical Parameters

- **Power (e.g., 0.8):** The probability of correctly rejecting the null hypothesis, minimizing Type II errors.
- **Statistical Significance Level (alpha, e.g., 0.05):** A p-value from the test below alpha rejects the Ho in favor of H1.
- **Minimum Detectable Effect (MDE):** A measure of practical significance, generally close to 2%.

### Step 6: Sample Size and Power Analysis

Calculate the required sample size using the appropriate formula. Refer to relevant literature for sample size calculations.

### Step 7: Experimentation Time

Select an appropriate time frame for the experiment, capturing potential seasonality and external factors. A common practice is a 2-week period for rolling out the experiment.

### Step 8: Statistical Test

Select the appropriate statistical test for your data. In this case, consider a two-sided t-test.

### Outcome

- If the test is statistically significant, the alternative hypothesis (H1) is supported.
- Take into account external factors such as holidays and external promotions.

**Practical Significance Factors**

Consider the Minimum Detectable Effect (MDE) and monetary value to evaluate practical significance.

This structured approach to A/B testing will help you determine which email campaign, if any, is effective and provide meaningful insights for decision-making.


***

## Common Errors in Interpreting A/B Results

1. **Misinterpretation of Statistical Results:**
   - The most common mistake is not having enough users in the test to detect a significant change — not enough Statistical Power.
   - Continuously monitoring p-values can result in bias and misunderstanding the significance. It is recommended to evaluate p-values only after a pre-agreed experiment duration.
   - Looking at multiple metrics (other than OEC and guardrail metrics) introduces bias.

2. **Sample Ratio Mismatch:**
   - If the test is designed to have a 1:1 ratio of randomized units (equal sample size for treatment and control), deviating from the actual ratio of randomized units in an experiment results in inaccurate results.

3. **Analysis by Segments Impacted by Treatment:**
   - Consider a long-term experiment where users may shift between segments. Just looking at one segment for results may be misleading.


***

## References

- [Udacity - A/B Testing](https://www.udacity.com/course/ab-testing--ud257)
- [Datainterview.com](https://www.datainterview.com)
