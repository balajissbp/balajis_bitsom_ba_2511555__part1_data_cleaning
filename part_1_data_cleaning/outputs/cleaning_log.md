| Rule Area	                   | Required Action
______________________________


Missing region             | 25

Missing ship_mode	       | 20

Missing discount	       | 44 customers not eligible for discount either ship mode or region is unknown to provide so. condition used =IF(OR(ship_mode="unknown",region="unknown"),"flag",0)

Negative discount	| 15 Negative discount 
Discount above allowed range	| 0

Cancelled orders	| 145 orders cancelles
Failed payments	| 67
Refunded orders	| 70
Ship date before order date	Flag as invalid shipping record