# Improving the Economy Passenger Experience

**Course:** I310D – Introduction to Human-Centered Data Science  
**Group:** iSchool  
**Members:** Evan, Aryan, and Ipek

## Research Question

Can airline service ratings predict overall satisfaction among standard economy passengers?

Our intended audience is an airline’s customer experience team. Our goal is to identify services worth investigating and testing for improvements.

## Dataset

We used the Airline Passenger Satisfaction dataset from Kaggle:

https://www.kaggle.com/datasets/teejmahal20/airline-passenger-satisfaction

The dataset includes passenger service ratings and satisfaction labels. We filtered the provided training and test files to standard economy passengers, excluding Business and Eco Plus.

- Training passengers: 46,745
- Test passengers: 11,564
- Target categories: satisfied and neutral or dissatisfied

The original dataset belongs to its respective creators. See the source page for its license and usage terms.

## Repository Files

- `I310D_iSchool_Project.ipynb`: Python notebook containing data preparation, graphs, model training, evaluation, and interpretation.
- `train.csv`: Original training dataset.
- `test.csv`: Original test dataset.
- `requirements.txt`: Python libraries needed to run the analysis.

## Methods

We checked for missing values and exact duplicate rows, compared average service ratings across satisfaction groups, and trained decision tree classifiers using 11 service ratings.

There were no missing values in the selected predictors or satisfaction labels. Records with missing arrival delays were retained because arrival delay was not used as a predictor.

We compared maximum tree depths of 5 and 10, with `random_state=42`. Both models used the same training and test datasets. Our baseline always predicted the most common training category: neutral or dissatisfied.

## Results

| Test-set measure | Depth 5 | Depth 10 |
|---|---:|---:|
| Accuracy | 91.5% | 92.2% |
| Satisfied precision | 81% | 88% |
| Satisfied recall | 74% | 69% |
| Satisfied F1-score | 0.77 | 0.77 |

Baseline test accuracy was 80.6%.

We favored depth 5 because it was simpler and identified a larger proportion of satisfied passengers, while achieving accuracy close to depth 10. This was an exploratory comparison, not proof that depth 5 is optimal.

Wi-Fi accounted for approximately 95% of the depth-5 tree’s feature importance. This describes the model’s use of the ratings, not the causal effect of improving Wi-Fi.

## Recommendation and Limitations

We recommend investigating Wi-Fi improvements through a small pilot informed by passenger feedback. The pilot should include passengers with different needs and assess potential costs and access barriers.

Our findings show associations rather than causation. Results may not generalize beyond this dataset, and we have not evaluated performance across demographic groups.

Because we compared depths using the same test set, a future model-selection process should use validation within the training data and reserve an untouched test set for final evaluation.

## How to Run

### Google Colab

1. Download the notebook, `train.csv`, and `test.csv` from this repository.
2. Open Google Colab: https://colab.research.google.com/
3. Upload and open `I310D_iSchool_Project.ipynb`.
4. Upload both CSV files using Colab’s Files sidebar.
5. Select **Runtime → Run all**.

The CSV files may need to be uploaded again when starting a new Colab session.

### Local JupyterLab

1. Download or clone this repository.
2. Install the analysis libraries and JupyterLab:

   ```bash
   pip install -r requirements.txt jupyterlab
   ```

3. Start JupyterLab from the repository folder:

   ```bash
   jupyter lab
   ```

4. Open the notebook and run all cells from top to bottom.

Keep the notebook and both CSV files in the same folder.

## Tools

- Python
- pandas
- Matplotlib
- scikit-learn
- Google Colab / JupyterLab
