# 2026-06-16-R-basic

ELIXIR-EE training course on R and RStudio basic usage. Targeted to learners who have no or very little prior experience with R and RStudio.

Repository: https://github.com/ELIXIREstonia/2026-06-16-R-basic

The main instructional materials are the R Markdown documents in this repository:

- `R-basic-warmup.Rmd` — warm-up material for complete beginners
- `R-basic.Rmd` — learner-facing workshop material
- `R-basic-key.Rmd` — answer key with solutions

## Getting started

Open the repository folder as an RStudio project:

1. Select **File > New Project > Existing Directory**.
2. Choose the downloaded or cloned `2026-06-16-R-basic` folder.
3. Open `R-basic-warmup.Rmd` or `R-basic.Rmd`.

Using a project keeps relative paths such as `data/Islander_data.csv` working
consistently.

R Markdown allows code, explanation, and documentation to be kept in the same
document. You can render the learner document from R with:

```r
# render learner material
rmarkdown::render("R-basic.Rmd")
```

Data files used in the examples are located in the `data/` folder. Current files included:

- `data/Islander_data.csv`
- `data/Islander_data.tsv`
- `data/Islander_data.xlsx`

Learning outcomes for the training:

1.  **Understanding Basic R Data Structures**:

    -   Learners will be able to distinguish between primary R data structures, namely vectors, matrices, data frames, and lists.

    -   They will practice initializing and inspecting these structures using basic R functions.

2.  **Data Transformation with Tidyverse**:

    -   Participants will practice using the **`%>%`** pipe operator to chain together functions for data manipulation.

    -   They will understand and be able to apply essential tidyverse functions like **`select`**, **`rename`**, **`filter`**, **`mutate`**, **`group_by`**, **`summarize`**, and **`arrange`** to transform and analyze datasets.
    -   They will be introduced to reshaping data with **`pivot_wider`** and **`pivot_longer`**.

3.  **Data Categorization and Conditional Operations**:

    -   Trainees will be equipped to generate new variables in a dataset based on conditional logic, such as categorizing numerical data into distinct groups.

4.  **Application of Data Manipulation Techniques**:

    -   By the end of the session, participants will have applied the introduced concepts to the provided memory-test dataset. They will practice grouping data, computing summary statistics, and creating columns based on specified criteria.

### Course materials (at a glance)

- Authors / date: Priit Adler & Nurlan Kerimov (2026-06-16).
- How to read data: `readr::read_csv()`, `readr::read_tsv()`, and `readxl::read_excel()` (examples shown in `R-basic.Rmd`).
- Tidyverse overview and common verbs taught: `%>%` (pipe), `filter()`, `mutate()`, `select()`, `rename()`, `arrange()`, `group_by()`, and `summarize()`.
- Conditional operations and new columns: `case_when()` examples for creating categories (age groups, etc.).
- Reshaping data: `tidyr::pivot_longer()` and `tidyr::pivot_wider()` using the same example dataset as the other tidyverse demonstrations.
- Practical dataset used in exercises: the "Memory Test on Drugged Islanders" dataset (Kaggle). Exercises include grouping, summarizing, dosage and age-group analyses, and comparing groups (happy/sad priming).

### Next step

The follow-up course on creating visualisations with R and ggplot2 takes place on June 17, 2026:
https://github.com/ELIXIREstonia/2026-06-17-R-visualisation

---

License: see `LICENSE`.
