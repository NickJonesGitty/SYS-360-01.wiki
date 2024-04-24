Pre-lab: Once you have completed the prior labs.  You should stop and terminate any existing EC2 instances

This will limit any additional charges to your AWS Educate account

Also, will clean up your console for the Final Lab

DONE

Set up Documentation journal
Use GitHub wiki like other Tech Journals - or
Google doc
Record your configuration steps


DONE


Configure Networking (VPC, Elastic IPs, Gateway, Routing)
Collect Screenshots from VPC Console of VPC, Subnets, Gateway, Elastic IPs

DONE

Create Instances
Screenshot of Instance data from EC2 console

NEED REAL INSTANCES

Configure security groups
Screenshot of security groups from EC2 Console

NEED TO DO

NOTE: Also add a NAT-Gateway Instance in your Public Subnet
Revisit Lab 11-1!
Configure the routing table for Private Subnet to route Internet traffic through the NAT Gateway (this will allow your private systems to connect outbound for repos and updates)

DONE

Configure EC2-Web and EC2-MySQL as a LAMP Stack (can find lots of simple config guides online)
Folks have had success with this guide (thanks Nick R.): [https://www.digitalocean.com/community/tutorials/how-to-install-wordpress-on-centos-7Links to an external site.](https://www.digitalocean.com/community/tutorials/how-to-install-wordpress-on-centos-7) 
Just make sure to set up MySql on the DB instance - and update the Word Press config to point to a remote DB instead of localhost
Screenshot of working application
Alternatively: You can take the following screenshots
Web Server (pub subnet) - successful netcat to Database Server on tcp/3306
Jump Box (pub subnet) - Unsuccessful netcat to Database server on tcp/3306
Jump box to database server - successful ssh
Web server to Database server - unsuccessful ssh
(screenshots of security groups and or NACLs should show that the rules are correct)