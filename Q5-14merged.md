

## Quiz 5 – Kubernetes & Nginx
- Which component is the "front door" of Kubernetes and handles all kubectl commands?
- etcd
- kubelet
## • Scheduler
-      API Server

- What is the "brain" of a Kubernetes Cluster that controls all operations?
## • Worker Node
- etcd Database
-      Control Plane (Master Node)
- kubelet Agent

- What is a Pod in Kubernetes?
## • A Kubernetes Node
## • A Virtual Machine
-      The smallest deployable unit — wrapping one or more Containers
## • A Docker Image

- When multiple containers share the same Pod, what do they share by default?
- Filesystem and storage volumes only
- Nothing — each container is fully isolated
- CPU and Memory limits only
-      Network namespace (same IP and localhost) and any mounted Volumes

- Which of the following is an example of static content served directly by Nginx?
- A user dashboard page generated per request
- Search results fetched from a database
- A JSON response from an API
-      A CSS stylesheet file

- What is the key difference between a Forward Proxy and a Reverse Proxy?
- A Forward Proxy is used for load balancing; a Reverse Proxy is used for caching only
-      A Forward Proxy hides the CLIENT; a Reverse Proxy hides the SERVER
- A Forward Proxy handles HTTPS; a Reverse Proxy handles HTTP only
- A Forward Proxy hides the SERVER; a Reverse Proxy hides the CLIENT


- Every Kubernetes YAML manifest requires four top-level fields. Which set is correct?
-      apiVersion, kind, metadata, spec
- apiVersion, type, name, containers
- name, image, namespace, labels
- kind, image, spec, template

- What is special about an Init Container inside a Pod?
- It runs in parallel alongside the Main Container
-      It runs to completion before the Main Container
- It runs after the Main Container and cleans up resources
- It is the same as a Sidecar Container with no difference

- What is the primary role of kube-proxy on each Node?
- Storing Pod logs to disk
-      Managing network rules so traffic reaches the correct Pods
- Running Containers using Docker
- Pulling container images from registries

- Which of the following is NOT a component of a Worker Node?
-      etcd
- kube-proxy
- kubelet
- Container Runtime (e.g., containerd)

- In a Pod YAML, where do you specify the container image?
- template.image
- spec.image
- metadata.image
-      spec.containers[].image

- If the Control Plane goes down, what happens to currently running Pods?
- All Pods stop immediately
-      Pods keep running but no new changes can be made
- Pods migrate to another Cluster automatically
- Pods automatically restart themselves


- What is the primary purpose of Labels in Kubernetes?
- Documentation only — they have no functional effect
-      Grouping and selecting Resources — used by Services, Deployments, and Selectors
- Setting environment variables inside a container
- Defining CPU and Memory limits for a container

- Which component is responsible for choosing the right Node for a new Pod?
## •      Scheduler
- kube-proxy
- etcd
- kubelet

- Which component runs on every Worker Node and manages Containers directly?
## • Scheduler
- API Server
-      kubelet
- etcd


StatusFinished
StartedTuesday, 17 March 2026, 12:25 PM
CompletedTuesday, 17 March 2026, 12:41 PM
Duration15 mins 58 secs
Grade15.00 out of 15.00 (100%)
## Question 1
## Correct
Mark 1.00 out of 1.00
## Question 2
## Correct
Mark 1.00 out of 1.00
## Question 3
## Correct
Mark 1.00 out of 1.00
What is the main purpose of a Kubernetes Deployment?
a.To manage and maintain a desired number of running pod replicas
b.To expose pods to external traffic
c.To schedule pods on specific nodes
d.To store configuration data for pods
The correct answer is: To manage and maintain a desired number of running pod replicas
Which kubectl command creates a Deployment named 'web' using nginx:1.25 with 3 replicas?
a.kubectl create deploy web --image=nginx:1.25 --replicas=3
b.kubectl run web --image=nginx:1.25 --replicas=3
c.kubectl apply web --image=nginx:1.25 --count=3
d.kubectl new deployment web --image=nginx:1.25 --replicas=3
The correct answer is: kubectl create deploy web --image=nginx:1.25 --replicas=3
What Kubernetes object does a Deployment automatically create to manage pods?
a.DaemonSet
b.StatefulSet
c.ReplicaSet
d.Job
The correct answer is: ReplicaSet
5/30/26, 10:01 AMQuiz 6: Attempt review | Digilians
https://lms.digilians.gov.eg/mod/quiz/review.php?attempt=28958&cmid=38511/5

## Question 4
## Correct
Mark 1.00 out of 1.00
## Question 5
## Correct
Mark 1.00 out of 1.00
## Question 6
## Correct
Mark 1.00 out of 1.00
What is the default Service type in Kubernetes?
a.NodePort
b.ClusterIP
c.ExternalName
d.LoadBalancer
The correct answer is: ClusterIP
What does a ClusterIP Service do?
a.Provisions an external load balancer from the cloud provider
b.Maps the service to an external DNS name
c.Exposes the service only inside the cluster with a stable internal IP
d.Exposes the service on each node IP at a static port
The correct answer is: Exposes the service only inside the cluster with a stable internal IP
What type of data should be stored in a Kubernetes Secret rather than a ConfigMap?
a.Passwords, tokens, and TLS certificates
b.Database hostnames
c.Feature flag settings
d.Application log levels
The correct answer is: Passwords, tokens, and TLS certificates
5/30/26, 10:01 AMQuiz 6: Attempt review | Digilians
https://lms.digilians.gov.eg/mod/quiz/review.php?attempt=28958&cmid=38512/5

## Question 7
## Correct
Mark 1.00 out of 1.00
## Question 8
## Correct
Mark 1.00 out of 1.00
## Question 9
## Correct
Mark 1.00 out of 1.00
How is data stored inside a Kubernetes Secret?
a.AES-256 encrypted
b.Plain text
c.SHA-256 hashed
d.Base64-encoded
The correct answer is: Base64-encoded
What is an Init Container?
a.A container that runs alongside the main container permanently
b.A container that runs to completion BEFORE the main container starts
c.A container used only for health checks
d.A backup container that runs when the main container fails
The correct answer is: A container that runs to completion BEFORE the main container starts
Which Service type exposes your application on a port between 30000-32767 on every cluster node?
a.NodePort
b.ClusterIP
c.ExternalName
d.LoadBalancer
The correct answer is: NodePort
5/30/26, 10:01 AMQuiz 6: Attempt review | Digilians
https://lms.digilians.gov.eg/mod/quiz/review.php?attempt=28958&cmid=38513/5

## Question 10
## Correct
Mark 1.00 out of 1.00
## Question 11
## Correct
Mark 1.00 out of 1.00
## Question 12
## Correct
Mark 1.00 out of 1.00
You want to inject ALL key-value pairs from a ConfigMap named app-config as environment variables. Which field do you use?
a.volumes with configMap name app-config
b.envFrom with configMapRef name app-config
c.env with configMap name app-config
d.environment with configMap app-config
The correct answer is: envFrom with configMapRef name app-config
A ConfigMap is mounted as a volume inside a running Pod and then updated. What happens to the files inside the Pod?
a.The volume files are automatically updated after a short sync delay
b.The update is rejected because mounted ConfigMaps are immutable
c.The Pod must be restarted to see the updated values
d.The Pod crashes and is recreated with the new values
The correct answer is: The volume files are automatically updated after a short sync delay
A Pod has 2 Init Containers: init-1 and init-2. init-1 fails. What happens?
a.The main container starts in degraded mode
b.The whole Pod is deleted and not recreated
c.init-1 is retried until it succeeds and init-2 waits
d.init-2 starts immediately while init-1 is retried
The correct answer is: init-1 is retried until it succeeds and init-2 waits
5/30/26, 10:01 AMQuiz 6: Attempt review | Digilians
https://lms.digilians.gov.eg/mod/quiz/review.php?attempt=28958&cmid=38514/5

## Question 13
## Correct
Mark 1.00 out of 1.00
## Question 14
## Correct
Mark 1.00 out of 1.00
## Question 15
## Correct
Mark 1.00 out of 1.00
A sidecar and main container share an emptyDir volume. The Pod is then deleted. What happens to the data?
a.The data is moved to a PersistentVolume automatically
b.The data remains on the node disk
c.The data is lost permanently when the Pod is deleted
d.The data is backed up to etcd
The correct answer is: The data is lost permanently when the Pod is deleted
Which command rolls back a Deployment to its previous version?
a.kubectl set image deployment/web --rollback
b.kubectl revert deployment/web
c.kubectl deployment rollback web
d.kubectl rollout undo deployment/web
The correct answer is: kubectl rollout undo deployment/web
A Secret is mounted as a volume at /etc/secrets. How does each key appear inside the Pod?
a.As a single JSON file with all key-value pairs
b.As separate files where each key is a filename and its value is the file content
c.As a single binary blob file
d.As environment variables loaded automatically
The correct answer is: As separate files where each key is a filename and its value is the file content
5/30/26, 10:01 AMQuiz 6: Attempt review | Digilians
https://lms.digilians.gov.eg/mod/quiz/review.php?attempt=28958&cmid=38515/5

StatusFinished
StartedTuesday, 31 March 2026, 9:12 AM
CompletedTuesday, 31 March 2026, 9:26 AM
Duration14 mins 23 secs
Grade15.00 out of 15.00 (100%)
## Question 1
## Correct
Mark 1.00 out of 1.00
## Question 2
## Correct
Mark 1.00 out of 1.00
## Question 3
## Correct
Mark 1.00 out of 1.00
How are StatefulSet pods named?
a.By namespace order
b.Stable: app-0, app-1, app-2
c.Random: app-7f4b-x8k2
d.By node name
The correct answer is: Stable: app-0, app-1, app-2
Where must a Static Pod file be placed?
a.Any path in pod spec
b.Inside etcd
c./etc/pods/
d./etc/kubernetes/manifests/
The correct answer is: /etc/kubernetes/manifests/
How do you permanently delete a Static Pod?
a.kubectl delete pod
b.Set replicas to 0
c.kubectl drain the node
d.Delete its file from /etc/kubernetes/manifests/
The correct answer is: Delete its file from /etc/kubernetes/manifests/
5/30/26, 10:04 AMQuiz 7: Attempt review | Digilians
https://lms.digilians.gov.eg/mod/quiz/review.php?attempt=30200&cmid=42711/5

## Question 4
## Correct
Mark 1.00 out of 1.00
## Question 5
## Correct
Mark 1.00 out of 1.00
## Question 6
## Correct
Mark 1.00 out of 1.00
Pod web-1 is deleted. What happens to PVC data-web-1?
a.PVC survives but web-1 gets a new one
b.PVC goes to Released state
c.PVC is deleted with the pod
d.PVC survives, web-1 reattaches on restart
The correct answer is: PVC survives, web-1 reattaches on restart
What does spec.serviceName do in a StatefulSet?
a.No effect — optional field
b.Defines the external LoadBalancer
c.Links to Headless Service for stable pod DNS
d.Names the ClusterIP service
The correct answer is: Links to Headless Service for stable pod DNS
A 4th node joins a cluster with a 3-node DaemonSet. What happens?
a.Pod auto-scheduled on node 4
b.Count stays at 3 until restart
c.Nothing — update manually
d.Pod waits for admin approval
The correct answer is: Pod auto-scheduled on node 4
5/30/26, 10:04 AMQuiz 7: Attempt review | Digilians
https://lms.digilians.gov.eg/mod/quiz/review.php?attempt=30200&cmid=42712/5

## Question 7
## Correct
Mark 1.00 out of 1.00
## Question 8
## Correct
Mark 1.00 out of 1.00
## Question 9
## Correct
Mark 1.00 out of 1.00
Affinity: disktype In [ssd, nvme]. Which nodes match?
a.Nodes with disktype --> with both ssd AND nvme
b.Nodes with disktype --> ssd OR nvme
c.Nodes without disktype label
d.Nodes where disktype
The correct answer is: Nodes with disktype --> ssd OR nvme
What value sets clusterIP to create a Headless Service?
a.None
b.127.0.0.1
c.null
d.0.0.0.0
The correct answer is: None
StatefulSet "web" has 3 replicas. Which PVCs are created?
a.None — added manually
b.Three PVCs named data-web
c.data-web-0, data-web-1, data-web-2
d.One shared PVC for all pods
The correct answer is: data-web-0, data-web-1, data-web-2
5/30/26, 10:04 AMQuiz 7: Attempt review | Digilians
https://lms.digilians.gov.eg/mod/quiz/review.php?attempt=30200&cmid=42713/5

## Question 10
## Correct
Mark 1.00 out of 1.00
## Question 11
## Correct
Mark 1.00 out of 1.00
## Question 12
## Correct
Mark 1.00 out of 1.00
StatefulSet scales from 3 to 1. Which pod is deleted first?
a.web-2 (reverse order)
b.Random
c.web-0 (forward order)
d.All at once
The correct answer is: web-2 (reverse order)
Which workload suits a StatefulSet?
a.Static file web server
b.One-time batch job
c.MySQL database with stable storage
d.Stateless REST API
The correct answer is: MySQL database with stable storage
What does spec.nodeName do?
a.Pins pod to that node, skips scheduler
b.Prefers that node but scheduler decides
c.Requires a label on the node
d.Scores that node higher
The correct answer is: Pins pod to that node, skips scheduler
5/30/26, 10:04 AMQuiz 7: Attempt review | Digilians
https://lms.digilians.gov.eg/mod/quiz/review.php?attempt=30200&cmid=42714/5

## Question 13
## Correct
Mark 1.00 out of 1.00
## Question 14
## Correct
Mark 1.00 out of 1.00
## Question 15
## Correct
Mark 1.00 out of 1.00
What does nodeSelector do?
a.Sets CPU/memory requests
b.Schedules pod on nodes with matching labels
c.Defines the pod namespace
d.Taints a node to repel pods
The correct answer is: Schedules pod on nodes with matching labels
Which taint effect evicts already-running pods? (ما هو تأثير التينت الذي يؤدي إلى طرد البود العاملة بالفعل؟)
a.NoExecute
b.PreferNoSchedule
c.NoSchedule
d.EvictOnDemand
The correct answer is: NoExecute
Which affinity type keeps a pod Pending if no node matches?
a.preferredDuringSchedulingIgnoredDuringExecution
b.mandatoryDuringExecution
c.requiredDuringSchedulingIgnoredDuringExecution
d.softDuringScheduling
The correct answer is: requiredDuringSchedulingIgnoredDuringExecution
5/30/26, 10:04 AMQuiz 7: Attempt review | Digilians
https://lms.digilians.gov.eg/mod/quiz/review.php?attempt=30200&cmid=42715/5

StatusFinished
StartedTuesday, 7 April 2026, 1:25 PM
CompletedTuesday, 7 April 2026, 1:39 PM
Duration13 mins 55 secs
Grade15.00 out of 15.00 (100%)
## Question 1
## Correct
Mark 1.00 out of 1.00
## Question 2
## Correct
Mark 1.00 out of 1.00
## Question 3
## Correct
Mark 1.00 out of 1.00
What is an AWS Region?
a.A virtual network inside your AWS account
b.A group of Edge Locations used for content delivery
c.A single data center owned by Amazon
d.A geographic area containing multiple Availability Zones
The correct answer is: A geographic area containing multiple Availability Zones
Which statement about the AWS Root Account is correct?
a.It should be locked and not used for daily operations
b.It cannot enable Multi-Factor Authentication
c.It has limited permissions compared to IAM users
d.It is the same as an IAM Administrator user
The correct answer is: It should be locked and not used for daily operations
What does an Internet Gateway do in a VPC?
a.It filters traffic between subnets inside the VPC
b.It assigns private IP addresses to EC2 instances
c.It enables communication between the VPC and the public internet
d.It allows only outbound traffic from private instances
The correct answer is: It enables communication between the VPC and the public internet
5/30/26, 10:05 AMQuiz 8: Attempt review | Digilians
https://lms.digilians.gov.eg/mod/quiz/review.php?attempt=31962&cmid=45461/5

## Question 4
## Correct
Mark 1.00 out of 1.00
## Question 5
## Correct
Mark 1.00 out of 1.00
## Question 6
## Correct
Mark 1.00 out of 1.00
What is an IAM Policy?
a.A log of all actions taken by IAM users
b.A password policy that enforces complexity rules
c.A billing plan that controls how much each user can spend
d.A JSON document that defines permissions — what actions are allowed or denied on which resources
The correct answer is: A JSON document that defines permissions — what actions are allowed or denied on which resources
What is a Route Table in AWS VPC?
a.A table that maps domain names to IP addresses
b.A set of rules that determines where network traffic is directed
c.A firewall that controls inbound and outbound traffic
d.A list of all EC2 instances in a subnet
The correct answer is: A set of rules that determines where network traffic is directed
What is Multi-Factor Authentication (MFA) in AWS?
a.A method to create multiple IAM users at once
b.A way to use multiple AWS accounts simultaneously
c.A service that monitors login attempts automatically
d.An extra security layer requiring a second verification step beyond a password
The correct answer is: An extra security layer requiring a second verification step beyond a password
5/30/26, 10:05 AMQuiz 8: Attempt review | Digilians
https://lms.digilians.gov.eg/mod/quiz/review.php?attempt=31962&cmid=45462/5

## Question 7
## Correct
Mark 1.00 out of 1.00
## Question 8
## Correct
Mark 1.00 out of 1.00
## Question 9
## Correct
Mark 1.00 out of 1.00
What is an Availability Zone (AZ) in AWS?
a.A CDN point of presence for low-latency content delivery
b.A logical container for all your AWS resources
c.A global region where AWS services are available
d.One or more physical data centers within a Region, isolated from failures
The correct answer is: One or more physical data centers within a Region, isolated from failures
What is the correct way to allow an IAM User to access specific AWS services?
a.Add the user directly to the VPC security group
b.Attach an IAM Policy to the user or to a Group the user belongs to
c.Give the user the Root Account password
d.Create a new AWS account for the user
The correct answer is: Attach an IAM Policy to the user or to a Group the user belongs to
Which of the following correctly describes a Private Subnet?
a.A subnet that requires a VPN to access EC2 instances
b.A subnet that blocks all outbound traffic automatically
c.A subnet whose Route Table has no direct route to an Internet Gateway
d.A subnet with more than 512 IP addresses
The correct answer is: A subnet whose Route Table has no direct route to an Internet Gateway
5/30/26, 10:05 AMQuiz 8: Attempt review | Digilians
https://lms.digilians.gov.eg/mod/quiz/review.php?attempt=31962&cmid=45463/5

## Question 10
## Correct
Mark 1.00 out of 1.00
## Question 11
## Correct
Mark 1.00 out of 1.00
## Question 12
## Correct
Mark 1.00 out of 1.00
What makes a subnet PUBLIC in AWS VPC?
a.Its Route Table has a route to an Internet Gateway
b.It is located in a specific Availability Zone
c.It has more than 256 IP addresses
d.Block Public Access is disabled on it
The correct answer is: Its Route Table has a route to an Internet Gateway
What is the purpose of an IAM Role?
a.To grant temporary permissions to AWS services or users
b.To store long-term access keys for a user
c.To set password policies for the AWS account
d.To define which AWS Region a user can access
The correct answer is: To grant temporary permissions to AWS services or users
Where should a NAT Gateway be placed?
a.Outside the VPC in an Edge Location
b.In any subnet — it does not matter
c.In the Public Subnet
d.In the Private Subnet
The correct answer is: In the Public Subnet
5/30/26, 10:05 AMQuiz 8: Attempt review | Digilians
https://lms.digilians.gov.eg/mod/quiz/review.php?attempt=31962&cmid=45464/5

## Question 13
## Correct
Mark 1.00 out of 1.00
## Question 14
## Correct
Mark 1.00 out of 1.00
## Question 15
## Correct
Mark 1.00 out of 1.00
What is the main purpose of an AWS Edge Location?
a.To provide additional Availability Zones
b.To run EC2 instances in remote areas
c.To cache content closer to end users via CloudFront CDN
d.To store S3 objects globally
The correct answer is: To cache content closer to end users via CloudFront CDN
What is the difference between a Security Group and a Network ACL?
a.NACLs apply only to EC2 instances; Security Groups apply to entire VPCs
b.Both are stateful and allow Deny rules
c.Security Groups work at the subnet level; NACLs work at the instance level
d.Security Groups work at the instance level; NACLs work at the subnet level
The correct answer is: Security Groups work at the instance level; NACLs work at the subnet level
What does the principle of Least Privilege mean in IAM?
a.Grant only the minimum permissions needed to perform a task
b.Give all users Administrator access to reduce errors
c.Allow all actions but deny specific ones using Deny policies
d.Use one shared IAM user for the entire team
The correct answer is: Grant only the minimum permissions needed to perform a task
5/30/26, 10:05 AMQuiz 8: Attempt review | Digilians
https://lms.digilians.gov.eg/mod/quiz/review.php?attempt=31962&cmid=45465/5

StatusFinished
StartedSunday, 19 April 2026, 9:15 AM
CompletedSunday, 19 April 2026, 9:32 AM
Duration17 mins 8 secs
Overdue12 mins 8 secs
## Question 1
## Complete
## Question 2
## Complete
## Question 3
## Complete
## Question 4
## Complete
What happens to the data on an EC2 instance store when the instance is stopped?
a.The data remains until the instance is terminated
b.The data is automatically backed up to S3
c.The data is permanently lost
d.The data is moved to EBS automatically
What does EC2 stand for?
a.Extended Cloud Computing
b.Elastic Compute Cloud
c.Elastic Container Cloud
d.Enterprise Compute Center
What type of storage is EBS?
a.Block storage — stores raw blocks, like a hard drive
b.Archive storage — optimized for infrequent access
c.File storage — accessed via NFS mount
d.Object storage — stores files as objects with metadata
EFS storage capacity is:
a.Fixed at 1 TB when you create it
b.Manually configured up to 16 TB
c.Elastic — grows and shrinks automatically as you add or remove files
d.Limited to 5 TB maximum
5/30/26, 10:07 AMQuiz 9: Attempt review | Digilians
https://lms.digilians.gov.eg/mod/quiz/review.php?attempt=32847&cmid=48091/4

## Question 5
## Complete
## Question 6
## Complete
## Question 7
## Complete
## Question 8
## Complete
What is a Security Group in EC2?
a.A virtual firewall that controls inbound and outbound traffic
b.A tool to monitor EC2 performance metrics
c.A way to back up EC2 instances automatically
d.An IAM policy attached to an EC2 instance
What is the purpose of an EC2 Key Pair?
a.To securely SSH into an EC2 instance
b.To configure the instance type and size
c.To authenticate API calls to AWS services
d.To encrypt EBS volumes attached to the instance
What is User Data in EC2?
a.The instance metadata available at 169.254.169.254
b.A configuration file for the instance security group
c.The personal files stored on the root EBS volume
d.A script that runs automatically when the instance starts for the first time
An EC2 instance is in the "stopped" state. Which statement is TRUE?
a.You are not billed for compute — only for attached EBS storage
b.All EBS volumes are automatically deleted
c.You are still billed at the full On-Demand rate
d.The instance public IP address stays the same
5/30/26, 10:07 AMQuiz 9: Attempt review | Digilians
https://lms.digilians.gov.eg/mod/quiz/review.php?attempt=32847&cmid=48092/4

## Question 9
## Complete
## Question 10
## Complete
## Question 11
## Complete
## Question 12
## Complete
An EBS volume is in us-east-1a. Where can you attach it?
a.Only to EC2 instances also in us-east-1a
b.To any EC2 instance in any region
c.To any EC2 instance in the us-east-1 region
d.To any EC2 instance in us-east-1b or us-east-1c
How can you increase an EBS volume size?
a.Modify the volume size in the console — no restart needed (Elastic Volumes)
b.Create a snapshot and restore it to a larger volume only after terminating the instance
c.EBS volume size cannot be changed after creation
d.Stop the EC2 instance, detach the volume, then create a larger one
You have EC2 instances in us-east-1a and us-east-1b. They need to share the same files. Which storage should you use?
a.S3 — mount it as a file system
b.EFS — it supports multiple instances across AZs
c.Instance Store — fastest option for shared storage
d.EBS — attach the same volume to both instances
What is the maximum size of a single object in S3?
a.100 GB
b.5 GB
c.5 TB
d.1 TB
5/30/26, 10:07 AMQuiz 9: Attempt review | Digilians
https://lms.digilians.gov.eg/mod/quiz/review.php?attempt=32847&cmid=48093/4

## Question 13
## Complete
## Question 14
## Complete
## Question 15
## Complete
By default, when you upload a file to S3, who can access it?
a.Anyone with an AWS account
b.Only the bucket owner — S3 is private by default
c.Anyone on the internet — it is public by default
d.Anyone in the same AWS account
What is a Presigned URL in S3?
a.A custom domain name for the S3 bucket
b.A URL that requires AWS login to access
c.A temporary URL that grants time-limited access to a private object
d.A permanent public URL for any S3 object
What is S3 Versioning used for?
a.To encrypt all objects stored in the bucket
b.To keep multiple versions of an object — protecting against accidental deletion or overwrite
c.To reduce the storage cost of frequently accessed files
d.To replicate objects to multiple S3 buckets automatically
5/30/26, 10:07 AMQuiz 9: Attempt review | Digilians
https://lms.digilians.gov.eg/mod/quiz/review.php?attempt=32847&cmid=48094/4

StatusFinished
StartedTuesday, 21 April 2026, 1:20 PM
CompletedTuesday, 21 April 2026, 1:36 PM
Duration15 mins 34 secs
Grade15.00 out of 15.00 (100%)
## Question 1
## Correct
Mark 1.00 out of 1.00
## Question 2
## Correct
Mark 1.00 out of 1.00
## Question 3
## Correct
Mark 1.00 out of 1.00
What is Amazon CloudWatch primarily used for?
a.Routing internet traffic to different AWS services
b.Monitoring AWS resources and collecting metrics, logs, and alarms
c.Deploying and managing EC2 instances automatically
d.Storing files and objects in the cloud
The correct answer is: Monitoring AWS resources and collecting metrics, logs, and alarms
Where do AWS Lambda function logs automatically appear?
a.EC2 instance local storage
b.S3 bucket in your account
c.DynamoDB table named Lambda-Logs
d.CloudWatch Log Groups under /aws/lambda/function-name
The correct answer is: CloudWatch Log Groups under /aws/lambda/function-name
Which EC2 metric is NOT available by default without installing the CloudWatch Agent?
a.NetworkIn
b.Memory Utilization
c.CPUUtilization
d.DiskReadOps
The correct answer is: Memory Utilization
5/30/26, 10:07 AMQuiz 10: Attempt review | Digilians
https://lms.digilians.gov.eg/mod/quiz/review.php?attempt=34032&cmid=50701/5

## Question 4
## Correct
Mark 1.00 out of 1.00
## Question 5
## Correct
Mark 1.00 out of 1.00
## Question 6
## Correct
Mark 1.00 out of 1.00
What type of service is Amazon Route 53?
a.A managed DNS (Domain Name System) service
b.A content delivery network
c.A firewall and DDoS protection service
d.A load balancing service
The correct answer is: A managed DNS (Domain Name System) service
Which DNS record type points a domain name directly to an IPv4 address?
a.CNAME
b.A Record
c.MX Record
d.TXT Record
The correct answer is: A Record
A company wants to send 70% of traffic to a new server and 30% to the old server for testing. Which routing policy should they use?
a.Geolocation routing
b.Weighted routing
c.Latency-based routing
d.Failover routing
The correct answer is: Weighted routing
5/30/26, 10:07 AMQuiz 10: Attempt review | Digilians
https://lms.digilians.gov.eg/mod/quiz/review.php?attempt=34032&cmid=50702/5

## Question 7
## Correct
Mark 1.00 out of 1.00
## Question 8
## Correct
Mark 1.00 out of 1.00
## Question 9
## Correct
Mark 1.00 out of 1.00
What is the main advantage of an Alias record over a CNAME record in Route 53?
a.Alias records can be used at the root domain level (e.g., example.com)
b.Alias records support IPv6 addressing
c.Alias records work for all DNS record types
d.Alias records have a longer TTL by default
The correct answer is: Alias records can be used at the root domain level (e.g., example.com)
Which type of load balancer operates at Layer 7 (HTTP/HTTPS) and supports path-based routing?
a.Gateway Load Balancer (GLB)
b.Application Load Balancer (ALB)
c.Classic Load Balancer (CLB)
d.Network Load Balancer (NLB)
The correct answer is: Application Load Balancer (ALB)
What is the purpose of a Target Group in an Application Load Balancer?
a.It stores the SSL certificates for HTTPS connections
b.It defines the group of EC2 instances that receive traffic from the load balancer
c.It manages the IAM permissions for the load balancer
d.It sets the routing rules based on geographic location
The correct answer is: It defines the group of EC2 instances that receive traffic from the load balancer
5/30/26, 10:07 AMQuiz 10: Attempt review | Digilians
https://lms.digilians.gov.eg/mod/quiz/review.php?attempt=34032&cmid=50703/5

## Question 10
## Correct
Mark 1.00 out of 1.00
## Question 11
## Correct
Mark 1.00 out of 1.00
## Question 12
## Correct
Mark 1.00 out of 1.00
Which load balancer type supports static Elastic IP addresses and is best for extreme performance?
a.Classic Load Balancer (CLB)
b.Network Load Balancer (NLB)
c.Gateway Load Balancer (GLB)
d.Application Load Balancer (ALB)
The correct answer is: Network Load Balancer (NLB)
What is Amazon CloudFront?
a.A Content Delivery Network (CDN) that caches content at Edge Locations worldwide
b.A monitoring service for tracking website performance
c.A storage service for static files and backups
d.A DNS service for routing users to the nearest AWS Region
The correct answer is: A Content Delivery Network (CDN) that caches content at Edge Locations worldwide
A developer updated a file in S3 but users still see the old version from CloudFront. What should the developer do?
a.Change the S3 bucket policy to force CloudFront to refresh
b.Disable the CloudFront distribution and re-enable it
c.Delete and recreate the CloudFront distribution
d.Create a CloudFront invalidation for the file path to clear the cached version
The correct answer is: Create a CloudFront invalidation for the file path to clear the cached version
5/30/26, 10:07 AMQuiz 10: Attempt review | Digilians
https://lms.digilians.gov.eg/mod/quiz/review.php?attempt=34032&cmid=50704/5

## Question 13
## Correct
Mark 1.00 out of 1.00
## Question 14
## Correct
Mark 1.00 out of 1.00
## Question 15
## Correct
Mark 1.00 out of 1.00
What does TTL (Time to Live) control in CloudFront?
a.How long the SSL certificate is valid before renewal
b.The maximum number of requests per second the distribution can handle
c.How long CloudFront keeps a cached copy of the content before fetching a fresh version from the origin
d.How long a user session stays active before timeout
The correct answer is: How long CloudFront keeps a cached copy of the content before fetching a fresh version from the origin
What is the main benefit of an Auto Scaling Group (ASG)?
a.It backs up EC2 instances automatically to S3 every hour
b.It automatically adds or removes EC2 instances based on demand to maintain performance and control cost
c.It distributes incoming traffic equally across all running EC2 instances
d.It monitors EC2 CPU and sends alerts when usage is too high
The correct answer is: It automatically adds or removes EC2 instances based on demand to maintain performance and control cost
Which scaling policy automatically keeps the average CPU utilization of an ASG at a target value such as 50%?
a.Step scaling
b.Scheduled scaling
c.Predictive scaling
d.Target tracking scaling
The correct answer is: Target tracking scaling
5/30/26, 10:07 AMQuiz 10: Attempt review | Digilians
https://lms.digilians.gov.eg/mod/quiz/review.php?attempt=34032&cmid=50705/5

StatusFinished
StartedTuesday, 28 April 2026, 9:23 AM
CompletedTuesday, 28 April 2026, 9:31 AM
Duration7 mins 50 secs
Grade15.00 out of 15.00 (100%)
## Question 1
## Correct
Mark 1.00 out of 1.00
## Question 2
## Correct
Mark 1.00 out of 1.00
## Question 3
## Correct
Mark 1.00 out of 1.00
What does IaC stand for in Terraform?
a.Integration and Continuity
b.Internet as a Cloud
c.Infrastructure as Code
d.Infrastructure as Configuration
The correct answer is: Infrastructure as Code
What is the main difference between a resource block and a data source block?
a.resource creates new infrastructure; data source reads existing infrastructure
b.resource is read-only; data source creates infrastructure
c.data source is only available in Terraform Cloud
d.Both do the same thing with different syntax
The correct answer is: resource creates new infrastructure; data source reads existing infrastructure
After terraform apply, a student wants the EC2 public IP printed automatically. What should they add?
a.A local block in locals.tf
b.An output block in outputs.tf
c.A data block in main.tf
d.A variable block in variables.tf
The correct answer is: An output block in outputs.tf
5/30/26, 10:08 AMQuiz 11-: Attempt review | Digilians
https://lms.digilians.gov.eg/mod/quiz/review.php?attempt=35303&cmid=54121/5

## Question 4
## Correct
Mark 1.00 out of 1.00
## Question 5
## Correct
Mark 1.00 out of 1.00
## Question 6
## Correct
Mark 1.00 out of 1.00
How do you run terraform apply using a specific tfvars file called prod.tfvars?
a.terraform apply -profile=prod
b.terraform apply -config=prod.tfvars
c.terraform apply --env=prod
d.terraform apply -var-file=prod.tfvars
The correct answer is: terraform apply -var-file=prod.tfvars
Why should a team store Terraform state in S3 instead of locally?
a.The whole team can access it and it supports versioning and encryption
b.S3 is faster than a local disk
c.Local state files are not supported in Terraform
d.AWS requires state to be stored in S3
The correct answer is: The whole team can access it and it supports versioning and encryption
What is the role of a DynamoDB table when used with an S3 Terraform backend?
a.It prevents two people from running terraform apply at the same time
b.It keeps a history of all past deployments
c.It stores the terraform.tfstate file
d.It manages the AWS credentials for Terraform
The correct answer is: It prevents two people from running terraform apply at the same time
5/30/26, 10:08 AMQuiz 11-: Attempt review | Digilians
https://lms.digilians.gov.eg/mod/quiz/review.php?attempt=35303&cmid=54122/5

## Question 7
## Correct
Mark 1.00 out of 1.00
## Question 8
## Correct
Mark 1.00 out of 1.00
## Question 9
## Correct
Mark 1.00 out of 1.00
What is a Terraform module?
a.A folder of reusable Terraform files that can be called from anywhere
b.A command to organize workspaces
c.A single .tf file with all resources
d.A plugin that connects Terraform to a cloud provider
The correct answer is: A folder of reusable Terraform files that can be called from anywhere
Which lifecycle rule prevents a production database from being accidentally deleted?
a.ignore_changes = all
b.create_before_destroy = true
c.force_destroy = false
d.prevent_destroy = true
The correct answer is: prevent_destroy = true
Terraform uses which type of approach to define infrastructure?
a.Imperative — you write steps one by one
b.Procedural — you write shell scripts
c.Declarative — you describe WHAT you want
d.Manual — you click in the AWS Console
The correct answer is: Declarative — you describe WHAT you want
5/30/26, 10:08 AMQuiz 11-: Attempt review | Digilians
https://lms.digilians.gov.eg/mod/quiz/review.php?attempt=35303&cmid=54123/5

## Question 10
## Correct
Mark 1.00 out of 1.00
## Question 11
## Correct
Mark 1.00 out of 1.00
## Question 12
## Correct
Mark 1.00 out of 1.00
An EC2 instance needs to be replaced with zero downtime. Which lifecycle rule should be used?
a.ignore_changes = ami
b.create_before_destroy = true
c.destroy_before_create = true
d.prevent_destroy = true
The correct answer is: create_before_destroy = true
What is the FIRST command you must run in a new Terraform project?
a.terraform apply
b.terraform validate
c.terraform plan
d.terraform init
The correct answer is: terraform init
What does the terraform plan command do?
a.Creates the infrastructure on AWS immediately
b.Downloads the AWS provider plugin
c.Deletes all existing resources
d.Shows what will change WITHOUT making any real changes
The correct answer is: Shows what will change WITHOUT making any real changes
5/30/26, 10:08 AMQuiz 11-: Attempt review | Digilians
https://lms.digilians.gov.eg/mod/quiz/review.php?attempt=35303&cmid=54124/5

## Question 13
## Correct
Mark 1.00 out of 1.00
## Question 14
## Correct
Mark 1.00 out of 1.00
## Question 15
## Correct
Mark 1.00 out of 1.00
What is the purpose of the terraform.tfstate file?
a.Stores the current state so Terraform knows what exists on the cloud
b.Stores your AWS access keys
c.Is the main configuration file for Terraform
d.Stores the output of the last plan command
The correct answer is: Stores the current state so Terraform knows what exists on the cloud
In a Terraform resource block, the second string in quotes is the local name. What is this name used for?
resource "aws_s3_bucket" "my_bucket" — what is "my_bucket"?
a.It becomes the actual resource name on AWS
b.It defines the provider type
c.To reference this resource inside the Terraform code
d.It defines the AWS region
The correct answer is: To reference this resource inside the Terraform code
A variable is defined with a default value of t2.micro. What happens if no value is passed at runtime?
a.Terraform ignores the variable
b.Terraform throws an error and stops
c.Terraform prompts the user to enter a value
d.Terraform uses the default value automatically
The correct answer is: Terraform uses the default value automatically
5/30/26, 10:08 AMQuiz 11-: Attempt review | Digilians
https://lms.digilians.gov.eg/mod/quiz/review.php?attempt=35303&cmid=54125/5

StatusFinished
StartedSaturday, 9 May 2026, 9:26 AM
CompletedSaturday, 9 May 2026, 9:33 AM
Duration6 mins 58 secs
Grade15.00 out of 15.00 (100%)
## Question 1
## Correct
Mark 1.00 out of 1.00
## Question 2
## Correct
Mark 1.00 out of 1.00
## Question 3
## Correct
Mark 1.00 out of 1.00
What is the purpose of the Ansible inventory file?
a.It contains the Ansible configuration settings
b.It logs the results of playbook runs
c.It defines the hosts and groups that Ansible will manage
d.It stores Ansible playbook tasks
The correct answer is: It defines the hosts and groups that Ansible will manage
In a YAML inventory, what keyword is used to define child groups inside a parent group?
a.members
b.children
c.nested
d.subgroups
The correct answer is: children
In Ansible inventory, what does a group allow you to do?
a.Create a new server automatically
b.Run tasks on multiple hosts at the same time using one name
c.Define the order of task execution
d.Store variables for a single host only
The correct answer is: Run tasks on multiple hosts at the same time using one name
5/30/26, 10:13 AMQuiz 12: Attempt review | Digilians
https://lms.digilians.gov.eg/mod/quiz/review.php?attempt=39697&cmid=58901/5

## Question 4
## Correct
Mark 1.00 out of 1.00
## Question 5
## Correct
Mark 1.00 out of 1.00
## Question 6
## Correct
Mark 1.00 out of 1.00
Which file is used to configure Ansible default settings such as inventory path and remote user?
a.ansible. cfg
b.playbook.yml
c.vars.yml
d.hosts.yml
The correct answer is: ansible. cfg
What is the purpose of group_vars in Ansible?
a.To define tasks that run on a specific group
b.To store SSH private keys for each group
c.To list all groups in the inventory
d.To define variables that apply to all hosts in a specific group
The correct answer is: To define variables that apply to all hosts in a specific group
What is the purpose of host_vars in Ansible?
a.To configure SSH settings for all hosts
b.To define tasks for a specific host
c.To define variables that apply to one specific host only
d.To store the inventory for a single host
The correct answer is: To define variables that apply to one specific host only
5/30/26, 10:13 AMQuiz 12: Attempt review | Digilians
https://lms.digilians.gov.eg/mod/quiz/review.php?attempt=39697&cmid=58902/5

## Question 7
## Correct
Mark 1.00 out of 1.00
## Question 8
## Correct
Mark 1.00 out of 1.00
## Question 9
## Correct
Mark 1.00 out of 1.00
Which Ansible module is used to test connectivity to all managed hosts?
a.test
b.ping
c.check
d.connect
The correct answer is: ping
A student has this in Ansible.cfg: remote_user = ec2-user. What does this mean?
a.Ansible creates a new user called ec2-user on all servers
b.Ansible will run all tasks as root automatically
c.Only hosts named ec2-user will be managed
d.Ansible connects to all hosts using the ec2-user SSH account
The correct answer is: Ansible connects to all hosts using the ec2-user SSH account
What does the become = True setting in ansible.cfg mean?
a.Ansible skips failed tasks automatically
b.Ansible will use sudo to run tasks as root
c.Ansible stores results in a become file
d.Ansible becomes the inventory manager
The correct answer is: Ansible will use sudo to run tasks as root
5/30/26, 10:13 AMQuiz 12: Attempt review | Digilians
https://lms.digilians.gov.eg/mod/quiz/review.php?attempt=39697&cmid=58903/5

## Question 10
## Correct
Mark 1.00 out of 1.00
## Question 11
## Correct
Mark 1.00 out of 1.00
## Question 12
## Correct
Mark 1.00 out of 1.00
In Terraform, what does the count argument do?
a.Creates multiple identical resources from a single resource block
b.Limits the number of API calls Terraform can make
c.Counts the number of existing resources on AWS
d.Sets the number of retries on failure
The correct answer is: Creates multiple identical resources from a single resource block
When using count, what value does count.index hold for the first resource?
a.1
b.null
c.-1
d.0
The correct answer is: 0
What is the main difference between count and for_each?
a.count is faster than for_each
b.count uses a number index; for_each uses a unique string key
c.count supports maps; for_each supports numbers only
d.for_each can only be used inside modules
The correct answer is: count uses a number index; for_each uses a unique string key
5/30/26, 10:13 AMQuiz 12: Attempt review | Digilians
https://lms.digilians.gov.eg/mod/quiz/review.php?attempt=39697&cmid=58904/5

## Question 13
## Correct
Mark 1.00 out of 1.00
## Question 14
## Correct
Mark 1.00 out of 1.00
## Question 15
## Correct
Mark 1.00 out of 1.00
Which function must you use to convert a list to a set before using it with for_each?
a.tolist()
b.flatten()
c.toset()
d.length()
The correct answer is: toset()
How do you reference the current key when using for_each?
a.count.key
b.each.index
c.for.key
d.each.key
The correct answer is: each.key
What does the splat operator [*] do in Terraform?
a.Creates multiple providers
b.Loops over a map variable
c.Gets a specific attribute from ALL instances created by count at once
d.Deletes all resources in a resource block
The correct answer is: Gets a specific attribute from ALL instances created by count at once
5/30/26, 10:13 AMQuiz 12: Attempt review | Digilians
https://lms.digilians.gov.eg/mod/quiz/review.php?attempt=39697&cmid=58905/5

StatusFinished
StartedTuesday, 12 May 2026, 9:22 AM
CompletedTuesday, 12 May 2026, 9:34 AM
Duration12 mins 25 secs
Grade15.00 out of 15.00 (100%)
## Question 1
## Correct
Mark 1.00 out of 1.00
## Question 2
## Correct
Mark 1.00 out of 1.00
## Question 3
## Correct
Mark 1.00 out of 1.00
What does CI stand for in CI/CD?
a.Controlled Integration
b.Continuous Integration
c.Continuous Infrastructure
d.Continuous Implementation
The correct answer is: Continuous Integration
What happens if you set the number of executors to 0 on the Jenkins Master?
a.The Master will not run any builds itself
b.Jenkins will stop working
c.Jenkins will delete all jobs
d.Only 0 builds can run at the same time
The correct answer is: The Master will not run any builds itself
Where do you go in Jenkins to create a new Freestyle Job?
a.Dashboard → Build → New Freestyle
b.Settings → New Item → Pipeline
c.Manage Jenkins → New Job → Freestyle
d.Dashboard → New Item → Freestyle project → OK
The correct answer is: Dashboard → New Item → Freestyle project → OK
5/30/26, 10:13 AMQuiz 13: Attempt review | Digilians
https://lms.digilians.gov.eg/mod/quiz/review.php?attempt=40747&cmid=60721/5

## Question 4
## Correct
Mark 1.00 out of 1.00
## Question 5
## Correct
Mark 1.00 out of 1.00
## Question 6
## Correct
Mark 1.00 out of 1.00
What does the GitHub hook trigger do in a Freestyle Job?
a.Starts a build automatically within seconds when code is pushed to GitHub
b.Runs the build every 5 minutes
c.Sends an email when a build finishes
d.Connects Jenkins to GitHub only for reading code
The correct answer is: Starts a build automatically within seconds when code is pushed to GitHub
What is the correct shell command to add in "Execute shell" to install Node.js packages and run tests?
a.git install && git test
b.jenkins install && jenkins test
c.npm install && npm test
d.node install && node test
The correct answer is: npm install && npm test
What is the purpose of "Post-build Actions" in a Freestyle Job?
a.Define what happens after the build finishes
b.Set up the Git repository connection
c.Choose which agent to run the build on
d.Configure the build schedule
The correct answer is: Define what happens after the build finishes
5/30/26, 10:13 AMQuiz 13: Attempt review | Digilians
https://lms.digilians.gov.eg/mod/quiz/review.php?attempt=40747&cmid=60722/5

## Question 7
## Correct
Mark 1.00 out of 1.00
## Question 8
## Correct
Mark 1.00 out of 1.00
## Question 9
## Correct
Mark 1.00 out of 1.00
Where does Jenkins store all its data including jobs and configurations?
a./usr/local/jenkins
b./var/jenkins_home
c./etc/jenkins
d./home/jenkins/data
The correct answer is: /var/jenkins_home
What is the purpose of the Jenkins Credentials Store?
a.Save Jenkins configuration backups
b.Keep Docker images
c.Store build artifacts
d.Safely store secrets
The correct answer is: Safely store secrets
What is the role of the Jenkins Master?
a.Run all build jobs directly
b.Write code for developers
c.Orchestrate and manage jobs — it does NOT run builds itself
d.Store Docker images
The correct answer is: Orchestrate and manage jobs — it does NOT run builds itself
5/30/26, 10:13 AMQuiz 13: Attempt review | Digilians
https://lms.digilians.gov.eg/mod/quiz/review.php?attempt=40747&cmid=60723/5

## Question 10
## Correct
Mark 1.00 out of 1.00
## Question 11
## Correct
Mark 1.00 out of 1.00
## Question 12
## Correct
Mark 1.00 out of 1.00
What is a Jenkins Agent (Node)?
a.A plugin for GitHub
b.The Jenkins database
c.A machine that runs the actual build jobs
d.The Jenkins web interface
The correct answer is: A machine that runs the actual build jobs
What is the main goal of Continuous Integration?
a.Manage server infrastructure
b.Deploy code to production automatically
c.Test code once a month
d.Detect problems early by integrating code frequently
The correct answer is: Detect problems early by integrating code frequently
What is the difference between Continuous Delivery and Continuous Deployment?
a.Continuous Delivery requires manual approval before production; Continuous Deployment is fully automatic
b.Continuous Delivery only works with Docker
c.They are exactly the same thing
d.Continuous Deployment requires manual approval; Continuous Delivery is automatic
The correct answer is: Continuous Delivery requires manual approval before production; Continuous Deployment is fully automatic
5/30/26, 10:13 AMQuiz 13: Attempt review | Digilians
https://lms.digilians.gov.eg/mod/quiz/review.php?attempt=40747&cmid=60724/5

## Question 13
## Correct
Mark 1.00 out of 1.00
## Question 14
## Correct
Mark 1.00 out of 1.00
## Question 15
## Correct
Mark 1.00 out of 1.00
Which of these is the CORRECT order of a typical CI/CD pipeline?
a.Code Commit → Build → Test → Docker Build → Deploy Staging → Deploy Production
b.Test → Code Commit → Build → Deploy
c.Docker Build → Code Commit → Test → Build
d.Deploy Production → Test → Build → Code Commit
The correct answer is: Code Commit → Build → Test → Docker Build → Deploy Staging → Deploy Production
What does the post block "always" do in a Jenkins Pipeline?
a.Only runs when the build succeeds
b.Runs only on the first build
c.Runs regardless of whether the build passed or failed
d.Only runs when the build fails
The correct answer is: Runs regardless of whether the build passed or failed
Which CI/CD tool is described as "self-hosted, open source, with 1800+ plugins"?
a.Jenkins
b.GitLab CI
c.GitHub Actions
d.CircleCI
The correct answer is: Jenkins
5/30/26, 10:13 AMQuiz 13: Attempt review | Digilians
https://lms.digilians.gov.eg/mod/quiz/review.php?attempt=40747&cmid=60725/5

StatusFinished
StartedSaturday, 23 May 2026, 10:18 AM
CompletedSaturday, 23 May 2026, 10:26 AM
Duration8 mins 15 secs
Grade15.00 out of 15.00 (100%)
## Question 1
## Correct
Mark 1.00 out of 1.00
## Question 2
## Correct
Mark 1.00 out of 1.00
## Question 3
## Correct
Mark 1.00 out of 1.00
What is a Jenkins Agent?
a.A machine that connects to Jenkins Master and runs the actual build jobs
b.The Jenkins database that stores build history
c.The Jenkins web user interface
d.A plugin that adds extra features to Jenkins
The correct answer is: A machine that connects to Jenkins Master and runs the actual build jobs
How do you access a pipeline parameter called VERSION inside a stage?
a.env.VERSION
b.params.VERSION
c.build.VERSION
d.VERSION
The correct answer is: params.VERSION
What is the main idea behind GitOps?
a.Run kubectl commands manually after every Git push
b.Use Git only for application code and not for infrastructure
c.Deploy code directly from CI pipeline to the cluster without using Git
d.Git is the single source of truth and every infrastructure change goes through Git
The correct answer is: Git is the single source of truth and every infrastructure change goes through Git
5/30/26, 10:14 AMQuiz 14: Attempt review | Digilians
https://lms.digilians.gov.eg/mod/quiz/review.php?attempt=48031&cmid=66101/5

## Question 4
## Correct
Mark 1.00 out of 1.00
## Question 5
## Correct
Mark 1.00 out of 1.00
## Question 6
## Correct
Mark 1.00 out of 1.00
What is the difference between Push model and Pull model in CI/CD?
a.Push and Pull work exactly the same way
b.Push means CI pipeline deploys directly to cluster and Pull means ArgoCD pulls from Git
c.Push is faster and Pull is more secure but slower
d.Push means Git sends code to the server and Pull means developer downloads code
The correct answer is: Push means CI pipeline deploys directly to cluster and Pull means ArgoCD pulls from Git
What does ArgoCD do when it detects a change in the Git repository?
a.It creates a new Git branch with the detected changes
b.It stops the running application and waits for manual approval
c.It sends an email notification to the developer
d.It automatically applies the updated Kubernetes manifests to the cluster
The correct answer is: It automatically applies the updated Kubernetes manifests to the cluster
What does selfHeal true mean in an ArgoCD Application?
a.ArgoCD fixes bugs in the application code automatically
b.ArgoCD restarts crashed pods automatically
c.ArgoCD updates the Git repository
d.If someone changes the cluster manually ArgoCD reverts it back to match Git
The correct answer is: If someone changes the cluster manually ArgoCD reverts it back to match Git
5/30/26, 10:14 AMQuiz 14: Attempt review | Digilians
https://lms.digilians.gov.eg/mod/quiz/review.php?attempt=48031&cmid=66102/5

## Question 7
## Correct
Mark 1.00 out of 1.00
## Question 8
## Correct
Mark 1.00 out of 1.00
## Question 9
## Correct
Mark 1.00 out of 1.00
What did the instructor say the most?
## ما أكثر جملة كان يقولها المحاضر؟
a.Enjoy
b.Yes
c.No
d.Fell free
The correct answers are: Fell free, Enjoy, No, Yes
What label do you set on a Jenkins Agent so the Jenkinsfile can target it?
a.The agent username and password
b.The Jenkins Master URL
c.The IP address of the agent machine
d.A label in the Node configuration such as node-agent
The correct answer is: A label in the Node configuration such as node-agent
What is the minimum software required on an EC2 to be a Jenkins Agent?
a.Docker
b.Python
c.Node.js
d.Java — the Jenkins Agent runs on the JVM
The correct answer is: Java — the Jenkins Agent runs on the JVM
5/30/26, 10:14 AMQuiz 14: Attempt review | Digilians
https://lms.digilians.gov.eg/mod/quiz/review.php?attempt=48031&cmid=66103/5

## Question 10
## Correct
Mark 1.00 out of 1.00
## Question 11
## Correct
Mark 1.00 out of 1.00
## Question 12
## Correct
Mark 1.00 out of 1.00
What is a Jenkinsfile?
a.A log file generated after each build
b.A Docker configuration file used by Jenkins
c.A file that stores Jenkins login credentials
d.A file stored in Git that defines the CI/CD pipeline as code
The correct answer is: A file stored in Git that defines the CI/CD pipeline as code
Where do you define environment variables that all stages can use?
a.In a separate .env file on the server
b.In Jenkins global settings only
c.Inside the environment block at the top of the pipeline
d.Inside each individual stage separately
The correct answer is: Inside the environment block at the top of the pipeline
Which box did we collect the most money for?
## ما أكثر صندوق جمعنا له نقود ؟
a.طنطا
b.اسكندريه
c.المنصوره
d.اسيوط
The correct answers are: طنطا, المنصوره, اسكندريه, اسيوط
5/30/26, 10:14 AMQuiz 14: Attempt review | Digilians
https://lms.digilians.gov.eg/mod/quiz/review.php?attempt=48031&cmid=66104/5

## Question 13
## Correct
Mark 1.00 out of 1.00
## Question 14
## Correct
Mark 1.00 out of 1.00
## Question 15
## Correct
Mark 1.00 out of 1.00
What does the when block do in a pipeline stage?
a.Runs the stage only if the condition is true and skips it otherwise
b.Sets a timer for how long the stage can run
c.Defines which agent runs the stage
d.Sends a notification when the stage starts
The correct answer is: Runs the stage only if the condition is true and skips it otherwise
What does input message in a pipeline do?
a.Pauses the pipeline and waits for a human to approve before continuing
b.Sends a message to Slack automatically
c.Runs the deploy command and shows a message in the log
d.Creates a pop-up in the Jenkins settings page
The correct answer is: Pauses the pipeline and waits for a human to approve before continuing
What does CD without human input- stand for in Jenkins?
a.Continuous Delivery
b.Code Design
c.Compact Disk
d.Continuous Deployment
The correct answer is: Continuous Deployment
5/30/26, 10:14 AMQuiz 14: Attempt review | Digilians
https://lms.digilians.gov.eg/mod/quiz/review.php?attempt=48031&cmid=66105/5

StatusFinished
StartedSunday, 29 March 2026, 11:15 AM
CompletedSunday, 29 March 2026, 11:59 AM
Duration43 mins 56 secs
## Question 1
## Complete
## Question 2
## Complete
## Question 3
## Complete
Your app on port 8080 is not reachable from outside. Firewall rules allow port 80 and 443 only. What is the fix?
a.Change the app to use port 3000
b.Allow port 8080 in the firewall rules
c.Restart the server
d.Change the subnet mask
The correct answer is: Allow port 8080 in the firewall rules
A Linux server shows high memory usage. Which command gives a real-time summary of CPU, memory, and processes?
a.df -h
b.top or htop
c.free -m
d.netstat -an
The correct answer is: top or htop
A script fails with 'Permission denied'. The file exists. What is the most likely fix?
a.Change the file owner to nobody
b.Move the file to /tmp
c.Delete and recreate the file
d.Run chmod +x script.sh then execute it
The correct answer is: Run chmod +x script.sh then execute it
5/30/26, 10:02 AMMidTerm: Attempt review | Digilians
https://lms.digilians.gov.eg/mod/quiz/review.php?attempt=29803&cmid=41791/13

## Question 4
## Complete
## Question 5
## Complete
## Question 6
## Complete
You want to see the last 20 lines of a log file that is being written to live. Which command is best?
a.tail -f -n 20 /var/log/app.log
b.grep -n 20 /var/log/app.log
c.cat /var/log/app.log
d.head -20 /var/log/app.log
The correct answer is: tail -f -n 20 /var/log/app.log
A process is consuming 100% CPU. You know its name is 'myapp'. Which command kills it by name?
a.killall myapp
b.terminate myapp
c.kill myapp
d.stop myapp
The correct answer is: killall myapp
What does chmod 644 filename do?
a.Owner has no permission
b.others have full access
c.Owner can read/write/execute
d.others can read
5/30/26, 10:02 AMMidTerm: Attempt review | Digilians
https://lms.digilians.gov.eg/mod/quiz/review.php?attempt=29803&cmid=41792/13

## Question 7
## Complete
## Question 8
## Complete
## Question 9
## Complete
Which file defines the hostname resolution before DNS is queried?
a.etc/nsswitch
b.etc/resolv.conf
c.etc/hostname
d.etc/hosts
The correct answer is: etc/hosts
You want to create a symbolic link called 'current' pointing to /opt/app/v2.1. Which command is correct?
a.ln -s /opt/app/v2.1 current
b.link -sym current /opt/app/v2.1
c.mklink current /opt/app/v2.1
d.ln /opt/app/v2.1 current
The correct answer is: ln -s /opt/app/v2.1 current
What does the command 'ps aux | grep nginx' do?
a.Shows nginx configuration
b.Lists all running processes filtered for nginx
c.Kills the nginx process
d.Starts nginx process
The correct answer is: Lists all running processes filtered for nginx
5/30/26, 10:02 AMMidTerm: Attempt review | Digilians
https://lms.digilians.gov.eg/mod/quiz/review.php?attempt=29803&cmid=41793/13

## Question 10
## Complete
## Question 11
## Complete
## Question 12
## Complete
Which command shows all open network ports and their listening services?
a.ip route show
b.ping localhost
c.ss -tlnp or netstat -tlnp
d.ifconfig -a
The correct answer is: ss -tlnp or netstat -tlnp
You want to redirect both stdout and stderr of a command to a file. Which syntax is correct?
a.command | file
b.command > file
c.command >> file
d.command > file 2>&1
The correct answer is: command > file 2>&1
What does the command 'env | grep PATH' display?
a.All environment variables
b.Running processes
c.All files in current PATH
d.Only the PATH environment variable value
The correct answer is: Only the PATH environment variable value
5/30/26, 10:02 AMMidTerm: Attempt review | Digilians
https://lms.digilians.gov.eg/mod/quiz/review.php?attempt=29803&cmid=41794/13

## Question 13
## Complete
## Question 14
## Complete
## Question 15
## Complete
You edited 3 files but only want to commit 2 of them. Which commands do you use?
a.git stage --select
b.git commit -a -m 'msg'
c.git add file1 file2 then git commit -m 'msg'
d.git push file1 file2
The correct answer is: git add file1 file2 then git commit -m 'msg'
Two developers edited the same line in the same file on different branches. When they merge, what happens?
a.Git raises a merge conflict that must be resolved manually
b.The newest commit wins automatically
c.Git picks the longer change
d.The file is deleted
The correct answer is: Git raises a merge conflict that must be resolved manually
Which command shows the full commit history with author, date, and message in one-line format?
a.git show --all
b.git diff --stat
c.git status
d.git log --oneline
The correct answer is: git log --oneline
5/30/26, 10:02 AMMidTerm: Attempt review | Digilians
https://lms.digilians.gov.eg/mod/quiz/review.php?attempt=29803&cmid=41795/13

## Question 16
## Complete
## Question 17
## Complete
## Question 18
## Complete
You want to save your current uncommitted changes temporarily and switch to another branch. Which command?
a.git pause
b.git stash
c.git commit -m temp
d.git branch --save
The correct answer is: git stash
You run a container but changes to files inside are lost when the container restarts. What is the correct fix?
a.Use --restart=always flag
b.Increase container memory
c.Use a larger base image
d.Mount a Docker volume to persist the data
The correct answer is: Mount a Docker volume to persist the data
Two containers on the same Docker host need to communicate by service name. What should you create?
a.A shared volume
b.Expose both on port 80
c.Link them using --link flag (deprecated)
d.A Docker user-defined bridge network
The correct answer is: A Docker user-defined bridge network
5/30/26, 10:02 AMMidTerm: Attempt review | Digilians
https://lms.digilians.gov.eg/mod/quiz/review.php?attempt=29803&cmid=41796/13

## Question 19
## Complete
## Question 20
## Complete
## Question 21
## Complete
## Question 22
## Complete
What is the difference between CMD and ENTRYPOINT in a Dockerfile?
a.ENTRYPOINT at runtime
b.CMD is for Linux
c.ENTRYPOINT for Windows
d.CMD runs at build time
You need to inspect why a container exited immediately after starting. Which command helps first?
a.docker inspect --live
b.docker exec -it container bash
c.docker logs
d.docker stats container
The correct answer is: docker logs
Which command builds a Docker image from a Dockerfile and tags it as myapp:v1?
a.docker create myapp:v1
b.docker run -t myapp:v1 .
c.docker build -t myapp:v1 .
d.docker tag . myapp:v1
The correct answer is: docker build -t myapp:v1 .
What is a Docker layer and why does it matter?
a.It is the memory limit per container
b.It is the container network interface
c.Each instruction in Dockerfile creates a cached layer
d.It is the Docker daemon version
5/30/26, 10:02 AMMidTerm: Attempt review | Digilians
https://lms.digilians.gov.eg/mod/quiz/review.php?attempt=29803&cmid=41797/13

## Question 23
## Complete
## Question 24
## Complete
## Question 25
## Complete
A container needs the environment variable DB_PASS at runtime. Which docker run option sets it?
a.--config DB_PASS=secret
b.--set DB_PASS=secret
c.--env-file DB_PASS=secret
d.-e DB_PASS=secret
The correct answer is: -e DB_PASS=secret
What is the difference between a VM and a container?
a.VMs share the host kernel
b.VMs share the host kernel
c.containers have their own OS kernel
d.Containers have their own OS kernel
You have a Docker Compose file. The web service should only start after the db service is healthy. Which config do you add?
a.depends_on with condition: service_healthy under web
b.restart: always under web
c.network: host under web
d.links: db under web
The correct answer is: depends_on with condition: service_healthy under web
5/30/26, 10:02 AMMidTerm: Attempt review | Digilians
https://lms.digilians.gov.eg/mod/quiz/review.php?attempt=29803&cmid=41798/13

## Question 26
## Complete
## Question 27
## Complete
## Question 28
## Complete
A multi-stage Dockerfile has a build stage and a final stage. What is the main benefit?
a.It runs builds in parallel
b.It enables multi-architecture builds automatically
c.The final image only contains what is needed, not build tools, making it smaller
d.Faster network downloads
The correct answer is: The final image only contains what is needed, not build tools, making it smaller
An Ingress resource routes traffic to two services: /api to backend-svc and / to frontend-svc. No Ingress Controller is installed. What happens?
a.The cluster rejects the Ingress YAML
b.Routing works but only for /api
c.Both services get the traffic directly
d.The Ingress has no effect until an Ingress Controller is installed
The correct answer is: The Ingress has no effect until an Ingress Controller is installed
You want to store a database password securely and inject it as an env variable into a Pod. What do you use?
a.A plain environment variable in the Deployment YAML
b.ConfigMap with the password value
c.A Kubernetes Secret referenced in the Pod env field
d.A hardcoded value in the container image
The correct answer is: A Kubernetes Secret referenced in the Pod env field
5/30/26, 10:02 AMMidTerm: Attempt review | Digilians
https://lms.digilians.gov.eg/mod/quiz/review.php?attempt=29803&cmid=41799/13

## Question 29
## Complete
## Question 30
## Complete
## Question 31
## Complete
A ConfigMap is updated while the Pod is running. The ConfigMap is mounted as a volume. What happens to the Pod?
a.The mounted files update automatically after a sync delay without restart
b.The update is rejected
c.The Pod crashes
d.Pod is automatically restarted
The correct answer is: The mounted files update automatically after a sync delay without restart
A PersistentVolumeClaim is in Pending state. What is the most likely reason?
a.No PersistentVolume matches the claim's storage class, access mode, or size
b.The Pod is not running
c.The Deployment has zero replicas
d.The namespace is wrong
The correct answer is: No PersistentVolume matches the claim's storage class, access mode, or size
Your app crashes repeatedly. kubectl get pods shows CrashLoopBackOff. What is your first debugging step?
a.Run kubectl exec into the pod
b.Scale down to 0 replicas
c.Delete and recreate the Pod
d.Run kubectl logs to read the container output
The correct answer is: Run kubectl logs to read the container output
5/30/26, 10:02 AMMidTerm: Attempt review | Digilians
https://lms.digilians.gov.eg/mod/quiz/review.php?attempt=29803&cmid=417910/13

## Question 32
## Complete
## Question 33
## Complete
## Question 34
## Complete
A Service with selector app=web is created but kubectl get endpoints shows no endpoints. What is the most likely issue?
a.No running Pods have the label app=web
b.The namespace is wrong
c.The Deployment does not exist
d.The Service port is wrong
The correct answer is: No running Pods have the label app=web
You want to store app configuration (non-sensitive) like APP_ENV=production and inject it into a Pod. What do you use?
a.ServiceAccount
b.PersistentVolume
c.ConfigMap
d.Secret
The correct answer is: ConfigMap
You want nginx to serve site A on domain app1.com and site B on domain app2.com from the same server. What nginx feature do you use?
a.Multiple nginx instances
b.upstream load balancing
c.Single server block with two root paths
d.Virtual hosts using multiple server blocks with server_name
The correct answer is: Virtual hosts using multiple server blocks with server_name
5/30/26, 10:02 AMMidTerm: Attempt review | Digilians
https://lms.digilians.gov.eg/mod/quiz/review.php?attempt=29803&cmid=417911/13

## Question 35
## Complete
## Question 36
## Complete
## Question 37
## Complete
etcd is unavailable. The cluster nodes are all running fine. What can still work and what breaks?
a.Running pods continue, but no new pods can be scheduled and no API changes take effect
b.Only the scheduler stops — all other components continue normally
c.Everything keeps working — etcd is only used during cluster setup
d.All running pods are immediately terminated because they lose their config
The correct answer is: Running pods continue, but no new pods can be scheduled and no API changes take effect
You have a log file where each line has: date, status, response_time separated by spaces. You want to print only the status column (column 2).
Which awk command is correct?
a.awk 'col=2 {print}' logfile
b.awk '{print $1}' logfile
c.awk -f 2 logfile
d.awk '{print $2}' logfile
The correct answer is: awk '{print $2}' logfile
You want to find all lines in access.log where the HTTP status code (field 9) is 500 and print only the IP address (field 1). Which awk one-liner is
correct?
a.awk '$9 == 500' access.log
b.awk 'NR==500 {print $1}' access.log
c.grep 500 access.log | cut -d' ' -f1
d.awk '$9 == 500 {print $1}' access.log
The correct answer is: awk '$9 == 500 {print $1}' access.log
5/30/26, 10:02 AMMidTerm: Attempt review | Digilians
https://lms.digilians.gov.eg/mod/quiz/review.php?attempt=29803&cmid=417912/13

## Question 38
## Complete
## Question 39
## Complete
## Question 40
## Complete
You mount a hostPath volume pointing to /var/data on a node. The Pod is rescheduled to a different node. What happens to the data?
a.Kubernetes copies the data before rescheduling
b.The data is lost — hostPath is tied to a specific node's filesystem
c.The Pod fails to start because hostPath is not portable across nodes
d.Data is automatically synced to the new node
The correct answer is: The data is lost — hostPath is tied to a specific node's filesystem
A developer creates a PVC requesting 10Gi with storageClassName: fast-ssd. No PV exists. What does Kubernetes do if a StorageClass named fast-
ssd is configured with a provisioner?
a.Kubernetes automatically provisions a new PV using the fast-ssd StorageClass provisioner
b.The PVC is rejected because no PV exists
c.The PVC stays Pending until an admin manually creates a matching PV
d.Kubernetes uses the default StorageClass and ignores the requested one
The correct answer is: Kubernetes automatically provisions a new PV using the fast-ssd StorageClass provisioner
A PV was created with reclaimPolicy: Delete. The PVC bound to it is deleted. What happens to the PV and its data?
a.The PV becomes Available and waits for a new PVC
b.The PV is released and kept for the next PVC to bind
c.The PV stays bound and data is preserved
d.The PV and its underlying storage are automatically deleted
The correct answer is: The PV and its underlying storage are automatically deleted
5/30/26, 10:02 AMMidTerm: Attempt review | Digilians
https://lms.digilians.gov.eg/mod/quiz/review.php?attempt=29803&cmid=417913/13