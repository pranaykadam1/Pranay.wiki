Welcome to the Pranay wiki!

setwd('C://Users//9109405//Downloads//train_oSwQCTC')
rm(list=ls())
data<-read.csv('train_HK6lq50.csv')
str(data)
###################################################
data$is_pass<- as.factor(data$is_pass)
data$trainee_engagement_rating<- as.factor(data$trainee_engagement_rating)
data$total_programs_enrolled<- as.factor(data$total_programs_enrolled)
data$city_tier<- as.factor(data$city_tier)
data$id<- as.integer(data$id)
###################################################
summary(data)
#### program_id with OTHER-39040 which is 50% 
#### age has more number of NA's- program_id
### total_programs_enrolled has more than 50% values for 2
### 10% are is_handicapped---6570
### is_pass is 50867.. data is scewed towards pass..
### test_type almost 65% are offline


############################################################

# Dividing the data into Training and Testing sets
set.seed(1234)
split<- sample(2, nrow(data), replace = TRUE, prob = c(0.7,0.3))
train<- data[split==1,]
test<- data[split==2,]
#############################################################
summary(train)
train_age<- subset(train, select = -c(is_pass))
### Dependent variable is age
rm(missing)

###############################################################

install.packages('DMwR')
library(DMwR)
knnOutput <- knnImputation(train_age[, !names(train_age) %in% "medv"]) 
anyNA(knnOutput)
# perform knn imputation


##### We will try predecting the age using linear regression



########################


