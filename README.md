# Learning PySpark

A hands-on collection of Jupyter notebooks for learning Apache Spark with Python. Start by reading and inspecting a CSV, then clean and aggregate DataFrames, and finish by training, evaluating, and saving a regression model with Spark ML.

## Run the notebooks locally

1. Install `uv`, Python 3.12, and a JDK supported by Spark 4.3 (Java 17, 21, or 25). Check that `java -version` works in your terminal. [Spark setup documentation](https://spark.apache.org/docs/4.3.0/)
2. From the repository root, install the locked dependencies into `.venv`.

   ```bash
   uv sync --locked
   ```

3. Open the repository in VS Code with the Jupyter extension and select the Python interpreter from `.venv` as the notebook kernel.
4. Replace the machine-specific absolute paths with paths to your checkout, then run each notebook from top to bottom. In the filters and aggregations notebook, point the CSV reader at the `BookImputed.csv` directory so it works after the imputation notebook regenerates the Spark output files.

## Learning path

| Notebook | What you'll practice |
| --- | --- |
| [1. Getting started](src/bigdatapyspark/pysparknb.ipynb) | Start a Spark session, read a CSV, display rows, and inspect the schema. |
| [2. DataFrame operations](src/bigdatapyspark/pysparknb2.ipynb) | Infer types, select columns, summarize data, and add, rename, or drop columns. |
| [3. Missing data](src/bigdatapyspark/pysparknb3.ipynb) | Drop or fill nulls, impute numeric values with the median, and write a CSV dataset. |
| [4. Filters and aggregations](src/bigdatapyspark/pysparknb4.ipynb) | Filter rows, group records, and calculate sums, means, and counts. |
| [5. Machine learning](src/bigdatapyspark/pysparkML.ipynb) | Predict salaries and restaurant tips with linear regression. Index categorical features, assemble feature vectors, split data into training and test sets, evaluate predictions, and reload a fitted model. |

## Practice datasets

- [Book1.csv](Book1.csv) has sample employee records for DataFrame and missing-data exercises. The missing-data notebook writes the results to `BookImputed.csv/`.
- [AggregateBook.csv](AggregateBook.csv) has employee salaries and departments for grouped aggregations.
- [MLBook.csv](MLBook.csv) has age, experience, and salary for the first regression example.
- [tips.csv](src/bigdatapyspark/tips.csv) has restaurant bills, party sizes, and tips for the second regression example. The notebook downloads it from the [Seaborn sample data repository](https://github.com/mwaskom/seaborn-data/blob/master/tips.csv).
