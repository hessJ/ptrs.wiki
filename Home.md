Welcome to the tutorial page for ptrs!

Follow these steps to generate run ptrs using toy data:

1. Download ```ExampleWeightFile.txt``` from main page and ```ptrs.R```
2. Navigate to directory where these downloads are saved
3. Run the following R code


```
# Load functions for ptrs 
source("ptrs.R")

# Load the differential gene expression z-scores and p-values
load_weights(file="ExampleWeightFile.txt", gene_col = "GeneSymbol", weight_col = "z.score", p_col = "P")

# Create random expression values for 100 subjects
datExpr = matrix(data = NA, nrow = nrow(munge_file), ncol = 100)
datExpr = data.frame(datExpr)
datExpr = data.frame(sapply(datExpr, function(x) rnorm(n = nrow(datExpr), mean = 0, sd=1)))
rownames(datExpr) = sample(munge_file$gene_id)
colnames(datExpr) = paste("subject.", 1:ncol(datExpr), sep="")

# Compute PTRS using ExampleWeightFile.txt results
score_df = ptrs(datExpr)

# Plot score density
plot(density(score_df$ptrs.0.5))

# Create random binary phenotype (case = 1, control = 0)
dx = sample(c(0,1), replace=T, nrow(score_df))

# Test for difference in PTRS between cases and controls
fit = lm(as.matrix(score_df) ~ dx)
coefs = summary(fit)
coefs = lapply(coefs, function(x) broom::tidy(x$coefficients))
coefs = ldply(coefs)
coefs = coefs[grepl("dx", coefs$.rownames), ]
print(coefs)

```