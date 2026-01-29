# Implement Cloud Security Fundamentals On Google Cloud  
  
## Overview:  
  
Deploy, configure, and test a new Kubernetes Engine cluster that will be used for application development and pipeline testing by the development team.  
  
As per the organization's security standards ensure that the new Kubernetes Engine cluster is built according to the organization's most recent security standards and thereby must comply with the following:  
1. The cluster must be deployed using a dedicated service account configured with the least privileges required.  
2. The cluster must be deployed as a Kubernetes Engine private cluster, with the public endpoint disabled, and the master authorized network set to include only the ip-address of the company group's management jumphost.  
3. The Kubernetes Engine private cluster must be deployed to the build-subnet in the Build Virtual Private cloud (VPC).  
4. The minimum permissions required by the service account that is specified for a Kubernetes Engine cluster is covered by these three built in roles:  
  
roles/monitoring.viewer  
roles/monitoring.metricWriter  
roles/logging.logWriter  
  
 5. Harden the cluster's security guide in the Use least privilege Google service accounts section.  
  
 6. Bind the above roles to the service account used by the cluster as well as a custom role that in order to provide access to any other services specified by the development team.  
  
 7. The development team requires that the service account used by the cluster should have the permissions necessary to add and update objects in Google Cloud Storage buckets. Create a new custom IAM role that will provide the following permissions:  
  
storage.buckets.get  
storage.objects.get  
storage.objects.list  
storage.objects.update  
storage.objects.create  
  
## Notes:  
* Test the new cluster and that it is correctly configured by connecting to it from the jumphost, in the management subnet mgmt-subnet.  
* The compute instance is not in the same subnet as the private cluster so make sure that the master authorized networks for the cluster includes the internal ip-address for the instance, and you must specify the --internal-ip flag when retrieving cluster credentials using the gcloud container clusters get-credentials command.  
* Validate that the cluster is working correctly by deploying a simple application to the cluster to test that management access to the cluster using the kubectl tool is working from the jumphost compute instance.  
* Use the correct region and zone.  
* Build Infrastructure With Terraform On Google Cloud