Welcome to the aws wiki!

# Example Bookstrap Scripts
I've collected a few bootstap scripts along the way. 
## Install Apache on Linux AMI, Create Index, and S3 Bucket
Note: Requires that the instance be granted a S3_admin type role
#!/bin/bash
`yum update -y`
`yum install httpd -y`
`service httpd start`
`chkconfig httpd on`
`cd /var/www/html`
`echo "<html><h1>Hello Cloud Gurus Welcome To My Webpage</h1></html>" > index.html`
`aws s3 mb s3://YOURBUCKETNAMEHERE`
`aws s3 cp index.html s3://YOURBUCKETNAMEHERE`

## Install Apache, Install Older WordPress for Linux AMI
Note: Installing a much older version of WordPress is not the best idea. This Bootscrip script was created because the Limux AMI yum update would not let users install php72.
`#!/bin/bash`
`yum install httpd php php-mysql -y`
`cd /var/www/html`
`wget https://wordpress.org/wordpress-5.1.1.tar.gz`
`tar -xzf wordpress-5.1.1.tar.gz`
`cp -r wordpress/* /var/www/html/`
`rm -rf wordpress`
`rm -rf wordpress-5.1.1.tar.gz`
`chmod -R 755 wp-content`

chown -R apache:apache wp-content

service httpd start

chkconfig httpd on


