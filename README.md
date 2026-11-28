<div align="center">

# 🔗 Basic Canonical Correlation Analysis (CCA) in R
**Practicum Documentation — Applied Multivariate Analysis (Analisis Peubah Ganda)**

[![R](https://img.shields.io/badge/Language-R_4.x-276DC3?style=for-the-badge&logo=r&logoColor=white)](https://www.r-project.org/)
[![RStudio](https://img.shields.io/badge/IDE-RStudio-75AADB?style=for-the-badge&logo=rstudio&logoColor=white)](https://posit.co/)
[![Institution](https://img.shields.io/badge/Institution-Politeknik_Statistika_STIS-003366?style=for-the-badge)](https://stis.ac.id/)
[![Live Demo](https://img.shields.io/badge/RPubs-Praktikum_12_APG-8A2BE2?style=for-the-badge)](https://rpubs.com/Huda12/praktikum12apg)

---

**Compiled by:** **Qorinul Huda**  
*Lecturer Practicum Assistant (Asisten Praktikum Dosen)*  
**Politeknik Statistika STIS 2022 - 2023, Jakarta**

</div>

---

## 📌 Overview

This repository contains the practicum documentation, R scripts, and reproducible analytical workflow for **Basic Canonical Correlation Analysis (CCA)** under the **Applied Multivariate Analysis (*Analisis Peubah Ganda*)** course at **Politeknik Statistika STIS, Jakarta**.

Canonical Correlation Analysis examines linear relationships between **two sets of multivariate variables** ($\mathbf{X} \in \mathbb{R}^p$ and $\mathbf{Y} \in \mathbb{R}^q$) simultaneously by finding pairs of linear combinations—called **canonical variates** ($U_k = \mathbf{a}_k'\mathbf{X}$ and $V_k = \mathbf{b}_k'\mathbf{Y}$)—that maximize the correlation between the two sets while remaining orthogonal to previous canonical variate pairs.

> 🔗 **Live Practicum Demo & Rendered Report:**  
> Access the complete practicum module on RPubs: **[Praktikum 12 APG — Basic Canonical Correlation Analysis](https://rpubs.com/Huda12/praktikum12apg)**

---

## 🎯 Learning Objectives

By completing this practicum module, students and researchers will be able to:

1. **Partition Multivariate Variable Sets:** Structure datasets into two conceptual indicator blocks ($\mathbf{X}$ and $\mathbf{Y}$) and inspect within-set and between-set correlation structures.
2. **Formulate Canonical Variates:** Derive canonical weights/loadings and canonical correlations ($r_c$) using covariance/correlation blocks ($\mathbf{\Sigma}_{11}, \mathbf{\Sigma}_{22}, \mathbf{\Sigma}_{12}$).
3. **Test Statistical Significance:** Evaluate canonical dimensions sequentially using **Wilks’ Lambda**, **Pillai’s Trace**, **Hotelling-Lawley Trace**, and **Roy’s Largest Root** tests.
4. **Assess Redundancy & Shared Variance:** Compute canonical loadings, cross-loadings, variance extracted, and redundancy indices to measure how well one variable set predicts the other.
5. **Visualize Canonical Relationships:** Plot canonical variate scores and scatter/biplot diagrams to interpret cross-set associations.

---

