**Amazon Virtual Private Cloud**

Imagine the millions of customers who use AWS services. Also, imagine the millions of resources that these customers have created, such as Amazon EC2 instances. Without boundaries around all of these resources, network traffic would be able to flow between them unrestricted.

A networking service that you use to establish boundaries around your AWS resources is **Amazon VPC **

A VPC lets you provision a logically isolated section of the AWS cloud where you can launch AWS resources in a virtual network that you define. These resources can be public facing so they have access to the internet or private with no internet access, usually for backend services like databases or application servers. The public and private grouping of resources are known as **subnets** and they ranges of IP addresses in your VPC.

For Ex. In our coffee shop, we have different employees and one is a cashier. They take customers orders and thus we want customers to interact with them, so we put them in what we call a **public subnet**. Hence they can talk to the customers or the internet. But for our baristas, we want them to focus on making coffee and not interact with customers directly, so we put them in a **private subnet**.

**Internet Gateway**

To allow public traffic from the internet to access your VPC, you attach an internet gateway to the VPC.

![image](https://user-images.githubusercontent.com/40449290/205290003-6a711d7e-8132-4cb6-a3d0-4f11ea528bd7.png)

An internet gateway is a connection between a VPC and the internet. You can think of an internet gateway as being similar to a doorway that customers use to enter the coffee shop. Without an internet gateway, no one can access the resources within your VPC.

What if you have a VPC that includes only private resources?

**Virtual Private Gateway**

To access private resources in a VPC, you can use a virtual private gateway.

For Ex. Think of the internet as the road between your home and the coffee shop. Suppose that you are travelling on this road with a bodyguard to protect you. You are still using the same road as other customers, but with an extra layer of protection.

The bodyguard is like a Virtual Private Network(VPN) connection that encrypts(or protects) your internet traffic from all the other requests around it.

The virtual private gateway is the component that allows protected internet traffic to enter into the VPC. even though your connection to the coffee shop has extra protection, traffic jams are possible because you are using the same road as other customers. 

![image](https://user-images.githubusercontent.com/40449290/205291206-47505f23-2bf8-41cc-9fd1-1b60759fa020.png)

A virtual private gateway enables you to establish a virtual private network(VPN) connection between your VPC and a private network, such as an on-premises data center or internal corporate network. A virtual private gateway allows traffic into the VPC only if it is coming from an approved network.

**AWS Direct Connect**

It is a service that enables you to establish a dedicated private connection between your data center and a VPC.

Suppose that there is an apartment building with a hallway directly linking the building to the coffee shop. Only the residents of the apartment building can travel through this hallway.

This private hallway provides the same type of dedicated connection as AWS direct Connect. Residents are able to get into the coffee shop without needing to use the public road shared with other customers.

![image](https://user-images.githubusercontent.com/40449290/205292142-f07b6c6e-955e-4cb0-921f-aeadf4b8a062.png)

The private connection that AWS Direct Connect provides helps you to reduce network costs and increase the amount of bandwidth that can travel through your network. 