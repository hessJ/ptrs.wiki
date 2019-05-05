Welcome to the ptrs wiki!

Tutorial:
First, download ```ExampleWeightFile.txt``` from main page. 

```
load_weights(file="ExampleWeightFile.txt", gene_col = "GeneSymbol", weight_col = "z.score", p_col = "P")
head(munge_file)

datExpr = matrix(data = NA, nrow = nrow(munge_file), ncol = 100)
datExpr = data.frame(datExpr)
datExpr = data.frame(sapply(datExpr, function(x) rnorm(n = nrow(datExpr), mean = 0, sd=1)))
rownames(datExpr) = sample(munge_file$gene_id)
colnames(datExpr) = paste("subject.", 1:ncol(datExpr), sep="")

score_df = ptrs(datExpr)

plot(density(score_df$ptrs.0.5))

dx = sample(c(0,1), replace=T, nrow(score_df))

fit = lm(as.matrix(score_df) ~ dx)
coefs = summary(fit)
coefs = lapply(coefs, function(x) broom::tidy(x$coefficients))
coefs = ldply(coefs)
coefs = coefs[grepl("dx", coefs$.rownames), ]
print(coefs)

```