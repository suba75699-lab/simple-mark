terraform {

required providers {

local = {

source = "hashicorp/local"

}

0.40 4G+

provider "local" {}

resource "local_file" "example" {

}

filename = "hello.txt"

content = "Infrastructure as Code using Terraform"
