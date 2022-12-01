An Edge location is a site that Amazon CloudFront uses to store cached copies of your content closer to your customers for faster delivery. 

![image](https://user-images.githubusercontent.com/40449290/205010882-94201df1-8ff9-4292-be65-480d2078dc0d.png)

Amazon EC2 instance

Suppose that your companys data is stored in Brazil, and you have customers who live in China. To provide content to these customers, you dont need to move all the content to one of the Chinese regions.

Edge Location(Cache)

Instead of requiring your customers to get  their data from Brazil, you can cache a copy locally at an edge location is close to your customers in China.

Customer

When a customer in china requests one of your files, amazon cloudFront retrives the file from the cache in the edge location and delivers the file to the customer. The file is delivered to the customer faster because it came from the edge location near China instead of the original source in Brazil.

AWS Outposts

A fully operational mini region setup inside your own data center. All the operations and functions are handled by AWS.
