# Cloud Security Principles and Frameworks


## Reading & Resources 
- [AWS Architecture Blog - Compute Abstractions on AWS: A Visual Story](https://aws.amazon.com/blogs/architecture/compute-abstractions-on-aws-a-visual-story/)
- ChatGPT & BARD

# Bookmark and Review
- [13 Compliance Frameworks for Cloud-based Orgs](https://www.horangi.com/blog/13-compliance-frameworks-for-cloud-based-organizations)
- [Cloud Security Alliance (CSA)](https://cloudsecurityalliance.org/)
- [Cloud Controls Matrix (CCM)](https://cloudsecurityalliance.org/research/cloud-controls-matrix/)
- [CSA Security Guidance for Cloud Computing](https://cloudsecurityalliance.org/research/guidance/)

# Why is this important?
- Many companies are shifting to Cloud-based models. It provides them a cost-effective way to access power and speed of hardware at a fraction of the cost. It also provides unprecedented access to scalability over an internally housed system. 
- As companies move to Cloud-based services there are compliance regulations that clients and providers should be aware of. 


# Explain the levels of abstraction in AWS to someone without a technical background.
- Imagine a small town and its downtown area. This building is 3 floors with a basement. 
- Basement: Physical hardware (servers, storage, etc.) ️
- Ground Floor: Virtual Machines (rented rooms with basic software)
- First Floor: Containers (smaller, portable units for specific apps)
- Second Floor: Serverless Computing (helpful assistants for tasks)
- Penthouse: PaaS/SaaS (fully furnished apartments with ready-to-use apps) ️

With each level up it gets less user-intensive and more reliant on the provider of the service. 

# What are the control plane and data plane responsible for in container abstraction?
- Control plane - manage the container's lifecycle, scheduling of containers on resources load balancing provide API for users to interact with. 
- Data Plane - runs the container, executes code within the container, networking and communication, and storage and resource utilization. 

# Where does AWS Lambda fall in the layers of abstraction and what makes it so special?
- This is the top level as it's used to perform a function only at the SaaS/PaaS level. 
