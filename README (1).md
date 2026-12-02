# PySpark Lab: Shopping Basket Analysis

This lab starts Apache Spark locally in a Jupyter notebook and counts how often each shopping basket appears in three sample transactions. The sample data is included in the notebook.

## Requirements

* Python and a Jupyter kernel
* Java Development Kit (JDK) 21
* PySpark 4.3.0 and findspark 2.0.1
* VS Code with the Microsoft Python and Jupyter extensions

## Environment setup

1. Open PowerShell in VS Code and install the Python packages in the environment you will use for the notebook.

   ```powershell
   python -m pip install pyspark==4.3.0 findspark==2.0.1 ipykernel
   ```

2. Open `pyspark_lab.ipynb`. In the kernel picker at the top right, select the Python environment where you installed the packages. The lab used Anaconda's `base` environment.
3. In the first code cell, set `JAVA_HOME` to your JDK folder. Choose the folder that contains `bin`.

   ```python
   os.environ["JAVA_HOME"] = r"C:\path\to\your\jdk"
   ```

## Run the notebook

1. Run the setup cell to initialize `findspark`, create a local `SparkContext`, and sum the numbers 1, 2, and 3 using an RDD.
2. Run the shopping basket cell. It sorts the items in each basket, assigns each basket a count of one with `map()`, and adds counts for matching baskets with `reduceByKey()`.

## Expected results

```text
Spark version: 4.3.0
Test result: 6
[(('bread', 'eggs'), 1), (('bread', 'milk'), 2)]
```

Bread and milk is the most frequent basket, appearing in two of the three transactions. Sorting the items ensures that bread and milk counts as the same basket in either order.

## Environment setup discussion

`JAVA_HOME` tells Spark where to find the Java installation it uses to start the JVM. An incorrect path or a missing Java installation can cause a Java gateway startup error. `findspark.init()` helps Python locate PySpark when Spark is installed outside Python's import path. If PySpark is unavailable to the selected kernel, importing it can raise `ModuleNotFoundError`.

If the notebook reports a missing module, check that its kernel matches the environment where the packages were installed.
