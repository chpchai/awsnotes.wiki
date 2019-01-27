# Fargate ([blog](https://aws.amazon.com/blogs/compute/task-networking-in-aws-fargate/))
A task is a logical group of one or more Docker containers that are deployed with specified settings. 
## Container Networking
Container networking is often used for tightly coupled application components. In Fargate, when you launch multiple containers as part of a single task, they can also communicate with each other over the local loopback interface. Fargate uses a special container networking mode called awsvpc, which gives all the containers in a task a shared elastic network interface to use for communication.
However, it removes the ability to independently scale different types of workload up and down.
![](https://d2908q01vomqb2.cloudfront.net/1b6453892473a467d07372d45eb05abc2031647a/2018/01/26/Slide1.png)

## External Networking
### Public Subnet
A public subnet is a subnet that has an associated internet gateway. Fargate tasks in that subnet are assigned both private and public IP addresses:
![](https://d2908q01vomqb2.cloudfront.net/1b6453892473a467d07372d45eb05abc2031647a/2018/01/26/Slide2.png)

### Private subnets

### Load Balancer
Another potential use case for a load balancer is for internal communication from one service to another service within the private subnet. This is typically used for a microservice deployment. 
![](https://d2908q01vomqb2.cloudfront.net/1b6453892473a467d07372d45eb05abc2031647a/2018/01/26/Slide6.png)
