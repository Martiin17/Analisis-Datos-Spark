# E-commerce Data Analysis with PySpark

Distributed analysis of an e-commerce dataset (customers, categories, inventory logs, orders, order items, products and reviews) using the **PySpark RDD API**.

## Questions answered

1. Which state accumulates the most discounts, in total and on average?
2. Most common postal codes for refunded orders, and the most frequent customer name there
3. Active customers and marketing consent by payment type and customer segment
4. Heaviest brands in stock among products described as "stuff"
5. Share of products with stock at least 20% above their brand average
6. Orders containing none of the 10 best-selling products
7. Countries with the highest average of inactive users
8. Names with the most helpful votes in those countries

## Some findings

- About **40%** of products have stock at least 20% above their brand average.
- About **90%** of customers are active and **70%** gave marketing consent.
- 3M, Adidas and Hasbro lead stock weight among "stuff" products.

## Stack

Python · PySpark (RDD) · Google Colab

## Run it

Open `Analisis-Spark/Analisis.ipynb` in Google Colab. The dataset link is in `Analisis-Spark/data.txt`.

*Academic project, FIUBA.*
