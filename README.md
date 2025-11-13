# genai-project-1
Create main.tf
--------------

locals {
  name = "Rowland-Gen-AI"

}

resource "aws_vpc" "vpc" {
  cidr_block       = var.cidr
  instance_tenancy = "default"

  tags = {
    Name = "${local.name}-vpc"
  }
}

//Creating internet Gateway 
resource "aws_internet_gateway" "igw" {
  vpc_id = aws_vpc.vpc.id

  tags = {
    Name = "${local.name}-IGW"
  }
}

# create public subnet 1
resource "aws_subnet" "pub_sub1" {
  vpc_id            = aws_vpc.vpc.id
  cidr_block        = var.public_subnet_1
  availability_zone = "eu-west-3a"

  tags = {
    Name = "${local.name}-pub_sub1"
  }
}

//creating public route table 
resource "aws_route_table" "pub-rt" {
  vpc_id = aws_vpc.vpc.id
  route {
    cidr_block = var.allcidr
    gateway_id = aws_internet_gateway.igw.id
  }
  tags = {
    Name = "${local.name}-pub_rt"
  }
}

//creating public route table association 1
resource "aws_route_table_association" "pub-RTA1" {
  subnet_id      = aws_subnet.pub_sub1.id
  route_table_id = aws_route_table.pub-rt.id
}


//security group for docker host 
resource "aws_security_group" "docker-sg" {
  name        = "docker-sg"
  description = "allowing inbound traffic"
  vpc_id      = aws_vpc.vpc.id

  ingress {
    description = "SSH"
    protocol    = "tcp"
    from_port   = var.sshport
    to_port     = var.sshport
    cidr_blocks = [var.allcidr]
  }

  ingress {
    description = "http-port"
    protocol    = "tcp"
    from_port   = var.httpport
    to_port     = var.httpport
    cidr_blocks = [var.allcidr]
  }

  ingress {
    description = "app-port"
    protocol    = "tcp"
    from_port   = var.appport
    to_port     = var.appport
    cidr_blocks = [var.allcidr]
  }

  ingress {
    description = "docker-port"
    protocol    = "tcp"
    from_port   = var.dockerport
    to_port     = var.dockerport
    cidr_blocks = [var.allcidr]
  }

  egress {
    from_port   = 0
    to_port     = 0
    protocol    = "-1"
    cidr_blocks = [var.allcidr]
  }
  tags = {
    name = "${local.name}-docker-sg"
  }
}

#creating the RSA keypair of size 4096 bits
resource "tls_private_key" "key" { 
  algorithm = "RSA"
  rsa_bits  = 4096
}

//saving the private key locally
resource "local_file" "key" {
  content         = tls_private_key.key.private_key_pem
  filename        = "chat-key"
  file_permission = "600"
}

//Registering the Public Key on AWS
resource "aws_key_pair" "key" {
  key_name   = "chat-pub-key"
  public_key = tls_private_key.key.public_key_openssh
}


#creating m-node redhart instance
resource "aws_instance" "docker" {
  ami                         = var.redhat 
  instance_type               = "t2.medium"
  key_name                    = aws_key_pair.key.id
  subnet_id                   = aws_subnet.pub_sub1.id
  vpc_security_group_ids      = [aws_security_group.docker-sg.id]
  associate_public_ip_address = true
  user_data                   = file("./docker.sh")
  tags = {
    Name = "docker"
  }

}


Create Output.tf
----------------

output "docker_ip" {
  value = aws_instance.docker.public_ip
}



create provider.tf
------------------

provider "aws" {
  region  = "eu-west-3"
  profile = "default"
}



create variable.tf
-----------------

variable allcidr {}
variable redhat  {}
variable cidr  {}
variable public_subnet_1  {}
variable sshport  {}
variable httpport  {}
variable dockerport  {}
variable appport  {}


create terraform.tfvars
------------------------

allcidr = "0.0.0.0/0"
redhat  = "ami-0574a94188d1b84a1"
cidr = "10.0.0.0/16"
public_subnet_1 = "10.0.1.0/24"
sshport = 22
httpport = 80
dockerport = 8080
appport = 8000


Create docker.sh
----------------

#!/bin/bash
sudo yum update -y
sudo yum upgrade -y
sudo yum install -y yum-utils
sudo yum install -y git
sudo yum-config-manager --add-repo https://download.docker.com/linux/centos/docker-ce.repo
sudo yum install docker-ce -y
sudo systemctl start docker
sudo systemctl enable docker
sudo usermod -aG docker ec2-user


Provision infrastructure
-----------------------

terraform init
terraform validate
terraform plan
terraform apply -auto-approve

when you are ready to destroy the setup run:
terraform destroy -auto-approve
