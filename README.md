# RSM8413-Census Canada: clustering and segmentation contest

Rotman School of Management · Machine Learning Analytics · Group Assignment 4

A discount grocer wants to open a warehouse store. We use the 2021 census to study neighbourhoods and, later, predict each test area's median household income.

## Assignment parts

| Part | Work | Team member | Status |
| --- | --- | --- | --- |
| Executive summary | Summarize the main findings after the models are ready | Vaibhav | Open |
| One (a) | Clean the data and explain which variables to use | Vaibhav | Ready |
| One (b) | Show correlations and selected scatter plots | Vaibhav | Ready |
| One (c) | Choose the number of k-means clusters | Rosie | Open |
| One (d) | Describe and compare the clusters | Rosie | Open |
| One (e) | Compare BIRCH with k-means using the same number of clusters | Kunbo | Open |
| Two (f) | Build clusters with income left out | Yuanyuan | Open |
| Two (g) | Train and validate models that use the clusters to predict income | Shared | Open |
| Two (h) | Compare the best models and choose one | Emma | Open |
| Final predictions | Write the 855 estimates in test-row order | Part Two team | Open |

## Project files

| Folder | Contents | Add files |
| --- | --- | --- |
| [data](data/) | Original training and test CSVs and the two cleaned copies | [Upload data](https://github.com/vaibhavverma463/RSM8413-Census-Canada-clustering-and-segmentation-contest/upload/main/data) |
| [notebooks](notebooks/) | [Shared Jupyter notebook](notebooks/Census_Clustering.ipynb) with all parts in assignment order | [Upload notebook](https://github.com/vaibhavverma463/RSM8413-Census-Canada-clustering-and-segmentation-contest/upload/main/notebooks) |
| [report](report/) | [Editable report](report/Census_Report_Draft.docx), [PDF draft](report/Census_Report_Draft.pdf), [contribution statement](report/Contribution_Statement.pdf) and [AI appendix](report/AI_Appendix.pdf) | [Upload report files](https://github.com/vaibhavverma463/RSM8413-Census-Canada-clustering-and-segmentation-contest/upload/main/report) |
| [predictions](predictions/) | [Format for the final predictions file](predictions/README.md) | [Upload predictions](https://github.com/vaibhavverma463/RSM8413-Census-Canada-clustering-and-segmentation-contest/upload/main/predictions) |

## Run the notebook

1. Open `notebooks/Census_Clustering.ipynb` in Jupyter with Python 3, pandas, NumPy and Matplotlib.
2. Select **Restart Kernel and Run All Cells**. The completed cells read the two original CSV files, create the clean copies and show the tables and charts.
3. For Quercus, the same notebook also runs with both original CSV files in the notebook's folder.

The income analysis uses 5,245 training tracts with known income. All 855 test tracts stay in the original order.

## Final team submission

One person submits the final report PDF (at most 10 pages plus appendices), one notebook, the predictions text file, the contribution statement and the AI appendix on Quercus by Sunday, December 13 at 11:59 p.m. Toronto time. [Assignment instructions on Quercus](https://q.utoronto.ca/courses/472591/files/45374583)
