## JonesVPC 

**Name tag:** ```JonesVPC```

**IPv4 CIDR block:** ```10.0.0.0/16```

- **Rest is Default**

***

## Subnets (VPC -> Subnets)

### Public Subnet

<blockquote>

_**Select VPC:**_ ```JonesVPC```

_**Name:**_ ```JonesPublic```

_**Availability Zone:**_ ```us-east-1a```

_**CIDR Block:**_ ```10.0.1.0/24```

</blockquote>

### Private Subnet

<blockquote>

_**Select VPC:**_ ```JonesVPC```

_**Name:**_ ```JonesPrivate```

_**Availability Zone:**_ ```us-east-1b```

_**CIDR Block:**_ ```10.0.2.0/24```

</blockquote>

***

## Internet Gateway

**Name:** ```Jones-IGW```

_**Internet Gateway**_ (VPC -> Internet Gateways)

**Name:** ```JonesVPC-igw```

Select ```JonesVPC-igw``` -> Actions -> Attach to VPC - Select ```JonesVPC ```

***

## Route Tables (VPC -> Route Tables) 

### Public Routing Table:

<blockquote>

Name: PublicRouting 

Select ```JonesVPC``` 

</blockquote>

### Private Routing Table

<blockquote>  

Name: ```PrivateRouting```

Select ```JonesVPC```

</blockquote>

### NAT Gateway:

PrivateRouting -> Routes -> Edit Routes

Add Route: 

Destination: 0.0.0.0/0

Target: ```nat-0b68540530bdd7a51```

TESTING





***

## Associate Subnets to Route Tables

```PublicRouting``` subnet -> ```Subnet Associations``` - Edit Subnet Associations 

Select ```JonesPublic``` subnet -> Save 


```PrivateRouting``` subnet -> ```Subnet Associations``` - Edit Subnet Associations 

Select ```JonesPrivate``` subnet -> Save 

Main route table kept Default Configuration

***

## Adding Routes 

Select ```PublicRouting``` table -> Routes -> Edit Routes 

Added the Following Route: 

Destination: ```0.0.0.0/24```

Target: Internet Gateway - ```igw-046e730f0f63f9b75```

**Save Routes** 

***

## Testing VPC, Routing, and Subnets

Pings from Private Instance (success to Public, Fail to Internet) - _**SUCCESSFUL**_

Pings from Public Instance (success to Private, Success to Internet) - _**SUCCESFUL**_

- Security Groups were modified to allow both SSH and ICMP for testing purposes. SCP was utilized to transfer the private key from local to the public subnet instance.  

## NAT Gateway Instance 

Name: ```Jones-NAT-Gateway```

- Assigned to JonesVPC and Public Subnet

Primary Public IPv4: 34.199.56.250

Primary Private IPv4: 10.0.1.62

## Testing NAT Gateway

Ping of 8.8.8.8 from your Private Instance - SUCCESFUL






 


