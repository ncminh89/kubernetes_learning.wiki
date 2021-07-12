Create subnet

`aws ec2 create-subnet --vpc-id vpc-ea1a168d --cidr-block 172.31.0.0/24`

--cidr-block: looking for the cidr of vpc + /24

Create ec2 install | Amazon linux x64

`aws ec2 run-instances --image-id ami-0e5182fad1edfaa68 --count 1 --instance-type t2.micro --key-name mitofu --security-group-ids sg-f15d1b8e --subnet-id subnet-6e7f829e`