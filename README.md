# Google Cloud Platform (GCP) Cheat Sheet

## Table of Contents
- [Installation and Setup](#installation-and-setup)
- [gcloud CLI](#gcloud-cli)
- [Compute Engine](#compute-engine)
- [Cloud Storage](#cloud-storage)
- [Cloud Functions](#cloud-functions)
- [Cloud IAM](#cloud-iam)
- [Cloud Deployment Manager](#cloud-deployment-manager)
- [Best Practices and Security](#best-practices-and-security)
- [Integration with Other Tools](#integration-with-other-tools)
- [Troubleshooting Tips](#troubleshooting-tips)

## Installation and Setup

### gcloud CLI Installation
```bash
# Install gcloud CLI (Linux/macOS)
curl https://sdk.cloud.google.com | bash
exec -l $SHELL

# Install via package manager (Ubuntu/Debian)
echo "deb [signed-by=/usr/share/keyrings/cloud.google.gpg] https://packages.cloud.google.com/apt cloud-sdk main" | sudo tee -a /etc/apt/sources.list.d/google-cloud-sdk.list
curl https://packages.cloud.google.com/apt/doc/apt-key.gpg | sudo apt-key --keyring /usr/share/keyrings/cloud.google.gpg add -
sudo apt-get update && sudo apt-get install google-cloud-cli

# Install via Homebrew (macOS)
brew install --cask google-cloud-sdk

# Install via Docker
docker run -ti --name gcloud-config google/cloud-sdk gcloud auth login

# Verify installation
gcloud version
```

### Authentication and Configuration
```bash
# Initialize gcloud
gcloud init

# Login to Google Cloud
gcloud auth login

# Login with service account
gcloud auth activate-service-account --key-file=path/to/keyfile.json

# List configurations
gcloud config configurations list

# Set default project
gcloud config set project PROJECT_ID

# Set default region and zone
gcloud config set compute/region us-central1
gcloud config set compute/zone us-central1-a

# Show current configuration
gcloud config list

# Create new configuration
gcloud config configurations create my-config
gcloud config configurations activate my-config
```

## gcloud CLI

### General Commands
```bash
# Get help
gcloud help
gcloud compute instances --help

# List available regions
gcloud compute regions list

# List available zones
gcloud compute zones list

# List projects
gcloud projects list

# Set current project
gcloud config set project my-project-id

# List enabled APIs
gcloud services list --enabled

# Enable API
gcloud services enable compute.googleapis.com
gcloud services enable storage.googleapis.com

# Get information about current account
gcloud auth list
gcloud config get-value account
```

## Compute Engine

### Instance Management
```bash
# List instances
gcloud compute instances list

# Create instance
gcloud compute instances create my-instance \
    --zone=us-central1-a \
    --machine-type=e2-medium \
    --subnet=default \
    --network-tier=PREMIUM \
    --maintenance-policy=MIGRATE \
    --image=ubuntu-2004-focal-v20210720 \
    --image-project=ubuntu-os-cloud \
    --boot-disk-size=10GB \
    --boot-disk-type=pd-standard \
    --boot-disk-device-name=my-instance

# Create instance with startup script
gcloud compute instances create my-instance \
    --zone=us-central1-a \
    --machine-type=e2-medium \
    --image-family=ubuntu-2004-lts \
    --image-project=ubuntu-os-cloud \
    --metadata-from-file startup-script=startup.sh

# Start/Stop/Reset instances
gcloud compute instances start my-instance --zone=us-central1-a
gcloud compute instances stop my-instance --zone=us-central1-a
gcloud compute instances reset my-instance --zone=us-central1-a

# Delete instance
gcloud compute instances delete my-instance --zone=us-central1-a

# SSH into instance
gcloud compute ssh my-instance --zone=us-central1-a

# Copy files to/from instance
gcloud compute scp local-file.txt my-instance:~/remote-file.txt --zone=us-central1-a
gcloud compute scp my-instance:~/remote-file.txt ./local-file.txt --zone=us-central1-a
```

### Instance Templates and Groups
```bash
# Create instance template
gcloud compute instance-templates create my-template \
    --machine-type=e2-medium \
    --image-family=ubuntu-2004-lts \
    --image-project=ubuntu-os-cloud \
    --boot-disk-size=10GB

# Create managed instance group
gcloud compute instance-groups managed create my-group \
    --base-instance-name=my-instance \
    --size=3 \
    --template=my-template \
    --zone=us-central1-a

# Auto-scale instance group
gcloud compute instance-groups managed set-autoscaling my-group \
    --max-num-replicas=10 \
    --min-num-replicas=1 \
    --target-cpu-utilization=0.6 \
    --zone=us-central1-a

# Update instance group
gcloud compute instance-groups managed rolling-action start-update my-group \
    --version=template=my-new-template \
    --zone=us-central1-a
```

### Disks and Images
```bash
# List disks
gcloud compute disks list

# Create disk
gcloud compute disks create my-disk \
    --size=100GB \
    --zone=us-central1-a \
    --type=pd-ssd

# Attach disk to instance
gcloud compute instances attach-disk my-instance \
    --disk=my-disk \
    --zone=us-central1-a

# Create snapshot
gcloud compute disks snapshot my-disk \
    --snapshot-names=my-snapshot \
    --zone=us-central1-a

# Create image from disk
gcloud compute images create my-image \
    --source-disk=my-disk \
    --source-disk-zone=us-central1-a

# List images
gcloud compute images list --project=my-project-id
```

## Cloud Storage

### Bucket Management
```bash
# Create bucket
gsutil mb gs://my-bucket-name

# Create bucket with specific location and storage class
gsutil mb -p my-project-id -c regional -l us-central1 gs://my-bucket-name

# List buckets
gsutil ls

# List objects in bucket
gsutil ls gs://my-bucket-name
gsutil ls -r gs://my-bucket-name/**

# Delete bucket
gsutil rb gs://my-bucket-name
gsutil rb -f gs://my-bucket-name  # Force delete non-empty bucket
```

### Object Operations
```bash
# Upload file
gsutil cp local-file.txt gs://my-bucket-name/
gsutil cp -r local-directory gs://my-bucket-name/

# Download file
gsutil cp gs://my-bucket-name/file.txt ./
gsutil cp -r gs://my-bucket-name/directory ./

# Sync directories
gsutil rsync -r -d local-directory gs://my-bucket-name/remote-directory

# Move objects
gsutil mv gs://my-bucket-name/old-name.txt gs://my-bucket-name/new-name.txt

# Copy objects between buckets
gsutil cp gs://source-bucket/file.txt gs://destination-bucket/

# Delete objects
gsutil rm gs://my-bucket-name/file.txt
gsutil rm -r gs://my-bucket-name/directory/

# Set object metadata
gsutil setmeta -h "Content-Type:text/plain" gs://my-bucket-name/file.txt

# Make object public
gsutil acl ch -u AllUsers:R gs://my-bucket-name/file.txt
```

### Bucket Configuration
```bash
# Set bucket policy
gsutil iam ch user:user@example.com:objectViewer gs://my-bucket-name

# Enable versioning
gsutil versioning set on gs://my-bucket-name

# Set lifecycle policy
gsutil lifecycle set lifecycle.json gs://my-bucket-name

# Enable logging
gsutil logging set on -b gs://log-bucket gs://my-bucket-name

# Set CORS policy
gsutil cors set cors.json gs://my-bucket-name
```

### Example lifecycle.json
```json
{
  "rule": [
    {
      "action": {"type": "Delete"},
      "condition": {
        "age": 30,
        "matchesStorageClass": ["NEARLINE", "COLDLINE", "ARCHIVE"]
      }
    },
    {
      "action": {"type": "SetStorageClass", "storageClass": "NEARLINE"},
      "condition": {"age": 30}
    }
  ]
}
```

## Cloud Functions

### Function Management
```bash
# Deploy function
gcloud functions deploy my-function \
    --runtime python39 \
    --trigger-http \
    --allow-unauthenticated \
    --source . \
    --entry-point main

# Deploy function with environment variables
gcloud functions deploy my-function \
    --runtime python39 \
    --trigger-http \
    --set-env-vars KEY1=value1,KEY2=value2

# Deploy function triggered by Cloud Storage
gcloud functions deploy my-function \
    --runtime python39 \
    --trigger-bucket my-bucket-name \
    --source .

# Deploy function triggered by Pub/Sub
gcloud functions deploy my-function \
    --runtime python39 \
    --trigger-topic my-topic \
    --source .

# List functions
gcloud functions list

# Get function details
gcloud functions describe my-function

# Call function
gcloud functions call my-function --data='{"name":"World"}'

# View function logs
gcloud functions logs read my-function

# Delete function
gcloud functions delete my-function
```

### Function Source Code Example (Python)
```python
# main.py
import functions_framework
import json

@functions_framework.http
def main(request):
    """HTTP Cloud Function.
    Args:
        request (flask.Request): The request object.
    Returns:
        The response text, or any set of values that can be turned into a
        Response object using `make_response`
    """
    request_json = request.get_json(silent=True)
    request_args = request.args

    if request_json and 'name' in request_json:
        name = request_json['name']
    elif request_args and 'name' in request_args:
        name = request_args['name']
    else:
        name = 'World'
    
    return f'Hello {name}!'
```

## Cloud IAM

### User and Service Account Management
```bash
# List users
gcloud auth list

# Create service account
gcloud iam service-accounts create my-service-account \
    --description="My service account" \
    --display-name="My Service Account"

# List service accounts
gcloud iam service-accounts list

# Generate and download service account key
gcloud iam service-accounts keys create ~/key.json \
    --iam-account=my-service-account@my-project-id.iam.gserviceaccount.com

# Delete service account key
gcloud iam service-accounts keys delete key-id \
    --iam-account=my-service-account@my-project-id.iam.gserviceaccount.com

# Delete service account
gcloud iam service-accounts delete my-service-account@my-project-id.iam.gserviceaccount.com
```

### IAM Policy Management
```bash
# Get IAM policy
gcloud projects get-iam-policy my-project-id

# Add IAM policy binding
gcloud projects add-iam-policy-binding my-project-id \
    --member="user:user@example.com" \
    --role="roles/viewer"

gcloud projects add-iam-policy-binding my-project-id \
    --member="serviceAccount:my-service-account@my-project-id.iam.gserviceaccount.com" \
    --role="roles/storage.objectViewer"

# Remove IAM policy binding
gcloud projects remove-iam-policy-binding my-project-id \
    --member="user:user@example.com" \
    --role="roles/viewer"

# List roles
gcloud iam roles list

# Create custom role
gcloud iam roles create my_custom_role \
    --project=my-project-id \
    --file=role-definition.yaml

# Update custom role
gcloud iam roles update my_custom_role \
    --project=my-project-id \
    --file=role-definition.yaml
```

### Custom Role Definition Example
```yaml
# role-definition.yaml
title: "My Custom Role"
description: "Custom role for specific permissions"
stage: "ALPHA"
includedPermissions:
- storage.objects.get
- storage.objects.list
- compute.instances.get
- compute.instances.list
```

## Cloud Deployment Manager

### Deployment Management
```bash
# Create deployment
gcloud deployment-manager deployments create my-deployment \
    --config=config.yaml

# List deployments
gcloud deployment-manager deployments list

# Describe deployment
gcloud deployment-manager deployments describe my-deployment

# Update deployment
gcloud deployment-manager deployments update my-deployment \
    --config=updated-config.yaml

# Delete deployment
gcloud deployment-manager deployments delete my-deployment

# Preview deployment
gcloud deployment-manager deployments create my-deployment \
    --config=config.yaml \
    --preview
```

### Basic Deployment Manager Template
```yaml
# config.yaml
imports:
- path: vm-template.jinja

resources:
- name: my-vm
  type: vm-template.jinja
  properties:
    zone: us-central1-a
    machineType: e2-medium
    network: default
    sourceImage: projects/ubuntu-os-cloud/global/images/family/ubuntu-2004-lts
```

```jinja2
# vm-template.jinja
resources:
- name: {{ env["name"] }}
  type: compute.v1.instance
  properties:
    zone: {{ properties["zone"] }}
    machineType: zones/{{ properties["zone"] }}/machineTypes/{{ properties["machineType"] }}
    disks:
    - deviceName: boot
      type: PERSISTENT
      boot: true
      autoDelete: true
      initializeParams:
        sourceImage: {{ properties["sourceImage"] }}
    networkInterfaces:
    - network: global/networks/{{ properties["network"] }}
      accessConfigs:
      - name: External NAT
        type: ONE_TO_ONE_NAT
```

## Best Practices and Security

### Security Best Practices
```bash
# Enable audit logs
gcloud logging sinks create my-audit-sink \
    bigquery.googleapis.com/projects/my-project-id/datasets/audit_logs \
    --log-filter='protoPayload.serviceName="compute.googleapis.com"'

# Set up VPC firewall rules
gcloud compute firewall-rules create allow-http \
    --allow tcp:80 \
    --source-ranges 0.0.0.0/0 \
    --description "Allow HTTP traffic"

gcloud compute firewall-rules create allow-https \
    --allow tcp:443 \
    --source-ranges 0.0.0.0/0 \
    --description "Allow HTTPS traffic"

# Create VPC network
gcloud compute networks create my-vpc \
    --subnet-mode=custom

gcloud compute networks subnets create my-subnet \
    --network=my-vpc \
    --range=10.0.0.0/24 \
    --region=us-central1

# Enable private Google access
gcloud compute networks subnets update my-subnet \
    --region=us-central1 \
    --enable-private-ip-google-access

# Create Cloud KMS key ring and key
gcloud kms keyrings create my-keyring --location=global

gcloud kms keys create my-key \
    --location=global \
    --keyring=my-keyring \
    --purpose=encryption
```

### Monitoring and Logging
```bash
# Enable monitoring
gcloud services enable monitoring.googleapis.com

# Create alerting policy
gcloud alpha monitoring policies create --policy-from-file=policy.json

# View logs
gcloud logging read "resource.type=gce_instance" --limit=10

# Create log metric
gcloud logging metrics create my-metric \
    --description="My custom metric" \
    --log-filter='resource.type="gce_instance"'

# Export logs
gcloud logging sinks create my-sink \
    storage.googleapis.com/my-log-bucket \
    --log-filter='severity="ERROR"'
```

## Integration with Other Tools

### Terraform Integration
```hcl
provider "google" {
  project = "my-project-id"
  region  = "us-central1"
  zone    = "us-central1-a"
}

resource "google_compute_instance" "default" {
  name         = "my-instance"
  machine_type = "e2-medium"
  zone         = "us-central1-a"

  boot_disk {
    initialize_params {
      image = "ubuntu-os-cloud/ubuntu-2004-lts"
    }
  }

  network_interface {
    network = "default"
    access_config {
      // Ephemeral public IP
    }
  }
}
```

### Ansible Integration
```yaml
- name: Create GCP instance
  gcp_compute_instance:
    name: my-instance
    machine_type: e2-medium
    disks:
      - auto_delete: true
        boot: true
        initialize_params:
          source_image: projects/ubuntu-os-cloud/global/images/family/ubuntu-2004-lts
    network_interfaces:
      - network:
          selfLink: global/networks/default
        access_configs:
          - name: External NAT
            type: ONE_TO_ONE_NAT
    zone: us-central1-a
    project: my-project-id
    auth_kind: serviceaccount
    service_account_file: /path/to/credentials.json
    state: present
```

### Kubernetes Integration
```bash
# Create GKE cluster
gcloud container clusters create my-cluster \
    --zone=us-central1-a \
    --num-nodes=3 \
    --enable-autoscaling \
    --min-nodes=1 \
    --max-nodes=10

# Get credentials for kubectl
gcloud container clusters get-credentials my-cluster --zone=us-central1-a

# Delete cluster
gcloud container clusters delete my-cluster --zone=us-central1-a
```

## Troubleshooting Tips

### Common Issues and Solutions
```bash
# Check quota limits
gcloud compute project-info describe --project=my-project-id

# Check service account permissions
gcloud projects get-iam-policy my-project-id \
    --flatten="bindings[].members" \
    --format="table(bindings.role)" \
    --filter="bindings.members:my-service-account@my-project-id.iam.gserviceaccount.com"

# Debug API calls
gcloud compute instances list --log-http

# Check operation status
gcloud compute operations list --filter="zone:us-central1-a"

# Test connectivity
gcloud compute instances list --format="table(name,status,zone)"

# Check billing
gcloud billing accounts list
gcloud billing projects describe my-project-id

# View error logs
gcloud logging read "severity=ERROR" --limit=10 --format=json

# Test IAM permissions
gcloud auth application-default print-access-token
```

### Performance Optimization
```bash
# Use parallel operations
gcloud compute instances create instance-{1..5} \
    --async \
    --zone=us-central1-a \
    --machine-type=e2-medium

# Enable gcloud completion
gcloud components install completion

# Use filters to reduce output
gcloud compute instances list --filter="status:RUNNING"

# Use batch operations
gcloud compute instances create-with-container my-container-vm \
    --zone=us-central1-a \
    --container-image=gcr.io/my-project/my-image
```

## Common Use Cases and Patterns

### Load Balancing
```bash
# Create HTTP load balancer
gcloud compute url-maps create my-map \
    --default-service my-backend-service

gcloud compute target-http-proxies create my-proxy \
    --url-map my-map

gcloud compute forwarding-rules create my-rule \
    --global \
    --target-http-proxy my-proxy \
    --ports 80

# Create backend service
gcloud compute backend-services create my-backend-service \
    --protocol HTTP \
    --health-checks my-health-check \
    --global

# Add instance group to backend service
gcloud compute backend-services add-backend my-backend-service \
    --instance-group my-instance-group \
    --instance-group-zone us-central1-a \
    --global
```

### Auto Scaling with Load Balancer
```bash
# Create health check
gcloud compute health-checks create http my-health-check \
    --port 80 \
    --request-path /health

# Create instance template with load balancer tags
gcloud compute instance-templates create my-lb-template \
    --machine-type e2-medium \
    --image-family ubuntu-2004-lts \
    --image-project ubuntu-os-cloud \
    --tags http-server \
    --metadata startup-script='#!/bin/bash
apt-get update
apt-get install -y apache2
systemctl start apache2
systemctl enable apache2'

# Create managed instance group with auto-scaling
gcloud compute instance-groups managed create my-lb-group \
    --base-instance-name my-lb-instance \
    --size 2 \
    --template my-lb-template \
    --zone us-central1-a

gcloud compute instance-groups managed set-autoscaling my-lb-group \
    --max-num-replicas 10 \
    --min-num-replicas 2 \
    --target-cpu-utilization 0.6 \
    --zone us-central1-a
```

## Official Documentation Links

- [Google Cloud CLI Documentation](https://cloud.google.com/cli/docs)
- [Compute Engine Documentation](https://cloud.google.com/compute/docs)
- [Cloud Storage Documentation](https://cloud.google.com/storage/docs)
- [Cloud Functions Documentation](https://cloud.google.com/functions/docs)
- [Cloud IAM Documentation](https://cloud.google.com/iam/docs)
- [Deployment Manager Documentation](https://cloud.google.com/deployment-manager/docs)
- [Google Cloud Architecture Center](https://cloud.google.com/architecture)
- [Google Cloud Security Documentation](https://cloud.google.com/security/overview)