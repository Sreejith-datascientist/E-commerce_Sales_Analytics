# Ecommerce Sales Analysis

The Retail Sales Analysis of Ecommerce Platform using PowerBI tool to understand how sales are performing on various categories of Products and to find Promotions and 
Discount were effectively contributed in generating Revenue   

## Dataset
- Sales dataset and Promotion Dataset
- Added Columns in Sales Dataset are Months, Promo_Status, Discount_Tier
- Months = MONTH(Sales_Data_Ecommerce[event_date])
- Promo_Status = IF(
    ISBLANK(RELATED('Promotion Dataset'[Promotion Id])),
    "Non-Promoted",
    "Promoted")
- Discount_Tier = VAR Disc = RELATED('Promotion Dataset'[Discount])
                  RETURN
                  SWITCH(
                      TRUE(),
                      ISBLANK(Disc) || Disc = 0, "No Discount",
                      Disc <= 0.10, "1% - 10%",
                      Disc <= 0.20, "11% - 20%",
                      "Above 20%"
                 )

## Data Cleaning
- ProductID data type changed to text for both Sales dataset and Promotion Dataset
- Removed blank rows

## Model Relationship
- Model Relationship made using the column ProductID
- Since ProductId in Promotion dataset is unique used Many(*) to 1 Cardinality

![Model Relationship](https://github.com/Sreejith-datascientist/E-commerce_Sales_Analytics/blob/a25ef15fd1f7c16a0310457ac388b62df64cfe8e/images/Model%20Relationship.png)

## Measures

Potential_Revenue = CALCULATE(SUM(Sales_Data_Ecommerce[price]),FILTER(Sales_Data_Ecommerce,OR(Sales_Data_Ecommerce[event_type] = "Cart", Sales_Data_Ecommerce[event_type] = "Purchase")))

Revenue = CALCULATE(SUM(Sales_Data_Ecommerce[price]),FILTER(Sales_Data_Ecommerce, Sales_Data_Ecommerce[event_type]="Purchase"))

Cart_Abandonment_Rate = 1-DIVIDE(CALCULATE(COUNTROWS(Sales_Data_Ecommerce),Sales_Data_Ecommerce[event_type] = "Purchase"),CALCULATE(COUNTROWS(Sales_Data_Ecommerce),Sales_Data_Ecommerce[event_type] = "Cart"))

Conversion_Rate = DIVIDE(CALCULATE(COUNTROWS('Sales_Data_Ecommerce'), 'Sales_Data_Ecommerce'[event_type] = "Purchase"),
CALCULATE(COUNTROWS('Sales_Data_Ecommerce'), 'Sales_Data_Ecommerce'[event_type] = "View"),0)

User_Count = DISTINCTCOUNT(Sales_Data_Ecommerce[user_id])
 
## Business Problems

**How is price varying by brand/category/time/channel?**
- Used Column Chart for X axis Category and Y Axis Price 
- To make X axis dynamic used Parameter from Modelling tab and made a dynamic table with columns from Sales dataset Brand, Category, Event_Hour, Channel 
- Most Priced product category is Electronics, Appliances and Computers etc. 
- Most Priced Brands are Apple, Samsung, Xiaomi etc. 
- Both Browser and App Channel used for buying products.
- Most peak time user activity was between 5 AM to 5 PM. 

![Price Variations](https://github.com/Sreejith-datascientist/E-commerce_Sales_Analytics/blob/bb8fd93396a861ea9e3680a2a4accca529a54dcd/images/Price%20Variations.png)

**Is traffic varied by day/time/channel?**
- Used Line Chart with X axis as Channel and Days of the week, Y axis as Count of UserID
- Used two slicers channel and Day of week
- It is clearly visible that Weekend - Friday, Saturday and Sunday is having More Traffic than other days.
- Both Browser and App have used by Users to buy products

![Traffic Variations](https://github.com/Sreejith-datascientist/E-commerce_Sales_Analytics/blob/ce463064082e89495fd356d1f0ae9b2df4dad122/images/Traffic%20Variations.png)


**Define & calculate high level metrics like (Revenue, potential revenue, products, categories etc…) by month, time, state, channel etc…**
- Added Metrics of Potential Revenue and Revenue. Added slicers of channel, state, months, category to filter the Tree map of Category and Sub category wise Revenue.
- Potential Revenue found by using the purchased products as well as products that is added to the cart by the user.
- Revenue is found by using the Purchased Products
- From the Tree map it is evident that Electronics Category produced more revenue along with Computers and Appliances.
- Browser produced more revenue than App channel. The October to December month produced more revenue than other months
- The state MS produced highest revenue of $82K

![Metrics](https://github.com/Sreejith-datascientist/E-commerce_Sales_Analytics/blob/bf4178ab94b460b1d2fd558137f8cd373d0ab116/images/Metrics.png)


**What is Activity by Brand or category, brad preference, Brand activity by various parameters etc...?**
- Revenue by category shows that the Electronics, Computers and Appliances gives highest revenue.
- Apple, Samsung and Xiaomi Brand contributes more revenue.
- Between October to December produces more revenue than other months
- Weekend Friday, Saturday and Sunday produces more revenue than other days.

![Brand Category Activity](https://github.com/Sreejith-datascientist/E-commerce_Sales_Analytics/blob/df3932214b52d33649276027e26d1de7f57882d0/images/Brand%20Category%20Activity.png)


**What is effect of Special Promotions?**
- During Promotions in October and November revenue went high compared to other months. 
- Created a column 'Promo_Status' based on Promotion dataset to identify products which has got Promotion and No Promotion
- Created a column 'Discount_Tier' based on Discount and segmented to 'No Discount', '1-10%', '11-20%' and 'Above 20%'
- It is clearly seen from the chart that Non Promoted Products have contributed more revenue during the Promotion Period. May be because of Festival Season.
- During these Month Electronics, Computers and Appliances produced more revenue.
- Created a Measure Conversion Rate based on people who Viewed the product and Purchased that Product.
- Based on the Discount Tier chart it is found that People have mostly used 1-10% discount. But more revenue contributed from 11-20%.
- The above 20% discount may be used for the products that are not moving and that may be reason revenue fell short

![Promotions](https://github.com/Sreejith-datascientist/E-commerce_Sales_Analytics/blob/e77bc9c487d4735a7bc656707cd58273f5f85920/images/Promotions.png)

**Conclusion**
- The Usage of Promotions during the Month of October and November have generated more revenue compared to other Months,
but non discounted products have more contribution than the discounted products and this may be because of Festive Season.
- Electronics, Computer and Appliances Category contributing more Revenue.

**Recommendations**
- Check the Previous Years Sales dataset to compare and know more about the fact that Festival season is generting more revenue or not.
- Reduce Cart Abondonment Rate by checking any issue on Payment Window.
