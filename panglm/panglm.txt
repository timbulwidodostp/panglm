# Olah Data Semarang
# WhatsApp : +6285227746673
# IG : @olahdatasemarang_
# Fit a generalized linear model for panel data Use panglm With (In) R Software
install.packages("panglm")
library("panglm")
# Estimate Fit a generalized linear model for panel data Use panglm With (In) R Software
panglm_data = read.csv("https://raw.githubusercontent.com/timbulwidodostp/panglm/main/panglm/panglm.csv",sep = ";")
panglm <- panglm(panglm ~ panglm_1 + panglm_2 + panglm_3 + panglm_4, data = panglm_data, index = c("id", "visit"), model = "pooling")
panglm_ <- panglm(panglm ~ panglm_1 + panglm_2 + panglm_3 + panglm_4, data = panglm_data, index = c("id", "visit"), model = "within")
panglm__ <- panglm(panglm ~ panglm_1 + panglm_2 + panglm_3 + panglm_4, data = panglm_data, index = c("id", "visit"), model = "random")
summary(panglm)
summary(panglm_)
summary(panglm__)
# Fit a generalized linear model for panel data Use panglm With (In) R Software
# Olah Data Semarang
# WhatsApp : +6285227746673
# IG : @olahdatasemarang_
# Finished