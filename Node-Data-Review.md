# Node Summaries
(Task #34)

## Existing Nodes & Properties
* Product
    * ASIN
    * Id
    * category_ct
    * group
    * review_avg_rating -> review_rating_avg
    * review_ct
    * review_downloaded -> review_downloaded_ct
    * salesrank
    * title
* Review
    * Id
    * customer
    * helpful
    * rating
    * review_date
    * votes
* Category
    * Id
    * category_path

## New Nodes & Properties
* Product
    * category_path_ct
    * category_path_depth_avg
    * category_path_depth_sd
    * review_rating_sd
    * review_votes_total
    * review_votes_avg
    * review_votes_sd
    * review_mttr (mean time to review; average time between reviews)
    * review_helpful_ratio_avg
    * review_helpful_ratio_sd
    * review_rating_avg_wtd (`(review.review_rating_avg * review.review_helpful_ratio_avg)/review.review_helpful_ratio_avg`)
    * review_rating_wtd_avg (`AVG(review.review_rating_wtd)`)
    * review_rating_wtd_sd
    * customers_unique
* Review
    * review_helpful_ratio (`review.helpful/review.votes`)
    * review_rating_wtd (`(review.rating * review.review_helpful_ratio)/review.review_helpful_ratio`)
* Category
    * path_depth
* Customer_History (derived from Review nodes, reoriented around customer ids)
    * helpful_ratio (`review.helpful/review.votes`)
    * rating_wtd (`(review.rating * review.review_helpful_ratio)/review.review_helpful_ratio`)
* Customer (summarizing intermediate Customer_History by customer)
    * Id
    * review_ct
    * helpful_avg
    * helpful_sd
    * rating_avg
    * rating_sd
    * rating_avg_wtd (`(product.rating * review.helpful)/review.helpful`)
    * votes_total
    * votes_avg
    * votes_sd
    * helful_ratio_avg
    * helpful_ratio_sd
* Summary_Product
    * review_ct
    * review_ct_avg
    * review_ct_sd
* Summary_Review
    * product_ct
    * review_unique_customers
* Summary_Category
    * path_depth_avg
    * path_depth_sd
* Summary_Customer
    * customer_unique_ct

## Existing Relationships
Product:
* Product - IS_RELATED_TO -> Product
* Product - REVIEWED_BY -> Review
* Product - CATEGORIZED_AS -> Category (path)

## New Relationships
Customer:
* Customer - WROTE -> Review
* Customer - REVIEWED -> Product
    * Embed review metadata on edge?