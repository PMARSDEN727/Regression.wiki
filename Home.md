Welcome to the Regression wiki!
---
title: "Homework 2"
author: "Patrick Marsden"
date: "February 23, 2017"
output:
  word_document: default
  pdf_document: default
---
```{r}
library(latex2exp)
library(ggplot2)
library(dplyr)
```
###2.4  
```{r}
#2.4
GPA <- read.table('file:///C:/Users/John/Documents/MY DOCUMENTS/school/GPA.txt', header = T)
#head(GPA)

#inorder write col names to the file and get rid of row names 

#CODE COMMENTED OUT IN ORDER TO STOP REDUNDENT COL NAMES

#names(GPA) <- c("GPA", "ACT")
#write.table(GPA, 'file:///C:/Users/John/Documents/MY DOCUMENTS/school/GPA.txt', sep = "\t",
#            row.names = F)
#GPA <- read.table('file:///C:/Users/John/Documents/MY DOCUMENTS/school/GPA.txt', header = T)
head(GPA)
```
**a.**  
```{r}
##a.
my.reg <- lm(GPA ~ ACT, data = GPA)
confint(my.reg, level = 0.99)
```
The 99% CI for $\beta_{1}$ is (0.00539, 0.07227)  
The interval does not include 0  
If the interval contained zero, that would be strong evidence that there is not a relationship between ATC scores and GPA  
  
**b.**
```{r}
summary(my.reg)
```
**TEST:**  
$H_0 : \beta_1 = 0$  
$H_a : \beta_1 \neq 0$  
$\alpha = 0.10$  

**Decision Rule:**  
Reject $H_0$ if p-val < $\alpha$  
Fail to reject $H_0$ if p-val > $\alpha$  

**Test Stat:**  
t = 3.04  

**Results:**  
Reject $H_0$ based on p-val < $\alpha$  
There is a statistacally significant relationship between ATC scores and freshman GPA's  

**c.**  
**p-val = 0.00292**  

###2.6  
```{r}

#frieght <-read.table("file:///C:/Users/John/Documents/MY DOCUMENTS/school/airfrieght.txt")
#names(frieght) <- c("Broken Ampules", "Transfers")
#write.table(frieght, "file:///C:/Users/John/Documents/MY DOCUMENTS/school/airfrieght.txt", 
#            sep = "\t", row.names = F)

frieght <-read.table("file:///C:/Users/John/Documents/MY DOCUMENTS/school/airfrieght.txt", header = T)
head(frieght)
```
  
**a.**  
```{r}
frieght.reg <- lm(Broken.Ampules ~ Transfers, data = frieght)
confint(frieght.reg, level = 0.95)
```
The 95% CI for $\beta_1$ is (2.9183, 5.0816)  
$\beta_1$ = 4 $\pm$ 1.081612  
Since zero is not contained in the interval there is a statistically significant relationship between the number of broken ampules and the number of transfers   

**b.**  
```{r}
summary(frieght.reg)
```
**TEST:**  
$H_0 : \beta_1 = 0$  
$H_a : \beta_1 \neq 0$  
$\alpha = 0.05$  

**Decision Rule:**  
Reject $H_0$ if p-val < $\alpha$  
Fail to reject $H_0$ if p-val > $\alpha$  

**Test Stat:**  
t = 8.528 

**Results:**  
Reject $H_0$ based on p-val < $\alpha$  
There is a statisticaly significant realtionship between the number of broken ampules and the number of transfers between flight enroute  
**p-val**  
2.75e^-05  
  
**c.**
From above output  
The 95% CI for $\beta_0$ = (8.670, 11.73)  
When there are no in transit transfers of cases, there are still on average 10.2 $\pm$ 1.53 amplules broken in each shipment  

**d.**
```{r}

```

###2.10  
**a.**  
Prediction interval  
**b.**  
Confidence interval  
**c.**
